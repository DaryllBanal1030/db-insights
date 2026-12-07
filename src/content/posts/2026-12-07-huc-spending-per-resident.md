---
# Post 04: Data Story #2 (DBAnalytics, Local government theme). Text from
# dbinsights-brand/posts/post-04/caption-spending.md, as written; only the
# formatting changed for the web (headings, the four findings as a list,
# hashtags left out). Dated Mon Dec 7, 2026: slide 8 lists it as "Now" for
# the week of Dec 7-11.
# Figures and their checks are listed in that caption file: BLGF SRE FY2025
# (preliminary), "spending" = total current operating expenditures, divided
# by PSA 2024 Census residents; checked by tools/huc_spending_table.py and
# tools/check_huc_spending.py. BLGF's terms: cite them, don't redistribute
# their file, so no data download here.
# Images: render/chart-huc-spending.png, slide 3 of DBInsights-post04.pdf
# (where every PHP 100 goes) and render/chart-huc-surplus.png, as WebP.
title: "How the Philippines' 34 highly urbanized cities spend their money"
date: 2026-12-07
format: "Data Story"
summary: "All 34 highly urbanized cities ranked by 2025 spending per resident, where the money goes, and how much of its income each city kept."
source: "Bureau of Local Government Finance, Statement of Receipts and Expenditures by LGU, FY2025 (preliminary); PSA 2024 Census of Population. Spending = total current operating expenditures (day-to-day spending; projects and loan principal are counted separately)."
sourceLine: "BLGF FY2025 (preliminary) · PSA 2024 Census of Population"
# Fill this in with the LinkedIn post's link, then uncomment:
# linkedinUrl: "https://lnkd.in/..."
cover: "/img/posts/2026-12-07-huc-spending-per-resident.webp"
coverAlt: "Bar chart of the 34 highly urbanized cities ranked by 2025 spending per resident, from Makati at PHP 60,469 down to Zamboanga at PHP 2,994"
draft: false
---

<!-- Web copies (WebP) of the post's charts and slide 3, served from
     public/img/posts/. width/height stop the page jumping while they load. -->
<figure class="map-frame">
<img
  src="/img/posts/2026-12-07-huc-spending-per-resident.webp"
  width="1400"
  height="1238"
  decoding="async"
  alt="Bar chart of the 34 highly urbanized cities ranked by PHP spent per resident, FY2025. The seven above PHP 10,000 are in navy: 1 Makati PHP 60,469, its bar cut to fit; 2 San Juan PHP 20,590; 3 Mandaluyong PHP 17,746; 4 Pasig PHP 14,488; 5 Pasay PHP 14,251; 6 Muntinlupa PHP 12,116; 7 Taguig PHP 11,769. Then 8 Puerto Princesa PHP 9,947; 9 Quezon City PHP 9,663; 10 Cebu PHP 7,807; 11 Parañaque PHP 7,658; 12 Manila PHP 7,470; 13 Marikina PHP 7,333; 14 Valenzuela PHP 7,275; 15 Olongapo PHP 7,246; 16 Iligan PHP 7,180; 17 Cagayan de Oro PHP 7,109; 18 Iloilo PHP 6,890; 19 Mandaue PHP 6,785; 20 Malabon PHP 6,785; 21 Navotas PHP 6,579; 22 Lapu-Lapu PHP 6,119; 23 Naga (new HUC) PHP 5,480; 24 Lucena PHP 5,211; 25 Angeles PHP 5,162; 26 Las Piñas PHP 5,023; 27 Butuan PHP 4,719; 28 Davao PHP 4,717; 29 Bacolod PHP 4,472; 30 General Santos PHP 4,386; 31 Baguio PHP 4,314; 32 Tacloban PHP 3,872; 33 Caloocan PHP 3,555; 34 Zamboanga PHP 2,994."
/>
<figcaption>
<span>Spending per resident, FY2025: BLGF (preliminary), PSA 2024 Census</span>
<a href="/img/posts/2026-12-07-huc-spending-per-resident.webp">Open the full-size chart</a>
</figcaption>
</figure>

Makati spends PHP 60,469 per resident. Zamboanga City spends PHP 2,994. That's ==20 times more==.

Last week I ranked the Philippines' 34 highly urbanized cities (HUCs) by revenue. This time I looked at how they spend it, using the 2025 reports the cities file with the Bureau of Local Government Finance, divided by each city's 2024 census population.

## What stood out

- Out of every PHP 100 the 34 HUCs spend, about PHP 45 goes to social services like health and education, and PHP 43 goes to running the city.
- Makati puts 2 of every 3 pesos into social services. It spends PHP 15,178 per resident on health, 11 times the HUC average.
- No HUC spent more than it earned in 2025, and the lowest spenders kept the most. Tacloban kept 56% of its income, Zamboanga 52%.
- Naga, the newest HUC, spends PHP 5,480 per resident (23rd of 34) and kept 43% of its income.

<figure class="map-frame">
<img
  src="/img/posts/2026-12-07-huc-every-php-100.webp"
  width="1600"
  height="2001"
  loading="lazy"
  decoding="async"
  alt="Slide: Where every PHP 100 goes, all 34 HUCs combined, FY2025, as a grid of 100 squares. PHP 45 social services (health PHP 16, education PHP 11, housing, welfare, jobs); PHP 43 running the city (city hall offices, finance, peace and order); PHP 11 economic services (agriculture, trade and other economic programs); PHP 1 loan interest (interest and charges on city debt). Nearly half goes straight to people: health, schools, housing and welfare. Total: PHP 198.8 billion in day-to-day spending (current operating expenditures)."
/>
<figcaption>
<span>Where every PHP 100 goes, all 34 HUCs, FY2025</span>
<a href="/img/posts/2026-12-07-huc-every-php-100.webp">Open the full-size slide</a>
</figcaption>
</figure>

<figure class="map-frame">
<img
  src="/img/posts/2026-12-07-huc-spending-vs-surplus.webp"
  width="1400"
  height="1040"
  loading="lazy"
  decoding="async"
  alt="Scatter chart of the 34 HUCs: PHP spent per resident on a log scale against the share of income kept. The low spenders sit high: Tacloban 56%, Butuan 54%, Zamboanga 52%. Naga (new HUC) kept 43%. The high spenders sit low: San Juan 19%, Mandaluyong 14%, Makati 10%, and Malabon kept 3%. No city is below 0%, so none ran a deficit."
/>
<figcaption>
<span>Spending per resident vs share of income kept, FY2025</span>
<a href="/img/posts/2026-12-07-huc-spending-vs-surplus.webp">Open the full-size chart</a>
</figcaption>
</figure>

## One caveat

Per-resident figures only count the people who live in a city. Makati's offices also bring in many workers who live somewhere else.

## Your turn

Is a big surplus a sign of careful management, or money that should be working for residents?

Next: where LGU money comes from, mapped for every city and municipality.
