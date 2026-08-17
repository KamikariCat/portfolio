# VoiceRoomsBot

VoiceRoomsBot was a Discord bot for creating and managing temporary private voice rooms.

I had already seen this pattern on individual Discord servers: server-specific bots that could create private rooms for their communities. I checked the existing market and found relatively few general-purpose products doing the same thing, so I decided to turn the idea into a bot anyone could install.

At its peak, VoiceRoomsBot was installed on **more than 14,000 Discord servers**.

**14,000+ servers · Solo-built · Monetized**

## Product Model

The core interaction was deliberately simple.

A server administrator installed and initialized the bot. VoiceRoomsBot created a dedicated Discord category with an entry room.

When a user joined that room:

1. VoiceRoomsBot created a new private room.
2. The user was moved into it.
3. The room became associated with that user.
4. Other users could join according to its permissions.
5. When the room became empty, it was removed.

This created temporary voice infrastructure dynamically instead of requiring server administrators to manually create and manage rooms.

The bot also supported text channels associated with rooms and a configurable permissions model.

## Architecture

The project was built with:

- Node.js
- Discord.js
- MongoDB
- Prisma
- Docker

Server configuration and persistent bot state were stored as MongoDB documents.

The runtime model was driven by Discord events. User actions caused the bot to create, update, move, and remove Discord resources.

The interesting engineering problem was not the database itself, but keeping dynamically created Discord resources consistent with the application's state.

## Dynamic Resource Lifecycle

One of the recurring production problems was room cleanup.

A bot restart could leave previously created rooms behind. If users continued using the server, those rooms could accumulate and become stale.

I eventually made room lifecycle explicit: when a user left a room, the bot checked the relevant rooms and removed empty ones.

This became an important part of operating a system that continuously creates and destroys external resources.

Discord state could also outlive the process itself. Restarting the application did not automatically remove resources that had previously been created, so lifecycle handling had to account for that.

## Operating the Bot

This was a real running product rather than a local project.

I monitored logs and fixed issues based on both technical failures and reports from the community. Users regularly reported problems when something behaved unexpectedly, giving me direct feedback about failures in production.

The bot was eventually containerized with Docker. When an instance failed, I could restart the container remotely, including from my phone over SSH.

The infrastructure was intentionally simple, but the application was operated continuously and maintained as a live product.

## Monetization

I implemented a small premium system using Patreon rather than building a separate payment system.

The flow was:

```text
Patreon subscription
        ↓
Patreon Discord role
        ↓
VoiceRoomsBot detects entitlement
        ↓
Premium access for the user
```

A user subscribed through Patreon and received a Discord role through Patreon's integration. VoiceRoomsBot detected that role and enabled the corresponding premium functionality for the subscription period.

This allowed the bot to have a paid tier without introducing separate payment infrastructure.

The project generated real revenue, although monetization was never its primary goal.

## Product Experimentation

At one point I released a premium feature related to Discord permissions.

Shortly afterwards, Discord introduced a similar capability through its own interface.

That became a useful product lesson: when building on top of a platform, the platform itself can eventually absorb functionality that third-party developers build around it.

I ultimately made the feature available more broadly rather than keeping it as a major paid differentiator.

## Scale

The project grew organically from a handful of servers to hundreds, thousands, and eventually **more than 14,000 servers at its peak**.

That growth happened without a conventional product team behind it. I built, operated, debugged, and maintained the bot myself.

The project eventually declined after changes around the Discord platform affected its ability to operate at the same scale.

## What I Took From It

VoiceRoomsBot taught me a different kind of engineering from isolated application development:

- external platform APIs become part of your system's constraints;
- dynamically created resources need explicit lifecycle management;
- production failures are often discovered by users before they appear in planned testing.

More importantly, it was one of my earliest examples of building and operating a product that reached thousands of communities.

A small idea turned into a product installed on more than 14,000 servers — and that made it one of the more valuable projects I built.
