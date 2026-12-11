# Harigurus: online shop and ceremony booking

I worked at Harigurus as a Full Stack Developer from April 2022 to February 2023. Harigurus lets people book a purohit (priest) for a ceremony and buy what the ceremony needs.

The company's code is private, so there is no source in this repo. It is a write-up of what I built there.

[Main site](https://harigurus.com/) | [Shop](https://shop.harigurus.com/) | [Booking flow in detail](docs/ARCHITECTURE.md)

![Harigurus homepage with the Book appointment button](docs/screenshots/service-booking.webp)

## What I built

### The shop

I built [shop.harigurus.com](https://shop.harigurus.com/), the company's online store, on my own. It is a Next.js app. I built:

- The product pages, where customers browse what the store sells.
- The cart and checkout.
- Online payments.
- Orders and the admin side.

### Ceremony booking

- The booking pages in React. The customer picks a ceremony, a date and a time slot, then enters contact details and an address. Every field is validated before the form can be sent.
- The Express API behind those pages. It checks each submission again and saves the customer and the booking.
- Razorpay payments. After checkout, the server verifies the payment with Razorpay and only then marks the booking as confirmed.
- Twilio messages. The customer and the purohit get a message when the booking is confirmed and when its status changes.

### Other work on the main site

The main site is a React app. Outside the booking flow, I made its pages work on phones, fixed forms and their validation, and made pages load faster.

## How a booking gets confirmed

```mermaid
flowchart TD
    Customer[Customer picks a ceremony and a time slot] --> Booking[Booking details are validated]
    Booking --> Checkout[Razorpay checkout]
    Checkout --> Verify[Server verifies the payment]
    Verify --> Confirm[Booking is marked confirmed]
    Confirm --> SMS[Twilio message is sent]
```

The browser coming back from the payment page proves nothing, because anyone can open that URL. So the server asks Razorpay whether the payment went through before it confirms the booking.
