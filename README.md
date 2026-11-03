<div align="center">

# Dacheng Lu

**Engineering for work that lasts.**  
Automation · AI agents · Open source

[Website](https://www.dev-lu.com/) · [Selected projects](https://www.dev-lu.com/#projects) · [Contact](mailto:mail@dev-lu.com)

</div>

I build practical tools for long-running work: keeping context, making execution recoverable, and connecting useful knowledge with its sources.

## Three projects, one direction

| Project | Purpose | Start here |
| --- | --- | --- |
| [Longhaul · 远航](https://github.com/dacheng-lu/longhaul) | Coordinate exploratory work, decisions and evidence across sessions. | [Checkpoint example](https://github.com/dacheng-lu/longhaul/blob/main/docs/first-checkpoint.md) |
| [Makeextreme · 登峰](https://github.com/dacheng-lu/makeextreme) | Run known-stage pipelines, check artifacts and resume after interruption. | [Recovery test](https://github.com/dacheng-lu/makeextreme/tree/main/examples/video_pipeline) |
| [FlowLore · 流谱](https://github.com/dacheng-lu/flowlore) | Find traceable automation sources, patterns and recipe drafts. | [Browse the catalog](https://github.com/dacheng-lu/flowlore/blob/main/docs/CATALOG.md) |

Each project is independent. The [offline release digest example](https://github.com/dacheng-lu/flowlore/tree/main/examples/release-digest) illustrates their roles with fictional data and a manually scripted handoff; no shared adapter is built in.

## In practice

In a documented Makeextreme video pipeline test, the runner was interrupted during OCR. After restarting, all **7 of 7 artifacts** matched an uninterrupted run byte for byte. The result applies to the documented setup; it does not guarantee deterministic transcription or every future run. [Explore the test](https://github.com/dacheng-lu/makeextreme/tree/main/examples/video_pipeline).

[English · 中文 · Deutsch on dev-lu.com](https://www.dev-lu.com/)
