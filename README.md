# Seattle Airbnb Listings Analysis

**Deliverable:** `Seattle_Airbnb_Analysis.xlsx`
**Source:** `listings_csv.xlsx` (sheet `listings`, 3,818 listings x 92 columns, scraped 2016-01-04)

## Goal
Reduce a wide, messy Airbnb scrape to the fields that matter and analyse pricing, listing types, hosts, policies and amenities across Seattle.

## Data cleaning
| Step | Treatment |
|---|---|
| Columns cut from 92 to 49 | Dropped URLs and image links, scrape metadata, long free text (summary, space, description, notes, transit, host_about), `license` (100% blank), `square_feet` (97% blank), redundant location fields and other low-use columns |
| Currency text to numbers | `price`, `weekly_price`, `monthly_price`, `security_deposit`, `cleaning_fee`, `extra_people` were text like `$1,250.00` |
| Blank weekly/monthly/deposit/cleaning fee | Left blank (host did not offer it), not set to zero, so averages cover only listings that offer it |
| Zip code | One garbled value (`99\n98122`) fixed to 98122; stored as text; 7 blanks remain |
| City | 8 spelling variants (including Chinese characters); every listing is Seattle, so the field was dropped in favour of Area and Neighborhood |
| t/f flags | Converted to Yes/No (superhost, instant bookable); 2 superhost values blank because host data is missing |
| Amenities | Parsed the raw list into Amenity Count plus Wi-Fi, Kitchen, Free Parking, Washer, Air Con, Pets Allowed flags |
| Property type | 1 blank set to "Unknown" |

Kept and flagged only: blank bathrooms (16), bedrooms (6), beds (1); 372 studios (0 bedrooms); three long-stay minimums (two at 1000 nights, one at 31). No duplicate listing IDs were found.

## Workbook structure
| Sheet | Contents |
|---|---|
| Dashboard | KPIs and charts (price by area, price by bedrooms, price bands) |
| Assumptions | Minimum listings to rank, price band edges, revenue-estimate caveat |
| Listings Data | Cleaned data as an Excel table, plus formula columns: Price per Guest, Est. Booked Nights, Est. Annual Revenue |
| Cleaning Log | Each step with counts |
| By Area | 17 areas plus the top 15 neighborhoods: price, rating, superhost %, availability, est. revenue |
| By Listing Type | Room type, property type, bedrooms |
| Hosts & Policies | Superhost, instant book, cancellation policy, response time |
| Price Bands & Amenities | Price distribution and percentiles, and the average price with vs without each amenity |

All analysis cells are live formulas on `Listings Data`; band edges and ranking thresholds are inputs on `Assumptions`.

## Key results
- Average nightly price $128, median $100.
- Magnolia is the priciest area (about $178 a night), followed by Queen Anne and Downtown.
- 67% of listings are entire homes; 20% of hosts are superhosts.
- Strict-cancellation listings average about $155 vs about $110 for flexible.

## Assumptions and limitations
- Currency is USD.
- Est. Booked Nights = 365 - `availability_365`; Est. Annual Revenue = price x booked nights. Open calendar days are not confirmed bookings (hosts also block dates), so treat revenue as an upper-bound ranking indicator, not income.
- Amenity premiums are raw averages and not controlled for size or location.
- "Other neighborhoods" is a catch-all area in the source data.
- Cleaning-log counts are fixed numbers from the cleaning run.
