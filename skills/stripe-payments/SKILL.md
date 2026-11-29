---
name: stripe-payments
description: Take payments with Stripe in a PocketBase app on PocketBase Cloud - turning on the store starter's built-in Stripe Checkout, or adding Checkout and a signed webhook to another app. Use when the user asks about Stripe, payments, checkout, selling, a secret key or a webhook.
---

# Stripe payments

## 1. Find out what the app already has

Do not guess. `search_cloud_files` for `stripe` in the instance's files:

- **The store starter** (`store`) already has Stripe Checkout: a cart, `POST /checkout`, and a signed `POST /stripe/webhook` in `pb_hooks/checkout.pb.js`, with the Stripe calls in `pb_hooks/lib/stripe.js`. It only needs two keys (below). Its README explains it.
- **No match:** the app has no payment code; offer section 3, or Stripe Payment Links (section 4) when the user wants the least setup.

## 2. Turn on the store starter's Checkout

1. **Keys.** The two values are secrets: never ask for them in chat. `request_env_values` with keys `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` gives the user a portal page to type them; saving them restarts the instance.
   - `STRIPE_SECRET_KEY`: Stripe → Developers → API keys (`sk_test_…` to try it, `sk_live_…` to sell).
   - `STRIPE_WEBHOOK_SECRET`: Stripe → Developers → Webhooks → add an endpoint `https://<the site's address>/stripe/webhook` with the events `checkout.session.completed` and `checkout.session.expired`, then copy its signing secret (`whsec_…`).
2. **Return address.** Set `meta.appURL` to the site's public address with `update_pocketbase_settings`, so Stripe sends buyers back to the right place.
3. **Check.** With the key set, product pages show **Add to cart**. Ask the user to buy once in test mode (card `4242 4242 4242 4242`); the order then shows as paid on `/staff`. `get_logs` with `contains: "stripe"` shows a refused webhook.

Card details never reach the instance: Stripe hosts the payment page.

## 3. Add Checkout to another app

Work on a preview, keep the keys in env values, and verify every webhook.

```js
/// <reference path="../pb_data/types.d.ts" />
routerAdd("POST", "/checkout", (e) => {
  const appURL = $app.settings().meta.appURL;
  const fields = {
    mode: "payment",
    "line_items[0][price]": e.requestInfo().body.price,
    "line_items[0][quantity]": "1",
    success_url: `${appURL}/thanks`,
    cancel_url: `${appURL}/`,
  };
  const body = Object.entries(fields)
    .map(([key, value]) => `${encodeURIComponent(key)}=${encodeURIComponent(String(value))}`)
    .join("&");
  const res = $http.send({
    url: "https://api.stripe.com/v1/checkout/sessions",
    method: "POST",
    body,
    headers: {
      Authorization: `Bearer ${$os.getenv("STRIPE_SECRET_KEY")}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    timeout: 20,
  });
  if (res.statusCode >= 400) throw new BadRequestError("Stripe refused the checkout.");
  return e.json(200, { url: res.json.url });
});

routerAdd("POST", "/stripe/webhook", (e) => {
  const raw = toString(e.request.body);
  const header = e.request.header.get("Stripe-Signature") || "";
  const parts = Object.fromEntries(header.split(",").map((p) => p.trim().split("=")));
  const expected = $security.hs256(`${parts.t}.${raw}`, $os.getenv("STRIPE_WEBHOOK_SECRET"));
  if (!parts.v1 || !$security.equal(parts.v1, expected) || Math.abs(Date.now() / 1000 - Number(parts.t)) > 300) {
    return e.json(400, { message: "invalid signature" });
  }
  const event = JSON.parse(raw);
  if (event.type === "checkout.session.completed") {
    // mark the order paid, using event.data.object
  }
  return e.json(200, { received: true });
});
```

- Never trust the success page alone: only the signed webhook proves a payment.
- Store a pending order before sending the buyer to Stripe, and ignore a webhook for an order already paid, since Stripe can send one twice.
- PocketBase's JavaScript has no `URLSearchParams` or `fetch`: build the form body by hand and call `$http.send`, as above.
- `search_docs` has the PocketBase routing and `$http` details; the store starter's `pb_hooks/lib/stripe.js` is a complete, tested version of the above.

## 4. Payment Links, with no code

Stripe Payment Links need no keys on the instance: the user makes a link in Stripe and puts it on the page (the store starter shows **Buy now** for a product whose **checkout** field holds one). Stripe keeps those orders, so the app does not know who paid.

## Say plainly

- Whether the app takes payments today, from what section 1 found.
- That test mode takes no real money, and what changes when they switch to live keys.
- That PocketBase Cloud does not see or store card details.
