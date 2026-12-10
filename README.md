# BirunX — Purchase

A Google Tag Manager custom template that fires on order confirmation and sends
the **order number** to [BirunX](https://birunx.com), together with the Google Ads
click identifiers captured earlier by **BirunX — All Pages**.

That pairing is the tag's entire job: it says which ad click produced which order.
BirunX then computes that order's contribution margin from the store platform's
own order data and uploads the figure to Google Ads as an offline conversion, so
campaigns bid on profit rather than on revenue.

## What it does

- Resolves the order id from the dataLayer using the schema you select, or from
  the override field when you map it yourself.
- Reads the `_bx_*` cookies written by **BirunX — All Pages**.
- Sends one beacon to the BirunX API.

The tag reads the dataLayer only through GTM's sandboxed `copyFromDataLayer` API,
under the `read_data_layer` permission declared in the template — which is
declared for four exact keys, not for a wildcard.

## What it deliberately does not do

It carries **no money**: no revenue, tax, shipping, discount or coupon, and no
customer email or phone. Every one of those reaches BirunX from the store
platform's own API, which is the authoritative source, and a second copy taken
from the browser can only disagree with it. Measured on a real purchase event, one
store's dataLayer declared a total of `195` against items summing to `135`, with
`tax: 0` and `shipping: 0` — three figures that cannot all be true, and nothing in
the browser able to say which was. Booking the wrong one overstates profit, and an
overstated profit makes Google bid on margin that does not exist.

Customer identifiers are hashed server-side from the platform's own payload, so a
shopper's email or phone never has to enter the browser at all.

## Configuration

| Field                           | Required | Notes                                                                                                             |
| ------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| **Your store ID (required)**    | Yes      | 16 hexadecimal characters, from the BirunX dashboard, Integrations → GTM.                                         |
| **Data layer schema**           | No       | Which schema your platform pushes. `Auto` tries the known ones in order.                                          |
| **Order ID (override)**         | No       | Fill in to override the dataLayer, or when the schema is `Salla`/`Custom`.                                        |
| **Consent mode**                | No       | How consent is evaluated before identifiers are sent. Same options as the All Pages tag; keep the two the same.   |
| **Statistics consent variable** | No       | Used only when consent mode is `Custom`. Only `granted` (or `true`) sends.                                        |
| **Marketing consent variable**  | No       | Used only when consent mode is `Custom`. Only `granted` (or `true`) sends.                                        |
| **Debug mode**                  | No       | Prints the tag's decisions to the console while GTM Preview is open. Nothing is printed on a published container. |

The destination is fixed at `https://api.birunx.com` and there is no field to
change it — see the All Pages README for why.

Trigger it on your store's purchase event — usually a custom event named
`purchase`, or a view of the order-confirmation page. **Not** on All Pages: that
would send the order again for every page the buyer opens afterwards.

## Installation

The full step-by-step guide, in English and Arabic, including which dataLayer
schema to pick, is on the BirunX site:

**<https://birunx.com/en/help/google-tag-manager>** · **<https://birunx.com/ar/help/google-tag-manager>**

It is deliberately not repeated here, so that there is only ever one version of it
to keep correct.

## Salla stores

Salla pushes order data under the key `0.order_id`. That is not a valid JavaScript
identifier, so it cannot be declared in a `read_data_layer` permission, and GTM
will not grant access to it.

Selecting the **Salla** schema therefore skips dataLayer reads entirely. Fill in
**Order ID (override)** yourself with a GTM Data Layer Variable reading
`0.order_id`. This is standard GTM practice.

## Data sent

Sent to `https://api.birunx.com/api/tracking/orders/{storeId}`:

- The order id.
- The click identifiers from the `_bx_*` cookies.
- The GA4 client id, and a timestamp.

That is the whole payload. No name, email address, phone number, postal address or
payment detail is read or transmitted by this tag, and no monetary figure either.

## Privacy

- [Privacy policy](https://birunx.com/en/legal/privacy)
- [How your data is used in Google Ads](https://birunx.com/en/legal/google-ads)

## Support

<support@birunx.com>

## Licence

Apache License 2.0 — see [LICENSE](./LICENSE).
