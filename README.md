# Approov CLI — Scoop bucket

A [Scoop](https://scoop.sh) bucket for the **Approov CLI**, the command-line tool for managing
your Approov account, apps, devices, policies and secrets.

[![Bucket](https://img.shields.io/badge/scoop-bucket-blue)](https://github.com/approov/scoop-approov)
[![Latest release](https://img.shields.io/github/v/release/approov/approov-cli?label=approov%20cli&sort=semver)](https://github.com/approov/approov-cli/releases/latest)
[![Support](https://img.shields.io/badge/support-support%40approov.io-informational)](mailto:support@approov.io)

> [!NOTE]
> This repository contains **one manifest and nothing else** — no binaries and no source code.
> Scoop reads `bucket/approov.json` to learn where to download the CLI from and how to verify it.
> The binaries live in
> **[approov/approov-cli](https://github.com/approov/approov-cli/releases)**, which is the single
> origin for every Approov CLI download and all installation documentation.

---

## 📥 Install

```powershell
scoop bucket add approov https://github.com/approov/scoop-approov
scoop install approov
approov
```

Running `approov` with no arguments prints the installed version, then the list of commands.

Upgrade later with:

```powershell
scoop update approov
```

Remove it with:

```powershell
scoop uninstall approov
scoop bucket rm approov
```

## 💡 Why Scoop

Scoop installs **per-user into `~/scoop`, with no administrator rights and no UAC prompt**, and
puts `approov` on your `PATH` automatically. That makes it the right choice on a machine where
you cannot elevate — a common situation in managed corporate environments.

If you *can* elevate and would rather have a conventional system-wide install with an entry in
*Apps & features*, use the MSI instead. Every option is documented on the
[releases page](https://github.com/approov/approov-cli/releases/latest).

| You want | Use |
| --- | --- |
| Per-user, no admin rights | **Scoop** (this bucket) |
| System-wide, Apps & features entry, upgrades | **MSI** — see the [releases page](https://github.com/approov/approov-cli/releases/latest) |
| No package manager, place the binary yourself | **zip** — see the [releases page](https://github.com/approov/approov-cli/releases/latest) |

## 📦 What the manifest points at

`bucket/approov.json` references the published `approov-<version>-windows-amd64.zip`, pinned by
SHA-256. Scoop verifies that checksum on download, so a corrupted or substituted archive fails
before anything is installed.

The executable inside the archive is Authenticode-signed by Approov Limited. Every release also ships `SHA256SUMS` and a detached PGP signature
(`SHA256SUMS.asc`) if you want to verify independently — see
[verifying your download](https://github.com/approov/approov-cli#verify-your-download).

## 🔄 How this bucket is updated

The manifest is bumped automatically: each Approov CLI release opens a pull request here with
the new version and checksum, taken directly from that release's `SHA256SUMS` so the manifest
cannot disagree with what was published. A maintainer reviews and merges it, which is what makes
the new version available to `scoop update`.

You do not need to do anything for this — it is noted so the automated pull requests are not a
surprise.

## 🆘 Support

Questions or problems with the CLI or with this bucket:

**[support@approov.io](mailto:support@approov.io)**

Please include your Windows version, the CLI version (the first line printed by running `approov`
with no arguments), the command you ran and its full output. For a Scoop-specific problem, `scoop info approov` is useful too.

Issues are disabled here — this repository holds a single manifest, so
[support@approov.io](mailto:support@approov.io) is the right route for everything.

More about Approov: [approov.io](https://approov.io) ·
[documentation](https://approov.io/docs/) ·
[all downloads](https://github.com/approov/approov-cli/releases/latest)
