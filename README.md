# QuietPass API examples

[QuietPass](https://quietpass.com/) lets you send a phone number and choose the information you need: free number details, current network and live status, or linked messaging accounts. Use the answers in your forms, CRM, or automation workflows.

[API quickstart](https://quietpass.com/docs/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) · [API reference](https://quietpass.com/docs/api/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) · [Integrations](https://quietpass.com/integrations/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) · [Pricing](https://quietpass.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) · [Coverage](https://quietpass.com/coverage/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)

## Choose a starter

| Tool | What you need | Download |
| --- | --- | --- |
| JavaScript | Node.js 20+; no packages | [JavaScript starter](javascript/quietpass.mjs) |
| Python | Python 3.10+; standard library | [Python starter](python/quietpass.py) |
| Postman | Postman | [Postman collection](postman/quietpass.postman_collection.json) |
| n8n | An n8n instance | [API workflow](n8n/quietpass.n8n.json) |

JavaScript and Python use the same [request JSON](request.json). The n8n workflow has equivalent fields in **Contact and limits** and imports inactive with paid checks off.

## Make your first lookup

Create a [QuietPass account](https://quietpass.com/signup.html?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) and an API key. For JavaScript and Python, set `QUIETPASS_API_KEY` in your server environment.

In [request.json](request.json), set `phone` to the number you want to check. Use `defaultCountry` for a local number; international numbers beginning with `+` or `00` do not need it. For example, `07400 123456` with `defaultCountry: "GB"` is accepted.

The supplied request selects free number details:

```json
{
  "phone": "",
  "defaultCountry": "GB",
  "checks": ["basic_line_type"],
  "currency": "GBP",
  "maxSpend": "0.00"
}
```

Run either starter from this repository's root:

```sh
node javascript/quietpass.mjs request.json
```

```sh
python3 python/quietpass.py request.json
```

For Postman, [open the public collection](https://www.postman.com/c9ventures-2507049/quietpass-api/collection/60120118-7078b738-2c5b-494e-8faf-792fd7d22f24) or import the download. Set the collection variable `QUIETPASS_API_KEY`, then send **Run a free lookup** in **Lookups**. The folder also includes **Run a Core lookup**, **Run a Full lookup**, **Read the original lookup**, and **Missing country (expected error)**.

## Add the checks you need

| Package | Check names | Price per number, per lookup |
| --- | --- | --- |
| Basic details | `basic_line_type` | Free |
| Core | `enhanced_line_type`, `current_carrier`, `mnp`, `live_status`, `sms`, `whatsapp`, `telegram` | $0.03 / £0.025 / €0.03 |
| Full | Core plus `viber` and `zalo` | $0.04 / £0.03 / €0.035 |

Viber and Zalo alone cost $0.015 / £0.012 / €0.015 per number, per lookup. You are charged only when a selected paid check returns a definite answer, including a definite no. [Billing details](https://quietpass.com/pricing/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples#charging).

The trial includes $2 / £2 / €2 in credit for 14 days, up to 100 billable lookups. No card is required.

For example, set `checks` to `["current_carrier", "whatsapp"]` and `maxSpend` to `"0.05"` for a Core lookup. Set `currency` to your workspace's currency. The lookup returns the actual charge in `billing.amount` and `billing.currency`.

**Quotes are optional.** To review a quote first, run either starter with `request.json --quote`. Run it again without `--quote` to execute that saved quote. In Postman, open **Optional quote flow** and send **Quote a lookup (no charge)**, then use **Execute a quote** with the returned quote ID.

## Read a result again

The scripts save a reference beside the request file as `request.json.quietpass-operation.json`. Rerun the same command to read the original lookup before submitting anything again. To deliberately check again after the original lookup has settled or expired, add `--new-lookup`.

In Postman, use **Read the original lookup** with the original `Idempotency-Key`. For a quoted lookup, use **Read a quoted result** with the original quote ID.

Saved results are available for 24 hours. Keep the original request and operation reference after a timeout; a missing response does not establish whether the lookup ran.

## Connect a platform

- [HubSpot setup](https://quietpass.com/integrations/hubspot/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)
- [n8n verified node and HubSpot workflows](https://quietpass.com/integrations/n8n/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)
- [Make setup and workflow downloads](https://quietpass.com/integrations/make/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)
- [Zapier setup](https://quietpass.com/integrations/zapier/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)
- [Clay setup](https://quietpass.com/integrations/clay/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)
- [HighLevel setup](https://quietpass.com/integrations/highlevel/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples)

The n8n HTTP starter in this repository uses built-in nodes. The HubSpot workflows use the separate [verified QuietPass node](https://github.com/c9-ventures-ltd/n8n-nodes-quietpass).

## Help

[Contact QuietPass](https://quietpass.com/contact/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) with the request reference and error code if you need help. Keep API keys and customer data out of public issues and shared exports.

These files match the starters published on quietpass.com. [Service terms](https://quietpass.com/terms/?utm_source=github&utm_medium=referral&utm_campaign=integrations&utm_content=examples) apply to use of the API.
