# Mapping Document Automation — Design 

| | |
|---|---|
| **Status** | Design / proposal. Nothing in this document is built yet |
| **Goal** | Operations downloads a current, standard-format mapping sheet for any customer message, generated from the code and the customer reference document |
| **Principle** | Deterministic. The same inputs always give the same sheet. Every cell is traceable to a file and line, or to a line in the customer spec. Anything that cannot be proven is listed as *Needs confirmation*, never guessed |
| **Pilot** | Solvay (JSON). Examples below come from `apps-edi/Solvay/` |

---

## 1. Problem

Today a mapping sheet is built by hand from the code and the customer's reference. The code lives on the server, the reference lives on the support portal, and sheets go stale after every customer change. Operations must ask a developer each time.

---

## 2. End-to-end flow

```mermaid
flowchart LR
    subgraph IN["1. Inputs"]
        A["Java code<br/>(server, read-only)"]
        B["Customer spec / samples<br/>(support portal)"]
        CFG["Customer config<br/>(message, class, direction)"]
    end

    subgraph EX["2. Extract"]
        C["Code extractor"]
        D["Spec extractor"]
    end

    ROWS[("3. Normalised rows<br/>JSON per message")]

    subgraph MT["4. Match and classify"]
        M["Join on field path"]
        S{"Status"}
    end

    R["5. Renderer<br/>fixed Excel template"]
    P["6. Publish<br/>portal page for Ops"]

    A --> C
    B --> D
    CFG --> C
    CFG --> D
    C --> ROWS
    D --> ROWS
    ROWS --> M --> S
    S --> R --> P
```

Each stage reads one file and writes one file, so a stage can be re-run, tested and diffed on its own.

---

## 3. Technical flow (stage by stage)

### 3.1 Stage 1 — Fetch inputs

| Item | How | Output |
|---|---|---|
| Java sources | Scheduled read-only SFTP/SSH pull from the server folder (the same access used for WinSCP). Fall back to git when the server is unreachable, and say so in the footer | `work/<customer>/src/*.java` + `manifest.json` (file, SHA-256, size, modified time, source = server\|git) |
| Customer spec | Download from the support portal (API or direct URL) or a watched upload folder. Accept `.xlsx`, `.csv`, sample `.json` / `.xml` | `work/<customer>/spec/*` |
| Config | One small YAML per message (below) | `customers/<customer>/messages.yaml` |

```yaml
customer: Solvay
cono: IT
messages:
  - id: SOLV2FOOUT
    name: Freight Order (API 3, outbound)
    direction: outbound
    format: json
    class: SolvayFOPlanBookingConfirmation
    spec: spec/FO_test.json
  - id: API6
    name: Order Request / Freight Booking (inbound)
    direction: inbound
    format: json
    class: SolvayOrderRequest
    spec: spec/6200000256-FB.json
```

The config is the only manual input. It says which class implements which message, so the extractor does not guess.

### 3.2 Stage 2a — Code extractor

Two techniques, used in order.

**Phase A: regex inventory (quick, rough).** Finds every field touched. Cannot link a read to a write and cannot see conditions. Useful as a first pass and as a cross-check for Phase B (counts must agree).

| Pattern (Java regex) | Finds |
|---|---|
| `get(EX\d+)Value\("(\w+)"\)` | read of a TIETAN field, e.g. `getEX20Value("ERFN20")` |
| `getEX30EX12ValueFields\("(\w+)"` | read of an address block by address type |
| `\.opt(String\|Boolean\|JSONObject\|JSONArray)\("(\w+)"` | read of a JSON field (inbound JSON) |
| `\.put\("(\w+)"` | write of a JSON key (outbound JSON) |
| `\.addField\("(\w+)"` | write of a TIETAN column (inbound) |
| `xPath\.compile\("([^"]+)"\)` / `getNodeContent\("(\w+)"\)` | read of an XML path (XML customers) |

Real inventory from the pilot files (regex only):

