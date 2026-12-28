# Selected Work

A collection of things I've built over the years — from multiplayer game systems to Discord products and small open-source libraries.

Some of these started as experiments. Some became real products. The common part is that I built them because there was something I wanted to make work.

## Projects

### [Sky Harbor](projects/sky-harbor/sky-harbor.md)

A multiplayer space-strategy prototype built around a custom 2D galaxy model.

The project started from a familiar OGame-like genre, but the world model was redesigned around a two-dimensional grid. That decision affected navigation, flight routes, interception, observation, runtime scheduling, and several other gameplay systems.

Built as a solo project covering game design, UI/UX, visual direction, lore, backend architecture, and gameplay systems.

---

### [Analytics Platform](projects/analytics-platform.md)

An internal analytics application that replaced a manual Excel-based reporting workflow.

The system ingests data from a legacy marketplace API, validates and normalizes it into PostgreSQL, performs marketplace-specific economic calculations, exposes business-oriented API endpoints, and provides an authenticated React frontend.

The project evolved from a small Bun script that calculated totals for a few thousand orders into a working internal application.

---

### [LoveLink](https://lovelink.date/)

[Case study](projects/lovelink.md)

A Discord-based dating product built around profile discovery, mutual matching, and consent-based contact exchange.

The MVP is live and currently has **200+ registered Discord accounts**, with new registrations continuing to arrive organically.

The product uses Discord itself as the interface: messages and interactive components form the frontend, while a small service architecture handles discovery, matching, persistence, and runtime state.

---

### [VoiceRoomsBot](https://vrb-docs.netlify.app/)

[Case study](projects/voiceroomsbot.md)

A Discord bot for creating temporary private voice rooms.

The project grew organically to **more than 14,000 Discord servers at its peak** and was operated as a real product, including dynamic resource management, production maintenance, and a small premium system.

## Professional Experience

### [NUR.KZ](https://nur.kz/)

One of Kazakhstan's major digital media platforms. I worked on NUR.KZ as part of the frontend team at **Genesis**, contributing to production features inside a large existing codebase.

My work included the frontend of a new commenting system and a vanilla JavaScript sports advertising banner for 1xBet. The banner consumed live match data and betting odds from the backend, and the implementation later became the starting point for a similar Parimatch project.

This was my experience working within an established production team, with code review, QA, design collaboration, production releases, and real users.

## Library

### [NoriStore](projects/nori-store.md)

A small TypeScript state-management library built around a simple observable store model.

It was intentionally kept small rather than trying to reproduce the feature set of larger state-management libraries.

I built it because I wanted a simple store for my own projects. It is not intended to compete with larger state-management libraries; it is just a small tool that does one thing without much ceremony.

## About

These projects cover different parts of how I like to build software: figuring out a problem, choosing an approach, building the system, and then changing it when reality shows that the first idea was wrong.

For a broader view of my professional experience, see the CV.
