<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Project Rules

- Gunakan pnpm untuk manajemen package.
- Terapkan arsitektur feature-first: semua logic, UI spesifik fitur, hooks, services, dan types berada di `src/features/<nama-fitur>/`.
- Gunakan `src/components/ui/` khusus untuk komponen shadcn/ui.
- Gunakan TanStack Query untuk server state dan fetching API. Pisahkan `queryFn` di `services/` dan custom hook di `hooks/`.
- Jaga agar file di `src/app/` tetap tipis, hanya untuk composition dan routing.
- Jangan gunakan em-dash dalam copywriting atau komentar jika tidak diperlukan.