| File | `getEX..Value` | `getEX30EX12` | `opt*("...")` | `.put("...")` | `.addField("...")` |
|---|---|---|---|---|---|
| `SolvayFOPlanBookingConfirmation.java` | 49 | 7 | 8 | 136 | 0 |
| `SolvayOrderRequest.java` | 0 | 0 | 178 | 0 | 8 |
| `SolvayTransportationDocument.java` | 2 | 0 | 171 | 0 | 34 |

Reading the table: the outbound class is a **TIETAN read -> JSON write** mapper (49 reads, 136 writes). The two inbound classes are **JSON read -> TIETAN write** mappers (about 170 reads each, 8 and 34 writes). Those counts tell the extractor which direction each class runs.

**Phase B: syntax tree (accurate).** Use JavaParser (an ordinary Java library, Java 21 supported) to build the syntax tree of each class, then:

```mermaid
flowchart TD
    F["Java file"] --> T["Parse to syntax tree (JavaParser)"]
    T --> R["Collect READS<br/>method calls matching the read patterns<br/>(with argument literal + line)"]
    T --> W["Collect WRITES<br/>put / addField calls<br/>(key literal + value expression + line)"]
    T --> V["Collect LOCAL VARIABLES<br/>String sX = <read expression>"]
    R --> DF["Data-flow (one level)<br/>value expression of a write<br/>-> variable -> its read"]
    W --> DF
    V --> DF
    T --> G["Collect GUARDS<br/>enclosing if / ternary / switch conditions"]
    G --> ATT["Attach guards to each write"]
    DF --> ROW["Mapping row"]
    ATT --> ROW
    DF -.->|"cannot resolve"| NC["Row with status Needs confirmation"]
```

Algorithm for one write, `out.put("key", expr)`:

1. Record `key`, the line, and the **enclosing path** (for nested JSON: `transportationDocument.carrierParty.lbnId`, built by following `new JSONObject().put(...)` and `getJSONObject(...)` chains).
2. Look at `expr`:
   - a literal (`"Q41_200"`) -> source = **constant**.
   - a ternary of literals (`bFreightOrder ? "TO" : "BO"`) -> source = constant, rule = the quoted ternary.
   - a variable -> find its declaration in the same method; if it is `x = objEX92.getEX20Value("F")` -> source = `EX20.F`.
   - a call to a local helper (`sourcePartyId(...)`, `getOutboundContainerType(...)`) -> source = the helper's argument reads, rule = "via helper `name`" with a link to its line.
   - anything else -> **Needs confirmation** (listed with the expression text).
3. Collect every enclosing `if` / ternary / `switch` condition text, in order. They become the **Rule** column, quoted exactly as written.
4. Emit a row.

Limits, stated up front: one level of variable following, local helpers one level deep, no inter-class tracing. These cover most of the Solvay code. The rest is reported as *Needs confirmation* rather than guessed.

### 3.3 Stage 2b — Spec extractor

| Spec type | Method | Gives |
|---|---|---|
| Sample JSON | Walk every path (`a.b[].c`), record type of each value, presence per sample, example value | path, type, example |
| Sample XML | Walk every element and attribute path | path, type, example |
| Excel / CSV table from the portal | Read columns by header name (header names mapped once in config) | path, description, type, length, mandatory |
| EDIFACT segment table | Read segment / element / qualifier columns | segment path, description |

Where the spec has a description, it is copied word for word. Where it has none, the description cell is left empty. Nothing is written by a model.

### 3.3a Stage 2c — Meridian field dictionary (makes the sheet readable for Operations)

Operations thinks in Meridian screens, not in column codes. A third input, the **field dictionary**, translates every TIETAN column into what Operations sees.

| Dictionary column | Example | Where it comes from |
|---|---|---|
| Table + column | `EX20.ERFN20` | key |
| Meridian screen / section | Doc Entry > Header | support page (field help / doc entry documentation) |
| Field label | Shipper Reference Number | support page |
| Level | Header / Container (`EX25`) / Line item (`EX29`) / Address (`EX30`) / Invoice (`EX36`) | support page, or the table name as fallback |
| Type / length / allowed values | text(20) | support page, or the schema script (`TIEx.sql`) as fallback |
| Lookup | `PortLoadID` -> `EX55` ports | support page or schema |

