# PDF Voice 3.0 — GridPulse Edition

A redesigned, responsive PDF-to-speech web app, retaining the Cinematic Red design tokens. The supplied GridPulse component reacts to pointer movement and gently lights random cells in the hero. A **Grid effects** switch disables the animated grid; operating system reduced-motion preferences also suppress animation. The animated spectrum stays separate from the document and playback controls.

## Stack

- Next.js App Router + React + TypeScript
- Tailwind CSS 4, shadcn-compatible directory structure (`components.json`, `components/ui`, `app/globals.css`, `@/lib/utils`)
- Supplied `components/ui/grid-pulse.tsx` (React Canvas, no additional animation library)
- Lucide React icons, local Fontsource Inter and Barlow Condensed fonts
- PDF.js (bundled local worker), browser Web Speech API
- Browser-local document processing; no database, backend or API keys

## Run locally

Requires **Node.js 22 or newer** (tested with Node 24) and npm. Extract the ZIP, open a terminal in the folder containing package.json, and run:

```bash
npm ci
npm run dev
```

Open http://localhost:3000 (or follow the terminal output). For a production build:

```bash
npm run build
npm start
```

## Deploy on Vercel

1. Upload the extracted project files to a GitHub repository.
2. In Vercel, import the repository.
3. Select **Next.js**, with the root directory containing package.json.
4. Use the project build command `npm run build`; keep the output directory automatic.
5. Select Node.js 22.x or newer if prompted, and deploy. No environment variables required.

This replaces the old static HTML project; use the Next.js preset, not "Other."

## Folder structure

```text
app/                       Page, layout and global Tailwind/Cinematic Red styles
components/
  listening-studio.tsx      PDF upload, player, document preview and controls
  grid-pulse-demo.tsx       Supplied stand-alone demonstration, available for reuse
  ui/grid-pulse.tsx         Supplied decorative grid component
lib/
  document.ts               Validation and text segmentation
  pdf-parser.ts             Client-side PDF.js parsing and cancellation
  voices.ts                 Voice persona selection
  utils.ts                  shadcn-style cn helper
tests/                      Unit tests, fixture PDF and browser smoke-test script
components.json             shadcn CLI configuration and aliases
```

The project is already configured for shadcn, Tailwind and TypeScript. There is no need to run shadcn init again. To add additional shadcn UI primitives, use `npx shadcn@latest add button` (or other appropriate component) from the root directory. The `components/ui` folder is the canonical reusable primitives location used by the supplied import.

## Existing functionality and guardrails

- Browse or drag and drop a PDF up to 50 MB.
- Reject unsupported extension/MIME and non-PDF headers gracefully. An invalid upload does not replace the last successfully parsed document.
- Extract text in order by page; useful for text-based PDFs.
- Prefer an available American male voice, offer 10 country/gender personas and an honest device-default fallback.
- Playback starts only on user interaction: play/pause/resume, stop, previous/next page, pace 0.5–2x, progress and transcript.
- Request cancellation when loading another document. Files and content aren't intentionally uploaded or stored by the application.

## Design decisions

The spectrum in the supplied GridPulse component is retained. The broader interface retains Cinematic Red (#0B0B0D, #171719, #C11119, #FF646B). The canvas is decorative, pointer-transparent and isolated to the hero. It does not require images, accounts or context providers. Responsive layout stacks the upload/player/transcript on narrow phones. The sample demo component is not routed as a user-facing screen.

## Limitations

Browser voices are device dependent: persona genders are inferred from voice names because Web Speech exposes no standard gender property. Only available matched personas are selectable; an actual American male voice is not guaranteed. Browser/vendor voice services may process speech remotely. Some speech synthesis implementations have playback limitations. OCR, password unlocking, exact complex-layout reading order, persistent libraries, background/lock-screen audio and native iOS distribution are not implemented. This is a responsive web app, not a native iOS binary.

## Test

```bash
npm test
npm run typecheck
npm run build
```

Optional browser smoke test: start the production server on port 3100, install Playwright Chromium (`npx playwright install chromium`), and run `node tests/browser-smoke.mjs`. Use CHROMIUM_PATH if using a system executable. The smoke test simulates speech callbacks; it does not verify audible narration or OS voices. Fixture PDF is original synthetic content.
