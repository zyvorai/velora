<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Velora: VMs and models on your Mac. Debian, Ubuntu, macOS, MLX and Kubernetes.">

<p align="center"><b>Your Mac as a small lab: Linux and macOS guests, local models and Kubernetes in one app.</b></p>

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

<table>
<tr>
<td width="50%" valign="top">

**Machines**<br>
Boot Debian, Ubuntu or macOS in one click on Apple's Virtualization framework. Snapshots and restore, clones with a fresh identity, suspend and resume, shared folders, Rosetta, port forwards on `127.0.0.1`.

</td>
<td width="50%" valign="top">

**Console and Command**<br>
A live serial console, a command box with exit codes, and file upload and download, through a small guest agent on virtio-vsock.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Models and endpoints**<br>
MLX models on your GPU behind an OpenAI-compatible gateway with keys, versions and rollback. Nothing leaves your Mac.

</td>
<td width="50%" valign="top">

**LoRA fine-tuning**<br>
Checkpoint, pause, resume and yield to inference.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Kubernetes**<br>
k3s clusters of Velora Ubuntu VMs. Verified for a single node; multi-node join is not verified.

</td>
<td width="50%" valign="top">

**FluxVM and Kairon**<br>
FluxVM images, snapshots and clones from the app; Kairon registers this Mac as a Kubernetes Node.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Fleet**<br>
A card per Mac with memory, heat, disk, Thunderbolt links and RDMA.

</td>
</tr>
</table>

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install guide](docs/INSTALL.md) · [Tutorials](docs/tutorials/README.md) · [How it works](docs/how-it-works.md) |
| Integrations | [FluxVM](docs/fluxvm.md) · [Kairon](docs/kairon.md) · [Kubernetes](docs/kubernetes.md) |
| Background | [What is verified](docs/RELEASE.md) · [Client overview (PDF)](docs/Velora-Client-Overview.pdf) · [Security](SECURITY.md) |

Report a problem: [open an issue](https://github.com/zyvorai/velora/issues/new?template=bug_report.md) with your Mac model, macOS version and Velora version.

The Velora source code is private.

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends. macOS guests are licensed by Apple, not by Velora: [MACOS-LICENSING.md](MACOS-LICENSING.md). This website and documentation are Copyright 2026 Zyvor AI Labs, all rights reserved ([LICENSE](LICENSE)).
