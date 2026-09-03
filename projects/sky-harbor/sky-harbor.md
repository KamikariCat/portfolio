# Sky Harbor

Sky Harbor is a multiplayer space-strategy prototype built around a different approach to navigation and the world model behind it.

The project started from a familiar OGame-like genre, but I wanted the game to have its own identity rather than reproduce the same linear galaxy structure. That led to a change in one of the game's fundamental assumptions: instead of arranging systems along a line, I represented them on a two-dimensional grid.

From there, several other systems followed naturally.

## A Solo Product Project

Sky Harbor was not only a backend experiment. It was a solo project spanning game design, world-building, UI/UX, visual direction, and engineering.

I designed the game and its interface in Figma, defined the visual direction and colour palette, selected the iconography, and created the game's lore. The visual assets were generated with AI where appropriate, while the overall composition and product direction were my own.

The project was developed with the intention of eventually becoming a complete product. The prototype therefore covered more than the backend architecture: there was already a designed interface and a coherent game world around the systems being implemented.

## A Different World Model

The galaxy is represented as a two-dimensional grid. A location is identified by three values:

```text
Galaxy
 └── System (x, y)
      └── Planet (position from star)
```

The first two values represent the horizontal and vertical coordinates of a system. The third identifies the planet's position relative to its star.

The world is generated from deterministic rules rather than by storing every possible location in the database. The game instance defines parameters such as map dimensions, spacing, gaps from the edges, and valid placement ranges. When a planet is created, the server finds an available position according to those rules.

Empty cells therefore do not need to exist as database records.

The map can be expanded without invalidating existing coordinates. Increasing the X or Y dimensions adds available space for future players; reducing them could put existing planets outside the valid world and is therefore not allowed.

There are twelve planets per system. That number is a game-design choice inspired by Battlestar Galactica rather than a technical requirement.

The project also has its own written lore. It is separate from the technical architecture, but it provides the setting and direction for the game.

## Navigation

Once systems became points on a 2D grid, distance was no longer just the difference between two sequential system numbers.

A flight has three components:

```text
Planet A
   ↓
edge of system A
   ↓
distance between systems
   ↓
edge of system B
   ↓
Planet B
```

The distance between systems is calculated from their Cartesian coordinates. I also added the time required to travel from a planet to the edge of its system and from the destination system's edge to the target planet.

This makes the position of a planet inside its system part of the travel calculation.

The route itself is calculated separately. A grid-traversal algorithm determines which systems the line between the origin and destination intersects. Those systems become the actual route of the fleet.

## Why the Route Matters

The important consequence of the 2D model is that the route is not just a number.

If a fleet travels through:

```text
System 1 → System 2 → System 3 → System 4
```

then those systems become part of the flight's runtime state.

The fleet moves through the route at a defined speed rather than instantly appearing at its destination. While it is inside a system, another fleet can potentially enter or leave the same system.

That turned the route itself into a foundation for gameplay.

It made questions such as interception possible without introducing a completely separate world model.

## Flight Prototype

The flight system is the most developed part of the gameplay prototype.

The implemented flow is:

1. create a flight from A to B;
2. calculate its route;
3. schedule movement through the route;
4. return the fleet to its origin;
5. notify the client about the relevant events.

The client can currently launch a fleet, observe its progress, and receive a notification when it arrives.

There is also a working prototype of a narrative interaction flow. The player can interact with a character through a dialogue interface, make a choice, and then select a fleet and mission. The final connection between that interaction and actual mission execution was not implemented yet, but the player-facing flow itself was functional.

The larger mission system was designed around the same foundation, but most mission types are not implemented yet.

## Missions as a Generic Mechanic

One of the planned mechanics is `Hold`.

A fleet can hold around a planet or within a system. A system hold can also have different aggression levels.

This creates the possibility of interception without requiring a special architectural concept called “piracy”. A fleet can simply be present in a system with a particular behaviour, and another fleet crossing the same system can trigger the relevant game logic.

The same approach was used when thinking about other mechanics: prefer general systems whose combinations produce gameplay instead of creating a separate implementation for every named mechanic.

## Observation

The 2D world also made spatial observation meaningful.

Observatories were designed to reveal only a limited area around them. Increasing observation range expands the visible part of the map, creating a fog-of-war-like mechanic.

This is another example of a mechanic that follows from the spatial model rather than requiring a completely separate representation of the world.

## Runtime Scheduling

Flights contain time-based events. A naive implementation could create an independent timer for every active flight, but that does not scale well when the number of simultaneous flights grows.

The prototype instead uses a binary min-heap to keep scheduled events ordered by execution time.

Conceptually:

```text
earliest event
      ↓
   execute
      ↓
take next event
      ↓
   execute
```

The scheduler only needs to care about the next event that is due rather than continuously scanning every active flight.

This mechanism is already part of the working flight prototype.

## State and Recovery

Active flight processing uses runtime state for fast operation, but important flight information is also persisted.

