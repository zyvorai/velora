<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/velora-banner-dark.png">
  <img src="docs/social/velora-banner-light.png" width="840" alt="Velora: VMs and models on your Mac. Debian, Ubuntu, macOS, MLX and Kubernetes.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/velora?label=release&color=0071e3)](https://github.com/zyvorai/velora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/velora/) &nbsp;·&nbsp; [Tutorials](docs/tutorials/README.md) &nbsp;·&nbsp; [Licensing](LICENSING.md)

</div>

Debian, Ubuntu and macOS virtual machines, local MLX models, Kubernetes, FluxVM and Kairon, in one native app for Apple silicon.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/app-dark-home.png">
  <img src="docs/ux/app-light-home.png" alt="The Velora home pane: memory, gateway and a setup checklist (demo data)." width="100%">
</picture>

*Demo data. Light and dark captures of the panes are in [`docs/ux/`](docs/ux/).*

<a id="download-the-30-day-trial"></a>

## Quickstart

```bash
brew install --cask zyvorai/tap/velora
```

Or download the DMG and its `.sha256` from the [latest release](https://github.com/zyvorai/velora/releases/latest), verify it and drag Velora to Applications. It is signed with our Developer ID and notarized by Apple.

```bash
cd ~/Downloads && shasum -a 256 -c Velora-*.dmg.sha256
```

The app runs without a key. You need an Apple silicon Mac (M1 or newer; Intel Macs are not supported) on macOS 26 or later, with about 10 GB free disk for a Linux guest and about 17 GB more for a macOS guest. See the [install guide](docs/INSTALL.md).

## What you get

| Feature | What it does |
|---|---|
| **Machines** | Boot Debian, Ubuntu or macOS in one click on Apple's Virtualization framework. Snapshots and restore, clones with a fresh identity, suspend and resume, shared folders, Rosetta, port forwards on `127.0.0.1`. |
| **Console and Command** | A live serial console, a command box with exit codes, and file upload and download, through a small guest agent on virtio-vsock. |
| **Models and endpoints** | MLX models on your GPU behind an OpenAI-compatible gateway with keys, versions and rollback. Nothing leaves your Mac. |
| **LoRA fine-tuning** | Checkpoint, pause, resume and yield to inference. |
| **Kubernetes** | k3s clusters of Velora Ubuntu VMs. Verified for a single node; multi-node join is not verified. |
| **FluxVM and Kairon** | FluxVM images, snapshots and clones from the app; Kairon registers this Mac as a Kubernetes Node. |
| **Fleet** | A card per Mac with memory, heat, disk, Thunderbolt links and RDMA. |

## Trial and licence

- The app is under the [Zyvor Production Licence v2.0](LICENSE) with the [Free Use Addendum](FREE-USE-ADDENDUM.md). Releases already published keep the terms they were published with.
- A free 30-day trial key is available from sales@zyvor.dev. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md).
- Production business use needs **Velora Pro: INR 7,299 per Mac per year incl. 18% GST in India (about US$74 excl. tax outside India)**. [Buy Velora Pro](https://zyvor.dev/buy#velora) (or the [payment page](https://rzp.io/rzp/cjooj55V)); start with the free 30-day trial above. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. Fleet and Enterprise: sales@zyvor.dev.
- macOS guests are licensed by Apple, not by Velora: [MACOS-LICENSING.md](MACOS-LICENSING.md).
- This website and documentation are Copyright 2026 Zyvor AI Labs, all rights reserved ([LICENSE](LICENSE)).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install guide](docs/INSTALL.md) · [Tutorials](docs/tutorials/README.md) · [How it works](docs/how-it-works.md) |
| Integrations | [FluxVM](docs/fluxvm.md) · [Kairon](docs/kairon.md) · [Kubernetes](docs/kubernetes.md) |
| Background | [What is verified](docs/RELEASE.md) · [Client overview (PDF)](docs/Velora-Client-Overview.pdf) · [Security](SECURITY.md) |

Report a problem: [open an issue](https://github.com/zyvorai/velora/issues/new?template=bug_report.md) with your Mac model, macOS version and Velora version.

The Velora source code is private.

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Velora Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
