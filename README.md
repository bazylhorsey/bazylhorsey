<p>
<a href="https://bazylhorsey.github.io">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bazylhorsey/bazylhorsey/HEAD/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bazylhorsey/bazylhorsey/HEAD/banner-light.png">
  <img alt="AI that has to work in production. Serial startup executive and two-time VC-backed CTO, Chicago." src="https://raw.githubusercontent.com/bazylhorsey/bazylhorsey/HEAD/banner-light.png" style="max-width: 100%;">
</picture>
</a>
</p>

I build production AI from zero and keep it running on customer sites, where the devices, the network and the IT team all belong to someone else. I set the mission, hire the team that writes most of the code, and still build core pieces myself.

### Arvist, CTO, 2023 to 2026
Vision AI for quality inspection and safety. Techstars '22, then a $4M seed led by Rackhouse.

| 20 | 9 | 3× | 131 | 26 ms |
|:--|:--|:--|:--|:--|
| customer deployments from the first commit | engineers, grown from just me | team throughput, to about 300 merged PRs a quarter | releases in one quarter | per inference, down from 400 ms |

- Took the platform from its first commit to five product lines.
- Ran engineering team with agents doing code review and site diagnosis.
- Designed and built the first claims agent (Claude over MCP). It grew into its own product line, Claims Management.
- Still hand-built core pieces that shipped: the encrypted edge OS installer, direct WMS/ERP integrations, the alerting service and the original CI/CD.
- Used frontier models for reasoning and small in-house models where latency and cost matter.
- As CISO, led ISO 27001:2022 certification and SOC 2 Type I readiness from zero.
- Sole technical lead on a DoD-funded MxD ergonomic safety AI project.

Before Arvist: CTO at Koloni, a smart-locker IoT company backed by Jason Calacanis, and CEO of Levity, a software studio that built client apps. Full history in my [resume (PDF)](https://bazylhorsey.github.io/Bazyl_Horsey_Resume.pdf).

### Open source

| Project | What it is |
|:--|:--|
| [Jorn](https://github.com/bazylhorsey/jorn) | Elm web framework, now at 1.0. Write the UI once, then decide at deploy time whether each piece runs in the browser, on a server or as a static site. My site runs on it. |
| [memkv](https://github.com/bazylhorsey/memkv) | Key-value store inside PostgreSQL 17 to 19, written in C. Strings, counters, hashes, sorted sets, lists, TTLs and rate limits in shared memory, committing in the same transaction as your rows. |
| [mcp-server-obsidian](https://github.com/bazylhorsey/mcp-server-obsidian) | MCP server for Obsidian vaults: notes, search, the link graph, canvas and Dataview-style queries. Reads the vault folder directly, no plugin. On npm. |
| [linear-to-github](https://github.com/bazylhorsey/linear-to-github) | Moves a Linear workspace to GitHub Issues with comments, sub-issues, statuses and files. Plans like Terraform and picks up where it left off. On npm. |
| [prompt-rust](https://github.com/bazylhorsey/prompt-rust) | Python's `input()` for Rust, on crates.io. Grew out of my request in [rust-lang/rust#117852](https://github.com/rust-lang/rust/issues/117852), and now my API change proposal to bring it into std, [libs-team#970](https://github.com/rust-lang/libs-team/issues/970). |
| [iroh-odin](https://github.com/bazylhorsey/iroh-odin) | Odin SDK for [iroh](https://iroh.computer): dial a peer by public key and get a direct, encrypted QUIC connection. |

Upstream fixes merged in [Roboflow Inference](https://github.com/roboflow/inference/pull/3486), [Lustre](https://github.com/lustre-labs/lustre/pulls?q=is%3Apr+author%3Abazylhorsey), [Frigate](https://github.com/blakeblackshear/frigate/pull/14854) and the [async FastAPI + SQLModel template](https://github.com/vargasjona/fastapi-alembic-sqlmodel-async/pulls?q=is%3Apr+author%3Abazylhorsey), plus PRs to the [Roboflow Python SDK](https://github.com/roboflow/roboflow-python/pull/605) and [iroh-c-ffi](https://github.com/n0-computer/iroh-c-ffi/pull/90).

### Writing

- [The Distracted Forward Deployed Officer](https://bazylhorsey.github.io/writing/distracted-forward-deployed-officer/): forward deployed engineering from the floor, with a nine-point playbook.
- [A Phantom Zone for AI](https://bazylhorsey.github.io/writing/phantom-zone-for-ai/): booting an air-gapped GPU node that must prove itself before it sees a model or data.
- [Escapes Multiply](https://bazylhorsey.github.io/writing/escapes-multiply/): an interactive analysis of what computer vision is worth next to human inspectors.
- [The Passion of the Wheel](https://bazylhorsey.github.io/writing/passion-of-the-wheel/): mathematicians, musicians, and the machine that took the part we wanted to keep.
- [Frontiers in Sustainability, 2024](https://doi.org/10.3389/frsus.2024.1416964): green logistics in the turkey supply chain (second author).

Podcasts: [BetterTech](https://youtu.be/EaAD5_CzLFk), [Software Leaders Uncensored](https://youtu.be/mk7CKtatU8U), [Deep Learning Leaders](https://encord.com/deep-learning-leaders/). More at [bazylhorsey.github.io](https://bazylhorsey.github.io).
