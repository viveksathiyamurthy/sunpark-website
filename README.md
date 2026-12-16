# Sunpark

Two pages for Sunpark resort.

| Folder | What it is | Who uses it |
|---|---|---|
| `index.html` | Public website: rooms, facilities, dining, gallery, house rules, enquiry form | Guests |
| `owners/index.html` | Reservation calendar: rooms by day, bookings with guest details, status and source, today's arrivals and departures | Owners |

## Where they run now

Both are published as Claude pages (claude.ai artifacts):

- Website: https://claude.ai/artifact/PnJ6Gx1DNhSYsiJ9jddPeS
- Owner app: https://claude.ai/artifact/7Ux6VCrtou3u2xoc5ZwfjU

The owner app keeps rooms and bookings in the artifact's shared database (`claude.use("db")`, collections `rooms` and `bookings`). Only people the owner shares it with as Contributor or above can read or change bookings. Opened outside claude.ai, the app shows a notice instead of data.

## Still to do

- Replace the sample text, prices, phone, email and address on the website with Sunpark's real details.
- Add real photos in place of the illustrations.
