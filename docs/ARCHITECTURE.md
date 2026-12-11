# Booking flow

[Back to the write-up](../README.md) | [Harigurus](https://harigurus.com/)

This page walks through the ceremony booking flow I built at Harigurus. The company's code is private, so the steps are described in words and diagrams.

## What each part does

| Part | What I built |
| --- | --- |
| React pages | Ceremony picker, date and time slot inputs, customer details form, validation, mobile layout |
| Express API | Booking request handlers, validation, saving the customer and the booking |
| Razorpay | Checkout, then payment verification on the server and the booking status update |
| Twilio | Messages to the customer and the purohit when a booking is confirmed or its status changes |

## Order of events

```mermaid
sequenceDiagram
    participant Customer
    participant App as Booking app
    participant Payment as Razorpay
    participant SMS as Twilio
    Customer->>App: Ceremony, time slot and contact details
    App->>Payment: Open checkout
    Payment-->>App: Payment result
    App->>App: Verify the payment, update the booking
    App->>SMS: Send the confirmation
    SMS-->>Customer: Confirmation message
```

## Why the server verifies the payment

After checkout, Razorpay sends the customer's browser back to the site. That redirect can be faked, so the app does not trust it. The server checks the payment with Razorpay first. If the payment is good, the booking is marked confirmed and the Twilio message goes out. If it is not, the booking stays unpaid and no message is sent.
