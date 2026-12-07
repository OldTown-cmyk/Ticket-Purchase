# CloudTrip — Flight Booking Front-End

A single-file, front-end-only flight booking experience built to look and behave like a
mainstream Chinese OTA (Ctrip-style). Everything — markup, CSS and JavaScript — lives in
`cloudtrip-flights.html`; there is no build step, no framework and no network dependency
apart from one web font.

## What it is

A self-contained UI prototype that walks a user through the full international booking flow:
search → flight list → flight detail → passenger details → checkout with countdown →
ticketing confirmation → order history.

Flight numbers, departure/arrival times, aircraft types and terminal information follow
real published schedules for the two covered routes; prices are generated locally and swing
with a Chinese New Year demand curve. **No booking is transmitted anywhere** — orders are
written to `localStorage`, which makes the prototype safe to demo and share.

## Routes and dates

| Key | Route | Local time |
| --- | --- | --- |
| `xmn_sin` | Xiamen (XMN) → Singapore Changi (SIN) | UTC+8 |
| `kul_xmn` | Kuala Lumpur (KUL) → Xiamen (XMN) | UTC+8 |

Departure dates cover **2027-02-01 through 2027-02-21**, generated in code from
`DATES`. Each route offers direct flights plus one-stop itineraries (via Kuala Lumpur and
via Guangzhou / Haikou), with layover duration, change-of-terminal notes and total journey
time shown on the card.

## Features

- **Route swap** — the ⇄ button in the search card flips the whole app between
  `xmn_sin` and `kul_xmn`, resetting filters and re-rendering.
- **Low-price strip** — 21-day horizontal date bar with per-day lowest fare and
  "lowest" badges; tap a date to requery.
- **Filters** — All / Non-stop / With stopover, plus sort by lowest price or earliest
  departure.
- **Flight cards** — airline badge, flight number, aircraft type, times, duration,
  baggage and change/refund policy, remaining-seat hints, tax-inclusive price.
- **Passenger form** — surname/given name in pinyin, optional Chinese name, document type
  (passport or PRC ID card, with separate validation for each), document number, expiry,
  date of birth, sex, nationality, plus contact phone and email.
- **Saved traveller** — the settings page stores a profile under `ct_profile`; the booking
  page shows it as a one-tap "常用乘机人" card.
- **Checkout** — 15-minute countdown, fare breakdown (base fare, taxes, total), and a
  simulated payment step.
- **Ticketing page** — success banner, order number (`CT` + date + 4 digits), per-airline
  e-ticket number, 25×25 check-in QR code, masked passenger details, and an
  **exit/departure notice** card (document validity, visa-free stay limits, arrival-card
  requirements, customs rules) placed directly under the success banner.
- **Order history** — orders persist in `ct_orders`; open any order to review it, and use
  the discreet **删除此订单** link at the very bottom of the detail page to remove it
  (confirmation dialog, then back to the list).
- **PII masking** — passports render as `E******8`, ID cards as `350***********1234`,
  phone numbers as `138****8000`, both on screen and in stored orders.

## Running it

Just open the file:

```
file:///C:/Users/Administrator/Doubao/chats/2026-12-06/new-chat-5/cloudtrip-flights.html
```

To reach it from a phone on the same network:

```powershell
python -m http.server 6688 --bind 0.0.0.0 --directory "C:\Users\Administrator\Doubao\chats\2026-12-06\new-chat-5"
```

Then browse to `http://<your-lan-ip>:6688/cloudtrip-flights.html`.

## Structure

```
cloudtrip-flights.html
├── <style>        ~200 lines of scoped CSS (mobile-first, max-width 500px canvas)
├── data layer     CITY, AIRLINE, DATES, FLIGHTS, ROUTE_META, TIPS
├── helpers        hash(), priceOf(), seatsOf(), maskCert(), qrcode(), logos
├── views          renderHome / renderDetail / renderBook / renderPay
│                  renderOrder / renderOrders / renderSettings
└── controller     bind() (event delegation) + submitBook() / finish() / askDelete()
```

State lives in a single `S` object and is re-rendered wholesale on every transition; there
is no virtual DOM and no routing — the view name plus a small payload is the whole router.

## Notes

- The brand "云途旅行 / CloudTrip" is fictional, and no real airline or OTA logo is used;
  airline badges are drawn from two-letter codes so the page never impersonates a real
  carrier.
- Prices are deterministic per route + date (seeded hash with ±5% jitter), so a given date
  always shows the same fare.
- `localStorage` keys: `ct_orders` (order array), `ct_profile` (saved traveller).
