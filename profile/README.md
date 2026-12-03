# Open Canoe Timing

Open-source tools for canoe slalom races that work alongside Canoe123, the timing software used at races in Czechia. They take what the timing system knows and bring it to the people around the course: results boards for spectators and athletes, a penalty-check app for the people who check gate penalties, live results on the internet, and small utilities for organisers and timekeepers. Everything is MIT-licensed.

> **Status: a rebuild is in progress.** The on-site server has been rebuilt as the one place that interprets Canoe123 data, under a written contract, and the scoreboard and penalty-check app have been rewritten to show what it delivers; the live results follow next. The `main` branches are work in progress and not released yet. Venues use the tagged releases of the previous, race-proven line (tag `legacy-2026` in each repository) until the new line is released for the spring 2027 season. Progress: [c123-server milestones](https://github.com/OpenCanoeTiming/c123-server/milestones). Design and contract: [c123-server `docs/arch`](https://github.com/OpenCanoeTiming/c123-server/tree/main/docs/arch).

## How the projects fit together

```text
Canoe123 (timing software on the timing PC)
   │  live TCP feed + XML results file
   ▼
c123-server              venue laptop: the single source of truth for the clients
   ├──► c123-scoreboard      big screens and LED walls at the venue
   ├──► c123-penalty-check   tablets for checking and correcting gate penalties
   └──► c123-live-mini       public live results on the internet

timing-design-system     shared styles for the server's admin page, penalty-check and the XML tools
c123-xml-tools           standalone browser tools for Canoe123 XML files
```

| Project | What it is for |
|---------|----------------|
| [c123-server](https://github.com/OpenCanoeTiming/c123-server) | On-site server on the venue laptop: reads Canoe123, serves the clients, admin page for the timekeeper. Windows installer. |
| [c123-scoreboard](https://github.com/OpenCanoeTiming/c123-scoreboard) | Results board for big screens and LED walls (vertical and ledwall layouts, Raspberry Pi kiosk setup). |
| [c123-penalty-check](https://github.com/OpenCanoeTiming/c123-penalty-check) | Tablet app for checking gate penalties against the judges' sheets and correcting them. |
| [c123-live-mini](https://github.com/OpenCanoeTiming/c123-live-mini) | Public live results: a small cloud service and a mobile-first page for spectators. |
| [timing-design-system](https://github.com/OpenCanoeTiming/timing-design-system) | Shared CSS and React components of the operator tools. |
| [c123-xml-tools](https://github.com/OpenCanoeTiming/c123-xml-tools) | Browser tools for Canoe123 XML files: penalty-correction analysis, combined rankings, late entries. [Open the tools](https://opencanoetiming.github.io/c123-xml-tools/). |

Each repository's README says how to run it.

## Where this is going

The first goal is a release of the whole new line, live results included, for the spring 2027 season. After that, the tools follow what race days show. Kayak Cross support is a later goal and not part of the current rebuild.

## Technology

TypeScript and Node.js for the server; React with Vite for the scoreboard, the penalty-check app and the live page; Fastify and SQLite for the live results service; plain CSS with design tokens for the operator tools; single-file HTML pages for the XML tools.

## Contributing

Contributions are welcome; please read the [Contributing Guide](https://github.com/OpenCanoeTiming/.github/blob/main/CONTRIBUTING.md) first.

## Acknowledgments

This project would not exist without **[Canoe123](https://www.siwidata.com/)**, the professional timing system developed by **Siwidata**. Canoe123 is the backbone of canoe slalom timing at events worldwide, from local club races to World Championships.

We extend our gratitude to the Siwidata team for creating such a reliable and feature-rich timing solution, and for the protocol that makes these open-source extensions possible.

Canoe123 is a separate product and not part of OpenCanoeTiming; these tools work alongside it.
