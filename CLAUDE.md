# DevStash

A developer knowledge hub for snippets, commands, prompts, notes, files, images, links and custom types

## Conext Files

Read the following to get the full context of the project:

-@context/project-overview.md
-@context/coding-standards.md
-@context/ai-interaction.md
-@context/current-feature.md

## Commands

```bash
npm run dev      # dev server at http://localhost:3000
npm run build    # production build; also runs the TypeScript check
npm run start    # serve the production build
npm run lint     # ESLint over the whole repo
npx eslint src/app/page.tsx   # lint a single file
```

No test runner is configured.

### Caching model

`next.config.ts` enables `cacheComponents` and `partialPrefetching`, which change how routes must be written:

- Data fetching is dynamic by default. Opt in to caching with the `"use cache"` directive, plus `cacheLife` and `cacheTag`.
- The route segment exports `dynamic`, `dynamicParams`, `revalidate`, `fetchCache` and `runtime` are not supported. Don't add them.
- Each route prerenders a static shell, and dynamic content streams into it.
- Client-side navigation hides recent routes with React `<Activity>` instead of unmounting them, so component state survives navigation while effects are cleaned up and re-run.
- Links prefetch only a shared App Shell per route. Use `<Link prefetch={true}>` to also prefetch content that depends on `params` or `searchParams`.

Start with `getting-started/caching.md` and `api-reference/config/next-config-js/cacheComponents.md`, both under `node_modules/next/dist/docs/app/`.

### Styling

Tailwind v4 runs through the `@tailwindcss/turbopack` loader rule in `next.config.ts`, not PostCSS. There is no `tailwind.config` file; put theme customization in `src/app/globals.css` with `@theme`.

`src/app/layout.tsx` loads Geist and Geist Mono as the CSS variables `--font-geist-sans` and `--font-geist-mono`, but they are not mapped to Tailwind's `--font-sans` and `--font-mono`, so text renders in Tailwind's default fonts.