When a fleet starts a flight, the relevant state is recorded in the database. If the runtime service goes down before the operation completes, the server can inspect active flight records during recovery and restore the affected ships and resources.

This prevents a runtime failure from turning into permanent loss of a player's fleet.

I initially considered using Redis for this state, but the final approach was to keep the recovery information in the regular database.

## Resources and Construction

Resource production uses the same general principle as flight scheduling: the server does not need one active timer per planet.

Instead, the state can be represented using values such as:

```text
last update time
current resources
production rate
modifiers
```

The current resource amount can then be calculated from elapsed time.

The client can visually update the resource count every second, but the authoritative calculation remains on the server.

Ship construction follows the same model. A production queue can represent when the next ship will be completed instead of maintaining a timer that increments the state every second.

These are established strategy-game mechanics rather than original ideas. There was no reason to reinvent them.

## Services

The prototype is split into three service repositories.

### API

The API is the main backend used by the client.

At the current stage it contains both API responsibilities and game logic. As the game logic became more complex, it became clear that these responsibilities should eventually be separated.

### SocketHub

SocketHub is a WebSocket service responsible for real-time client notifications.

The working prototype uses it for events such as fleet arrival. There is also an early attack-notification prototype, but the actual combat mechanic behind it is not implemented.

### FlightHub

FlightHub was designed to own active flight processing.

The repository exists, but the complete service is not implemented yet. The working flight prototype contains the scheduling and movement concepts that were intended to become part of it.

## Typed Service Communication

The services communicate through RabbitMQ.

As the number of service-to-service interactions grew, I created a separate shared NPM package for transport definitions.

Instead of manually duplicating message names and payload structures across repositories, the shared package defines:

- message names;
- payload types;
- sender/receiver relationships;
- communication paths.

A service can use a predefined transport definition to send or receive a message and get the corresponding TypeScript types automatically.

The package is versioned normally and installed by the individual services. During development, services were kept on the current version because transport changes generally needed to be synchronized across them.

This became a single source of truth for service communication contracts.

## Architecture That Emerged From the Project

The original API gradually accumulated more game logic than it should have.

Eventually, other services needed to ask questions that belonged to the game's rules rather than to the API itself. For example, systems responsible for flights or other gameplay processes could need to know the current state of a planet, the result of a game calculation, or whether an operation was valid.

Routing those requests through the API would effectively make the API a proxy for the game rules.

That led to the design of a separate **Game Core**:

```text
Client
  ↓
API
  ↓
Game Core
```

Game Core would become the source of truth for game calculations and rules, while the API would remain responsible for client communication.

The separation was designed but not completed in the prototype.

## Configuration and Game Instances

The game was designed around isolated game instances.

An instance represents an independent game world with its own configuration and database. Parameters such as map dimensions and other world-generation settings belong to that instance.

The planned architecture also included a signalling server responsible for discovering available instances. A client could contact the signalling server, receive the list of available game worlds, and then communicate directly with the selected game server.

This would allow different instances to use different configurations or be deployed in different regions without requiring a single game server to host every world.

Configuration was also considered in terms of how safely it could change.

World-defining parameters such as map dimensions and placement rules were treated as sensitive. Some values could be changed freely, while others could only be expanded in a backward-compatible direction.

## Retrospective

If I returned to the project today, I would make several architectural changes.

### Extract Game Core

Game Core would be separated from the API so that services could depend directly on game rules instead of reaching them through an API layer.

### Simplify the Backend

The services originally used NestJS largely because its microservice features made the initial architecture convenient.

With the project experience I have now, I would use a simpler implementation. The game's logic is sufficiently specific that NestJS introduced more abstraction than I needed.

### Replace RabbitMQ

RabbitMQ is used primarily as a messaging layer. If I redesigned the communication infrastructure today, I would likely use NATS instead because the project's requirement is primarily lightweight service-to-service messaging.

These are retrospective improvements rather than claims that the original implementation was unusable.

## Current State

The working prototype demonstrates:

- a deterministic two-dimensional world model;
- coordinate-based navigation;
- distance and route calculation;
- fleet movement between systems;
- round-trip missions;
- runtime scheduling with a binary min-heap;
- WebSocket notifications;
- persistent recovery information for active flights;
- elapsed-time-based resource calculations;
- elapsed-time-based construction;
- typed service transport;
- API and SocketHub services.

Combat and the broader mission system remain designed rather than implemented. The complete FlightHub service and Game Core separation also remain unfinished.

## What I Took From the Project

The most interesting part of Sky Harbor was not any individual technology.

It was the way one fundamental design decision propagated through the rest of the system.

Changing the galaxy from a linear list into a 2D world changed how distance was calculated. That changed how routes were represented. Routes made intermediate systems meaningful. Intermediate systems made interception and observation possible. Time-based movement required event scheduling. Growing game logic exposed the need for a dedicated Game Core. Growing service communication led to a shared typed transport layer.

That progression was the main engineering lesson of the project: **good foundational models can remove the need for many special-case mechanics later.**
