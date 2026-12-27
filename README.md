<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/logo-dark.svg">
    <img src="public/logo.svg" alt="Docin logo" width="64">
  </picture>
</p>

# Docin

Contract and document workspace with a Notion-style block editor, renewal tracking, file uploads, and Gemini AI assist. Live at [docin.vercel.app](https://docin.vercel.app).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/docin-editor-publish.png">
  <img src="docs/images/docin-editor-publish-light.png" alt="Docin BlockNote editor with Publish popover">
</picture>

## What it does

- **Nested documents & block editor:** Real-time hierarchical pages powered by Convex and BlockNote, with cover images, emoji icons, soft-delete trash/restore, and public shareable links.
- **Contract renewals & uploads:** Dedicated `/renewal` and `/upload` workflows alongside Edge Store file storage.
- **AI & admin:** Gemini-powered document assistance (`@google/generative-ai`), Clerk authentication, dark/light mode, and an `/admin` view.

## Document uploads

![Docin document upload dropzone](docs/images/docin-upload.png)

## Quick start

**Requirements:** Node.js 18+, a [Convex](https://convex.dev) project, a [Clerk](https://clerk.com) app, and an [Edge Store](https://edgestore.dev) project.

```bash
npm install
npx convex dev
```

In a second terminal, start the Next.js dev server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

Add a `.env.local` file in the project root with your Convex, Clerk, Edge Store, and Gemini keys:

```bash
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EDGE_STORE_ACCESS_KEY=
EDGE_STORE_SECRET_KEY=
```

*(Built on top of [evanch98/notion-clone-nextjs](https://github.com/evanch98/notion-clone-nextjs).)*
