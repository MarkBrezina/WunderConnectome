# Solution walkthrough

[Overview](README.md) · [Research process](PROCESS.md)

This describes the code currently present under `submission/`. The final competition placement is author-reported; the repository does not yet contain a submission receipt mapping that placement to a file hash.

## Input processing

[`lobfeat.py`](submission/lobfeat.py) constructs 225 values per row:

- 112 input values supplied by the competition.
- 112 first differences, set to zero on the first row of each sequence.
- One time value, `log1p(step) / log1p(20000)`.

Non-finite input values are replaced with zero. Stored centring/scaling parameters are applied, followed by `asinh` compression and clipping. The saved parameters are loaded at inference; the callback does not fit a scaler on the incoming evaluation sequence.

The comments explain why this version avoids treating the encoded inputs as directly comparable raw prices and volumes. Numerical ordering is not enough to reconstruct exchange depth or price semantics.

## Recurrent model

[`netstep.py`](submission/netstep.py) implements an input projection with SiLU, GRU recurrence and a prediction head using the hidden state and projected input. Predictions are rescaled and clipped to [-2, 2]. The available model note specifies one GRU layer, hidden size 128 and head size 64. **112 is the raw input count, not the documented hidden size.**

A NumPy implementation is available without PyTorch at inference. An optional Numba implementation follows the same gate equations, with fallback to NumPy if the compiled path cannot be constructed. Full numerical parity and competition-budget timing should be checked on the submitted model and target hardware; comments containing timing estimates are not new benchmark measurements.

## Callback lifecycle

[`solution.py`](submission/solution.py) loads saved weights and preprocessing, checks feature dimensions and retains state between rows. A new sequence ID resets the feature history and recurrent state. Warm-up rows still advance both states; the callback returns `None` only after that update when a prediction is not requested.

The code also sets single-thread defaults for common numerical libraries before importing NumPy, reflecting the scorer's one-core constraint.

## Reproducibility boundary

Available artefacts are the entry point, feature code, inference implementation, saved weights, model note and submission archive. The full training pipeline, original data, all local experiment artefacts and a final submission receipt are not bundled here. The broader research log contains references to notebooks and files that are not present in this repository.

`MODEL.md` reports validation correlation 0.653240824858575, development correlation 0.45383084332033735 and best epoch 10. Preserve those as the packaged model's recorded summary. Do not substitute the higher local score of another sample or ensemble for its official competition result.
