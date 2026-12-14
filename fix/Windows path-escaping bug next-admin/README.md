1. Quick Fix (Patch the Import Path)

Open `./node_modules/@premieroctet/next-admin/dist/utils/prisma-runtime.mjs` and replace the backslashes with forward slashes:

```
// Change line 1 from:
import { Prisma } from ".\..\generated\prisma/client.mjs";

// To:
import { Prisma } from "../generated/prisma/client.mjs";
```
