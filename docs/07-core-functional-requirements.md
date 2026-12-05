# Core functional requirements

The following ten Must requirements directly trace to the instructor handout [1]. Each has a named owner and a measurable acceptance condition.

| ID / feature | Owner | Acceptance criterion |
| --- | --- | --- |
| R01 Registration and authentication | Mobile/Web | Valid account signs in; invalid credentials rejected |
| R02 Real-time availability | Backend | Fresh occupancy updates within 30 seconds; stale after 120 seconds |
| R03 Interactive map | Mapping | Map pins show price, capacity and timestamp |
| R04 Reservations | Backend | Concurrent requests for last space yield one confirmed booking |
| R05 Digital payment | Payment | Duplicate callback creates no duplicate charge |
| R06 History and receipts | Web | User sees only own bookings and itemized receipts |
| R07 Operator dashboard | Web | Operator edits only assigned garage rates and capacity |
| R08 Occupancy analytics | Backend | Report matches seeded occupancy totals |
| R09 Notifications | Mobile | Confirmation and closure alerts delivered or queued |
| R10 Navigation integration | Mapping | Route opens correct garage entrance |