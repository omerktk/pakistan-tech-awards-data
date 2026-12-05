# Pakistan Tech Awards • Data Explorer

[![Static Site](https://img.shields.io/badge/Static%20Site-HTML%20%2B%20JSON-blue)](index.html)
[![GitHub Pages](https://img.shields.io/badge/Hosting-GitHub%20Pages%20Ready-brightgreen)](https://pages.github.com/)
[![Data Source](https://img.shields.io/badge/Source-awards.server4sale.com.pk-orange)](https://awards.server4sale.com.pk/)
[![License](https://img.shields.io/badge/Code%20License-MIT-yellow.svg)](LICENSE)

A lightweight, **100% static** interactive dashboard for exploring publicly listed nominees, companies, categories, rankings, and vote statistics from the **Pakistan Tech Awards**.

---

## Official Data Source & Attribution

- **Main Event Website:** [https://awards.server4sale.com.pk/](https://awards.server4sale.com.pk/)
- **Public Nominees Directory:** [https://awards.server4sale.com.pk/nominees](https://awards.server4sale.com.pk/nominees)
- **What this repository contains:** An archived static snapshot of the publicly visible nominee listings (`data/nominees.json`) and resized WebP card thumbnails (`images/`) packaged so developers and community members can search, filter, and analyze categories without hitting the live awards server.
- **Original Profiles:** Every nominee card links directly back to its official profile page on `https://awards.server4sale.com.pk/`.

---

## Features

- **Purely Static (`index.html` + `data/nominees.json` + `images/*.webp`):** Runs directly on **GitHub Pages** or any static web server with zero backend dependencies.
- **Live KPI Summary:** Displays total nominees, total votes, number of categories, and the top category.
- **Multi-Facet Filtering:**
  - Filter by **Category** (with live category search and nominee counts)
  - Filter by **Placement / Rank** (`#1`, `#2`, `#3`, `Top 10`)
  - Filter by **Common Company Keywords** (auto-extracted from affiliations)
- **Global Search & Sorting:** Instant search across names, companies, categories, and ranks; sort by most/least votes or alphabetically (`A–Z` / `Z–A`).
- **Compressed Images:** Avatar thumbnails are resized and compressed to WebP (`<= 360px`) for fast loading.

---

## Running Locally

Because browsers block `fetch` / `$.getJSON` requests over `file://`, serve the folder over a local static server:

```bash
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## Repository Structure

```text
pakistan-tech-awards-data/
├── index.html          # Static DataTables + Bootstrap 5 dashboard
├── data/
│   └── nominees.json   # Archived public nominee dataset
├── images/             # Compressed WebP nominee card thumbnails
├── .gitignore
├── LICENSE             # MIT License (dashboard UI code)
└── README.md
```

---

## Data Notice & Removal Requests

- **Scope of License:** The [MIT License](LICENSE) covers only the dashboard UI code in `index.html`. All nominee names, company affiliations, trademarks, and profile photos remain the property of their respective owners and the original event website ([awards.server4sale.com.pk](https://awards.server4sale.com.pk/)).
- **Snapshot Disclaimer:** Vote counts and rankings represent a static point-in-time snapshot and may differ from live or final official results on [awards.server4sale.com.pk](https://awards.server4sale.com.pk/).
- **Opt-Out / Takedown:** This dataset contains only information publicly displayed on the awards portal. If any nominee or the event organizer wishes to update or remove an entry or image, please open an issue in this repository.
