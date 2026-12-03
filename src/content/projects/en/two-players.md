---
title: "two-players.org"
rank: 1
size: large
thumbnail: "/images/projects/two-players.org_landing.webp"
thumbnailAlt: "two-players.org landing page"
description: "A web platform for playing classic combinatorial games online, with support for multiple games, room system, and real-time chat."
tags: ["Web", "SvelteKit", "Go", "WebSockets"]
---

> A web platform for playing classic combinatorial games online, with support for multiple games, room system, and real-time chat.

## Why

While exploring Wikipedia I randomly came across the combinatorial game theory page and found it really interesting. I picked up _Lessons in Play_ based on the recommendations, and on the first chapter it told me to go play some games of Domineering with a friend first. However, I didn't have dominoes nor a board to play on, looking online I didn't see any place these classic combinatorial games... So I built one. This project became my way to explore both game theory and **fullstack** development, and now there is a platform where anyone can play these games with friends online ^^

Play here!: https://two-players.org

## Features

- **Multiple games**: Tic-Tac-Toe, Domineering, Dots and Boxes, and more
- **Real-time gameplay** with WebSockets
- **In-game chat** to communicate with your opponent
- **Rematch system** for playing multiple rounds
- **Modern and responsive interface** with clean design

<div class="img-file">landing.webp</div>
<div class="img-frame">
    <a href="/images/projects/two-players.org_landing.webp" class="glightbox" data-description="two-players.org landing page">
        <img src="/images/projects/two-players.org_landing.webp" alt="two-players.org landing page" />
    </a>
    two-players.org landing page
</div>

<div class="img-file">tic-tac-toe_lobby.webp</div>
<div class="img-frame">
    <a href="/images/projects/two-players.org_tic-tac-toe_lobby.webp" class="glightbox" data-description="Game lobby for tic-tac-toe.">
        <img src="/images/projects/two-players.org_tic-tac-toe_lobby.webp" alt="Game lobby with player list" />
    </a>
    Game lobby for tic-tac-toe.
</div>

<div class="img-file">domineering.webp</div>
<div class="img-frame">
    <a href="/images/projects/two-players.org_domineering.webp" class="glightbox" data-description="Playing Domineering on two-players.org">
        <img src="/images/projects/two-players.org_domineering.webp" alt="Playing Domineering" />
    </a>
    Playing Domineering on two-players.org
</div>

## Stack

- **Backend:** Go, PostgreSQL, WebSockets, sqlc, go-migrate
- **Frontend:** SvelteKit, TypeScript, TailwindCSS, Bun

## What I Learned

- **Real-time Architecture**: Implemented WebSocket-based pub/sub system with goroutine per client pattern, handling concurrent connections with mutex guards and non-blocking channel queues
- **Modular Game System**: Designed extensible game architecture using factory pattern and interfaces, allowing seamless addition of new games
- **Concurrent State Management**: Built thread safe room system with lazy loading and automatic cleanup of stale connections
- **Database Integration**: Managed schema migrations with `go-migrate` and generated type-safe queries using `sqlc`
- **Modern Frontend Development**: Created reactive UI with SvelteKit components and TailwindCSS, implementing real-time state synchronization
- **Production Deployment**: Deployed fullstack application on VPS, managing Linux services and PostgreSQL database

## Links

- [Site](https://two-players.org)
- [GitHub Repository](https://github.com/DCCXXV/two-players.org)
