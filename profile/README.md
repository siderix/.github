# Siderix

**From software to silicon.** [Siderix](https://siderix.io) is a software-to-hardware compilation and verification platform that deterministically turns standard software into synthesizable RTL for FPGAs and ASICs—complete with co-simulation and co-verification against the source software.

> **Why *Siderix*?** The name comes from *Σίδηρος* (*sídēros*), Greek for *iron*: the conversion of software into hardware, forged with the strength and durability of iron. It is also a nod to **Rust**—iron's natural counterpart, and both Siderix's implementation language and its primary frontend.

## Open Source

We publish a growing series of open-source hardware demos built end-to-end with Siderix, demonstrating real-world systems compiled directly from software into synthesizable RTL.

| Repository | Domain | Description | License |
| :--- | :--- | :--- | :--- |
| [**siderix/soru**](https://github.com/siderix/soru) | Wireless | **SORU** (*Siderix O-RU*) — a 5G O-RAN Split 7.2x Category A radio unit targeting AMD RFSoC FPGAs, compiled from standard Rust to Verilog with no hand-written RTL. | GPL-3.0-or-later\* |
| [**siderix/sgames**](https://github.com/siderix/sgames) | Graphics | **SGAMES** (*Siderix Games*) — a standalone 1080p30 HDMI FPGA arcade console with 6 games targeting TUL PYNQ-Z2, compiled from Rust to Verilog with Siderix. | GPL-3.0-or-later |
| *More coming soon* | — | Additional open-source hardware demos built with Siderix are on the way. | — |

\* *Some repositories include components under additional licenses for ecosystem compatibility (for example, Linux kernel drivers under GPL-2.0). See each repository's `LICENSE` file for details.*

Our open-source projects are released under strong copyleft licenses (primarily **GPL-3.0**). You are free to use, study, modify, and redistribute them, provided that any distributed derivative works or products incorporating them comply with GPL-3.0's copyleft and source-code disclosure obligations.

## Commercial Licensing & Support

Need different licensing terms or want to use Siderix on your own workloads?

- **Commercial Licensing:** If you want to incorporate our open-source designs into proprietary hardware or commercial products without GPL-3.0 copyleft obligations, alternative commercial licenses are available.
- **Siderix Toolchain & Support:** To learn more about the Siderix compiler, request evaluation access, or discuss commercial support and collaboration, visit **[siderix.io](https://siderix.io)**.
