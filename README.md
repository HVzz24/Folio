<div align="center">

<img src="docs/images/folio-banner.svg" alt="Folio — a private, thoughtful resume studio" width="100%">

<h1>Folio</h1>

<p><strong>A quieter, clearer way to build a CV that feels like you.</strong></p>
<p>Write, refine, and preview your resume in real time — right in your browser.</p>

<p>
  <a href="https://hvzz24.github.io/Folio/"><strong>Open Folio ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Explore the studio</a>
  &nbsp;·&nbsp;
  <a href="#get-started">Run it locally</a>
</p>

<p>
  <img src="https://img.shields.io/github/actions/workflow/status/HVzz24/Folio/deploy-pages.yml?branch=main&label=GitHub%20Pages&logo=github" alt="GitHub Pages deployment">
  <img src="https://img.shields.io/badge/React-18-149eca?logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/data-local%20by%20default-365a42" alt="Data stays in your browser">
</p>

</div>

---

<div align="center">

**Your story deserves a better editor.**

Folio brings focused writing, a live resume preview, and practical layout controls together — without an account or a backend.

</div>

## Screenshots

Take a look around the studio, then [open the live editor](https://hvzz24.github.io/Folio/) to try it yourself. These static, illustrative interface mockups are stored in the repository and load directly on GitHub; sample names and the example analysis score are fictional.

<p align="center">
  <img src="docs/images/folio-editor.svg" alt="Illustrative Folio editor view showing editing tools and a live resume preview" width="100%">
</p>

<p align="center">
  <img src="docs/images/folio-analysis.svg" alt="Illustrative Folio ATS analysis view showing an in-browser job description comparison" width="100%">
</p>

## Made for the work that matters

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>✍️ Write your way</h3>
      Edit your profile, experience, education, projects, skills, and custom sections. Reorder, hide, or rename sections, and add tailored details to entries.
    </td>
    <td width="50%" valign="top">
      <h3>👀 See every change</h3>
      Edit alongside a live preview. Choose A4 or Letter, single- or two-column layouts, and tune typography, spacing, margins, and accent color.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 Export a clean PDF</h3>
      Use your browser’s print dialog to save a selectable-text PDF. Preview the page first and choose the scale and print options that work for you.
    </td>
    <td width="50%" valign="top">
      <h3>🔎 Check a role match</h3>
      Compare your CV with a job description for keyword, skills, experience, and formatting signals — with suggestions to help guide your edits.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📋 Bring your own content</h3>
      Paste a Markdown CV to review detected sections before importing, or import and export a validated JSON backup.
    </td>
    <td width="50%" valign="top">
      <h3>🔒 Keep it yours</h3>
      Your CV is saved in this browser’s local storage. Editing, Markdown parsing, and job-match analysis run locally — no account or app backend.
    </td>
  </tr>
</table>

> **A note on ATS scores:** Folio’s score is a transparent, rule-based estimate to help you review a CV against a job description. It is not an employer’s ATS result, a hiring prediction, or a guarantee of compatibility.

## Under the hood

Folio is a client-side app. Resume changes flow through a typed store, are persisted in the browser, and feed the live document preview. Import and analysis tools operate on that local data; PDF output is produced by the browser’s print engine.

```mermaid
flowchart LR
    Person([You]) --> UI[React editor]
    UI <--> Store[Zustand resume store]
    Store --> Local[(Browser localStorage)]
    Store --> Preview[Live resume preview]
    UI --> Import[Markdown / JSON import]
    Import --> Validate[Parse and validate]
    Validate --> Store
    Store --> ATS[Rule-based job-match analysis]
    Preview --> Print[Browser print dialog]
    Print --> PDF[Save as PDF]
```

## Get started

### Try the live app

Head to **[hvzz24.github.io/Folio](https://hvzz24.github.io/Folio/)** — no sign-up or installation needed.

### Run Folio locally

**You’ll need:** Node.js 20 or later and npm.

```bash
git clone https://github.com/HVzz24/Folio.git
cd Folio
npm install
npm run dev
```

Open the local address printed by Vite.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Type-check and create the production build in `dist/` |
| `npm run preview` | Preview the production build locally |

## Exporting a PDF

Choose **Export PDF**, then select **Save as PDF** in your browser’s print dialog. For a clean export, use **100% scale**, turn off browser headers and footers, and check the print preview before saving.

The PDF is rendered by the browser. The print layout preserves selectable text and keeps entry details readable.

## Your data, your device

- Folio saves resume content in the browser’s local storage. There is no account or app backend.
- Markdown parsing and job-description analysis run in your browser; pasted content is not uploaded.
- Export a JSON backup before switching browsers or clearing site data. Local storage does not sync between devices.
- The live demo includes fictional sample content. Avoid entering personal information on a shared device, and do not commit a personal CV or export to a public repository.
- Imported JSON is validated before it can replace the current resume.

## Deploying to GitHub Pages

The [Pages workflow](.github/workflows/deploy-pages.yml) builds and deploys the site when code is pushed to `main`, or when manually started from the **Actions** tab.

1. In repository **Settings → Pages**, set the source to **GitHub Actions**.
2. Push to `main`, or run **Deploy GitHub Pages** from **Actions**.
3. When the workflow completes, open the Pages URL.

## Built with

React · TypeScript · Vite · Zustand · Zod · Tailwind CSS · Lucide

<div align="center">

<br>

**Make room for the story.**

[Open Folio](https://hvzz24.github.io/Folio/) · [View the source](https://github.com/HVzz24/Folio)

</div>
