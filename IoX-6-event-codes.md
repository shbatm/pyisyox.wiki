# IoX 6 event codes — gaps in the ISY994 Developer Cookbook

A running log of WebSocket event `<control>` / `<action>` codes seen on real eisy / IoX 6 hardware that aren't fully covered by the *ISY994 Developer Cookbook* §8.5 (the latest published reference — ISY994 era, pre-IoX-6, pre-Matter). Built while reconciling [`pyisyox`](https://github.com/shbatm/pyisyox)'s event enums against the cookbook.

---

## ❓ Truly unknown — need name + document

### Control `_26`

- **Seen as:** `_26 = 2` (no other action values observed yet)
- **What we need:** name, full action-code list, `<eventInfo>` structure
- **Currently:** pyisyox passes the raw frame through as an unrecognised control event (no decoding)

### Control `_28` — assumed Matter network status

- **Seen as:** `_28 = 1.3` (dotted sub-code shape, similar to `_7`'s `2.1` / `2.2`)
- **pyisyox shipped:** [`SystemEventControl.MATTER_STATUS`](https://github.com/shbatm/pyisyox/blob/main/pyisyox/runtime/events.py) (label only, no action decoding)
- **What we need:** confirm the name; full action-code list and what each dotted sub-code means; `<eventInfo>` structure

There may be other `_NN` codes above `_23` we haven't captured yet — additions welcome.

---

## ✋ Need confirmation — pyisyox shipped a guess

### Trigger action `_1` / `9` — variable table changed

The cookbook's `_1` (Trigger Events, §8.5.3) lists actions `0`–`8`. Action `9` fires when a variable is added, removed, or has its precision changed on a given type. The per-value frames (actions `6` / `7`) only carry `<val>` / `<init>`, so a precision edit silently desyncs every consumer until they refetch `/api/variables/{type}` — which is what action `9` prompts.

- **Seen as:** `trigger = 9`, `<eventInfo><var><type>N</type><id>0</id></var></eventInfo>`
- **`id=0` sentinel:** "this whole type's table changed structurally"
- **pyisyox shipped:** [`TriggerAction.VARIABLE_TABLE_CHANGED = "9"`](https://github.com/shbatm/pyisyox/blob/main/pyisyox/runtime/events.py); fires a `VariableTableChangeEvent` to subscribers, who refetch
- **What we need:** confirm the name; whether other structural events (rename? folder reparenting?) share this action or get their own; whether `id` is ever non-zero

### Device-write progress sub-codes `_7A` / `_7M`

PyISY 3.x exposed these as `NodeChangeAction.DEVICE_WRITING` (`_7A`, `<eventInfo><message>`) and `DEVICE_MEMORY` (`_7M`, `<eventInfo><memory><cmd1><cmd2><value>`). They have an underscore prefix (so they look like control codes) but the cookbook's `_7` (Progress Report, §8.5.10) only lists actions `1`, `2.1`, `2.2`, `2.3`.

- **pyisyox shipped:** [`DeviceWriteAction`](https://github.com/shbatm/pyisyox/blob/main/pyisyox/runtime/events.py) (`PROGRESS = "_7A"`, `MEMORY = "_7M"`) with `<eventInfo>` child tags mapped per the PyISY 3.x convention
- **What we need:** clarify where they sit in the formal taxonomy (sub-codes of `_7`? distinct controls?)

---

## 📖 Documentation gaps — wire shape is known, cookbook diagrams aren't

### `_3` (Node Changed/Updated) — `NE` vs `CE` vs `WD`

Cookbook lists all three but doesn't spell out the operational distinctions:

- **`NE`** = "Node Error (Comm. Errors)" / **`CE`** = "Clear Node Error". Both fire on real hardware; we'd like to know which protocol / write path raises `NE` vs `CE`, and whether they always pair.
- **`WD`** = "Programming Device", documented with `node` = address. Also seen arriving standalone from PG3 plugin nodes (no preceding `WH`). Is that expected, and does it carry an `<eventInfo>` payload in that case?

### `family.xsd` is stale when fetched from the eisy

Not an event code, but related — `family.xsd` documents node families `0`–`9` only. IoX 6 uses more:

| id | family | source |
|---|---|---|
| 0–9 | Core / Insteon / UPB / RCS / Z-Wave / Auto / Generic / UDI / Brultech / NCD | `family.xsd` |
| 10 | Node Server (PG3 plugins) | observed; PyISY 3.x |
| 12 | Z-Matter radio acting as a **Z-Wave** controller | observed (eisy) |
| 13 | Folder | observed (eisy) |
| 14 | Z-Matter zigbee?
| 15 | Z-Matter radio acting as a **Matter / Thread** controller | observed (eisy) |

pyisyox's `NodeFamily` enum carries 10–15 based on observation. An updated `family.xsd` (and any others we missed) would let consumers stop guessing.

---

## How to add to this log

When a new undocumented code shows up in HA / `pyisyox` debug logs (look for `_NN = X` where the control isn't named, or a `trigger` / `node_lifecycle` action that renders as the raw value), append a row with:

- the raw `<control>` / `<action>` values
- the captured frame (full `<Event>...</Event>` XML if available)
- which firmware version emitted it
- which hardware / module produced it (Insteon write, Z-Wave inclusion, PG3 plugin slot N, Matter pairing, …)
