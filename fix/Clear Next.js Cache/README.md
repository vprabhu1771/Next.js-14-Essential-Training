# Prisma 7 + Next.js 16: Fixing the `next-admin-generator-prisma` `.ts.mjs` Import Bug

## Overview

You're running **Prisma 7 (`^7.10.1`)** with **Next.js 16 (`16.5.1`)**. In Prisma 7, the legacy `prisma-client-js` generator has been removed, and the new `prisma-client` generator defaults to `importFileExtension = "ts"`.

When `@premieroctet/next-admin-generator-prisma` copies the generated client into `node_modules/@premieroctet/next-admin/dist/generated/prisma/`, it appends `.mjs` to the existing `.ts` imports — producing broken paths like `./enums.ts.mjs`.

## The Fix

### 1. Update `prisma/schema.prisma`

Set `importFileExtension = ""` (or `"js"` if your `tsconfig.json` uses `NodeNext`/`Node16` module resolution) on your client generator, and make sure `nextAdmin` is placed **after** it:

```prisma
generator client {
  provider            = "prisma-client"
  output              = "../src/generated/prisma" // keep your current output path
  importFileExtension = ""
}

generator nextAdmin {
  provider = "next-admin-generator-prisma"
}
```

### 2. Clean and Regenerate

Delete the old generated files inside `node_modules` before running `prisma generate`, so stale `.ts.mjs` artifacts are removed:

```bash
rm -rf node_modules/@premieroctet/next-admin/dist/generated
npx prisma generate
```

> **Windows PowerShell:** `Remove-Item -Recurse -Force node_modules/@premieroctet/next-admin/dist/generated`

### 3. Restart the Next.js Dev Server

Clear the `.next` cache and restart your server so Turbopack/Next.js 16 doesn't serve the cached module resolution error:

```bash
rm -rf .next
npm run dev
```

## Still Seeing Errors?

If you still hit a module or TypeScript resolution error after regenerating, share:

- Your `prisma/schema.prisma` generator block
- Your `tsconfig.json` (specifically the `moduleResolution` setting)

…so we can determine the exact matching extension configuration for your setup.
