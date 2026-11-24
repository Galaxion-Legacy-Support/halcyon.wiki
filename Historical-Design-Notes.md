# Historical Design Notes

> **These were InWorldz's plans, not ours.** They are summarised here for the record. None of them was finished, and none is on our [Roadmap](Roadmap).

Around 2016–2017 InWorldz planned to let people visit Halcyon worlds **in a web browser**, without installing a viewer. The original wiki held these design notes for it.

## A browser viewer (HTML5)

A first version was to show, at minimum:

- prims, with their shape, colour and texture changes, and static meshes, each placed, rotated and scaled;
- terrain, with at least its first texture;
- a first-person camera, and the sun fixed at mid-morning;
- clicking objects and sitting;
- sounds played as the server directs, converted to a format browsers play;
- simple particles, enough for coloured smoke.

Voice, day cycles, fog, a following camera, full particles and crossing between regions were left for later.

**Signing in** was to use tokens: the user server would issue the browser a sign-in token (valid for 48 hours), the browser would open a WebSocket to the Arbiter (below) and present it, and the Arbiter would check it and connect to the region with a token of its own.

Prims were to be turned into a 3D format a browser engine (Babylon.js) loads directly.

## The Arbiter

Rather than each region sending every message to every browser separately, a go-between, the **Arbiter**, was to sit between regions and browsers:

- The region would keep one stand-in client for each browser visitor, and tag each outgoing message with the visitors who need it.
- The Arbiter would gather messages into batches at a steady rate (about 30 a second), so one message needed by many visitors is sent once.
- It was to start with just enough to show a live scene: full object updates, object removals and movement updates.

## A compact prim format

For the browser, a prim was to be sent in a compact binary form (FlatBuffers) holding only what's needed to draw it: its id, position and rotation, shape, textures and the like, leaving out what only the server uses.

## The Transformation Gateway

A separate C# service (its repository was named `chrysalis`) to convert Halcyon's content into what a browser can use, on demand:

- **Shapes:** a prim, in the compact form above, turned into geometry laid out like Babylon.js's own file format, each face becoming part of the mesh with its own material.
- **Textures:** fetched from a cache or the asset server and returned as PNG where there's transparency, JPEG otherwise.
- It was to answer over plain HTTP, keep no state, and run as several copies if one became a bottleneck.
