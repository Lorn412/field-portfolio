# Field tooling (portfolio)

**Daniil Koshelev** — field engineer. I build offline utilities that a person on site can run without a developer standing next to them.

This public page is the **showcase**. The real ISS kits stay in private repositories.

## What I ship

| Product | Job on site |
|---------|-------------|
| **ISSio** | Live USB: Capture / Deploy of Windows and Astra. One Safe path, kiosk UI, refuse imaging the kit itself. |
| **Service utility (ПНР / ОТК)** | Avalonia / Windows: ping, hostname, disks, drivers, SecurOS ID. Same version for Astra and Windows. |
| **SecurOS First Run** | Windows-only first-boot wizard: license key, UVSS template, hostname, apply. Not an MSI — a configurator on a thick image. |

## How I work

- Offline first: no apt/download on the object.
- Honest status: percent and errors a technician can act on, not a log dump.
- Prove on a stand (cold boot / soak), then publish to the issuance folder.

## Stack

C# / Avalonia, Python field kits, PowerShell publish, Linux live (squash/casper), Git.

## Contact

GitHub: [Lorn412](https://github.com/Lorn412)