Source (confirmed from the support portal): **Tietan Support > development > Document Layout Only** (`view_layout_only.php`). The page is a form (Cono, Document, database `production_docs`) that returns an HTML table with these columns:

| Portal column | Use |
|---|---|
| `OrderNo` | screen order of the field; rows in the sheet follow it |
| `FieldName` + `TableName` | join key to code reads and writes (e.g. `NAME30` + `EX30`) |
| `FieldDescription` | the Operations label (e.g. Shipper, Shipper Extra Text, Consignee, Notify Party) |
| `AIR_Description`, `TRUCK_Description` | label when the mode is air or truck, when different |
| `Row`, `Column`, `NumberRows` | position on the Meridian screen |
| `Type` | `ADDRESS`, `STRING`, `TEXT`, ... |
| further columns (cut off in the screenshot) | appear to hold address-type codes (`EX`, `CO`, `NO`); to be read from the full page |

How the scraper uses it:
- **Fetch:** an authenticated HTTP request to the form for each (Cono, Document) pair. The Document list comes from the dropdown, so doc entry, line items, containers and so on are all covered. Credentials are supplied from a secrets store and are never written into files or the repo.
- **Per Cono:** layouts can differ by Cono, so the dictionary is stored per Cono and the sheet uses the Cono of the message (Solvay: `IT`).
- **Address blocks:** an `ADDRESS` row carries the label and the `STRING` rows that follow (`NAME30`, `ADR130` ... `ADR530`) have blank descriptions. The parser attaches each of them to the preceding `ADDRESS` block, giving labels such as "Shipper > address line 2". `ExtraText` rows keep their own label.
- **Mode-aware labels:** where `AIR_Description` or `TRUCK_Description` is filled, the sheet shows it as an extra label for that mode.
- **Fallbacks:** schema scripts (`apps-edi/dsm/db/TIEx.sql`) give type and length where the portal gives none. A column the portal does not list goes to a **Missing labels** list.

How it is used:
- Every code row `EX30.NAME30` gets the screen, label and level (Header, Container, Line item, Address, Charge) from the dictionary, so the sheet shows **Doc Entry > Shipper > Name** next to the code name.
- Rows are ordered by `OrderNo` (the order Operations sees on screen), not by the order the Java writes them.
- Validation messages are lifted **verbatim from `checkFile`** (for example `Missing Requested Container Loading Date.`) into a **"What Operations sees if missing"** column. This is the same idea as the validation column in `GoodYear TR Mapping.xlsx`.
- Code lookups are labelled (`PortLoadID` -> "Port of Loading, from port table `EX55`").
- The dictionary is built once per Cono and reused by every customer.

Example, from the existing GoodYear TR mapping workbook (spec side) combined with the dictionary. The Meridian label column below is illustrative, and the real value comes from the portal table for the message's Cono:

| Customer field (spec) | Meridian screen > label | Column | Validation shown to Ops |
|---|---|---|---|
| `FTX+BLC+++6800831714` Shipper Reference Number | Doc Entry > Header > Shipper Ref | `ERFN20` | Missing Shipper Reference Number. |
| `RFF+BN` Booking Number | Doc Entry > Header > Booking No | `PickupDelRefNo` | Missing Booking Number. |
| `RFF+FF` BDP Reference Number | Doc Entry > Header > Job Number | `EREF20` | (none) |
| `LOC+9` Port of Load | Doc Entry > Header > Port of Load | `PortLoadID` | Missing Port of Load. |
| `DTM+132` Estimated Time of Arrival | Doc Entry > Header > ETA | `ETAD20` | Missing ETA Date. |

The screen and label text in the middle column is illustrative: it must come from the portal's Document Layout table, which I have seen only as a partial screenshot.

Line-item and container rows follow the same rule. `EX29.HZFG29` appears under **Line items** as the dangerous-goods flag, `EX29.ExxonOCLN` as the customer line reference used for linking, and `EX25.ReqLoadDisDate` under **Containers** as the requested loading date, each with the Ops label and the validation text.

### 3.4 Stage 3 — Normalised row (the contract between stages)

