<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/edge-stack-banner-dark.png">
  <img src="docs/social/edge-stack-banner-light.png" width="840" alt="Zyvor Edge Stack: one map of the edge line. A landing page and cross-product contract checks.">
</picture>

[![Suite CI](https://github.com/zyvorai/edge-stack/actions/workflows/suite-ci.yml/badge.svg)](https://github.com/zyvorai/edge-stack/actions/workflows/suite-ci.yml)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Live site](https://zyvorai.github.io/edge-stack/) &nbsp;·&nbsp; [How they fit](docs/HOW_THEY_FIT.md) &nbsp;·&nbsp; [Suite CI](docs/SUITE_CI.md)

</div>

![Each product owns its plane and Yard pulls: a landing page, in-process stubs, a smoke test and the suite-ci workflow](docs/ux/readme-how-it-works.jpg)

This repository is **not** a monorepo build. It hosts the static landing page for Device Agent, Nodra, Fleet, OTA, Yard, relay-edge and relay-pubsub (and optional Relay / Zynera), plus Python stubs that prove the HTTP wire shapes Yard's connectors rely on. Product builds stay in each repository.

## Quickstart

Needs Python 3 (standard library only) and `make`.

```bash
git clone https://github.com/zyvorai/edge-stack.git
cd edge-stack
make ci
```

`make ci` runs the four connector-path smokes and checks that the suite docs are present. The `suite-ci` workflow runs the same smoke on every push to `main` and every pull request.

## What you get

| Feature | What it does |
|---|---|
| **One map** | What each product owns, the data paths between them, lab ports and ownership. [How they fit](docs/HOW_THEY_FIT.md) |
| **A: Device Agent to Yard** | Bearer gate, inventory and sensors pull, ingest answers 202. |
| **B: Nodra to Yard** | Devices and twins join, OTA campaign list, numeric observations ingest. |
| **C: Fleet to Yard** | Sites, rollouts and OTA devices in the lifecycle summary shape. |
| **D: relay-pubsub** | Documented backends, including the honest `grpc` scaffold. |
| **Stated limits** | Suite CI does not cover full builds, RAUC flashing, Fleet HA or live lab hosts. [Suite CI](docs/SUITE_CI.md) |

Yard never replaces Nodra, Fleet or OTA. It pulls what they already own and shows it as assets, observations and integration status.

## Documentation

| Topic | Pages |
|---|---|
| Architecture | [How they fit](docs/HOW_THEY_FIT.md) |
| Testing | [Suite CI](docs/SUITE_CI.md) |
| Upkeep | [Landing page and upkeep](docs/LANDING.md) |
| Products | [Device Agent](https://github.com/zyvorai/zyvor-device-agent) · [Nodra](https://github.com/zyvorai/nodra) · [Fleet](https://github.com/zyvorai/zyvorai-fleet) · [OTA](https://github.com/zyvorai/ota) · [Yard](https://github.com/zyvorai/yard) · [relay-edge](https://github.com/zyvorai/relay-edge) · [relay-pubsub](https://github.com/zyvorai/relay-pubsub) |

## Maturity

> **Maturity (honest):** Integration smoke and narrative docs — product maturity lives in each upstream repo. `make ci` here validates suite contracts, not full product qualification.

## Support

It is free to evaluate for 60 days (no production use), and free for your own internal operations on up to 3 nodes, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md). Other use needs a commercial license (sales@zyvor.dev). If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License and support

**Free, with no order** ([Edge Stack Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Zyvor Edge Stack is source-available under the **[Zyvor Production Licence v2.0](LICENSE)** (SPDX `LicenseRef-Zyvor-Production-2.0`, also in [LICENSES/](LICENSES/LicenseRef-Zyvor-Production-2.0.txt); see [NOTICE](NOTICE)). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. Buy: [zyvor.dev/buy](https://zyvor.dev/buy).

**Zyvor Enterprise** adds what production teams ask for: supported releases, deployment and upgrade guidance, priority incident triage, a named technical contact and 24x7 critical intake. [Pricing](https://zyvor.dev/pricing?utm_source=github&utm_medium=edge-stack&utm_campaign=readme_license) · [Buy / get a quote](https://zyvor.dev/buy) · [sales@zyvor.dev](mailto:sales@zyvor.dev).

Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Edge support is per managed device per year: 1-999 devices USD 18 (INR 1,784), 1,000-9,999 USD 12 (INR 1,189), 10,000+ USD 8 (INR 793), annual minimum USD 5,000 (INR 495,600). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. Buy / get a quote: [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact [sales@zyvor.dev](mailto:sales@zyvor.dev).
