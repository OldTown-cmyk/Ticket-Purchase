# CloudTrip · 云途旅行

A flight-booking interface that feels like a real OTA — built as one self-contained HTML file.

No framework, no build step, no backend. Open the file and the whole flow works:
search, compare, pick a fare, fill in the passenger, pay, get a ticket.

**[Live demo](https://4kt7e8qr6sugu.doubao.link/app/app_17kf014b6mn)**

---

## Highlights

- **One file, zero dependencies** — markup, CSS and JS stay inline in `cloudtrip-flights.html`; the only external request is a web font.
- **Mobile-first, Ctrip-flavoured** — blue gradient search card, 21-day low-price strip, filter/sort chips, dense flight cards, sticky checkout bar.
- **Realistic schedule data** — flight numbers, departure/arrival times, aircraft types and terminals follow published timetables.
- **Complete funnel** — flight list → detail → passenger form → 15-minute checkout → ticketing → order history.
- **Privacy-aware rendering** — document and phone numbers are masked everywhere they appear.
- **Persistence without a server** — orders and the saved traveller live in `localStorage`.

## Routes and travel window

| Key | Route | Notes |
| --- | --- | --- |
| `xmn_sin` | Xiamen `XMN` → Singapore Changi `SIN` | direct + one-stop via KUL |
| `kul_xmn` | Kuala Lumpur `KUL` → Xiamen `XMN` | direct + one-stop via CAN / HAK |

Departure dates span **2027-02-01 → 2027-02-21**. The ⇄ button in the search card swaps the
two routes and re-queries; every itinerary shows duration, layover length, terminal changes
and total travel time.

## Features

| Area | What it does |
| --- | --- |
| Search | Route swap, date picker, passenger count, cabin |
| Low-price strip | 21-day horizontal calendar with per-day lowest fare and "lowest" badges |
| Filters | All / non-stop / with stopover · sort by price or departure time |
| Flight cards | Airline badge, flight no., aircraft type, times, baggage, change/refund rules, seats left, tax-inclusive total |
| Passenger form | Pinyin surname/given name, Chinese name, passport **or** PRC ID card with separate validation, expiry, date of birth, sex, nationality, phone, email |
| Saved traveller | Stored profile appears as a one-tap "常用乘机人" card on the booking page |
| Checkout | 15-minute countdown, fare breakdown, payment step |
| Ticketing | Order number, per-airline e-ticket number, 25×25 check-in QR, **departure notice** card (document validity, visa-free limits, arrival card, customs) |
| Orders | History list; open any order and remove it from the discreet link at the bottom of the detail page |
| Settings | Save the traveller profile used for autofill |
| Masking | `E******8` for passports, `350***********1234` for ID cards, `138****8000` for phones |

### Departure notice

Each route carries its own advisory block, rendered both as a thin banner under the search
card and as a full notice card on the detail and ticketing pages — covering the 3-hour
check-in cutoff, 6-month passport validity, the 30-day visa-free arrangement, the arrival
card that must be filed within 3 days before landing, and customs restrictions. Stopover
itineraries get an extra layover reminder.

## Getting started

```bash
git clone https://github.com/<your-username>/cloudtrip-flights.git
cd cloudtrip-flights
```

Then either open `cloudtrip-flights.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000/cloudtrip-flights.html
```

To publish on GitHub Pages, rename the file to `index.html`, push, and enable Pages on the
default branch.

## Project structure

```
cloudtrip-flights.html
├── <style>        scoped CSS, mobile-first, 500px canvas
├── data           CITY · AIRLINE · DATES · FLIGHTS · ROUTE_META · TIPS
├── helpers        hash() · priceOf() · seatsOf() · maskCert() · qrcode() · logo()
├── views          renderHome · renderDetail · renderBook · renderPay
│                  renderOrder · renderOrders · renderSettings
└── controller     bind() event delegation · submitBook() · finish() · askDelete()
```

State is a single `S` object re-rendered wholesale on each transition — no virtual DOM, no
router. The view name plus a small payload *is* the router.

## How the data works

- **Schedules** — hand-entered from public timetables; `FLIGHTS` groups itineraries by route,
  each leg carrying flight no., aircraft, times and terminal.
- **Prices** — `priceOf()` applies a Chinese New Year demand curve to a base fare
  (2/3–2/4 ×1.33, 2/5–2/7 ×1.46, 2/8–2/9 ×1.30, 2/10–2/13 ×1.18, 2/1–2/2 ×1.12,
  2/14–2/16 ×1.05, otherwise ×0.96) plus a ±5 % jitter from a seeded hash of route + date,
  so a given date always shows the same fare.
- **Scarcity** — `seatsOf()` derives a stable "only 2 / 3 / 4 seats left" hint the same way.
- **Identifiers** — order numbers are `CT` + date + 4 digits; e-ticket numbers prefix a
  10-digit sequence with the airline's ticketing code (MF 731, SQ 618, MH 232, AK 807,
  OD 816, CZ 784, SC 324, HU 880).
- **QR code** — `qrcode()` draws a deterministic 25×25 matrix; it is decorative, not scannable.
- **Storage keys** — `ct_orders` (array of orders), `ct_profile` (saved traveller).

## Disclaimer

This is a **front-end UI demo**. No request ever leaves the browser: nothing is booked, no
payment is processed, and orders exist only in `localStorage`. The "云途旅行 / CloudTrip"
brand is fictional, and airline badges are rendered from IATA codes rather than real logos,
so the page never impersonates an airline or a travel agency. Schedule and policy details
are indicative — always confirm with the carrier and official immigration sources.

## License

MIT