```json
{
  "message": "SOLV2FOOUT",
  "direction": "outbound",
  "source": { "kind": "tietan", "table": "EX20", "field": "ShipRef7" },
  "target": { "kind": "json", "path": "senderParty.lbnId" },
  "rule": "direct",
  "guards": [],
  "code_ref": { "file": "SolvayFOPlanBookingConfirmation.java", "line": 593 },
  "confidence": "traced"
}
```

`confidence` is one of `traced` (read-to-write proven), `constant`, `via-helper`, `untraced`.

### 3.5 Stage 4 — Match and classify

Join code rows and spec rows on the normalised path (case-insensitive, array indexes removed, namespace prefixes stripped).

```mermaid
flowchart TD
    S["Spec path"] --> Q{"Used by code?"}
    Q -- yes --> M["Mapped"]
    Q -- no --> U["Unmapped"]
    C["Code path"] --> Q2{"In spec?"}
    Q2 -- yes --> M
    Q2 -- no --> X["Code-only / doubtful"]
    C --> Q3{"confidence = untraced?"}
    Q3 -- yes --> N["Needs confirmation"]
```

| Status | Meaning | What Operations does with it |
|---|---|---|
| **Mapped** | In spec and in code | Reads the rule and target |
| **Unmapped** | In spec, not used by code | Decides whether the business needs it. Feeds change requests |
| **Code-only / doubtful** | In code, not in spec | Confirms with the customer (hard-coded value, or a field the spec does not mention) |
| **Needs confirmation** | The extractor could not prove the source | A developer confirms; the row lists the exact expression |

### 3.6 Stage 5 — Render

A fixed Excel template, one sheet per message, same columns for every customer.

| # | Column | Source |
|---|---|---|
| 1 | Source field / path | code or spec |
| 2 | Customer description | spec text only |
| 3 | Type / length | spec |
| 4 | Mandatory | spec |
| 5 | Target `table.field` or JSON path | code |
| 6 | Meridian screen > label | field dictionary (section 3.3a) |
| 7 | Level (Header / Container / Line item / Address / Charge) | field dictionary |
| 8 | Rule or default | quoted guards and ternaries from code |
| 9 | What Operations sees if missing | validation text lifted verbatim from `checkFile` |
| 10 | Status | section 3.5 |
| 11 | Code reference `file:line` | code |
| 12 | Confidence | extractor |

Rows are ordered by Level, then by the order on the Meridian screen. Developer-only columns (11, 12) sit at the far right and can be hidden for Operations.

Extra sheets: **Header** (customer, CONO, message, direction, generated on, source = server or git, file SHA-256), **Unmapped / Code-only**, **Needs confirmation**, **Change log** (carried over from the previous run: what changed since last time).

Renderer: Apache POI (Java, same stack as the rest) or openpyxl. Styling is fixed so every customer's sheet looks the same.

### 3.7 Stage 6 — Publish

```mermaid
sequenceDiagram
    participant Dev as Developer / code change on server
    participant Job as Generator job
    participant Portal as Support portal
    participant Ops as Operations

    Dev->>Job: file hash changed (nightly check or on demand)
    Job->>Job: fetch, extract, match, render
    Job->>Portal: upload .xlsx + manifest to the customer page
    Ops->>Portal: opens customer page
    Portal-->>Ops: latest sheet, "generated <date>, hash <short>"
    Ops->>Ops: downloads, reviews Needs confirmation rows
```

The job only regenerates when a source file hash or a spec file changed, and writes a diff of rows (added / removed / changed) into the Change log sheet. A failed run keeps the last good sheet and marks it **stale** with the reason.

---

## 4. Worked example 1 — Solvay outbound Freight Order (`SOLV2FOOUT`, API 3)

Class: `SolvayFOPlanBookingConfirmation`. Direction: TIETAN `EX20` / `EX29` / address tables -> Solvay JSON. `bFreightOrder = sTYPE.equals("SOLV2FOOUT")` switches between Freight Order and Freight Booking (`SOLV2BCOUT`).

What the code does (exact statements):

