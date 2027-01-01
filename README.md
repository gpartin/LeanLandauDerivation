# LeanLandauDerivation

Research toward Landau's critical-velocity criterion from the exact V3.7
two-field C19 action. Lean proves that the *jointly prepared resolved family*
has a positive phase-speed infimum and a moving-receiver phase sign change.
For every fixed positive resolved wave number, exact live Ψ–χ native mode
witnesses approach its predicted speed in the provider's joint large-box,
near-threshold preparation limit.

On one *fixed* action-admissible critical χ background, Lean proves a
different answer: exact live first-variation positive-frequency modes have native phase
speeds arbitrarily close to zero. Zero is the greatest lower bound for
this axis branch, and every positive moving-receiver speed admits a mode
with negative phase rate on sufficiently large periodic boxes. This is a
large-box limit at fixed native lattice spacing, not a spatial continuum
refinement theorem.

Lean also proves a decisive scope limit: at a fixed finite grid, two distinct
resolved wave numbers in that family require different occupied χ backgrounds.
The positive family infimum is therefore not the critical velocity of one
live native medium. The fixed critical medium has a zero spectral threshold.
An additional fixed-background theorem supplies a one-sided bound: above
the occupied slow sound speed, exact live modes have negative moving phase.

The proof is a spectral and phase-readout result. It does not prove energy
emission by a moving source, drag-free transport, full finite-band stability,
or a physical quantum superfluid. Speeds use native lattice coordinates and
the centered time step; no wave-built SI-scale speed is claimed.

The research extension sharpens the prepared resolved-family result: it derives
the unique receiver-crossing pitch from the two action-derived dispersion
coefficients. For each receiver speed strictly above the prepared family's
critical speed and each positive resolved pitch, the receiver frequency is
negative below its unique crossing, zero at it, and positive above it.
Exact native live-mode witnesses reproduce either strict sign under
refinement. On the separate fixed critical background, one live mode per
sufficiently large box has negative phase rate for every receiver above any
chosen positive speed floor. These do not turn the prepared family into one
medium or prove physical drag.

See [stages and claim gates](DERIVATION.md).

Use the guarded Lean 4.37.0 C19Workspace research preflight with `--build`,
then the owner `verify.py` under those same exact package overrides. Do not
run bare Lake in an owner checkout.

[Support independent mathematical research](https://emergentphysicslab.com/sponsor)

## Research preprint

- [Published preprint v1.0](https://doi.org/10.5281/zenodo.25770484) and [concept DOI](https://doi.org/10.5281/zenodo.25770483).
- [Manuscript archive](paper/README.md) and [exact owner-verified source](https://github.com/gpartin/LeanLandauDerivation/tree/83b269dfb5469a6f4aa5e382cad78e07cacc17d2).
- Preprint reports the owner-verified mathematical scope, not LeanPool acceptance, peer review, or experimental confirmation.

## License

The Lean software is released under the [MIT License](LICENSE), as stated
in the existing source headers. The archived manuscript, PDF and original
illustration remain under their separate
[CC BY-NC-ND 4.0 license](paper/LICENSE.md).
