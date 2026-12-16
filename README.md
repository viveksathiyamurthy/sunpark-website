# Sun Park Home Stay

Two pages for Sun Park Home Stay, a whole-house homestay in Malvan, Sindhudurg, Maharashtra.

| Folder | What it is | Who uses it |
|---|---|---|
| `index.html` | Public website: the house (8 bedrooms, 8 bathrooms, up to 16 adults), amenities, nearby sights, getting here, good to know, links to Agoda and Google, enquiry form | Guests |
| `owners/index.html` | Reservation calendar: rooms by day, bookings with guest details, status and source, today's arrivals and departures | Owners |

## Where they run now

Both are published as Claude pages (claude.ai artifacts):

- Website: https://claude.ai/artifact/PnJ6Gx1DNhSYsiJ9jddPeS
- Owner app: https://claude.ai/artifact/7Ux6VCrtou3u2xoc5ZwfjU

The owner app keeps rooms and bookings in the artifact's shared database (`claude.use("db")`, collections `rooms` and `bookings`). Only people the owner shares it with as Contributor or above can read or change bookings. Opened outside claude.ai, the app shows a notice instead of data.

## Where the website facts come from

From the Agoda listing (https://www.agoda.com/en-in/sun-park-home-stay/hotel/malvan-in.html), read on 16 Dec 2026: entire house, 8 bedrooms (4 double, 4 single), 8 bathrooms, max 16 adults, air conditioning, TV, Wi-Fi, balcony/terrace, private entrance, desk, free parking; distances to Malvan Marine Sanctuary 90 m, Rock Garden 1.4 km, Sindhudurg Fort 1.7 km, Tsunami Island 2.2 km, Rameshwar Temple 6.8 km; Goa airport about 100 km, Kankavli station about 30 km; children 3 to 7 stay free. The listing had no guest reviews, so none are quoted.

## Still to do

- Add phone, WhatsApp and email: fill in `CONTACT` at the top of the script in `index.html` (empty values stay hidden).
- Confirm check-in and check-out times and the cancellation rule.
- Add real photos of the house (the page uses illustrations for now).
