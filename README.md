# CloudLab

[**Play CloudLab on GitHub Pages**](https://soksan0.github.io/cloudlab/)

CloudLab is a browser game about keeping a growing online service running. Start with one server, read the performance monitor, and spend your earnings on the resource that is holding you back. As traffic grows, decide when to upgrade hardware, add servers, or rent cloud and GPU capacity.

![CloudLab workshop with the server, performance monitor, and CPU upgrade panel](docs/workshop.webp)

## What you’ll learn

- **Find bottlenecks.** Compare incoming traffic with the requests your service can handle. CPU, memory, storage, and network capacity can each limit throughput.
- **Make trade-offs.** Load balancing spreads requests, while autoscaling adds rental capacity and operating costs. The finance panel shows whether the extra capacity pays for itself.
- **Respond to incidents.** Use the live dashboard to diagnose traffic spikes and recover while keeping the company solvent.

Choose the guided tutorial for your first session. Progress is saved in your browser, and the Save menu can export a backup. Prices, workloads, and service rates are simplified for gameplay.

## Inside the project

CloudLab was built for ICT 209 with React, TypeScript, and Vite. The game runs entirely in the browser.

**My role:** I designed the interface and gameplay, and built and revised features with AI coding agents. The simulation rules are simplified teaching models, not real cloud pricing, so please don't use the numbers to size a real system.

| Path | What to look for |
| --- | --- |
| [`src/App.tsx`](src/App.tsx) | Connects the workshop, performance dashboard, tutorial, and save controls. |
| [`src/sim/`](src/sim/) | Models workloads, infrastructure capacity, finances, incidents, and progression. |
| [`e2e/`](e2e/) | Playwright scenarios for gameplay, saves, and desktop layouts across browsers. |
| [`benchmarks/`](benchmarks/) | Scripts for comparing economy configurations and recording automated play sessions. |

GitHub Actions runs the Vitest suite and builds the site before deploying to Pages.
