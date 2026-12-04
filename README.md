# Restaurants by Neighbourhood in Calgary

A multi-source data acquisition project for DATA 3463 (Mount Royal University, Fall 2026).
It asks how cuisine diversity, price level and dietary options (vegan, halal, gluten-free)
vary across Calgary's neighbourhoods, and how they relate to income and transit access.

Five acquisition methods feed one integrated table of 2,639 restaurants with 41 fields:

| Method | Sources | Folder |
|---|---|---|
| APIs | OpenStreetMap (Overpass), Statistics Canada Census, City of Calgary | `Person_A` |
| Geospatial | Community boundaries, Calgary Transit GTFS | `Person_A` |
| Web scraping | Restaurant websites | `Person_B/menu_scraper` |
| Documents | PDF menus | `Person_C` |
| OCR | Menu images | `Person_D` |

## My contribution: web scraping (Ella Sadovaia)

- Drew a stratified sample of 323 restaurant websites and checked robots.txt before any request
  (3-second delay, identifying user agent, ordering platforms skipped).
- Built a scraper with requests, BeautifulSoup and Playwright that scores menu links,
  follows menu hub pages and renders JavaScript-only menus; all 451 pages were frozen as a snapshot.
- Wrote regex extractors for prices and dietary/protein keywords, fixed them against real menus
  (prices without $, size labels as dish names, cookie banners) and added a test for each case.
- Validated 57 items by hand: 91% of prices correct; dietary flags had no false positives.
- Cleaned the data, documented missing values, and produced Figure 3 (high-protein claims, chains vs. independents).

**Results:** 39% of sampled sites had a priced HTML menu; chain sites were harder to scrape
than independents (27% vs. 45%).

## Team

Peter Haydock (APIs and geospatial - Person A), Ella Sadovaia (web scraping - Person B),
Daheem Fatima (PDF documents - Person C), Izza Ansar (OCR and integration - Person D).

## Data and licences

Contains data from OpenStreetMap contributors, available under the Open Database License (ODbL).
Census data © Statistics Canada and City of Calgary, used under their open licences.
Scraped web pages, menu PDFs and menu images are not included in this repository;
they belong to the restaurants.
