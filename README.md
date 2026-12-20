# IASoft AI Usage Policy

IASoft's policy on using AI to write code, and the tools that check repositories against it.

| Path | What it is |
| --- | --- |
| [POLICY.md](POLICY.md) | The Insight Measurement & AI Usage Policy: how we decide whether code is understood well enough to build on, however it was written. |
| [tools/authorship_map.py](tools/authorship_map.py) | Generates and checks a repository's `AI-Human-Map.md`, which shows who wrote its code: AI models or IASoft engineers. |
| [docs/AI-HUMAN-MAP-SPEC.md](docs/AI-HUMAN-MAP-SPEC.md) | How the AI-Human-Map is measured, and how to set it up in a repository. |
| [tools/insight_map.py](tools/insight_map.py) | Generates and checks a repository's `Insight-Map.md`, which shows the insight level each section of the code requires and who holds it, and blocks changes that lack it. |
| [docs/INSIGHT-MAP-SPEC.md](docs/INSIGHT-MAP-SPEC.md) | How insight is recorded and verified, and how to set up the Insight-Map in a repository. |

This repository holds the reference copy of the tools. Repositories that use them copy them from here.

## License

The tools and specs (`tools/`, `docs/`, `.github/`) are licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT License ([LICENSE-MIT](LICENSE-MIT))

at your option.

`policy.md` is not covered by these licenses.
