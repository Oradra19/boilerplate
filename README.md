# Next.js Feature-First Boilerplate

A reusable, production-ready **Next.js (App Router)** boilerplate built with a **feature-first architecture**, pre-configured with TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, ESLint, Husky, and lint-staged.

## Tech Stacks

- **Framework:** [Next.js](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling & UI:** [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/)
- **Server State Management:** [TanStack Query](https://tanstack.com/query/latest) (+ Devtools)
- **Linting & Git Hooks:** [ESLint](https://eslint.org/), [Husky](https://typicode.github.io/husky/), and [lint-staged](https://github.com/lint-staged/lint-staged)
- **Package Manager:** [pnpm](https://pnpm.io/)

## Project Structure

This project follows a **feature-first architecture** inside `src/` to keep code modular and scalable.

```text
src/
├── app/                      # Next.js App Router (routing, layout, global styles)
│   ├── globals.css
│   ├── layout.tsx            # Wrapped with QueryProvider
│   └── page.tsx
├── components/
│   ├── providers/            # Global React context/providers (e.g. QueryProvider)
│   └── ui/                   # Reusable shadcn/ui components
├── features/                 # Domain-specific feature modules
│   └── _example/             # Example feature structure
│       ├── components/       # Feature-specific UI components
│       ├── hooks/            # Custom hooks & TanStack Query hooks
│       ├── services/         # API calls / query functions
│       ├── index.ts          # Public exports for the feature
│       └── types.ts          # Feature-specific TypeScript types
├── lib/                      # Shared utilities & configurations
│   ├── query-client.ts       # Default TanStack QueryClient config
│   └── utils.ts              # shadcn/ui class name utility (cn)
└── types/                    # Global TypeScript definitions
```
