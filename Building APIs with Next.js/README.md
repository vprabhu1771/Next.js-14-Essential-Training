Building APIs with Next.js

```
https://nextjs.org/blog/building-apis-with-nextjs#11-create-a-nextjs-app
```

`app\api\server\route.ts`

```ts
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json(
    { message: 'Success', data: { id: 1 } },
    { status: 200 }
  );
}
```

```
http://localhost:3000/api/server
```

```
{
  "message": "Success",
  "data": {
    "id": 1
  }
}
```
