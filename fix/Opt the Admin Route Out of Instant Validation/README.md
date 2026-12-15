Because an admin panel typically renders dynamically per request with no meaningful static shell, you can also exempt this route from instant-navigation validation by exporting
`instant = false` at the top of `app/admin/[[...nextadmin]]/page.tsx`:

```
export const instant = false;

export default async function AdminPage(props: PromisePageProps) {
  // ...existing code
}
```
