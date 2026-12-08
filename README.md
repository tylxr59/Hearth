<p align="center">
  <img src="assets/logo.png" alt="Hearth logo" width="96" height="96">
</p>

<h1 align="center">Hearth</h1>

<p align="center">
  Local Home Assistant control for Nest Gen 2 thermostats, without Google's cloud.
</p>

<p align="center">
  <a href="https://github.com/tylxr59/Hearth/releases/latest">Latest release</a> ·
  <a href="docs/installation.md">Install guide</a> ·
  <a href="docs/technical.md#whats-tested">What's tested</a> ·
  <a href="LICENSE">MIT License</a>
</p>

---

Google ended cloud support for older Nest Learning Thermostats. Hearth keeps yours working locally: a one-time USB setup points the thermostat at your own Home Assistant instance instead of Google's servers, speaking the Nest's native protocol over your local network. The Nest's own dial, display, schedule, and HVAC control loops stay untouched. Hearth only replaces the cloud backend.

<p align="center">
  <img src="assets/screenshot.png" alt="Hearth thermostat card in Home Assistant" width="720">
</p>

> [!WARNING]
> **Experimental preview.** Hearth works on the maintainer's own thermostat, but full stock-Nest setup hasn't been tested end-to-end yet, and whole-flash restore has never been tested. Only try this if you're comfortable being an early tester. See [what's tested](docs/technical.md#whats-tested).

## Highlights

- **Native Home Assistant control.** Mode, target temperature, current temperature/humidity, Eco mode, and device settings reported by your Nest.
- **Schedules, weather, and NTP.** Read or replace the Nest's weekly schedule (with automatic backups), feed outdoor weather from any HA weather entity, and point the Nest's clock at your own NTP server.
- **Fully local and reversible.** No cloud or account needed. Setup saves a full flash backup and includes `--restore` to put original files back.

## Requirements

- **Nest Learning Thermostat Gen 2** with **Display-2.6** and software **5.9.4-5** (check **Settings → Technical info** on the Nest; other models and versions aren't tested yet).
- **Home Assistant** with [HACS](https://hacs.xyz/) (tested on HA 2026.10).
- **Linux computer** with Python 3.12+, Podman, a **USB data cable** (not charge-only), ~7 GB free disk space, and about an hour for the one-time USB setup.

## Quick start

1. Download **`hearth-nest-installer.zip`** from the [latest release](https://github.com/tylxr59/Hearth/releases/latest) and extract it. (HACS downloads `hearth.zip` automatically.)
2. Pull the Nest display off its wall base and plug it into your Linux computer over USB.
3. Run the guided wizard from the extracted folder:

```sh
python3 provision.py
```

The wizard installs Hearth in Home Assistant, backs up your thermostat, builds a per-device kit, and asks before every write. To undo it later, run `python3 provision.py --restore` from the same folder.

If your Nest is already set up and you only need the HA integration, add `https://github.com/tylxr59/Hearth` as a custom **Integration** repository in HACS, install Hearth, and restart Home Assistant.

## Documentation

- [Install guide](docs/installation.md): requirements, wizard walkthrough, and HACS setup
- [Using Hearth](docs/usage.md): controls, Eco, schedules, weather, and device settings
- [Undo and recovery](docs/recovery.md): restoring original files or handling interrupted setup
- [Technical info](docs/technical.md): how it works, what's tested, security, and privacy
- [Advanced CLI](docs/advanced-cli.md): running setup steps by hand
- [Troubleshooting](docs/troubleshooting.md): common USB, network, and HA issues

When asking for help in Issues, never share your private setup folder, `commissioning.zip`, raw logs, or serial number. Hearth's **Download diagnostics** file in Home Assistant is safe to share. Report security issues via a [GitHub security advisory](https://github.com/tylxr59/Hearth/security/advisories/new).

## Acknowledgements and license

[NoLongerEvil](https://github.com/codykociemba/NoLongerEvil-SelfHosted) served as the protocol reference (Hearth is an original implementation), and [NestDFUAttack](https://github.com/exploiteers/NestDFUAttack) and the OMAP loader projects made USB boot research possible. See [THIRD_PARTY.md](THIRD_PARTY.md).

Licensed under [MIT](LICENSE), except the standalone offline NAND ECC verifier (`GPL-2.0-only`). Releases never include Nest firmware, per-device keys, or backups.
