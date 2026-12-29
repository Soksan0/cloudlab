# CloudLab

**[Play it in your browser](https://soksan0.github.io/cloudlab/)**

Most people learn cloud infrastructure from diagrams and definitions. It only clicks when you see a busy service slow down and have to decide what to fix with a limited budget. CloudLab is a small game that lets you practise exactly that.

![CloudLab workshop with the server, performance monitor, and CPU upgrade panel](docs/workshop.webp)

## The problem it tackles

When a website gets slow, the hard part is working out *why*. Is the processor maxed out? Is memory full? Is the network the limit? And is buying more capacity even worth the money? Students rarely get to make those calls before they're on the job.

## How you play

You start with one server and a trickle of visitors. Watch the monitor, spot what is holding the service back, and spend your earnings on the fix. As traffic grows you decide when to upgrade hardware, add more servers, or rent cloud and GPU capacity, while keeping the company out of debt.

Along the way you practise three things:

- **Finding the bottleneck.** Processor, memory, storage and network can each be the thing that limits you.
- **Weighing cost against capacity.** Load balancing and autoscaling help, but they cost money. The finance panel shows whether it pays off.
- **Handling incidents.** Traffic spikes happen. Use the dashboard to work out what broke and recover.

New players can start with the guided tutorial. Progress saves in your browser, and you can export a backup.

## Good to know

Prices, workloads and speeds are simplified so the game is playable. They are teaching numbers, not real cloud pricing, so please don't use them to size a real system.

## Background

I made CloudLab for my ICT 209 course at the American University of Phnom Penh. I designed the gameplay and interface and decided how the simulation should behave, and I used AI coding tools to help write the code.

## For developers

Built with React, TypeScript and Vite. Everything runs in the browser.

```bash
npm ci
npm run dev      # local game
npm test         # unit tests (Vitest)
npm run test:e2e # browser tests (Playwright)
```

| Folder | What's inside |
| --- | --- |
| `src/sim/` | The simulation: traffic, capacity, money, incidents, progression |
| `src/` | The game screens, tutorial and save controls |
| `e2e/` | Browser tests for gameplay, saves and layouts |
| `benchmarks/` | Scripts for balancing the in-game economy |

GitHub Actions runs the tests and publishes the game to GitHub Pages when `main` changes.
