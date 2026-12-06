<div align="center">

# Dacheng Lu

**Engineering for work that lasts.**  
Automation · AI agents · Open source

[Website](https://www.dev-lu.com/) · [Selected projects](https://www.dev-lu.com/#projects) · [Contact](mailto:mail@dev-lu.com)

</div>

I build and test the parts of an agent’s harness that determine which inputs it accepts, when evidence needs checking again, and what work it can reuse.

## Three projects, one direction

| Project | Purpose | Start here |
| --- | --- | --- |
| [Longhaul · 远航](https://github.com/dacheng-lu/longhaul) | Coordinate exploratory work, decisions and evidence across sessions. | [Checkpoint example](https://github.com/dacheng-lu/longhaul/blob/main/docs/first-checkpoint.md) |
| [Makeextreme · 登峰](https://github.com/dacheng-lu/makeextreme) | Run known-stage pipelines, check artifacts and resume after interruption. | [First recovery example](https://github.com/dacheng-lu/makeextreme/blob/main/docs/first-recovery.md) |
| [FlowLore · 流谱](https://github.com/dacheng-lu/flowlore) | Find traceable automation sources, patterns and recipe drafts. | [Browse the catalog](https://github.com/dacheng-lu/flowlore/blob/main/docs/CATALOG.md) |

Each project is independent. The [offline release digest example](https://github.com/dacheng-lu/flowlore/tree/main/examples/release-digest) illustrates their roles with fictional data and a manually scripted handoff; no shared adapter is built in.

## In practice

**Source validation.** In a release-digest test, an input check rejected all nine malformed cases before any reached the model. [See the run summary](https://github.com/dacheng-lu/deck-llm-bench/blob/main/results/tests/format-schema-2026-11-20.json).

**Checkpoint recovery.** I interrupted Makeextreme during OCR and restarted the pipeline. The resumed run reused completed stages, and all seven artifacts matched the uninterrupted run byte for byte. [See the test record](https://github.com/dacheng-lu/makeextreme/blob/main/ARCHITECTURE.md).

[English · 中文 · Deutsch on dev-lu.com](https://www.dev-lu.com/)
