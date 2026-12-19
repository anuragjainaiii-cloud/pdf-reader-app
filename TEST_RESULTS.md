# Release verification

- npm dependency installation succeeded using the included package-lock.json.
- Production Next.js webpack build passed, including TypeScript checks and route prerendering.
- Standalone TypeScript check passed.
- Five unit tests passed: unsupported extensions/MIME, renamed file, valid PDF header, oversize file and bounded text segmentation/pagination.
- Chromium browser smoke test passed: GridPulse toggle, invalid upload, actual extraction of a generated two-page PDF, default American male selection using a simulated voice list, play/pause/resume/complete/stop with simulated speech callbacks, and page navigation. No page errors observed.
- Desktop (1440px), tablet (768px) and phone (360px) layouts checked; no horizontal overflow at tested widths. Desktop and mobile screenshots visually reviewed.

The browser smoke test uses a fake text-to-speech engine to verify application control flow. Audible narration, actual installed speech voices, complete assistive-technology accessibility, physical iOS devices and Vercel deployment have not been tested.
