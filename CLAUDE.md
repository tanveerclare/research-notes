# Project Instructions — My Research Notes

## Accuracy & Writing Style
- **Verify before writing:** Before answering or writing any topic, make sure every fact, definition, and claim is accurate according to authentic, authoritative sources (e.g., official documentation, peer-reviewed research, established institutions, or primary sources). Never guess or invent details; if something is uncertain or debated, state that clearly.
- **Voice & tone:** Always write like a senior, well-educated journalist—clear, accurate, objective, crisp, and engaging without hype, fluff, or unnecessary jargon. Explain complex ideas plainly so any thoughtful reader can follow.

## Stack & Structure
- Pure HTML and CSS only. Do not add frameworks, JavaScript, or build steps.
- Keep everything compatible with GitHub Pages.
- Folder structure:
  - `index.html` — Home page hub with topic cards
  - `style.css` — Shared stylesheet used by all pages
  - `topics/<slug>.html` — Individual topic pages

## Design & Page Rules
- Mobile-first reading: 18px base font, 1.6 line height, 680px max width.
- **Keep minimum border-radius, margin, and padding** — favor tight, clean, compact spacing and sharp/subtle corners across cards, sections, and containers.
- Preserve automatic dark and light mode via `prefers-color-scheme` in `style.css`.
- Categories on `index.html`: **AI**, **Web Dev**, **Ecom**, and **Electricity**. Place every topic card under its matching category.
- Every topic page must:
  - Link to `../style.css`
  - Start with `<a class="back-link" href="../index.html">← Back to Home</a>`
  - End with a `<section class="notes-box">` titled **My Questions & Takeaways**
- Keep HTML clean and well-commented so new pages are easy to duplicate and edit.
- Whenever adding a new topic page, also add a matching clickable card under the right category in `index.html`.

## Git & Deployment
- Repository: `tanveerclare/research-notes` (branch: `main`, deployed via GitHub Pages).
- Always summarize changes clearly and ask before force-pushing or deleting files.
