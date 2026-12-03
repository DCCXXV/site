---
title: "deadlocklytics.net"
rank: 4
size: large
thumbnail: "/images/projects/deadlocklytics_tierlist.webp"
thumbnailAlt: "Tier list de héroes"
description: "Una web de estadísticas para Deadlock minimalista y rápida"
tags: ["Web", "Go", "DuckDB", "htmx"]
---

> Una web de estadísticas para Deadlock minimalista y rápida

## Por qué

Estaba cansado de webs lentas con mala UX donde tenías que hacer clic demasiadas veces solo para ver una fracción de la información. Así que hice una web que simplemente muestra toda la información en una sola página para cada héroe u objeto, y luego tier lists para ellos. Todo lo que los jugadores pueden elegir está ordenado por número total de partidas, mostrando también su winrate bruto para que sea lo más transparente posible.

## Características

- Tier list de héroes, filtrable por rango y parche
- Una página por héroe y objeto con todas las estadísticas relevantes, gráficas y diagramas de Venn de objetos
- Notas de parche

<div class="img-file">tierlist.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_tierlist.webp" class="glightbox" data-description="Tier list de héroes">
        <img src="/images/projects/deadlocklytics_tierlist.webp" alt="Tier list de héroes" />
    </a>
    Tier list de héroes
</div>

<div class="img-file">hero.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_hero.webp" class="glightbox" data-description="Página de héroe (Graves)">
        <img src="/images/projects/deadlocklytics_hero.webp" alt="Página de héroe (Graves)" />
    </a>
    Página de héroe (Graves)
</div>

<div class="img-file">stats.webp</div>
<div class="img-frame">
    <a href="/images/projects/deadlocklytics_stats.webp" class="glightbox" data-description="Estadísticas de partidas">
        <img src="/images/projects/deadlocklytics_stats.webp" alt="Estadísticas de partidas" />
    </a>
    Estadísticas de partidas
</div>

## Stack

- **Datos:** DuckDB, SQLite, datos de partidas de [deadlock-api.com](https://deadlock-api.com)
- **Servidor:** Go
- **Frontend:** htmx, TailwindCSS, uPlot

## Enlaces

- [Sitio](https://deadlocklytics.net)
