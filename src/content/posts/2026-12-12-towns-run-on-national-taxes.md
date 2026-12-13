---
# Post 05: Map Story #1, the first Map Story (CONTEXT.md: it "replaced the separate
# Map Breakdown and Data Story on Dec 9, 2026; post 05 ... is the first"):
# DBSpatial map + DBAnalytics numbers. Text as
# posted on LinkedIn on Sat Dec 12, 2026, 10:59 AM Manila (the caption file,
# dbinsights-brand/posts/post-05/caption-nta.md, planned Tue Dec 15). Only the
# formatting changed for the web (headings, the findings as a list, hashtags
# left out).
# Figures and their checks are listed in that caption file and in
# render/DBInsights-post05-notes.md (re-checked by tools/build_post05_deck.py):
# median 89.0%, 1,184 at 80% or more, 65 under 50% (37 cities, 28
# municipalities), Metro Manila 13 of 17, all LGUs combined 62.5%, top 20
# earners 26% of LGU income. NTA share of income = NTA / total current
# operating income, BLGF SRE FY2025 (preliminary). BLGF's terms: cite them,
# don't redistribute their file, so no data download here.
# Images: slides 1, 3, 4 and 5 of render/DBInsights-post05.pdf, as WebP.
title: "Most towns in the Philippines run on national taxes"
date: 2026-12-12
format: "Map Story"
summary: "All 1,642 cities and municipalities mapped by how much of their 2025 income came from the National Tax Allotment, and the 65 that raise most of their own money."
source: "Bureau of Local Government Finance, Statement of Receipts and Expenditures by LGU, FY2025 (preliminary); boundaries: PSA/NAMRIA (HDX COD-AB). NTA share of income = National Tax Allotment ÷ total current operating income. Map made in QGIS and Blender."
sourceLine: "BLGF FY2025 (preliminary) · PSA/NAMRIA boundaries"
linkedinUrl: "https://lnkd.in/p/gr7BVU_u"
cover: "/img/posts/2026-12-12-nta-map.webp"
coverAlt: "3D map of the Philippines' cities and municipalities by how much of their 2025 income came from national taxes, with the places that raise most of their own money in gold"
# Also listed on /analytics: the post's data part (its "What stood out"
# findings and slides 3 to 5). The summary uses only the post's own numbers.
alsoIn:
  section: "analytics"
  cover: "/img/posts/2026-12-12-nta-every-lgu.webp"
  coverAlt: "Every city and municipality as one square, sorted by how much of its 2025 income came from national taxes; the typical town gets 89%"
  summary: "The numbers behind the map: the typical town gets 89% of its income from national taxes, and only 65 of 1,627 get less than half."
  anchor: "what-stood-out"
draft: false
---

<!-- Web copies (WebP) of the post's slides 1, 3, 4 and 5, served from
     public/img/posts/. width/height stop the page jumping while they load. -->
<figure class="map-frame">
<img
  src="/img/posts/2026-12-12-nta-map.webp"
  width="1600"
  height="2001"
  decoding="async"
  alt="3D map of the Philippines with all cities and municipalities as raised columns, coloured by their share of 2025 income from the National Tax Allotment (NTA): under 50% in gold, then 50 to 69% dark teal, 70 to 79% teal, 80 to 89% light teal, 90% and up grey, and no data pale grey. Taller and gold means a place raises more of its own money. Title: 'Most towns run on national taxes. Only 65 of 1,627 got less than half.' Callouts: Metro Manila, where 13 of its 17 LGUs are gold and Makati is the lowest at 6%; Limay, Bataan 22%, refinery and power plants; Caluya, Antique 10%, home of the Semirara mine; Malay, Aklan 23%, includes Boracay."
/>
<figcaption>
<span>Map: NTA share of 2025 income, by city and municipality</span>
<a href="/img/posts/2026-12-12-nta-map.webp">Open the full-size map</a>
</figcaption>
</figure>

