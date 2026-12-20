# IASoft AI Usage Policy

IASoft's policy on using AI to write code, and the tool that checks repositories against it.

With the new policy, what matters is whether the code is understood, not who or what typed it (The old trust level based policy focused solely on who typed the code, e.g. `AI-Human-Map`). The [Insight-Map](docs/INSIGHT-MAP-SPEC.md) shows, for each section of a repository's code, the insight level it requires and which engineer holds it, and blocks changes that lack it. Authorship is recorded in commit trailers for bookkeeping and audits only (policy section 3.6).

| Path | What it is |
| --- | --- |
| [POLICY.md](POLICY.md) | The Insight Measurement & AI Usage Policy: how we decide whether code is understood well enough to build on, however it was written. |
| [tools/insight_map.py](tools/insight_map.py) | Generates and checks a repository's `Insight-Map.md`, which shows the insight level each section of the code requires and who holds it, and blocks changes that lack it. |
| [docs/INSIGHT-MAP-SPEC.md](docs/INSIGHT-MAP-SPEC.md) | How insight is recorded and verified, and how to set up the Insight-Map in a repository. |

This repository holds the reference copy of the tool. Repositories that use it copy it from here.

The AI-Human-Map, which measured each author's share of the code, is retired and superseded by the Insight-Map. Its last version is in this repository's history.

## License

The tools and specs (`tools/`, `docs/`, `.github/`) are licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT License ([LICENSE-MIT](LICENSE-MIT))

at your option.

`POLICY.md` is not covered by these licenses.
