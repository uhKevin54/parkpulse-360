# Nonfunctional requirements

Quality targets apply to the proposed production platform, not the static prototype. QA must record evidence and exceptions before release.

| ID / attribute | Owner | Acceptance criterion |
| --- | --- | --- |
| R19 Security | Backend | Role checks deny cross-tenant access; MFA for admins |
| R20 Performance | Backend | Search p95 <= 2 seconds at 500 concurrent users |
| R21 Reliability | Backend | 99.9% monthly service availability target |
| R22 Accessibility | Web | Keyboard and screen reader checks against WCAG 2.2 AA |
| R23 Privacy | Backend | Deletion request removes eligible personal data within 30 days |
| R24 Recovery | Backend | Restore drill meets RPO 15 min and RTO 2 hours |
| R25 Auditability | Payment | Every rate change and refund has actor and timestamp |