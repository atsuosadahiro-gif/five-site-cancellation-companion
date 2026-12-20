# Five-site cancellation of a cubic coefficient at every nonnegative baseline increment

Atsuo Sadahiro · [Hexagon 2612.04824v1](https://hexagonmath.org/2612.04824v1) · Verification package v1.0.0

## Reproduce the finite calculations

On GitHub, download the named release asset QSPACE-Unification-P3-v1.0.0.zip. Extract it into a writable directory. From the extracted root, use Linux x86-64, Python 3.12, GCC 14 with OpenMP, GNU core utilities and mpmath 1.3.0. Keep assertions enabled. See anc/README.md for precision requirements, coverage and the meaning of each output column.

    sha256sum -c SHA256SUMS
    cd anc
    sha256sum -c SHA256SUMS
    sh verify.sh
    sh extra.sh
    python3 direct.py >work/direct.log
    cmp reference/direct.log work/direct.log

The main run covers four-column independence at 148 even orders from 6 through 300. Path and window checks cover 118 even orders through 240. The 45-digit cross-check uses the same node inputs at seven selected orders. The finite computations do not settle necessity of five sites at zero increment above order 300.

## Provenance and license

The submitted main.tex, anc/results.csv and anc/trials.json are unchanged. The rest of the RC2 verification archive supplies code, instructions and reference data. RC2 labels identify the source revision. The top-level README, license and manifest were added for this distribution.

ChatGPT generated the principal mathematical arguments, computational checks and manuscript text. The author reviewed the purpose and main conclusions. Independent review is pending.

Atsuo Sadahiro (ORCID 0009-0007-0245-0426), 2026. CC BY 4.0. See LICENSE.
