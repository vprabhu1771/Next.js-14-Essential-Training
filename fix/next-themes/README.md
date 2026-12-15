# Fixing the `<script>` Tag Warning in Next.js 16.5.1 with React 19.3.1

When using `@premieroctet/next-admin` with `next@16.5.1` and `react@19.3.1`, you may see a `<script>` tag warning in the dev overlay. This is caused by `next-themes` (an internal dependency of `@premieroctet/next-admin`) injecting its theme script inside the React component tree.

The fix is to swap `next-themes` with `@teispace/next-themes`, a drop-in replacement that injects the theme script via `useServerInsertedHTML` outside the React component tree.

## 1. Add the Override to `package.json`

Add the `"overrides"` field at the bottom of your `package.json`:

```json
{
  "name": "admin-demo",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "@premieroctet/next-admin": "^8.4.3",
    "@prisma/adapter-pg": "^7.10.1",
    "@prisma/client": "^7.10.1",
    "dotenv": "^18.0.10",
    "next": "16.5.1",
    "pg": "^8.23.1",
    "react": "19.3.1",
    "react-dom": "19.3.1"
  },
  "devDependencies": {
    "@premieroctet/next-admin-generator-prisma": "^1.1.0",
    "@tailwindcss/turbopack": "4.3.3",
    "@types/node": "^20",
    "@types/pg": "^8.23.1",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^10",
    "eslint-config-next": "16.5.1",
    "prisma": "^7.10.1",
    "tailwindcss": "^4.3.3",
    "typescript": "^5"
  },
  "overrides": {
    "next-themes": "npm:@teispace/next-themes@latest"
  }
}
```

## 2. Reinstall Dependencies and Restart

Clear the lockfile so npm resolves the overridden transitive dependency cleanly.

**macOS / Linux / Git Bash:**

```bash
rm -rf node_modules package-lock.json && npm install && npm run dev
```

**Windows (PowerShell):**

```powershell
Remove-Item -Recurse -Force node_modules, package-lock.json; npm install; npm run dev
```

## 3. Verify

After reinstalling, check that:

- The dev overlay warning clears completely
- No other console or hydration errors appear on `/admin`

If any other console or hydration error appears on `/admin`, troubleshoot it separately.
