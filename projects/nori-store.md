# Nori Store

Nori Store is a small, dependency-free state management library for JavaScript and TypeScript.

It started as a simple idea I picked up while working on the Nur.kz project. I liked the idea of having a small, explicit state abstraction instead of bringing a larger state-management solution into every small project, so I decided to build my own version.

This was never intended to compete with established libraries. It was a small engineering project: build something simple, package it properly, publish it, and actually use it.

## Core Model

The store is a class whose state is an object.

Only the first level of that object is observed. Each top-level property can have its own subscribers, represented by callback functions. When a relevant value changes, the corresponding subscribers are called.

The deliberately limited model is the main design decision.

I did not want to build deep reactivity. If the library started recursively tracking nested objects and trying to solve the same problems as MobX, it would stop being the small abstraction I wanted.

The result is a simple runtime store that works well for things like configuration, UI state, and temporary application data.

## React Integration

The core store is framework-independent. React support is provided through a small hook integration rather than being built into the store itself.

That means the same state abstraction can be used outside React, while React applications get a familiar way to subscribe to it.

One practical use case is modal state: a store can hold whether a modal is open, which component it should display, and its runtime properties.

I also use Nori Store in Sky Harbor itself, so the library became a real dependency of another project rather than remaining only an isolated experiment.

## Persistence

I added optional `localStorage` persistence because I did not want projects using the store to implement the same persistence layer themselves.

The core store does not require browser globals such as `window` or `document`. The browser-environment requirement only appears when persistence is enabled.

This keeps the basic store usable in environments where persistence is irrelevant, while giving browser applications a built-in persistence option when they need it.

## Package

Nori Store is published as an NPM package and written in TypeScript.

It has no runtime dependencies, its own documentation, and normal package versioning.

The package is intentionally small. Its purpose is not to provide every feature available in a mature state-management ecosystem, but to provide a tiny abstraction that is easy to understand and drop into a project.

## A Few Extra Experiments

The package also contains middleware and asynchronous update APIs.

These were not features I needed for my own projects. I added them mostly as small experiments in how the abstraction could be extended.

The asynchronous API is essentially a wrapper around the normal update mechanism, while middleware provides an additional interception point for state changes.

I rarely use either feature myself, and neither is part of the core reason the library exists.

## Why It Exists

There are already better-established state-management libraries for large applications.

Nori Store exists because I wanted to make a small one myself.

The useful part of the project was defining a deliberately narrow abstraction, implementing it, publishing it as a reusable package, documenting it, and then using it in a real project.

It remains a small tool rather than a grand framework.

That is exactly what I wanted it to be.
