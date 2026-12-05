# Risk management

Probability and impact use 1 (low) to 5 (high); score is their product. Scores >=15 require weekly sponsor attention. Owners monitor triggers and record residual risk after mitigation.

| Risk | P x I | Owner | Response |
| --- | --- | --- | --- |
| Stale occupancy | 4 x 5 = 20 | Backend | Suppress stale bookings; reconcile feed |
| Double booking | 3 x 5 = 15 | Backend | Atomic inventory holds and load test |
| Payment outage | 3 x 5 = 15 | Payment | Idempotency, retry and reconciliation |
| Flood or closure | 3 x 5 = 15 | Mapping | Operator closure override; no unsafe routing |
| Forecast error | 4 x 3 = 12 | Backend | Baseline model and confidence label |
| Privacy breach | 2 x 5 = 10 | Security | Least privilege, encryption, incident drill |
| Vendor delay | 4 x 4 = 16 | PM | Mock adapter; contract gate week 4 |
| Accessibility mismatch | 3 x 5 = 15 | Mapping | Verify facility data; exclude unknown |
| Semester slippage | 3 x 4 = 12 | PM | Defer Should features; protect core |
| Low adoption | 3 x 3 = 9 | Product | Usability tests and operator training |