```java
String senderLbnId    = objEX92.getEX20Value("RFN120").trim();
String recipientLbnId = objEX92.getEX20Value("ShipRef7").trim();
jsonOrderedMap.put("senderParty",    new JSONObject().put("lbnId", recipientLbnId));
jsonOrderedMap.put("recipientParty", new JSONObject().put("lbnId", senderLbnId));
transportationDocument.put("categoryCode",     bFreightOrder ? "TO"   : "BO");
transportationDocument.put("documentTypeCode", bFreightOrder ? "ZP40" : "ZB40");
```

Rows the extractor would emit (line numbers are from the file at the time of writing and shift with edits):

| Source | Target | Rule (quoted from code) | ~Line | Confidence |
|---|---|---|---|---|
| constant `Q41_200` | `originatorId` | always | 586 | constant |
| `EX20.ShipRef7` | `senderParty.lbnId` | direct. **Note the swap:** sender gets the recipient value | 585, 593 | traced |
| `EX20.RFN120` | `recipientParty.lbnId` | direct (same variable also feeds `documentRecipientParty.lbnId`) | 584, 594-595 | traced |
| constant | `senderParty.standardIds` (empty array) | only when `!bFreightOrder` | 598 | constant + guard |
| constant `TO` / `BO` | `categoryCode` | `bFreightOrder ? "TO" : "BO"` | 623 | constant |
| constant `ZP40` / `ZB40` | `documentTypeCode` | `bFreightOrder ? "ZP40" : "ZB40"` | 624 | constant |
| `EX29.ISOC29` (first non-empty, container filter) | `transportMeansTypeCode`, `vehicleResource.vehicleResourceId` | via helpers `getOutboundContainerType` -> `getMeansOfTransport`; only when `bFreightOrder` | 654-655 | via-helper + guard |
| `EX29.HZFG29` (any line = `Y`) | `dangerousGoodsIndicator` | `true` if any line item has `HZFG29` = `Y` | 657 | traced |
| `EX20.ShipRef8` | `carrierParty.standardIds[0].value` (`schemeAgencyId` = `TM`) | only when `bFreightOrder` | ~700 | traced + guard |
| `EX20.SCAC20` | additional party standard id (`schemeAgencyId` = `182`) | direct | ~715 | traced |
| `<FU>` + `<FUR item id>` + `<PRD item id>` | `businessTransactionDocumentReferences[].id` (`typeCode` `618`, `itemId` = PRD) | one per PRD item, only when `bFreightOrder`; id is `FU_FUR_PRD` | 778 | via-helper + guard |
| first Freight Unit, else `EX20.ERFN20` | `baseBusinessTransactionDocumentReference.id` (`typeCode` `1122`, `versionId` `1`) | `bFreightOrder && !sFirstFreightUnit.isEmpty() ? sFirstFreightUnit : sERFN20` | 798 | traced |
| `EX20.DELT20` | `transportationTerms.transportModeCode` | switch: `1`->`03`, `2`->`04`, `4`->`01`, default `03`; **forced `01` for Freight Order**; emitted only when `!bFreightOrder` | ~820 | traced + guard |
| `sExternalDocumentId` | `externalDocumentId` | assigned from a variable set elsewhere | 580 | **untraced** (listed under Needs confirmation until the helper is followed) |

The last row shows the "Needs confirmation" path working as intended: the extractor does not invent where `sExternalDocumentId` comes from.

