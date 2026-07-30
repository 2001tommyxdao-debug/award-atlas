# Award Atlas

An interactive globe for airline and hotel loyalty points. It maps where points are actually worth the most across 19 airline programs, 7 hotel programs and 5 transferable card currencies, with researched pricing on every redemption.

**The entire app is one HTML file.** No server, no database, no build step, no network calls. Open `award-atlas.html` in any browser and everything works, including offline.

## What's in it

| | Count |
|---|---|
| Airline programs | 19 |
| Priced flight redemptions | 280 |
| Hotel programs | 7 |
| Properties (with Google ratings) | 170 |
| Transferable card currencies | 5 |
| Airports | 171 |

**Airlines:** Virgin Atlantic, Delta SkyMiles, American AAdvantage, Alaska Atmos, United MileagePlus, Air Canada Aeroplan, Flying Blue, Avios (BA/Iberia/Qatar/Aer Lingus), Turkish Miles&Smiles, Avianca LifeMiles, Singapore KrisFlyer, ANA, JAL, Cathay Asia Miles, Korean SKYPASS, Emirates Skywards, Etihad Guest, Southwest, JetBlue.

**Hotels:** World of Hyatt, Marriott Bonvoy, Hilton Honors, IHG One Rewards, Wyndham, Choice Privileges, Accor.

**Cards:** Amex Membership Rewards, Chase Ultimate Rewards, Citi ThankYou, Capital One Miles, Bilt Rewards.

## Features

- **Rotatable 3D globe** using an orthographic projection rather than a flat map, so trans-Pacific routes draw as unbroken great-circle arcs instead of splitting at the antimeridian.
- **Four views:** Overview, Flights, Hotels, Card currencies.
- **Program picker** to view one program's chart, or all of them at once colored by program.
- **Region-pair filtering**, for example only flights between North America and East Asia.
- **Cabin filtering** across First, Business, Premium Economy and Economy.
- **Hotel rating filter and sort** using Google ratings.
- **Level-of-detail coastlines**, a coarse 110m layer while dragging for smooth interaction, swapping to a simplified 50m layer with island detail once you settle and zoom in.
- **Full-text search** across routes, cities, hotels and airlines.

## Running it

Nothing to install:

```bash
open award-atlas.html        # macOS
xdg-open award-atlas.html    # Linux
start award-atlas.html       # Windows
```

Or view it live via GitHub Pages once enabled on this repo.

## How it's built

`award-atlas.html` is a generated bundle. Inlined into it are the d3-geo projection library, two Natural Earth coastline layers (110m coarse and 50m simplified with islands preserved via Visvalingam simplification), and four data modules covering airports, flights, hotels and card currencies.

Data records are flat arrays. A flight redemption:

```js
// [from, to, airline, cabin, class, points, cash, cents-per-point, note]
["SFO","HND","ANA","First (The Suite)","F","72.5k","$14,000-18,000","~20c","The single best First redemption available with transferable points."]
```

A hotel:

```js
// [name, city, country, region, lat, lon, tier, points, cash, cpp, note, googleRating, reviewCount]
["Park Hyatt Kyoto","Kyoto","Japan","asia",34.9976,135.7709,"H1","35-75k (Cat 8)","$1,700","~3.1c","...",4.7,2000]
```

Class codes are `F` First, `J` Business, `W` Premium Economy, `Y` Economy. Hotel tiers are `H1` aspirational, `H2` solid value, `H3` value floor. The data structures live inside the HTML and can be edited directly.

## About the data

Everything was researched in **July 2026** from primary program pages and points-industry reporting. Award pricing is dynamic and devalues frequently, so treat every figure as a starting anchor rather than a quote, and verify before transferring anything. Points transfers are one way and irreversible.

The dataset deliberately records what is **no longer true**, because stale advice is the main failure mode in this space. As of July 2026 these are dead and should not be re-added: British Airways Avios on JAL and Cathay short-haul (December 2025 devaluation), United's Excursionist Perk (eliminated August 2025), the Turkish-to-Hawaii trick (December 2025), Asia Miles long-haul business (May 2026), Aeroplan's 6k US domestic band (moved to dynamic pricing March 2026), American AAdvantage on Bilt (ended June 2024), and Marriott transfers to Korean SKYPASS (ended June 2024).

### Known limitations

- **Google ratings are researched approximations**, not a live Places API pull.
- **Tiny island coastlines are not drawable.** No open coastline dataset carries resort-island shorelines at a file size that fits in a single HTML document. Natural Earth 50m has two polygons for the entire Maldives archipelago. Hotel pins on small islands get a locator halo instead. Pin coordinates are verified and authoritative; the coastline is context only.
- **Fonts load from Google Fonts.** Everything else is inlined, so with no connection the app still works and falls back to Georgia and system fonts.
- **This is a snapshot.** Refreshing the data means redoing the research, not pressing a button.

## Credits

Coastline geometry from [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas), public domain. Projection and great-circle math from [d3-geo](https://github.com/d3/d3-geo), ISC licensed. Typefaces: Fraunces, Inter and JetBrains Mono, all open licensed.

## License

MIT, see [LICENSE](LICENSE). The license covers the code. Award pricing is factual information about third-party loyalty programs and is not affiliated with, endorsed by, or sourced from any airline, hotel or card issuer.
