<p align="right">
  <sub><a href="https://github.com/luthiano">English</a> · <b>Português</b></sub>
</p>

<div align="center">
  <a href="https://luthiano.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-pt-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-pt-light.svg" />
      <img alt="Luthiano Vasconcelos — Código Aberto com Privacidade, Tecnologia Cívica e ESG, Telemetria Esportiva" src="./assets/hero-pt-light.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://luthiano.com"><img src="https://img.shields.io/badge/luthiano.com-009aab?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Site pessoal" /></a>
  <a href="https://www.strava.com/athletes/luthiano"><img src="https://img.shields.io/badge/Strava-FC4C02?style=for-the-badge&logo=strava&logoColor=white" alt="Strava" /></a>
  <a href="https://www.instagram.com/luthiano"><img src="https://img.shields.io/badge/Instagram-43586e?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

---

### 🏃‍♂️ Consistência Além dos Commits — Mapa de Treinos ao Vivo

> Atualizado diariamente via **GitHub Actions** usando [**`luthiano/workout-heatmap`**](https://github.com/luthiano/workout-heatmap) — um Web Component sem dependências e gerador de SVG estático que publica **apenas totais diários anonimizados** (sem rotas de GPS, sem frequência cardíaca, sem horários exatos e sem servidor de terceiros).

<div align="center">
  <a href="https://github.com/luthiano/workout-heatmap">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/workout-heatmap-pt-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/workout-heatmap-pt-light.svg" />
      <img alt="Mapa de Consistência de Treinos gerado por luthiano/workout-heatmap" src="./assets/workout-heatmap-pt-light.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <sub>Quer um mapa de consistência de treinos como este no seu perfil do GitHub ou site pessoal? Use a GitHub Action <a href="https://github.com/marketplace/actions/workout-heatmap"><b>Workout Heatmap</b></a>.</sub>
</p>

---

### 🛠️ Projetos de Código Aberto

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📈 <a href="https://github.com/luthiano/free-fit-viewer">Free FIT Viewer</a></h4>
      <p>
        Visualizador 100% local no navegador e Google Drive™ para arquivos <code>.fit</code>, <code>.tcx</code> e <code>.gpx</code>.
        Zero envio para servidores, aderente à LGPD/GDPR/CPRA, gerador de cartão PNG para compartilhar, comparação lado a lado e anonimizador de GPX.
      </p>
      <p>
        <a href="https://luthiano.com/free-fit-viewer/"><img src="https://img.shields.io/badge/Abrir_App-009aab?style=flat-square" alt="Abrir App" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>🔥 <a href="https://github.com/luthiano/workout-heatmap">Workout Heatmap</a></h4>
      <p>
        Web Component estilo GitHub sem dependências (<code>&lt;workout-heatmap&gt;</code>), incorporação via iframe e gerador de SVG estático claro/escuro para sites pessoais, Notion e perfis do GitHub.
      </p>
      <p>
        <a href="https://github.com/marketplace/actions/workout-heatmap"><img src="https://img.shields.io/github/v/release/luthiano/workout-heatmap?style=flat-square&label=GitHub%20Marketplace&logo=githubactions&logoColor=white&color=2088FF" alt="GitHub Marketplace" /></a>
        <a href="https://luthiano.com/workout-heatmap/"><img src="https://img.shields.io/badge/Demo_ao_Vivo-009aab?style=flat-square" alt="Demo ao Vivo" /></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📅 <a href="https://github.com/luthiano/fit2cal">fit2cal</a></h4>
      <p>
        Google Apps Script auto-hospedado que sincroniza arquivos <code>.fit</code> do Google Drive (e arquivos do Strava) em eventos no Google Agenda com emojis, geocodificação amigável à privacidade, anexos nativos e exportação anônima para Gist.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>⚖️ <a href="https://github.com/luthiano/tre-ce-legislacao-compilada-linker">Legislação Compilada do TRE-CE Linker</a></h4>
      <p>
        Extensão de código aberto para Chrome e Edge (Manifest V3) que consulta APIs públicas de dados abertos legislativos para buscar e inserir links oficiais de normas diretamente em editores web.
      </p>
    </td>
  </tr>
</table>

---

### 🔄 Como Minha Arquitetura de Telemetria Esportiva se Conecta

```mermaid
flowchart LR
  W["Relógio Esportivo (.fit)"] --> D["Google Drive (privado)"]
  D --> V["Free FIT Viewer (100% no navegador)"]
  D --> C["fit2cal (Apps Script)"]
  C --> Cal["Google Agenda (privado)"]
  C -->|"Apenas totais diários anonimizados"| G["Gist Público (workouts.json)"]
  G --> Site["Web Component"]
  G -->|"GitHub Action"| Prof["Perfil no GitHub (SVG Claro/Escuro)"]
```

---

<p align="center">
  <sub>
   Todos os repositórios aqui são projetos pessoais independentes de código aberto.
  </sub>
</p>
