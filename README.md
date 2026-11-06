# Harigurus — booking and payment workflows

Written case study of my eight-month Full Stack Developer role at Harigurus, 2022–2023.

[Company website](https://harigurus.com/) · [Contribution flow](docs/ARCHITECTURE.md)

![Harigurus service-booking homepage with its Book appointment action](docs/screenshots/service-booking.webp)

*Company website screenshot supplied by the author. The image provides product context, not a claim of sole platform or storefront ownership.*

## My contribution

- **Booking interface:** React ceremony selection, appointment dates/time slots, requirements, and contact/address validation.
- **Booking API:** Node.js/Express handlers that validate submissions and persist customer/booking records.
- **Payment verification:** Razorpay checkout and server-side verification linking payment state to booking confirmation.
- **Notifications:** Twilio booking confirmations and status messages following the booking/payment flow.

## Workflow

```mermaid
flowchart TD
    Customer[Customer selects service and schedule] --> Booking[Booking details validated]
    Booking --> Checkout[Razorpay checkout]
    Checkout --> Verify[Server verifies payment]
    Verify --> Confirm[Booking state confirmed]
    Confirm --> SMS[Twilio confirmation]
```

This is a contribution-level explanation. A client-side payment redirect alone is not a verified payment; confirmation belongs to the server-side flow. [Responsibilities and limits](docs/ARCHITECTURE.md).

## Scope of this repository

Production source code remains private with Harigurus. This repository contains documentation and an authentic product screenshot; it is not a runnable checkout, deployment guide, or copy of the company's application.

My confirmed work is the booking, API, Razorpay, and Twilio path within a team. The related [Harigurus shop](https://shop.harigurus.com/) is company context and does not establish personal authorship of its storefront. No platform-wide architecture, traffic/revenue metric, or current production implementation is inferred from this case study.
