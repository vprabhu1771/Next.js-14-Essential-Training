#
```
npm install prisma@prev @types/pg --save-dev
npm install @prisma/client@7 @prisma/adapter-pg pg dotenv
```

## Install the PostgreSQL adapter
```
npm install @prisma/adapter-pg pg
```

#
```
npx prisma

npx prisma init

npx prisma migrate dev --name init

npx prisma generate
```

`app\globals.css`

```css
@import "tailwindcss";

@import "@premieroctet/next-admin/theme";
@source "../node_modules/@premieroctet/next-admin/dist/**/*.{js,ts,jsx,tsx}";
```

`project_root/prisma.ts`

```ts
import { PrismaClient } from "./src/generated/prisma/client";
import { PrismaPg } from '@prisma/adapter-pg';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;

export default prisma;
```


# Restart Server
```bash
npm run dev
```
