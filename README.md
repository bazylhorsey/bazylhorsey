I'm a two-time VC-backed CTO in Chicago, working on applied AI: agentic systems and physical AI. I build AI that has to work in production, then keep it running on customer sites where the cameras, the network and the IT team all belong to someone else. I write much of the code and hire the people who write the rest.

### Arvist, 2023 to 2026

CTO at a Techstars-backed vision AI company for quality inspection and safety, from pre-seed through a $4M seed led by Rackhouse.

- Took the platform from its first commit to about 20 customer deployments across five product lines. Over 90% of the incidents we chased came from site power, network or hardware.
- Brought agents and MCP into the platform. That work became its own product line, Claims Management, where agents compile inspection evidence into carrier claims and run disputes on SLA timers.
- Grew engineering from just me to nine engineers across time zones, with agents doing code review and site diagnosis. In one quarter we merged about 300 PRs and shipped 131 releases. Median time to close a bug went from 10.9 days to 3, and median first response to a customer was 3 minutes.
- Matched each model to its job: frontier models where reasoning is the product, small in-house models where latency and unit cost matter. Moving GPT-dependent detections in-house cut one feature's GPT spend 6x, and a new segmentation model took inference from 400 ms to 26 ms and GPU load at five stations from 100% to about 30%.
- As CISO, led ISO 27001:2022 certification and SOC 2 Type I readiness from zero.
- Was sole technical lead on a DoD-funded MxD ergonomic safety AI project. The pilot site became a paying customer.

Before Arvist I went from part-time software manager to CTO at Koloni (2019 to 2022), a smart-locker and mobility IoT company backed by Jason Calacanis, where I built the BLE SDKs and our own System on Module. I also co-founded Levity (2020 to 2021) and ran it as CEO. It was the first startup out of Buena Vista University's Foundry incubator.

### Open source

- [Jorn](https://github.com/bazylhorsey/jorn) (Elm): write your UI once and decide at deploy time whether each piece runs in the browser, on a server, or both. A pure Elm virtual DOM, a diff that runs anywhere, a tested JSON wire protocol, and server components over websockets. My site runs on it.
- [obsidian-mcp-server](https://github.com/bazylhorsey/obsidian-mcp-server) (TypeScript): an MCP server that gives Claude Desktop and other AI tools access to local and remote Obsidian vaults, with knowledge graph analysis, Dataview-style queries and Canvas editing.
- [memkv](https://github.com/bazylhorsey/memkv) (C): a Valkey-style key-value store inside PostgreSQL 19 shared memory, with TTLs, LRU eviction and exact rate limiting. It installs without `shared_preload_libraries` or a restart.
- [prompt-rust](https://github.com/bazylhorsey/prompt-rust) (Rust): Python's `input()` for Rust, on crates.io. It follows the input macros proposed in RFC 3799 and grew out of my std feature request, [rust-lang/rust#117852](https://github.com/rust-lang/rust/issues/117852).
- Upstream: merged fixes to QR code detection in [Roboflow Inference](https://github.com/roboflow/inference/pull/3486) and to the auth cookie pattern in [Frigate](https://github.com/blakeblackshear/frigate/pull/14854), and PRs to [Lustre](https://github.com/lustre-labs/lustre/pulls?q=is%3Apr+author%3Abazylhorsey).

### Writing

- [The Distracted Forward Deployed Officer](https://bazylhorsey.github.io/writing/distracted-forward-deployed-officer/): what forward deployed engineering looks like from the floor, with a nine-point playbook.
- [A Phantom Zone for AI](https://bazylhorsey.github.io/writing/phantom-zone-for-ai/): how to boot an air-gapped GPU node so the model and the customer's data never touch memory until the machine proves what it is.
- [Escapes Multiply](https://bazylhorsey.github.io/writing/escapes-multiply/): an interactive analysis of what computer vision is worth next to human inspectors in quality control.
- [The Passion of the Wheel](https://bazylhorsey.github.io/writing/passion-of-the-wheel/): on mathematicians, musicians, and the machine that took the part we wanted to keep.
- [Implementing concepts from green logistics in the turkey production supply chain](https://doi.org/10.3389/frsus.2024.1416964), Frontiers in Sustainability, 2024 (second author).

I've been a guest on [BetterTech](https://youtu.be/EaAD5_CzLFk), [Software Leaders Uncensored](https://youtu.be/mk7CKtatU8U) and [Deep Learning Leaders](https://encord.com/deep-learning-leaders/). More, including what people I've worked with say, is at [bazylhorsey.github.io](https://bazylhorsey.github.io).
