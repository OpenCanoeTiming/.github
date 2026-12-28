# Open Canoe Timing

Open-source tools for canoe slalom races that work alongside Canoe123, the timing software used at races in Czechia. They take what the timing system knows and bring it to the people around the course: results boards for spectators and athletes, a penalty-check app for the people who check gate penalties, live results on the internet, and small utilities for organisers and timekeepers. Everything is MIT-licensed.

## Versions

The current line is built around one written contract, with the server as the only place that interprets Canoe123 data. These versions work together:

| Project | Current line | Legacy releases |
|---------|--------------|-----------------|
| [c123-server](https://github.com/OpenCanoeTiming/c123-server) | 2.x | up to [v0.12.2](https://github.com/OpenCanoeTiming/c123-server/releases/tag/v0.12.2) |
| [c123-scoreboard](https://github.com/OpenCanoeTiming/c123-scoreboard) | 4.x | up to [v3.5.4](https://github.com/OpenCanoeTiming/c123-scoreboard/releases/tag/v3.5.4) |
| [c123-penalty-check](https://github.com/OpenCanoeTiming/c123-penalty-check) | 2.x | up to [v1.6.0](https://github.com/OpenCanoeTiming/c123-penalty-check/releases/tag/v1.6.0) |
| [c123-live-mini](https://github.com/OpenCanoeTiming/c123-live-mini) | 1.x | up to [v0.13.0](https://github.com/OpenCanoeTiming/c123-live-mini/releases/tag/v0.13.0) |

Do not mix the two lines. The legacy releases work together with each other; they are the release tags linked above, and fixes to them go to the branch `legacy/2026` of each repository. The design and the contract of the current line are in [c123-server `docs/arch`](https://github.com/OpenCanoeTiming/c123-server/tree/main/docs/arch).

The scoreboard and the penalty-check app are static web pages. Each release of the current line carries a zip of the files to serve from any static web server on the venue network; the server's installer does not include them.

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

The tools follow what race days show. Kayak Cross support is a later goal.

## Technology

TypeScript and Node.js for the server; React with Vite for the scoreboard, the penalty-check app and the live page; Fastify and SQLite for the live results service; plain CSS with design tokens for the operator tools; single-file HTML pages for the XML tools.

## Contributing

Contributions are welcome; please read the [Contributing Guide](https://github.com/OpenCanoeTiming/.github/blob/main/CONTRIBUTING.md) first.

## Acknowledgments

This project would not exist without **[Canoe123](https://www.siwidata.com/)**, the professional timing system developed by **Siwidata**. Canoe123 is the backbone of canoe slalom timing at events worldwide, from local club races to World Championships.

We extend our gratitude to the Siwidata team for creating such a reliable and feature-rich timing solution, and for the protocol that makes these open-source extensions possible.

Canoe123 is a separate product and not part of OpenCanoeTiming; these tools work alongside it.
