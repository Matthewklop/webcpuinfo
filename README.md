# webcpuinfo

A tiny, honest, in-browser page that shows **your** machine's info — no install,
no server, no tracking, nothing uploaded.

Detects from standard browser APIs:
- Logical CPU cores (`navigator.hardwareConcurrency`)
- Device RAM (`navigator.deviceMemory`) & JS heap limit
- GPU adapter (WebGPU, where available)
- Architecture/bitness (UA high-entropy hints, where available)
- Browser, OS, platform
- An honest JS integer-mix benchmark (ops/sec)

## Why not the CPU model string?
A browser can report cores/memory/GPU, but **not the raw CPU model** — that
needs OS- or native-level access, which a static web page cannot do portably.

## Run it
This is a static site. Open `index.html`, or let GitHub Pages host it.
