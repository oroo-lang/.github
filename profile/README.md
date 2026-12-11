<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./oroo-mark-on-dark.svg">
    <img src="./oroo-mark-on-light.svg" width="160" alt="Oroo">
  </picture>
</p>

<p align="center">
  <b>Every TypeScript library, with types that are always true.</b><br>
  A new language that compiles to JavaScript and native code.
</p>

---

```ts
import { Hono } from "hono";
import { Json } from "core:serial";

type Quantity = Int32 where self >= 1 && self <= 100;

@derive(Decode, Encode)
struct NewOrder
{
    item: string;
    quantity: Quantity;
}

export function routes(app: Hono): void
{
    app.post("/orders", async (c) =>
    {
        return match (Json.decode<NewOrder>(await c.req.text()))
        {
            Ok(order) => c.json(order, 201),
            Err(problem) => c.text(`${problem}`, 400),
        };
    });
}
```

Hono keeps its own types. Send `quantity: 0` and the route returns `400`.

<p align="center"><sub>In design. No release yet.</sub></p>
