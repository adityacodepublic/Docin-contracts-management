<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/logo-dark.svg">
    <img src="public/logo.svg" alt="Docin logo" width="64">
  </picture>
</p>

# Docin

Contract and document workspace combining a real-time block editor with AI PDF-to-Markdown import, renewal tracking, in-document Q&A, and role-based user management. Live at [docin.vercel.app](https://docin.vercel.app).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/docin-editor-publish.png">
    <img src="docs/images/docin-editor-publish-light.png" alt="Docin BlockNote editor with Publish popover" width="100%">
  </picture>
  <sub>BlockNote workspace with nested sidebar navigation, live Convex sync, and one-click public sharing (adapts to light/dark mode).</sub>
</p>

## What it does

- **Nested contract workspace:** Real-time hierarchical pages backed by Convex and BlockNote, with cover images, icons, soft-delete trash/restore, and read-only public links (`/preview/[documentId]`).
- **AI PDF-to-Markdown import (`/upload`):** Encodes uploaded PDFs to base64 and sends them to Gemini (`gemini-2.0-flash-exp`) to convert layout-preserving Markdown and extract structured contract metadata (`title`, `expirationDate`, `status`) into a new editable document.
- **Renewal tracking (`/renewal`):** Joins each user's Convex documents with agreement status and expiration metadata into a status-badged grid that links straight to the underlying contract editor.
- **In-document AI Q&A:** Context-aware chat drawer (`EnhancedChatBot`) that passes the open document's content to Gemini so reviewers can ask questions about clauses without leaving the page.
- **Role-based admin panel (`/admin`):** Clerk session-claim RBAC (`checkRole("admin")`) paired with Next.js Server Actions (`setRole`, `removeRole`) to inspect organization users and update `publicMetadata.role`.

## PDF import & renewal pipeline

<p align="center">
  <img src="docs/images/docin-upload.png" alt="Docin document upload dropzone" width="100%">
  <sub>Upload view (<code>/upload</code>) feeding the PDF-to-Markdown conversion and metadata extraction pipeline.</sub>
</p>

```text
PDF upload (/upload)
  │
  ▼  chunked base64 inlineData
Gemini (gemini-2.0-flash-exp)
  ├── 1. Layout-preserving Markdown ──▶ Convex document (BlockNote editor + AI chat)
  └── 2. Structured JSON metadata   ──▶ Agreements API (status, expirationDate)
         ({ title, expirationDate,           │
            status })                        ▼
                                    Renewal dashboard (/renewal)
                                    (joined with Convex docs by document ID)
```

## How it works

Docin starts from the core Notion-style workspace in [evanch98/notion-clone-nextjs](https://github.com/evanch98/notion-clone-nextjs) (Convex document tree, BlockNote editor, Edge Store media uploads, Clerk auth) and extends it for contract workflows:

- **Ingestion (`hooks/use-uploadFile.tsx`):** Converts PDFs in chunked `Uint8Array` slices, runs two Gemini passes (Markdown conversion + JSON extraction), creates the Convex record, and dispatches content updates, agreement metadata persistence, and embedding indexing in parallel via `Promise.all`.
- **Renewal join (`app/(main)/_components/list.tsx`):** Subscribes to `api.documents.getSidebar` in Convex and joins against agreement records by document ID so titles stay live while renewal status and expiration dates render per card.
- **Document chat (`components/chat/enhanced-chat-bot.tsx`, `hooks/useGeminiQuery.tsx`):** Sends the active document body alongside each user prompt for grounded Q&A.
- **RBAC (`lib/utils/roles.ts`, `app/admin/_actions.ts`):** Verifies `sessionClaims.metadata.role === "admin"` on the server before rendering `/admin` or mutating user roles via Clerk's backend client.

### Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router, Server Actions), React 18, TypeScript |
| Real-time database | Convex |
| Editor & UI | BlockNote, Tailwind CSS, Radix UI, Zustand |
| Auth & RBAC | Clerk (`publicMetadata` role claims) |
| File storage | Edge Store |
| AI | Google Gemini (`@google/generative-ai`) |

## Quick start

**Requirements:** Node.js 18+, a [Convex](https://convex.dev) project, a [Clerk](https://clerk.com) app, an [Edge Store](https://edgestore.dev) project, and a Gemini API key.

1. Install dependencies and start Convex:

```bash
npm install
npx convex dev
```

2. Create `.env.local` in the project root:

```bash
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
EDGE_STORE_ACCESS_KEY=
EDGE_STORE_SECRET_KEY=
NEXT_PUBLIC_GEMINI_API_KEY=
```

3. Start the Next.js dev server in a second terminal:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scope notes

- Gemini requests are invoked client-side via `NEXT_PUBLIC_GEMINI_API_KEY` for demo simplicity; moving them behind a Next.js Route Handler would keep the key server-only in production.
- `/renewal` and `/upload` sync agreement metadata with a separate backend service (`contract-management.onrender.com`); if that service is cold or offline, core document editing and publishing via Convex continue to work normally.