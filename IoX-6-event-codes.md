# IoX 6 event codes — gaps in the ISY994 Developer Cookbook

A running log of WebSocket event `<control>` / `<action>` codes seen on real eisy / IoX 6 hardware that aren't fully covered by the *ISY994 Developer Cookbook* §8.5 (the latest published reference — ISY994 era, pre-IoX-6, pre-Matter). Built while reconciling [`pyisyox`](https://github.com/shbatm/pyisyox)'s event enums against the cookbook.

**Last UDI cross-check:** 2026-05-20, against UDI's internal `subscription-events.md` (derived from firmware `UDEvents.h`).

---

## ❓ Truly unknown — still need name + document

### Controls `_25` (ZMatter Z-Wave) and `_27` (ZigBee UYB) — sub-action structure

UDI's taxonomy names these `UD_UYZ_EVENT` and `UD_UYB_EVENT` and tells us the action shape is `"{category}.{type}"`. The categories themselves are listed:

- `_25` / `_27` categories: System Status (1), Discovery Status (2), General Status (3), General Error (4), S2 Process (5), OTA Firmware Upgrade (6), Backup/Restore (7), Device Interview (8), Button Detect (9) — `_25` also has Logger (10).

What's **not** in the doc: the per-`type` meaning inside each category. The doc references a separate `zwave.md` we don't have. Without it the dotted sub-codes (`1.3`, `8.2`, …) are opaque — pyisyox passes them through verbatim.

- **Currently:** [`SystemEventControl.ZMATTER_ZWAVE`](https://github.com/shbatm/pyisyox/blob/main/pyisyox/runtime/events.py) (`_25`) and `ZIGBEE_UYB` (`_27`) label the control only; actions pass through unchanged.
- **What we need:** the `zwave.md` sub-action table (or equivalent) and the `<eventInfo>` shape per sub-code; same for ZigBee.

There may be other `_NN` codes above `_28` we haven't captured yet — additions welcome.

---

## ✋ Need confirmation — pyisyox shipped a guess

### Device-write progress sub-codes `_7A` / `_7M`

PyISY 3.x exposed these as `NodeChangeAction.DEVICE_WRITING` (`_7A`, `<eventInfo><message>`) and `DEVICE_MEMORY` (`_7M`, `<eventInfo><memory><cmd1><cmd2><value>`). They have an underscore prefix (so they look like control codes) but the cookbook's `_7` (Progress Report, §8.5.10) only lists actions `1`, `2.1`, `2.2`, `2.3`. The new UDI doc lists `_7` actions `1`, `2.x`, `4.x`, `12.x`, `14.x`, `15.x` (per-driver progress) but doesn't mention `_7A` / `_7M`.

- **pyisyox shipped:** [`DeviceWriteAction`](https://github.com/shbatm/pyisyox/blob/main/pyisyox/runtime/events.py) (`PROGRESS = "_7A"`, `MEMORY = "_7M"`) with `<eventInfo>` child tags mapped per the PyISY 3.x convention
- **What we need:** clarify where they sit in the formal taxonomy (sub-codes of `_7`? distinct controls?). Insteon backlight writes still emit `_7M` on test hardware — they're real, just unmodelled in UDI's reference doc.

---

## 📖 Documentation gaps — wire shape is known, semantics aren't

### `_3` (Node Changed/Updated) — `NE` vs `CE` vs `WD` operational distinction

UDI's doc confirms the verbs:

- **`NE`** = `DEVINTIX_NODE_IN_ERROR_ACTION` — "Node in error (comm failure)".
- **`CE`** = `DEVINTIX_NODE_CLEAR_ERROR_ACTION` — "Node error cleared".
- **`WD`** = `DEVINTIX_WRITING_TO_DEVICE` — "Writing to device" (paired with `WH` = `DEVINTIX_HAS_PENDING_DEVICE_WRITES`).

What's still vague: which protocol / write path raises `NE` vs `CE`, and whether they always pair. We also see `WD` arriving standalone from PG3 plugin nodes (no preceding `WH`) — is that expected, and does it carry an `<eventInfo>` payload in that case?

Observed sequence on an Insteon backlight write: `WH` → `WD`; a separate property-update event follows with the new value. Is `CE` / `NE` ever part of that sequence?

### `_28` Profile change events are defined but never fired

UDI's reference doc lists eight `_28` Profile change actions (`1`–`8`: profile / editor / nodedef / linkdef updated/deleted) alongside the four active Matter (`UYM`) actions. The Profile actions have been **placeholders in `UDEvents.h` since December 2024** and no firmware path fires them — consumers must not subscribe to `_28` expecting profile-change notifications. Profile DB mutations via `/rest/profiles/.../update`, `/move`, or startup migration are silent (the per-node `_3 NI` event is the only nodedef-related notification today). We'd like either a firmware path that fires them, or the wire definitions removed so they stop misleading integrators.

### `family.xsd` is stale when fetched from the eisy

Not an event code, but related — `family.xsd` documents node families `0`–`9` only. IoX 6 uses more:

| id | family | source |
|---|---|---|
| 0–9 | Core / Insteon / UPB / RCS / Z-Wave / Auto / Generic / UDI / Brultech / NCD | `family.xsd` |
| 10 | Node Server (PG3 plugins) | observed; PyISY 3.x |
| 12 | Z-Matter radio acting as a **Z-Wave** controller | observed (eisy) |
| 13 | Folder | observed (eisy) |
| 14 | Z-Matter ZigBee? | observed (eisy); unconfirmed name |
| 15 | Z-Matter radio acting as a **Matter / Thread** controller | observed (eisy) |

pyisyox's `NodeFamily` enum carries 10–15 based on observation. An updated `family.xsd` (and any others we missed) would let consumers stop guessing.

---

## How to add to this log

When a new undocumented code shows up in HA / `pyisyox` debug logs (look for `_NN = X` where the control isn't named, or a `trigger` / `node_lifecycle` action that renders as the raw value), append a row with:

- the raw `<control>` / `<action>` values
- the captured frame (full `<Event>...</Event>` XML if available)
- which firmware version emitted it
- which hardware / module produced it (Insteon write, Z-Wave inclusion, PG3 plugin slot N, Matter pairing, …)
