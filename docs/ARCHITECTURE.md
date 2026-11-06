# Contribution flow

[Case study](../README.md) · [Company website](https://harigurus.com/)

This describes my confirmed booking/payment/notification responsibilities during an eight-month 2022–2023 role. It is not an independently inspected diagram of the entire company's infrastructure.

## Responsibility map

| Layer | My work | Boundary |
| --- | --- | --- |
| React interface | Ceremony/service selection, date/time inputs, customer details, validation, responsive layouts | Part of a team-built customer platform |
| Node.js/Express | Booking request handlers, validation, customer/booking persistence | Private company code is not reproduced here |
| Razorpay | Checkout integration and server-side payment verification/status updates | Client completion alone does not authorize confirmation |
| Twilio | Booking confirmations and status notifications | Follows the verified application workflow |

## State transition

```mermaid
sequenceDiagram
    participant Customer
    participant App as Booking application
    participant Payment as Razorpay
    participant SMS as Twilio
    Customer->>App: Service, schedule, and customer details
    App->>Payment: Checkout flow
    Payment-->>App: Payment result for server verification
    App->>App: Verify and update booking state
    App->>SMS: Send booking confirmation
    SMS-->>Customer: Confirmation message
```

Arrows summarize responsibilities, not exact private endpoints, callback payloads, retry policy, or an audited deployment topology. No proprietary schemas, source files, credentials, or customer records are included.

## What this demonstrates

The important engineering boundary is provisional client checkout versus server-verified booking state. Notifications should follow the confirmed state rather than turn a client redirect into payment evidence. This case study records contribution scope; it does not invent idempotency guarantees, failure-recovery results, or measured business outcomes.
