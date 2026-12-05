# System architecture

Use a modular backend with transactional relational storage, an event queue and a cache for search. Mobile and web clients share authenticated APIs. Garage adapters normalize occupancy events; mapping and payment providers are isolated behind interfaces.

The booking service is authoritative for inventory holds. Search cache is advisory. Operator dashboard uses role-scoped APIs. A forecast worker reads de-identified historical occupancy and publishes estimates.