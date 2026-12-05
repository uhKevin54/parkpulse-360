# Data flow and booking integrity

A driver selects a garage and time. Backend validates eligibility, creates a five-minute inventory hold atomically, and requests hosted payment. A verified payment callback confirms the reservation; timeout releases the hold. Late successful payment after expiry triggers reconciliation and refund, not silent overbooking.

Store reservation ID, garage ID, interval, status and payment reference. Never store raw card numbers. Use idempotency keys and signed webhooks. Notify the driver only after durable confirmation.