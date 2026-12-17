# Bangla Publishing Studio

A full-featured **Bengali & Multilingual Publishing Studio** built with **Next.js 16 (App Router + Turbopack)**, **TipTap**, **Prisma + LibSQL**, **Radix UI**, and **@fontsource** Bengali/Devanagari/Serif typography.

---

## Screenshots

### Desktop Studio
![Desktop Studio](./public/screenshots/desktop.png)

### Mobile View
![Mobile View](./public/screenshots/mobile.png)

---

## Features

- **Rich Document Editor (TipTap):** Full WYSIWYG editing with tables, images, links, highlights, custom font families, colors, subscripts/superscripts, and find & replace.
- **Bengali & Multilingual Typography:** Bundled offline `@fontsource` fonts including *Noto Sans Bengali*, *Noto Serif Bengali*, *Hind Siliguri*, *Tiro Bangla*, *Baloo Da 2*, *Anek Bangla*, *Galada*, *Atma*, *Mina*, plus Devanagari and classic editorial serif fonts.
- **Document Studio & Layout Tools:** Page chrome configuration, header/footer designer, cover designer, asset store, and Kruti Dev / legacy font converter dialog.
- **AI & Vision Assistance:** Built-in AI settings, vision dialog, and accuracy checker dialogs.
- **Collaboration & Cloud:** Comment rail, presence bar, command palette, stats dashboard, and cloud/auth/billing dialogs backed by Prisma + LibSQL.
- **PWA Support:** Installable Progressive Web App with offline font assets.

---

## Tech Stack

- **Framework:** Next.js 16.5.3 (App Router, Turbopack)
- **Editor:** TipTap (`@tiptap/*`)
- **Database:** Prisma 6 + `@libsql/client` (`@prisma/adapter-libsql`)
- **UI & Drag-and-Drop:** Radix UI, `@dnd-kit/core`, `@dnd-kit/sortable`, `@tanstack/react-query`, `@tanstack/react-table`
- **Fonts:** `@fontsource/*` (Bengali, Devanagari, Serif, Sans, Mono)

---

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Run locally:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3005](http://localhost:3005).

3. **Build for production:**
   ```bash
   npm run build
   npm run start
   ```
