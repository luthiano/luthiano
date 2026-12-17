<p align="right">
  <sub>🇺🇸 <b>English</b> · <a href="./README.pt-BR.md">🇧🇷 Português</a></sub>
</p>

<div align="center">
  <a href="https://luthiano.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Luthiano Vasconcelos — Privacy-First Open Source, Civic Tech & ESG, Endurance Telemetry" src="./assets/hero-light.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://luthiano.com"><img src="https://img.shields.io/badge/luthiano.com-009aab?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/luthiano"><img src="https://img.shields.io/badge/LinkedIn-123456?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.strava.com/athletes/luthiano"><img src="https://img.shields.io/badge/Strava-FC4C02?style=for-the-badge&logo=strava&logoColor=white" alt="Strava" /></a>
  <a href="https://www.instagram.com/luthiano"><img src="https://img.shields.io/badge/Instagram-43586e?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

---

### 🏃‍♂️ Consistency Beyond Commits — Live Workout Heatmap

> Auto-updated daily via **GitHub Actions** using [**`luthiano/workout-heatmap`**](https://github.com/luthiano/workout-heatmap) — a zero-dependency Web Component & static SVG generator that publishes **only daily anonymized totals** (zero GPS routes, zero heart rate, zero clock times, zero third-party backend).

<div align="center">
  <a href="https://github.com/luthiano/workout-heatmap">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/workout-heatmap-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/workout-heatmap-light.svg" />
      <img alt="Workout Consistency Heatmap powered by luthiano/workout-heatmap" src="./assets/workout-heatmap-light.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <sub>Want a workout consistency graph like this on your own GitHub Profile README or website? Check out <a href="https://github.com/luthiano/workout-heatmap"><b>workout-heatmap</b></a> (MIT · works with <code>fit2cal</code>, Strava GitHub Action, or local CSV).</sub>
</p>

---

### 🛠️ Open-Source Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🗺️ <a href="https://github.com/luthiano/free-fit-viewer">Free FIT Viewer</a></h4>
      <p>
        100% client-side analyzer for <code>.fit</code>, <code>.fit.gz</code>, <code>.tcx</code>, <code>.tcx.gz</code> &amp; <code>.gpx</code> workouts in the browser and Google Drive™.
        Zero server uploads, LGPD/GDPR/CPRA compliant, Share Card PNG generator, Ghost Overlay comparison &amp; GPX privacy anonymizer.
      </p>
      <p>
        <a href="https://luthiano.com/free-fit-viewer/"><img src="https://img.shields.io/badge/Live_App-009aab?style=flat-square" alt="Live App" /></a>
        <img src="https://img.shields.io/badge/Zero_Backend-123456?style=flat-square" alt="Zero Backend" />
        <img src="https://img.shields.io/badge/MIT-2ea043?style=flat-square" alt="MIT" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>🟩 <a href="https://github.com/luthiano/workout-heatmap">workout-heatmap</a></h4>
      <p>
        Zero-dependency GitHub-style workout consistency Web Component (<code>&lt;workout-heatmap&gt;</code>), iframe embed &amp; dark/light static SVG generator for personal websites, Notion, and GitHub Profile READMEs.
      </p>
      <p>
        <a href="https://luthiano.com/workout-heatmap/"><img src="https://img.shields.io/badge/Live_Demo-009aab?style=flat-square" alt="Live Demo" /></a>
        <img src="https://img.shields.io/badge/Web_Component-123456?style=flat-square" alt="Web Component" />
        <img src="https://img.shields.io/badge/MIT-2ea043?style=flat-square" alt="MIT" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📅 <a href="https://github.com/luthiano/fit2cal">fit2cal</a></h4>
      <p>
        Self-hosted Google Apps Script that syncs <code>.fit</code> files from Google Drive (plus optional Strava archives) into Google Calendar events with emoji titles, privacy-friendly area geocoding, native attachments &amp; anonymous Gist export.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Google_Apps_Script-123456?style=flat-square" alt="Apps Script" />
        <img src="https://img.shields.io/badge/Self_Hosted-009aab?style=flat-square" alt="Self Hosted" />
        <img src="https://img.shields.io/badge/MIT-2ea043?style=flat-square" alt="MIT" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>⚖️ <a href="https://github.com/luthiano/tre-ce-legislacao-compilada-linker">TRE-CE Legislação Compilada Linker</a></h4>
      <p>
        Open-source Chrome &amp; Edge (Manifest V3) extension querying public open-data legislation APIs to quickly search and insert official norm links directly into web editors.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Chrome_%26_Edge_MV3-123456?style=flat-square" alt="Chrome & Edge" />
        <img src="https://img.shields.io/badge/Open_Data-009aab?style=flat-square" alt="Open Data" />
        <img src="https://img.shields.io/badge/MIT-2ea043?style=flat-square" alt="MIT" />
      </p>
    </td>
  </tr>
</table>

---

### 🔄 How My Privacy-First Sports Telemetry Stack Connects

```mermaid
flowchart LR
  W["Smartwatch (.fit)"] --> D["Google Drive (private)"]
  D --> V["Free FIT Viewer (100% client-side)"]
  D --> C["fit2cal (Apps Script)"]
  C --> Cal["Google Calendar (private)"]
  C -->|"Daily anonymized totals only"| G["Public Gist (workouts.json)"]
  G --> Site["luthiano.com (Web Component)"]
  G -->|"GitHub Action"| Prof["GitHub Profile README (Light/Dark SVG)"]
```

---

### 🧭 Guiding Principles

- **01 · Open & Auditable:** MIT-licensed tools with zero opaque binaries or hidden trackers.
- **02 · Local-First & Private:** Client-side or self-hosted architectures by default — sensitive health telemetry and GPS routes stay on the user's device.
- **03 · Accessible & Sustainable:** Clean contrast, keyboard navigation, lightweight static assets, and a civic-tech & ESG mindset.

---

<p align="center">
  <sub>
    Public servant in Brazil working at the intersection of technology, accessibility, sustainability (ESG), governance &amp; compliance.<br/>
    All repositories here are independent personal open-source projects, with no institutional affiliation with TRE-CE or any listed manufacturer.
  </sub>
</p>
