# Pham Anh Tuan

I build native Windows tools in Rust and full-stack TypeScript applications focused on reliability and inspection.

## Native Windows tools

### [Marey](https://github.com/tuanpham21/marey) · UI motion · Rust, Win32, Direct2D

Did the animation skip a frame, or did the recording miss it?
Marey lays out captured frames and marks timing gaps separately from repeated frames.

Try `F4`, then `3`. Step through the simulated hold with `→` to see when a one-tick flash survives a 30 fps recording.

### [Milne](https://github.com/tuanpham21/milne) · System activity · Rust, Win32, Direct2D

Press `Ctrl+Alt+Shift+L` when the machine hitches.
Milne keeps the previous 30 seconds in memory so you can compare CPU use and handle counts before the mark.

Try specimen `3`. A 100 ms pulse can fall between samples, so Milne reports the result as inconclusive.

### [ModForge](https://github.com/tuanpham21/mod-forge) · Game mod manager · Rust, WebView2, Node.js

A local-first Windows 11 mod manager with a Rust/WebView2 shell and a zero-dependency Node.js backend bound strictly to `127.0.0.1`.
Guards 10-DLL slot collisions and supports byte-verified one-click rollback.

## Web systems and browser tools

### [Seat Reservation Platform](https://github.com/tuanpham21/seat-reservation-platform) · TypeScript, Next.js, PostgreSQL

Two users can ask for the same seat. Only one can hold it at a time.
Try the hold flow locally without Stripe credentials. Payment confirmation requires a verified test webhook, not a browser redirect.

### [Wishlist Dock](https://github.com/tuanpham21/Wishlist-Dock) · React

Move cards between stacks, then search the collection or swipe through it in the [live demo](https://wishlist-dock.vercel.app).

### [PDF Playground](https://github.com/tuanpham21/pdf-playground) · tldraw

Open a PDF, draw two overlapping shapes and pin them together. Move one and the other follows. Export a crop as PNG or save the annotated PDF.
