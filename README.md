# Pham Anh Tuan

**Agentic Systems / AI Platform & Native Systems Engineer** — I focus on verifiable agent workflows, durable state that stays consistent under concurrent writes, and lightweight native Windows tools.

## Agent Evaluation & Durable Backend Systems

### [durable-agent-bench](https://github.com/tuanpham21/durable-agent-bench) · Python

Run `python -m durable_agent_bench --json` for synthetic benchmarks of context compaction, claim verification, and code growth across edits.
The compaction test counts requirement IDs retained in a summary versus a checkpoint, not tasks completed by production agents.

### [seat-reservation-platform](https://github.com/tuanpham21/seat-reservation-platform) · TypeScript, PostgreSQL

Run the PostgreSQL integration tests to see how partial unique indexes enforce one active hold per seat and per user.
Local checkout uses Stripe test mode: confirming a reservation requires a verified, idempotent webhook, not a browser redirect.

## Native Windows Systems (Rust)

### [Marey](https://github.com/tuanpham21/marey)

The cadence ruler distinguishes timing gaps from repeated frames.
Press `F4`, then `3`, and step through the simulated hold with `→` to see when a one-tick flash survives a 30 fps recording.

### [Milne](https://github.com/tuanpham21/milne)

Press `Ctrl+Alt+Shift+L` at a stutter to inspect the previous 30 seconds of CPU use and handle counts.
Specimen `3` shows why a 100 ms pulse between samples yields an inconclusive result.

### [ModForge](https://github.com/tuanpham21/mod-forge) · Rust, WebView2, Node.js

This local-first game mod manager checks for DLL slot conflicts and verifies rollbacks byte for byte.
Its optional language model adapter is off by default.

## Browser & UI Tools

- [Wishlist Dock](https://github.com/tuanpham21/Wishlist-Dock) — Try the React widget in the [live demo](https://wishlist-dock.vercel.app): search stacks, move cards, or swipe through the collection.
- [PDF Playground](https://github.com/tuanpham21/pdf-playground) — Annotate PDFs on a tldraw canvas, pin shapes together, and export a PNG crop or an annotated PDF.
