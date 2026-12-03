---
title: "deadlocklytics.net"
rank: 4
size: large
thumbnail: "/images/projects/deadlocklytics_tierlist.webp"
thumbnailAlt: "Hero tier list"
description: "A minimalist and fast stats website for Deadlock"
tags: ["Web", "Go", "DuckDB", "htmx"]
---

> A minimalist and fast stats website for Deadlock

## Why

I was tired of slow websites with bad UX where you had to click way too many times only to see a fraction of the information. So I made a website that simply displays all info in a single page for every hero or item, and then tierlists for them. Everything where players can choose was sorted by # of games in total while also displaying its raw winrate as well so it's as transparent as possible.

## Features

- Hero tier list, filterable by rank and patch
- A page for every hero and item with every relevant stat, charts and item overlap Venn diagrams
- Patch notes

<div class="img-file">tierlist.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_tierlist.webp" class="glightbox" data-description="Hero tier list">
        <img src="/images/projects/deadlocklytics_tierlist.webp" alt="Hero tier list" />
    </a>
    Hero tier list
</div>

<div class="img-file">hero.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_hero.webp" class="glightbox" data-description="Hero page (Graves)">
        <img src="/images/projects/deadlocklytics_hero.webp" alt="Hero page (Graves)" />
    </a>
    Hero page (Graves)
</div>

<div class="img-file">stats.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_stats.webp" class="glightbox" data-description="Game stats">
        <img src="/images/projects/deadlocklytics_stats.webp" alt="Game stats" />
    </a>
    Game stats
</div>

## Stack

- **Data:** DuckDB, SQLite, match data from [deadlock-api.com](https://deadlock-api.com)
- **Server:** Go
- **Frontend:** htmx, TailwindCSS, uPlot

## Links

- [Site](https://deadlocklytics.net)
