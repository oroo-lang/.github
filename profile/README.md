<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./oroo-mark-on-dark.svg">
    <img src="./oroo-mark-on-light.svg" width="160" alt="Oroo">
  </picture>
</p>

<p align="center">
  <b>A fast, simple language for software that stays correct.</b><br>
  One way to write each thing, enforced by the compiler. Types that hold at run time.<br>
  Native code and JavaScript from one source, with npm libraries used directly.
</p>

---

`oroo.toml`, the one manifest:

```toml
[package]
name = "orders"
version = "0.1.0"
edition = 2027

[targets.node]
host = "node"

[dependencies]
nanoid = { npm = "^5.0.9" }
```

`src/orders.oroo`:

```ts
import { nanoid } from "nanoid";
import { Json } from "std:json";

type Quantity = Int where self is 1..=100;

@derive(Decodable)
struct NewOrder
{
    public item: string;
    public quantity: Quantity;
}

enum Payment
{
    Card(last4: string),
    Cash,
}

fn Describe(payment: Payment): string
{
    return match (payment)
    {
        Payment.Card(last4) => `card ending in ${last4}`,
        Payment.Cash => "cash",
    };
}

fn PlaceOrder(text: string): Result<string, Json.Invalid>
{
    let order = try Json.Decode<NewOrder>(text);
    return `${nanoid()}: ${order.quantity} × ${order.item}`;
}
```

- `{ "item": "tea", "quantity": 0 }` stops at `try` with `Json.Invalid`. A bad order never reaches the next line.
- Add a third `Payment` arm and `Describe` stops building until it handles it.
- `nanoid` is the npm package, called as it is. No wrapper, no bindings to write.

<p align="center"><sub>In design. No release yet.</sub></p>
