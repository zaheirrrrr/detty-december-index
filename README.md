# The Detty December Index

Lagos's December event season in numbers, built from public data.
Case study one of a 100-day public build on AI and data for events, music and media.

## The app
`index.html` is a free planner: pick a night and a naira budget, see events on a map and in a list, and save them to your calendar. It also carries five analyst notes on the data. No ads, no tracking, no sign-in.

Subscribable calendars in `calendars/`: `all.ics`, `headline.ics`, `island.ics`, `mainland.ics`, `beaches.ics`.

## Window
Events dated 15 December 2026 to 2 January 2027, in Lagos. Recorded on 8 December 2026.

## Files
- `data/events.csv`: one row per event per date. `in_scope` says whether a row is counted, and gives the reason if not.
- `data/ticket_tiers.csv`: one row per ticket tier, joined to events by `event_id`. Prices are in naira, as listed.
- `data/day02_counts.csv`: every count used in the Day 2 post, and how each was derived.
- `data/insights_counts.csv`: every number in the analyst notes, and how each was derived.
- `data/price_snapshots.csv`: DOT Tix ticket tiers at each check, for price tracking.
- `data/venues_geo.csv`: coordinates for venues that had no map pin on their listing, with source.
- `data.js`: the app's data, generated from the CSVs.

## Sources
- Lagos State December calendar, as published by Punch, 28 November 2026
- lists.ng, "Detty December 2026: every concert, date and venue", 5 December 2026
- DOT Tix event pages (tix.dot360.co), checked 8 and 9 December 2026
- Tix Africa discover listings for Nigeria (tix.africa), checked 8 December 2026, read page by page; map pins read from each event page on 8 and 9 December 2026
- OpenStreetMap Nominatim for a few headline venue coordinates, 9 December 2026

Every row carries its `listing_url` and `date_recorded`.

## What counts
A public event dated in the window, at a venue placed in Lagos by the listing's map pin or venue name.
A multi-day run of the same show counts once (`series_id`). A festival night with its own line-up and its own ticket counts as its own event.
Left out: conferences, lectures and business launches, church services, sports tournaments, vendor forms, adult listings, private parties, cancelled or duplicate listings, and listings with no venue that could be placed in Lagos.

`event_type` and `area` are my own classification from each listing's name, venue and map pin.

## Limits
- Eventbrite, Nairabox and promoters' own sites are not covered yet.
- Listings for late December go up later, so counts for Christmas week will rise. A recount comes before Day 10.
- "From" prices are the lowest price shown on a listing page, not every tier.

## Corrections
Spot a missing event or a wrong row? Open an issue with the public listing link.

Free to use with credit.
