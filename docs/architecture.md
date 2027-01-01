# Architecture

Update this as the system takes shape.

## Overview

A single Next.js and TypeScript app that holds both the interface and the server code.

## Components

None built yet. The app will need:

- Free Wikimedia sources for attractions, and Google Maps for the map, travel times,
  restaurants and missing details (see `docs/decisions/0002-map-and-picture-service.md`)
- A Neon Postgres database (see `docs/decisions/0003-database.md`)
- AI features, called from server code so API keys stay private. The model is a setting,
  and each provider sits behind its own adapter (see `docs/decisions/0004-ai-provider.md`)

For each component, note its responsibility, its location and what it depends on.