Most towns in the Philippines run on national taxes.

Quick context: every year, provinces, cities, municipalities and barangays share 40% of national taxes. This is the National Tax Allotment (NTA), formerly called the IRA. On top of it, each local government raises its own money through real property tax, business taxes and fees.

I mapped all 1,642 cities and municipalities by how much of their 2025 income came from the NTA. On the map, taller and gold means a place raises more of its own money.

## What stood out

- The typical town gets ==89%== of its income from national taxes. 1,184 of the 1,627 with data get 80% or more.
- Only 65 get less than half: 37 cities and 28 municipalities. Metro Manila alone has 13 of them, and Makati relies on national taxes the least of all, at 6%.
- Some of the 65 are smaller towns with a big local earner: Caluya in Antique (10%), home of the Semirara mine; Limay in Bataan (22%), with its refinery and power plants; and Malay in Aklan (23%), the town that includes Boracay.
- The average hides this. Add every LGU's income together and the NTA's share is 62.5%, because the 20 biggest earners hold a quarter of all LGU income and raise most of it themselves.

<figure class="map-frame">
<img
  src="/img/posts/2026-12-12-nta-every-lgu.webp"
  width="1600"
  height="2001"
  loading="lazy"
  decoding="async"
  alt="Slide: The typical town gets 89% from national taxes. Each of the 1,627 cities and municipalities with data is one square, sorted and coloured by its NTA share of income: 755 at 90% and up, 429 at 80 to 89%, 200 at 70 to 79%, 178 at 50 to 69%, 65 under 50%, and 15 with no data. The outlined square is the median town, at 89%. 1,184 of 1,627 get 80% or more of their income from national taxes; only 65 get less than half."
/>
<figcaption>
<span>Every city and municipality as one square</span>
<a href="/img/posts/2026-12-12-nta-every-lgu.webp">Open the full-size slide</a>
</figcaption>
</figure>

<figure class="map-frame">
<img
  src="/img/posts/2026-12-12-nta-the-65.webp"
  width="1600"
  height="2001"
  loading="lazy"
  decoding="async"
  alt="Slide: Only 65 get less than half from national taxes: 37 cities out of 147 and 28 municipalities out of 1,480. Bars for four of the 65 against a half-way line: Makati, Metro Manila 6%; Caluya, Antique, Semirara coal mine 10%; Limay, Bataan, refinery and power plants 22%; Malay, Aklan, includes Boracay 23%; compared with the typical town at 89%. Metro Manila alone has 13 of the 65, and Makati relies on national taxes the least of all 1,627."
/>
<figcaption>
<span>The 65 that fund most of themselves</span>
<a href="/img/posts/2026-12-12-nta-the-65.webp">Open the full-size slide</a>
</figcaption>
</figure>

<figure class="map-frame">
<img
  src="/img/posts/2026-12-12-nta-average-vs-typical.webp"
  width="1600"
  height="2001"
  loading="lazy"
  decoding="async"
  alt="Slide: The average hides how reliant most towns are. All LGUs combined: 62.5%, every peso of income added up. The typical town: 89%, the median of 1,627 LGUs. A curve lines up all 1,627 from most to least reliant on national taxes, with the median town at 89% and the all-combined line at 62.5%. Why the gap: the 20 LGUs with the biggest incomes hold a quarter of all LGU income, and the typical one of them gets only 28% from national taxes. In 2027, LGUs are set to get a record NTA; for the typical town, that money is almost the whole budget."
/>
<figcaption>
<span>Average vs typical</span>
<a href="/img/posts/2026-12-12-nta-average-vs-typical.webp">Open the full-size slide</a>
</figcaption>
</figure>

In 2027, local governments are set to get a record NTA. For most towns, that money is almost their whole budget.

## Your turn

Is your town one of the 65?

Up next: Metro Manila up close, all 17 of its LGUs on one map.
