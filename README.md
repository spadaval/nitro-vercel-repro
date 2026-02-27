# Nitro Vercel Readonly Request Repro

Minimal reproduction for a Nitro Vercel preset bug triggered during TanStack Start prerender when building with `VERCEL=1`.

## Setup

```bash
bun install
```

## Reproduce

```bash
VERCEL=1 bun run build
```

## Actual Result

Build fails in prerender with:

```txt
TypeError: Attempted to assign to readonly property.
  at fetch (.../.vercel/output/functions/__server.func/index.mjs:217:2)
error: Failed to fetch /: Internal Server Error
```

The generated handler attempts to mutate the `Request` object:

```txt
req.runtime = {
```

This appears to be incompatible with Bun's readonly `Request` implementation in this path.

## Minimal Files

- `package.json`
- `vite.config.ts`
- `tsconfig.json`
- `src/router.tsx`
- `src/routeTree.gen.ts`
- `src/routes/__root.tsx`
- `src/routes/index.tsx`
