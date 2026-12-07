# CloudTrip · 云途旅行

An international flight-booking interface that behaves like a production OTA — written as a
single self-contained HTML file.

No framework, no build step, no backend. Open the file and the whole funnel works end to
end: search, compare, pick a fare, enter the passenger, pay, receive a ticket.

---

## Highlights

- **One file, zero dependencies** — markup, styles and logic all live in
  `cloudtrip-flights.html`; the only outbound request is a web font.
- **Mobile-first, OTA-grade detail** — gradient search card, 21-day low-price strip,
  filter and sort chips, dense itinerary cards, sticky checkout bar.
- **Realistic schedule data** — flight numbers, block times, aircraft types and terminals
  follow published timetables.
- **Complete funnel** — flight list → detail → passenger form → 15-minute checkout →
  ticketing → order history.
- **Privacy-aware rendering** — document and phone numbers are masked everywhere they
  appear, on screen and in storage.
- **Persistence without a server** — orders and the saved traveller live in `localStorage`.

## Routes and travel window

| Key | Route | Notes |
| --- | --- | --- |
| `xmn_sin` | Xiamen `XMN` → Singapore Changi `SIN` | non-stop + one-stop via KUL |
| `kul_xmn` | Kuala Lumpur `KUL` → Xiamen `XMN` | non-stop + one-stop via CAN / HAK |

Departure dates span **2027-02-01 → 2027-02-21**. The ⇄ control in the search card swaps
the two routes and re-queries; each itinerary surfaces duration, layover length, terminal
changes and total travel time.

## Features

| Area | What it does |
| --- | --- |
| Search | Route swap, date picker, passenger count, cabin |
| Low-price strip | 21-day horizontal calendar with per-day lowest fare and "lowest" badges |
| Filters | All / non-stop / with stopover · sort by price or departure time |
| Itinerary cards | Airline badge, flight no., aircraft type, times, baggage, change & refund rules, seats left, tax-inclusive total |
| Passenger form | Pinyin surname / given name, Chinese name, passport **or** PRC ID card with dedicated validation, expiry, date of birth, sex, nationality, phone, email |
| Saved traveller | A stored profile appears as a one-tap "常用乘机人" card on the booking page |
| Checkout | 15-minute countdown, fare breakdown, payment step |
| Ticketing | Order number, per-airline e-ticket number, 25×25 check-in QR, departure-notice card |
| Orders | History list; open any order, and remove it from the link at the bottom of the detail page |
| Settings | Save the traveller profile used for autofill |
| Masking | `E******8` for passports, `350***********1234` for ID cards, `138****8000` for phones |

### Departure notice

Each route carries its own advisory block, rendered as a thin banner beneath the search
card and as a full card on the detail and ticketing pages — three-hour check-in cut-off,
six-month passport validity, the 30-day visa-free arrangement, the arrival card that must
be filed within three days before landing, and customs restrictions. Stopover itineraries
add a layover reminder.

## Getting started

```bash
git clone https://github.com/OldTown-cmyk/Ticket-Purchase.git
cd Ticket-Purchase
```

Open `cloudtrip-flights.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# → http://localhost:8000/cloudtrip-flights.html
```

For GitHub Pages, rename the file to `index.html` and enable Pages on the default branch.

## Project structure

```
cloudtrip-flights.html
├── <style>        scoped CSS, mobile-first, 500 px canvas
├── data           CITY · AIRLINE · DATES · FLIGHTS · ROUTE_META · TIPS
├── helpers        hash() · priceOf() · seatsOf() · maskCert() · qrcode() · logo()
├── views          renderHome · renderDetail · renderBook · renderPay
│                  renderOrder · renderOrders · renderSettings
└── controller     bind() event delegation · submitBook() · finish() · askDelete()
```

State is a single `S` object re-rendered wholesale on each transition — no virtual DOM, no
router. The view name plus a small payload *is* the router.

## How the data works

- **Schedules** — entered by hand from public timetables; `FLIGHTS` groups itineraries by
  route, each leg carrying flight number, aircraft, times and terminal.
- **Fares** — `priceOf()` applies a Chinese New Year demand curve to a base fare
  (2/3–2/4 ×1.33, 2/5–2/7 ×1.46, 2/8–2/9 ×1.30, 2/10–2/13 ×1.18, 2/1–2/2 ×1.12,
  2/14–2/16 ×1.05, otherwise ×0.96) plus a ±5 % jitter seeded by route + date, so the same
  date always quotes the same price.
- **Scarcity** — `seatsOf()` derives a stable "only 2 / 3 / 4 seats left" hint the same way.
- **Identifiers** — order numbers are `CT` + date + 4 digits; e-ticket numbers prefix a
  10-digit sequence with the airline ticketing code (MF 731, SQ 618, MH 232, AK 807,
  OD 816, CZ 784, SC 324, HU 880).
- **QR code** — `qrcode()` draws a deterministic 25×25 matrix.
- **Storage keys** — `ct_orders` (array of orders), `ct_profile` (saved traveller).

## Scope

The project covers the front end only: no upstream API is contacted, no payment is
processed, and orders exist purely in `localStorage`. Airline badges are drawn from IATA
codes rather than real logos, and schedule or policy details are indicative — confirm with
the carrier and official immigration sources before relying on them.

## License

MIT
