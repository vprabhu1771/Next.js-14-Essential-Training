The error is caused by **Prisma ORM 7's breaking change**: `new PrismaClient()` can no longer be called with no arguments; you must pass a driver adapter.

### Cause

Starting from Prisma 7, the Rust query engine has been removed, and the client no longer has a built-in database driver. All database connections must be established through **driver adapters** (such as `@prisma/adapter-pg` for PostgreSQL). Your `clientVersion: '7.10.1'` confirms that you are using v7.

### Fix Steps

**1. Install the PostgreSQL adapter and driver**

```bash
npm install @prisma/adapter-pg pg
```

**2. Create a shared Prisma singleton (recommended)**

Create `lib/prisma.ts`:

```ts
import { PrismaClient } from '@/app/generated/prisma/client';
import { PrismaPg } from '@prisma/adapter-pg';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```
# OR

```
// import { PrismaClient } from '@/app/generated/prisma/client';
import { PrismaClient } from "../src/generated/prisma/client";
import { PrismaPg } from '@prisma/adapter-pg';

const adapter = new PrismaPg({
  connectionString: process.env.DATABASE_URL!,
});

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;

export default prisma;
```

**3. Update the brands route**
```
app\api\brands\route.ts
```

```ts
import { NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';

export async function GET() {
  const brands = await prisma.brands.findMany();
  return NextResponse.json({ message: 'Success', data: brands }, { status: 200 });
}

export async function POST(request: Request) {
  const body = await request.json();
  const brand = await prisma.brands.create({
    data: { name: body.name },
  });
  return NextResponse.json({ message: 'Created', data: brand }, { status: 201 });
}
```

```
http://localhost:3000/api/brands
```
### Key Points

- **Import path must include `/client`**: `@/app/generated/prisma/client`, not `@/app/generated/prisma`.
- **`DATABASE_URL` must be a standard TCP connection string** (`postgres://...`), not an Accelerate URL (`prisma://` or `prisma+postgres://`).
- **Do not call `new PrismaClient()` in every route file**; use the singleton to avoid connection pool exhaustion during hot reload in development.
