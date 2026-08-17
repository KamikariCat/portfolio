# LoveLink

LoveLink is a Discord-based dating product built around a simple discovery and matching flow.

The idea came from looking at existing Discord dating bots and finding that the category was surprisingly underdeveloped. I tested several existing products and found obvious UX problems, particularly around discovery and profile flows.

I decided to build the MVP as a real product rather than treating it as a small bot: a Discord-native interface, web-assisted onboarding, persistent user state, and a small set of services that can evolve with the product.

The MVP is live and currently has **200+ registered Discord accounts**, with new registrations continuing to arrive organically.

## Product Flow

The user starts by installing the bot.

Because Discord's onboarding and direct-message behavior can be inconsistent, the installation flow uses a web page and webhook to complete the initial interaction and make sure the user receives the bot's message.

The onboarding then happens inside Discord.

A user is:

1. registered immediately and assigned a persistent account;
2. introduced to the product through an onboarding message;
3. asked to create a profile;
4. prompted to select their gender;
5. asked for basic profile information;
6. given access to discovery once the profile is complete.

The profile currently contains a name, city, age, and short biography.

There is no conventional frontend application. Discord messages with buttons are the UI: users interact with the components and the bot edits the message to move through the product.

## Matching

The core matching flow is based on mutual likes.

When a user likes another profile, the system checks whether the other user has previously liked them.

If there is no mutual like, nothing else happens.

If a mutual like exists, the system does not immediately reveal either user's Discord identity.

Instead, both users receive a separate consent prompt asking whether they want to exchange their Discord username.

Only when **both users agree** does LoveLink reveal the other's Discord username.

This makes a match different from simply exposing contact information: the match can exist without either user being forced to reveal themselves.

## Discovery Rules

The current MVP deliberately keeps discovery simple.

Age filtering is automatic, using a range of approximately **±3 years** around the user's age.

Users must be between 18 and 99 years old to register.

City is currently stored as profile information but is not yet used as a discovery filter. City-based discovery is planned as a future feature.

The product does not currently try to implement a large number of filters. The goal of the MVP was to get the core loop working first.

## Architecture

The current stack is:

- Bun
- TypeScript
- Discord.js
- Prisma
- MongoDB
- Redis
- Zod
- NATS
- Docker
- GitHub Actions

The project originally consisted of several separate repositories. It has since been consolidated into a monorepo containing the services and shared infrastructure they need.

The current repository contains:

```text
Bot
Like/Dislike
Match
Scout
Shared
DB
Redis
```

The shared package contains functionality and types used across the services.

MongoDB is used as the persistent database, Redis is shared runtime infrastructure, and Prisma provides the data-access layer.

## Service Boundaries

The Discord bot is responsible for the user-facing interaction and Discord integration.

The matching logic lives in a separate Match service because matching is a distinct domain operation that can evolve independently.

Like/Dislike is currently also separated into its own service. In retrospect, this could comfortably live inside the bot. Since the existing implementation is stable and does not create an operational problem, I have not spent time refactoring it purely for architectural cleanliness.

Scout is a separate service that was planned from the beginning for discovery-related work.

It already participates in the current product flow: when a user starts discovery, Scout builds the set of candidate profiles and stores the resulting data in Redis. The bot then works with that runtime dataset instead of repeatedly querying MongoDB while the user moves through the cards.

This gives discovery a short-lived runtime layer while keeping MongoDB as the persistent source of profile data.

## Privacy by Design

Because the product is driven by Discord buttons, interactive components can carry application-defined identifiers.

I deliberately do not put Discord user IDs into these component identifiers.

Instead, buttons carry internal application IDs. These IDs have no useful meaning outside LoveLink's own services.

This is not treated as a security boundary or a secret. It is a privacy and data-minimization measure: even if someone inspects a component identifier, they cannot use it to directly identify the Discord account behind a dating profile.

The product deliberately keeps that connection internal.

A user's Discord identity is revealed only after a mutual match and explicit consent from both users.


## Deployment

The monorepo is built into a single Docker image.

The image contains the compiled JavaScript for all services. A service environment variable determines which service the container starts.

This keeps the build and deployment process consistent while allowing each service to run independently.

GitHub Actions builds and deploys the services when changes are pushed to `master`.

## Product Iteration

The product is already generating enough real usage to expose friction in the onboarding flow.

Some registered users stop after selecting their gender and never complete their profile.

Instead of immediately redesigning the whole onboarding system, I identified a smaller intervention: send those users a short message containing a GIF that demonstrates how to continue.

This is the next product iteration.

There is another group of users who completed their profiles and used discovery but then stopped returning.

Scout was already planned as a background discovery service, and the product now has a concrete reason to use it: it can check whether new profiles are available for inactive users and send a polite notification when there is something new to discover.

The notification will return the user to the product's home screen rather than forcing them directly into discovery, leaving them free to change settings or choose what to do next.

## Current State

LoveLink is a working MVP rather than a finished dating platform.

The complete product loop currently works:

```text
Install
  ↓
Registration
  ↓
Profile
  ↓
Discovery
  ↓
Like / Dislike
  ↓
Mutual Like
  ↓
Mutual Consent
  ↓
Discord Contact Exchange
```

The product currently has **200+ registered Discord accounts** and continues to receive new registrations.

The next iterations are driven by actual user behavior rather than a large speculative roadmap: improve onboarding completion, re-engage users who stopped using discovery, and eventually add city-based discovery.

LoveLink is primarily an example of building, operating, observing, and iterating on a real product inside the constraints of an existing platform.
