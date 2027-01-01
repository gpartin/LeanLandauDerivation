# Landau red-team review

## Proven

- The action-derived resolved Bogoliubov family has a positive phase-speed
  infimum. Lean derives the value from the two coefficients, not a supplied
  critical-speed parameter.
- Fixed resolved wave numbers have exact native live Ψ–χ first-variation
  witnesses, with frequency convergence under refinement. The moving phase
  readout changes sign on either side of the family infimum.
- On one fixed occupied background, a separate Lean theorem proves exact
  live slow-mode witnesses with negative moving phase for every receiver
  speed above that background's long-wave sound speed.
- On a second fixed, exact occupied background at the restoring threshold,
  Lean proves exact live first-variation positive-frequency axis modes with arbitrarily
  small native phase speed. Their speed set has greatest lower bound zero.
- The extended resolved proof establishes strict speed monotonicity, a unique
  crossing for each supercritical receiver, exact negative/positive sign bands,
  and convergence of strict native sign witnesses. The crossing is computed
  from the existing sound and dispersion coefficients; no velocity was fitted.
- On the fixed critical medium, one eventual live mode is negative for all
  receiver speeds above a chosen positive floor. This strengthens the prior
  pointwise receiver statement without changing the background.

## Critical gap

The resolved family changes its occupied density with wave number at every
finite grid size. Lean proves this explicitly for wave numbers 1 and 2. Its
infimum is therefore not yet the Landau critical speed of one physical
medium. The fixed-background theorem supplies an upper obstruction only.
A positive lower bound is impossible on the tested critical background:
the exact live axis branch alone has speeds tending to zero. A numerical
screen suggests the other fixed background's slow phase speed can fall below
its long-wave sound speed at finite pitch; the proposed shortcut of
identifying the two speeds would be unsafe.

## Claim boundary

The moving receiver is a phase comparator, not an action-derived moving
obstacle. No theorem proves emission, draglessness, nonlinear persistence,
or a quantum superfluid. The zero threshold is in native lattice units for
one marginal occupied background. Exact native modes are first variations
about occupied histories. Continuum convergence is pointwise at fixed
resolved wave number; no uniform full-band result is claimed.
The zero-speed witness uses larger and larger periodic boxes at fixed native
lattice spacing. It is a thermodynamic/long-wave limit, not continuum
refinement at fixed physical size. The theorem does not assert zero speed
is attained in any one finite box.
The action permits the critical background, but this proof does not show
that generic initial data select it or that its full nonlinear orbit is
stable. The native phase comparator is not yet an inhabitant-built clock
and ruler measurement.

The proof build and axiom audit pass with the exact pinned providers. There
are no `sorry` declarations or added axioms in the proved handoffs. The
zero-threshold spectral result is complete for the stated native axis
branch. Keep physical Landau emission and superfluidity claims open until
stability, source-transfer and operational readout gates are proved; do not
port this as physical Landau closure.

## Extension audit

The new crossing theorem applies to the jointly prepared family, so its
connected sign bands cannot be promoted to a fixed-medium phase diagram.
The native statements are eventual at each fixed positive resolved pitch,
not uniform in all pitches. The fixed-critical-band theorem quantifies over
all faster receivers for the same mode, but it still concerns first variations
and not emission or nonlinear orbital stability. The extension reuses the
exact V3.7 action-derived provider equations and adds no coefficient or
independent matter law.

## Accepted LeanPool scope

The project was accepted in LeanPool PR #1821 at immutable merge
`39cdfc714bacb61edaea3b4b3dbfbe9d95c10179`, with the registered challenge
for `C19Landau.critical_native_speed_glb`. The additional receiver-band
result `C19Landau.receiver_band_trichotomy` requires `criticalSpeed < v`
and `0 < ξ`. The reviewer amended only its card caption at
`5357c33bc4d73f0c47d1a8f682edd13a1160cb72`; all proof modules and exercises
were unchanged by that repair. The owner source and published preprint
snapshot remain intact. This acceptance is a formal spectral/phase result,
not evidence of physical Landau emission or transport.
