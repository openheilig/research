# builds — which binary answers which question

**Purpose:** Which of the seven Sacred builds to open for a given question.

Seven builds of Sacred were surveyed with the same battery. They are not
interchangeable: each lost or kept different things, and picking the wrong one
costs days.

The seven-build survey and the [eight-build corpus audit](../engine/decompilation-corpus.md)
answer different questions. Keep the staged Linux image distinct from the
installed one. Armalion evidence remains available while product work on
those builds is paused.

The seven survey entries are not the denominator for the
[eight original exports](../engine/decompilation-corpus.md). The survey
includes a German sibling compared by byte difference; the export audit
lists Gold ENG and RUS separately and includes the server.

| File | What |
|---|---|
| [build-survey.md](build-survey.md) | The survey and the rule that follows from it — what transfers between builds and what does not. |
| `armalion-script-api.tsv` | The script API recovered from the pre-release Armalion build, which still carries debug information retail lost. |
| [armalion-source-tree.md](armalion-source-tree.md) | Sacred's original source tree — 76 files, 259 methods, 80 classes — from the same build's assert strings. 25 of the classes are still in retail's RTTI. |
| `armalion-source-tree.tsv` | That tree as `module / file / class / method`. |
| `gold-linux-resource-comparison.tsv` | Resource-level comparison of the Gold and Linux builds. |

Read `build-survey.md` before opening a binary. The most common wasted day in
this project was measuring the right thing in the wrong build.
