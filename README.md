# Sun Park Home Stay

Two pages for Sun Park Home Stay, a whole-house homestay in Malvan, Sindhudurg, Maharashtra.

| Folder | What it is | Who uses it |
|---|---|---|
| `index.html` | Public website: 11 rooms in two wings with extra-bed prices, amenities, nearby sights, getting here, good to know, links to Agoda and Google, enquiry form | Guests |
| `owners/index.html` | Reservation calendar: rooms by day, bookings with guest details, status and source, today's arrivals and departures | Owners |

## Where they run now

Both are published as Claude pages (claude.ai artifacts):

- Website: https://claude.ai/artifact/PnJ6Gx1DNhSYsiJ9jddPeS
- Owner app: https://claude.ai/artifact/7Ux6VCrtou3u2xoc5ZwfjU

The owner app keeps rooms and bookings in the artifact's shared database (`claude.use("db")`, collections `rooms` and `bookings`). Only people the owner shares it with as Contributor or above can read or change bookings. Opened outside claude.ai, the app shows a notice instead of data.

## Rooms tonight board

The website's "Rooms tonight" section shows the 11 rooms as squares: white is available, dark is booked. Its data is the one line of JSON between `<!-- AVAILABILITY:START -->` and `<!-- AVAILABILITY:END -->` in `index.html`:

```json
{"updated":"YYYY-MM-DDTHH:MM+05:30","rooms":[["1 double bed, AC",[["2026-12-20","2026-12-22"]]], ...]}
```

- `rooms` lists the owner app's rooms in calendar order: each room's `web` name and its booked stays for the next 60 days as `[checkIn, checkOut]` pairs. A stay counts when its status is `confirmed` or `checked-in`. Enquiries and cancelled bookings don't.
- The page works out tonight's date in India time and marks a room booked when `checkIn <= tonight < checkOut`, so the board stays right overnight between updates.
- If `updated` is more than 36 hours old, the board shows every room as available and asks guests to call or WhatsApp.

A scheduled task ("Sun Park: update Rooms tonight board") rewrites that line on the live page from the owner app's database every 4 hours. Only room names and dates go onto the website, never guest names or phone numbers. The copy of `index.html` in this repo isn't updated by the task.

## Where the website facts come from

Rooms, from the owner (16 Dec 2026): 11 rooms, 8 AC and 3 non-AC.
- Old wing: 7 double rooms (4 AC, 3 non-AC). The bed sleeps 2; an extra bed for a third guest is ₹100.
- New wing: 4 family rooms with 5, 4, 4 and 3 beds. One extra mattress can be added to any of them for ₹200. These are shown as AC (8 AC rooms minus the 4 in the old wing).

From the Agoda listing (https://www.agoda.com/en-in/sun-park-home-stay/hotel/malvan-in.html), read on 16 Dec 2026: TV, Wi-Fi, balcony/terrace, free parking; distances to Malvan Marine Sanctuary 90 m, Rock Garden 1.4 km, Sindhudurg Fort 1.7 km, Tsunami Island 2.2 km, Rameshwar Temple 6.8 km; Goa airport about 100 km, Kankavli station about 30 km; children 3 to 7 stay free. Agoda's room layout (one 8-bedroom house) is out of date and is not used.

The site shows no reviews or testimonials, by the owner's choice. The old and new wings are for the owners only: the site lists rooms by type, not by wing.

## Still to do

- Add an email address: fill in `CONTACT.email` at the top of the script in `index.html` (empty values stay hidden).
- Confirm check-in and check-out times, the cancellation rule and room prices.
- Add real photos of the house (the page uses illustrations for now).
