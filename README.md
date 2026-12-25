<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Edge Stack: one map of the edge line. A landing page and cross-product contract checks.">

<p align="center"><b>Seven edge products, one page that shows who owns what and a CI job that keeps the wiring honest.</b></p>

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

<table>
<tr>
<td width="50%" valign="top">

**One map**<br>
What each product owns, the data paths between them, lab ports and ownership. [How they fit](docs/HOW_THEY_FIT.md)

</td>
<td width="50%" valign="top">

**A: Device Agent to Yard**<br>
Bearer gate, inventory and sensors pull, ingest answers 202.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**B: Nodra to Yard**<br>
Devices and twins join, OTA campaign list, numeric observations ingest.

</td>
<td width="50%" valign="top">

**C: Fleet to Yard**<br>
Sites, rollouts and OTA devices in the lifecycle summary shape.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**D: relay-pubsub**<br>
Documented backends, including the honest `grpc` scaffold.

</td>
<td width="50%" valign="top">

**Stated limits**<br>
Suite CI does not cover full builds, RAUC flashing, Fleet HA or live lab hosts. [Suite CI](docs/SUITE_CI.md)

</td>
</tr>
</table>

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

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
