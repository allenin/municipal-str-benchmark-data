# Municipal short-term rental benchmark data

Aggregate public listing counts for **36 cities, towns and counties** (34 in 20 U.S. states and 2 in Ontario, Canada), compiled by [AllenIn](https://allenin.com) from public listing platforms. Counts only. No host, owner, address, parcel or individual listing is included.

- Public listings analyzed: **21,452**
- Municipalities: **36** (7 are counties)
- Snapshot dates: **December 4, 2026 to December 11, 2026**, one snapshot per municipality
- Median listings per municipality: **186.5** (mean 595.9, range 28 to 7,790; mean 390.3 without Nashville, TN)
- Size tiers: 10 municipalities under 100 listings, 14 with 100 to 499, 7 with 500 to 999, 5 with 1,000 or more
- Property mix (share of all listings): house, cabin or cottage 50.4%, apartment, condo, townhouse or loft 33.2%, private or shared room 10.2%, guest suite or guesthouse 3.5%, hotel, resort or other named property 1.5%, unique stay or campsite 1.2%
- Platforms: Airbnb was searched in all 36 municipalities. Vrbo and Booking.com were also searched in 8 of them, where 1.9% of listings also appeared on Vrbo and 3.3% on Booking.com

The full write-up, with charts and a sortable table, is at **https://allenin.com/municipal-str-benchmark-data**.

## File

`municipal-str-benchmark-data.csv` has one row per municipality.

| Column | Meaning |
| --- | --- |
| `municipality` | City, town or county name. "(unincorporated)" means the unincorporated area only. |
| `state_or_province` | U.S. state or Canadian province (ON for Ontario) |
| `country` | Country |
| `public_listings` | Distinct public listings found inside the jurisdiction boundary on the snapshot date |
| `private_or_shared_room_pct` | Percent of that municipality's listings whose platform type is a private or shared room |
| `hotel_or_lodging_flagged_pct` | Percent flagged by AllenIn as hotel, motel, inn, hostel, timeshare or aparthotel type lodging |
| `platforms_checked` | Platforms searched for that municipality |
| `snapshot_date` | Date of the snapshot (YYYY-MM-DD) |

## Methodology

- **Sample.** The municipalities are those for which AllenIn had compiled public listing data. They are not a random or representative sample of U.S. jurisdictions.
- **Collection.** Public search results on Airbnb for all 36 municipalities, plus Vrbo and Booking.com for 8 of them. Listings were kept when they fell inside the jurisdiction boundary used for that municipality.
- **What counts as a listing.** One record per distinct listing. When the same property was found on more than one platform, the records were merged into one (156 merged records).
- **Property type.** The type label comes from the platform listing title, such as Home, Apartment or Room, grouped into six categories. The hotel or lodging flag is AllenIn's own classification from the listing type and name.
- **Calculations.** Median and mean are across municipalities, not across listings. Percentages are rounded to one decimal place.

## Caveats

- A snapshot is not a census. Listings can be paused, hidden or removed, and some may be missed. Treat counts as a floor for the platforms searched.
- Counts are not like-for-like across municipalities. Platform coverage differs (28 Airbnb only, 8 with three platforms), snapshot dates differ by up to 7 days, and counties are not the same size as cities.
- There is no per-capita view, and no rates, bedrooms, occupancy or compliance rates. This data makes no revenue or tax estimates.
- A listed property is not necessarily booked. Public pages cannot show owner-blocked nights or off-platform bookings.
- Classifications come from listing text and can be wrong for a small number of listings.
- Appearing in this dataset implies no relationship with AllenIn. A municipality is included only because public listing data was compiled for it.

## License

This dataset is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). You can copy, modify and use it, including for commercial purposes, without asking. Attribution is appreciated but not required.

Suggested citation: AllenIn. (2026). Municipal Short-Term Rental Benchmark Data: 36 Cities, Towns and Counties. Public listing snapshots December 4, 2026 to December 11, 2026. https://allenin.com/municipal-str-benchmark-data

## More from AllenIn

- [Municipal STR benchmark data page](https://allenin.com/municipal-str-benchmark-data)
- [Municipal STR lodging tax (TOT) estimator](https://allenin.com/str-lodging-tax-calculator), a free browser-only planning tool
- [12-point STR ordinance enforceability grader](https://allenin.com/str-ordinance-grader), a free browser-only self-assessment
- [AllenIn](https://allenin.com), short-term rental compliance for cities and counties

Corrections or data requests: [j@allenin.com](mailto:j@allenin.com).