Spec side (from `FO_test.json` or the client's sample): every JSON path is listed. Joining gives:
- **Mapped:** `senderParty.lbnId`, `categoryCode`, `documentTypeCode`, ...
- **Unmapped:** a path present in the sample that no `put(...)` writes.
- **Code-only:** `originatorId` if the client's spec does not list it (it is a hard-coded constant).

---

## 5. Worked example 2 — Solvay inbound Order Request (API 6)

Class: `SolvayOrderRequest`. Direction: Solvay JSON -> TIETAN `EX20` / `EX25` / `EX29`.

What the code does:

```java
sFreightOrderId = root.optString("freightOrderId").trim();
// 1122 reference: job number = text after the first '-', minus trailing _<12 hex>
sJobNumber = id.substring(id.indexOf('-') + 1).replaceFirst("_[0-9A-Fa-f]{12}$", "").trim();
ex29.addField("ExxonOCLN", prdId);
ex29.addField("HZFG29", item.optBoolean("dangerousGoods") ? "Y" : "N");
ex29.addField("VOL29", volume);   ex29.addField("VUOM29", volumeUnit);
ex29.addField("FlashPoint", formatFlashPoint(flash.optString("value"), flash.optString("unit")));
eX25.addField("ReqLoadDisDate", reqLoadDisDate);
```

Rows the extractor would emit:

| Source (Solvay JSON path) | Target | Rule | ~Line | Confidence |
|---|---|---|---|---|
| `freightOrderId` | working variable `sFreightOrderId` (message identity) | `.trim()` | 146 | traced |
| `businessTransactionDocumentReferences[typeCode=1122].id` | job lookup key `EX20.EREF20` | strip up to first `-` and trailing `_<12 hex>`; then job looked up in `EX20` | 367 | via-helper |
| `businessTransactionDocumentReferences[typeCode=618].id` + `itemId` | per-item Freight Unit reference; selects `EX29` line where `ExxonOCLN = <FUR>_<PRD>` | split on `_`; tie-break by `ColemanPONumber` = FU; **fallback** for older messages: `ExxonOCLN` equals PRD or ends with `_<PRD>`, narrowed by TUR offset | 373, 726, 754-768 | via-helper |
| `items[PRD].id` | `EX29.ExxonOCLN` | direct | 714 | traced |
| `items[].dangerousGoods` (boolean) | `EX29.HZFG29` | `true` -> `Y`, else `N` | 793 | traced |
| volume value / unit | `EX29.VOL29` / `EX29.VUOM29` | only when present | 804-805 | traced + guard |
| `flashPoint.value` + `.unit` | `EX29.FlashPoint` | through `formatFlashPoint` (suffix `C`, `F`, `CS` handling) | 843 | via-helper |
| requested loading date / time | `EX25.ReqLoadDisDate`, `EX25.ReqLoadDisTime` | date reformatted by helper | 999-1000 | via-helper |
| `productInfo.id` | `EX29.PNBR29` | `putIfPresent`: existing API 2 value stays unchanged when the FO value is blank | 786-790 | traced + guard |

The linking rows are the ones Operations most often asks about, so the **Rule** column carries the full quoted condition and the fallback.

---

## 6. Worked example 3 — other formats (how the same engine extends)

| Customer / format | Read pattern the extractor adds | Write pattern | Spec input |
|---|---|---|---|
| Hershey / Kraton (SAP IDoc XML) | `xPath.compile("QALDOC/text()")`, `getNodeContent("X")`, segment classes (`E1EDK01`, `E1EDL20`) | `addField("COL", v)` | IDoc segment list |
| GoodYear (SAP TM XML) | XPath on `/TransportationOrderRequest/TransportationDocument/...`; namespace prefixes stripped first (`replaceMessageText`) | `addField` / StringBuilder XML | TM guide + `GoodYear TR Mapping.xlsx` |
| Wacker / GoodYear Turkey (EDIFACT) | segment parsers (`UNH`, `RFF`, `DTM`) | `buildLine("RFF+...")` string builder | EDIFACT segment sheet (format already used in `GoodYear TR Mapping.xlsx`) |
| DSM (XML) | XPath | `addField`, direct SQL | DSM spec |

Free-form string builders (EDIFACT, `sbBuildXML.append("<Tag>")`) are the hardest case. The extractor reads the literal tag or segment text and the variable appended after it; anything built with loops or helpers is flagged *Needs confirmation*.

---

## 7. Error and edge flows

| Situation | Behaviour |
|---|---|
| Server unreachable | Use the git copy, set footer `source = git`, mark sheet **possibly stale** |
| Class does not parse | Keep last good sheet, mark stale, send a shared-mailbox alert with the parse error and line |
| Spec missing or unreadable | Generate a code-only sheet; every row is **Code-only**; banner says "no spec loaded" |
| Same field written twice (e.g. remarks) | Both rows shown, flagged **multiple writes** (the "silent overwrite" risk from the team's Tales document) |
| Value from a loop or a helper deeper than one level | **Needs confirmation** with the expression text |
| Spec and code disagree on name case or prefix | Normalised before matching; unmatched leftovers listed, never dropped |
| Sheet differs from the hand-built sheet | Treated as a parser bug or a real gap; resolved in review, not hidden |

---

## 8. Repository layout (proposed)

```
tools/mapping-doc/
  extractor-java/          # JavaParser-based code extractor (Maven module)
  extractor-spec/          # JSON / XML / Excel spec reader
  matcher/                 # join + classify
  renderer/                # Excel template + writer
  customers/<customer>/messages.yaml
  templates/mapping-template.xlsx
  out/<customer>/<message>.xlsx   # generated, git-ignored
  run.sh | run.ps1         # fetch -> extract -> match -> render -> publish
```

CLI:

```
mapping-doc run --customer Solvay --message SOLV2FOOUT
mapping-doc run --customer Solvay --all
mapping-doc check            # parser self-test (section 9)
```

Scheduling: nightly, plus an on-demand button or command. A GitHub Actions workflow already exists in the repo for builds and can run the unit tests of the tool itself.

---

## 9. Testing the automation

| Test | How |
|---|---|
| **Golden test** | Run on `SolvayFOPlanBookingConfirmation.java`; compare with the hand-built Solvay mapping sheet. Every missing or extra row is a parser bug or a real documentation gap |
| **Count cross-check** | Phase A (regex) counts must equal Phase B (syntax tree) counts of reads and writes, or the difference is listed |
| **Determinism** | Run twice; output must be byte-identical apart from the timestamp |
| **Fixture tests** | Small Java snippets for each pattern (ternary, nested JSON, helper call, loop) with expected rows |
| **Runtime check (later)** | Run the real class against a sample in a test database and compare the fields it wrote with the sheet |

---

## 10. Rollout

| Phase | Work | Exit criteria |
|---|---|---|
| 0 | Regex inventory on all customers (throwaway script) | Reads and writes counted per class |
| 1 | JavaParser extractor for Solvay outbound + inbound; Excel renderer | Matches the hand-built Solvay sheet except for explained rows |
| 2 | Spec extractor (JSON samples first, then Excel from the portal); matcher | Mapped / Unmapped / Code-only classification correct on Solvay |
| 3 | Portal publish; Operations review | Ops downloads and uses a sheet without asking a developer |
| 4 | Extend to XML (Hershey, Kraton, GoodYear) and EDIFACT (Wacker, GoodYear Turkey) | One sheet per message, same format |

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Server code differs from git | Always show source and SHA-256 in the footer |
| Business logic hidden in long methods | Quote conditions; list untraced items; do not summarise |
| Portal has no API | Watched upload folder as the fallback; revisit when the portal owner answers |
| Parser misses a new coding pattern | Fixture tests per pattern; `Needs confirmation` is the safe default |
| Sheet read as the business truth | Header states "generated from code on <date>"; business meaning still comes from Operations and the client |
| Customer data in samples | Mask samples before they enter `work/`; keep `out/` and `work/` git-ignored |

---

## 12. Open questions (need an owner)

1. Does the support portal have an API or stable download URLs? (Decides how stage 1 fetches the spec.)
2. Who can grant read-only server access to an automated job?
3. Which Excel layout does Operations already use for mapping sheets? (The template should match it, so sheets can be compared.)
4. Which customers come after Solvay?
5. Where is the line between a Needs-confirmation row a developer must resolve and one Operations may resolve?
6. Layout pages: the portal page is structured (confirmed from a screenshot). Still open: how does the scraper authenticate (service account, session cookie), and is there an export or API so it does not have to parse HTML? What do the cut-off right-hand columns contain, and which Document values exist beyond DOCENTRY (line items, containers, invoices)? What does EDI > View Transmit Lists contain?

---

## 13. What this document does not claim

- The extractor, matcher, renderer and publisher do not exist yet.
- Line numbers in the examples come from the Solvay files at the time of writing and move with every edit.
- The `~Line` values marked with `~` were read from the code but not re-verified after the last edit; the tool would regenerate them.
- Dependence on the support portal is assumed, not confirmed.
