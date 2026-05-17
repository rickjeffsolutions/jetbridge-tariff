# CHANGELOG

All notable changes to JetBridge Tariff are documented here.

---

## [2.4.1] - 2026-04-30

- Fixed an edge case where ATC ground stops were being misclassified as carrier-fault dwell, resulting in incorrect invoice line items for a handful of gates at ORD and DFW (#1337)
- AODB sync now retries on partial feed failures instead of silently dropping the event window — this was causing some gates to appear unoccupied mid-turnaround
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Added configurable grace period thresholds per airline contract so ops teams can finally stop calling me about Southwest getting charged for two-minute overruns (#892)
- FIDS integration now pulls estimated vs. actual block-in times to weight the delay attribution model more accurately — invoices should reflect ground reality a lot better
- Rewrote the invoice rendering pipeline; PDFs were occasionally misaligning the per-minute fee breakdown table on longer dwell events
- Performance improvements

---

## [2.3.0] - 2025-11-04

- Occupancy sensor debounce logic tightened up after reports of phantom dwell readings on jetways with older IR hardware (#441) — minimum contact threshold is now configurable per gate
- Real-time congestion fee calculation now broadcasts to the ops dashboard websocket feed instead of waiting for the polling interval, so revenue teams see charges accumulate live
- Improved audit log schema to include raw sensor delta alongside the interpreted occupancy state; makes dispute resolution a lot easier to document

---

## [2.2.3] - 2025-08-19

- Patched a rounding error in the per-minute fee accumulator that was underbilling by a fraction of a cent on dwell windows exceeding four hours — small number, multiplied across a busy hub it adds up
- Performance improvements
- Updated AODB connector to handle the new message envelope format that some vendors started shipping earlier this summer