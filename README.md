<a href="https://adicadi.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Aditya Chaudhary. Full-stack apps, AI agents, and the servers under them." src="./assets/hero-light.svg" width="100%" />
  </picture>
</a>

[Portfolio](https://adicadi.github.io) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/adicadi/) &nbsp;·&nbsp; [Email](mailto:adicadi158@gmail.com) &nbsp;·&nbsp; [X](https://twitter.com/_adicadi_/)

I'm Aditya, based between Cottbus and Berlin. I build web and mobile apps and AI agents, usually from the database through to the screen, and I look after the servers they run on.

### Work

**Belzir GmbH**, Berlin &nbsp;`05/2026 – 09/2026`<br>
Full-stack and GenAI intern, then working student

- Multi-tenant DMARC analytics SaaS on `FastAPI`, `PostgreSQL`, `React` and `Docker Compose`.
- A slow core API endpoint, fixed by paginating before the per-document work instead of after (fig. 1).
- Alert-triage agent on Claude. Local rules settle most alerts before the model sees them, and an analyst approves the result (fig. 2). With a 94% cache hit rate, it costs about $0.18 a day.
- On-prem data extraction from German HR documents. Nothing is stored, and 25 regression tests cover the parsing and redaction.
- Native time-clock kiosk app in `Flutter`, 120/120 tests passing.
- Nine Ubuntu VMs to keep running: `Keycloak` for SSO, `OpenXPKI` for certificates, `Zabbix` and `Grafana` for finding out what broke.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/latency-dark.svg" />
  <img alt="Bar chart: one API endpoint, 1,300 ms before and 75 ms after." src="./assets/latency-light.svg" width="390" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/triage-dark.svg" />
  <img alt="Flow: local rules settle 59–73% of alerts, the rest go to Claude and then an analyst." src="./assets/triage-light.svg" width="390" />
</picture>
</p>

**Pixlia Tech**, remote &nbsp;`03/2024 – 09/2024`<br>
Machine learning intern

- Model evaluation benchmarks in `Python`, `PyTorch` and `scikit-learn`, and the REST APIs that put LLMs into production.

### Stack

`Python` for most things, `TypeScript` for the web, `Dart` for mobile, `SQL` throughout.<br>
`Claude API` and `LangGraph` for agents, `Claude Code` day to day, `PyTorch` for research.<br>
`FastAPI` and `PostgreSQL` behind `React` or `Next.js`. `Flutter` when it has to be native.<br>
`Docker Compose` on plain `Linux`, `Keycloak` for login, `Zabbix` and `Grafana` for monitoring.

### Hackathons

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/adicadi/Hackathon-2026"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/cliniflow-still.webp"><img src="./assets/cliniflow.webp" alt="CliniFlow dashboard and analytics screens" width="100%"></picture></a><br>
<b>CliniFlow</b><br>
Hospital management with LLM workflows, from admission to discharge.<br>
<sub>1st place, Build with AI 2026 · <a href="https://github.com/adicadi/Hackathon-2026">Code</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://jammap-silk.vercel.app"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/jammap-still.webp"><img src="./assets/jammap.webp" alt="Jammap live map locating a jamming source" width="100%"></picture></a><br>
<b>Jammap</b><br>
A GNSS jamming map built from ordinary Android phones.<br>
<sub>EDTH Berlin 2026 · <a href="https://jammap-silk.vercel.app">Live</a> · <a href="https://github.com/adicadi/jammap">Code</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://atomline.vercel.app"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/atom-still.webp"><img src="./assets/atom.webp" alt="Atom going from 2D drawing to 3D part to factory line" width="100%"></picture></a><br>
<b>Atom</b><br>
Agents that take a factory order from spec to production.<br>
<sub>Accel AI Innovate Berlin '26 · <a href="https://atomline.vercel.app">Live</a> · <a href="https://github.com/adicadi/atom">Code</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/adicadi/Mooody"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/mooody-still.webp"><img src="./assets/mooody.webp" alt="Mooody app screens" width="100%"></picture></a><br>
<b>Mooody</b><br>
A mood-support app for Android.<br>
<sub>1st place, Hacking 4 Community · <a href="https://github.com/adicadi/Mooody">Code</a></sub>
</td>
</tr>
</table>

<sub>Most of these are pinned below.</sub>
