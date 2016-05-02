## Table of Contents

1. **[Introduction](#introduction)**
2. **[Core](#core)**
  * [Runtime](#runtime) - Maintain state and act as a multiplexer for events
  * IO - Implement a Monad for impure procedures
  * Engine - Define a structure for game data and the building blocks for manipulating it
  * Render - Visualize the game data
  * Sound - Playback audio clips and background music
3. **Emitters**
  * Interval - Emit events a regular frequency
  * Input - Emit events upon user input
  * Collision - Emit events when entities collide
4. **Utility**
  * Assets - Manage game assets, such as sprite sheets and sound effects
  * AJAX - Request data from an HTTP server
  * Path - Implement time based path functions
  * Timeline - Implement a schedule of time based events

## Introduction

This document seeks to highlight the features of the `mu-engine` package, from the top down.
It is not a "Getting Started", but rather a more in-depth exploration of the individual pieces
of the engine the problems they solve.

Foremost, 

## Core

### Runtime

```typescript
import { Runtime, IO, Engine, Interval } from "mu";

Runtime(new Engine(), (cb: (event: any) => Engine) => {
  Interval(60, cb);
});
```