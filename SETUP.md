# Switching on real bookings

Right now the booking form runs in demo mode: it doesn't send anything or take payment. Two free services turn it on. Then you paste two values into `index.html`.

## 1. Booking emails (Formspree)

1. Sign up at formspree.io (the free plan covers 50 bookings a month).
2. Create a new form. Set the email to the salon's inbox.
3. Copy the form ID: the last part of the endpoint, e.g. `xyzabcd` from `https://formspree.io/f/xyzabcd`.

Every booking now emails the salon with the client's name, email, phone, treatment, date, time, length, inspiration photo and notes.

Formspree's paid plan can also send the client an automatic confirmation email. Otherwise Stripe's payment receipt serves as the client's confirmation.

## 2. Deposit (Stripe Payment Link)

1. Sign up at stripe.com. Use **Test mode** while you're demoing, so no real money moves.
2. Go to Products, then Add product: "Booking deposit", £10, one-off.
3. Create a **Payment Link** for it. Under "After payment", choose to show a confirmation page, or redirect back to the site.
4. Copy the link, e.g. `https://buy.stripe.com/test_...`.

The site sends clients to this link after the booking email goes out. It pre-fills their email and tags the payment with their name and slot, so the salon can match the deposit to the booking in the Stripe dashboard.

## 3. Paste the values in

Near the top of the script in `index.html`:

```js
const CONFIG={formspree:"xyzabcd",stripeLink:"https://buy.stripe.com/test_...",deposit:10};
```

Commit and push. GitHub Pages updates within a minute or two.

## Limits worth knowing

- Time slots are illustrative. They don't check a real calendar, so two people could request the same time, and the salon confirms by email. For live availability, connect a booking platform like Fresha or Square Appointments, or add a small backend.
- Photos are free stock images from Pexels. Swap in the salon's own work in `img/` before going live.
- The reviews section is a placeholder. Add genuine reviews only.
