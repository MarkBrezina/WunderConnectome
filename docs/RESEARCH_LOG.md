# WunderConnectome

**Sequence prediction, recurrent models and streaming inference for the Wunder Fund Alpha Connectome competition.**

Mark Brezina · Updated 28 November 2026

## Final outcome

I finished at **rank 830**. Approximately 1,200 participants submitted solutions, within a wider field of roughly 6,000 participants. These counts and the placement are my record of the competition; an official result export is not included.

The project's value is the research process: investigating anonymised inputs, comparing additions with a recurrent baseline, documenting unsuccessful ideas and implementing a stateful prediction callback under runtime constraints.

## Review the work

- [Solution walkthrough](SOLUTION.md): features, model, inference and provenance.
- [Research process and selected results](PROCESS.md): what helped, what failed and what changed my interpretation.
- [Packaged inference code and weights](submission/): the available model artefact.
- [Full historical research log](docs/RESEARCH_LOG.md): the detailed experiments and references.
- [Professional portfolio](https://github.com/MarkBrezina/MarkBrezina).

## Result boundaries

| Record | Meaning |
| --- | --- |
| Rank 830 | Final competition placement, author-reported |
| Masked weighted correlation 0.646531 | Best recorded recipe on one common 300-sequence local research screen |
| Validation weighted correlation 0.653241 | Summary stored in `submission/MODEL.md` for the packaged model |

These are different records. The local scores are not final leaderboard scores, and cannot be compared without matching the sample and masking. The historical log discusses ensemble variants; the published entry point loads a single recurrent model. The exact final-submission-to-checkpoint mapping still needs its submission record.
