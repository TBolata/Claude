# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack, with Node compat shim)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Tests (Vitest + jsdom)
npm test

# Run a single test file
npx vitest run src/path/to/test.ts

# Reset database
npm run db:reset

# After changing prisma/schema.prisma
npx prisma migrate dev
npx prisma generate
```

The `NODE_OPTIONS='--require ./node-compat.cjs'` prefix is already baked into all npm scripts — don't add it manually.

## Architecture

UIGen is a Next.js 15 (App Router) app that lets users describe React components in a chat, which Claude then generates live via a streaming AI response. No files are written to disk; everything runs in a virtual file system that renders in an iframe preview.

### Data Flow

1. **User sends a message** → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls `useAIChat` from the Vercel AI SDK, posting to `/api/chat` with the current VFS state serialized as `files`.

2. **API route** (`src/app/api/chat/route.ts`) reconstructs the `VirtualFileSystem`, calls `streamText` with two tools — `str_replace_editor` and `file_manager` — and streams the response back. On finish, it persists messages + VFS state to the DB (for authenticated users).

3. **Tool calls** stream back to the client. `FileSystemContext.handleToolCall` (`src/lib/contexts/file-system-context.tsx`) intercepts them and mutates the in-memory `VirtualFileSystem` instance, incrementing `refreshTrigger`.

4. **Preview** (`src/components/preview/PreviewFrame.tsx`) watches `refreshTrigger`. On change it calls `createImportMap` which Babel-transforms all `.jsx/.tsx` files into blob URLs and builds an ES importmap, then writes a full HTML document into an `<iframe srcdoc>`. Third-party imports are resolved via `https://esm.sh/`.

### Key Modules

| Module | Purpose |
|---|---|
| `src/lib/file-system.ts` | `VirtualFileSystem` class — in-memory tree with `serialize`/`deserialize`. All AI file edits go through this. |
| `src/lib/transform/jsx-transformer.ts` | Babel-transforms JSX/TSX to JS, builds ES import maps with blob URLs, creates the preview HTML document. |
| `src/lib/tools/str-replace.ts` | Vercel AI SDK tool definition for `str_replace_editor` (view/create/str_replace/insert). |
| `src/lib/tools/file-manager.ts` | Tool definition for `file_manager` (rename/delete). |
| `src/lib/prompts/generation.tsx` | System prompt sent to Claude. All generated projects must have `/App.jsx` as entry point; local imports use `@/` alias. |
| `src/lib/auth.ts` | JWT auth with `jose` + HttpOnly cookies. `server-only` import enforces server-side use. |
| `src/lib/provider.ts` | Returns the Anthropic language model; falls back to a mock/static provider when `ANTHROPIC_API_KEY` is absent. |
| `src/lib/anon-work-tracker.ts` | Tracks anonymous (unauthenticated) work in localStorage so it can be surfaced after sign-up. |

### Contexts

- **`FileSystemProvider`** — wraps the VFS instance; exposes file CRUD and `handleToolCall` which processes incoming AI tool calls.
- **`ChatProvider`** — wraps `useAIChat`; forwards tool calls to `FileSystemProvider.handleToolCall`. Depends on `FileSystemProvider` being an ancestor.

### Auth

JWT tokens stored in HttpOnly cookies (`auth-token`). `src/middleware.ts` gates protected routes. `getSession()` is server-only. Anonymous users can still use the app; their work is tracked via `anon-work-tracker`.

### Database

Prisma + SQLite (`prisma/dev.db`). Generated client is output to `src/generated/prisma`. Two models: `User` and `Project`. `Project.messages` and `Project.data` are JSON stored as strings.

### Preview Rendering

The preview iframe gets `sandbox="allow-scripts allow-same-origin allow-forms"`. Both flags are required because blob URLs in ES import maps need `allow-same-origin`. Tailwind is loaded from CDN (`cdn.tailwindcss.com`) inside the preview HTML. The AI prompt instructs Claude to use Tailwind classes, not inline styles.

### Testing

Tests live next to source files in `__tests__/` directories. Vitest is configured with `jsdom` environment and `vite-tsconfig-paths` for `@/` alias resolution (`vitest.config.mts`).
