# Pham Anh Tuan

I build tools for inspecting Windows performance and testing how software behaves when work is interrupted.

## Native Windows instruments

Both run on Windows 11 x64 and use Rust, Win32 and Direct2D.

### [Marey](https://github.com/tuanpham21/marey) · UI motion

Did the animation skip a frame, or did the recording miss it?
Marey lays out captured frames and marks timing gaps separately from repeated frames.

Try `F4`, then `3`. Step through the simulated hold with `→` to see when a one-tick flash survives a 30 fps recording.

### [Milne](https://github.com/tuanpham21/milne) · System activity

Press `Ctrl+Alt+Shift+L` when the machine hitches.
Milne keeps the previous 30 seconds in memory so you can compare CPU use and handle counts before the mark.

Try specimen `3`. A 100 ms pulse can fall between samples, so Milne reports the result as inconclusive.

## Agent evaluation and web systems

### [Durable Agent Bench](https://github.com/tuanpham21/durable-agent-bench) · Python

Which requirements survive a context reset? Which completion claims have evidence?
Run `python -m durable_agent_bench --json` for a deterministic report. The examples use controlled cases, not live model scores.

### [Seat Reservation Platform](https://github.com/tuanpham21/seat-reservation-platform) · TypeScript, Next.js, PostgreSQL

Two users can ask for the same seat. Only one can hold it at a time.
Try the hold flow locally without Stripe credentials. Payment confirmation requires a verified test webhook, not a browser redirect.

## Browser tools

### [Wishlist Dock](https://github.com/tuanpham21/Wishlist-Dock) · React

Move cards between stacks, then search the collection or swipe through it in the [live demo](https://wishlist-dock.vercel.app).

### [PDF Playground](https://github.com/tuanpham21/pdf-playground) · tldraw

Open a PDF, draw two overlapping shapes and pin them together. Move one and the other follows. Export a crop as PNG or save the annotated PDF.
