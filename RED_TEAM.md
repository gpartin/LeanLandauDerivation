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

## Critical gap

The resolved family changes its occupied density with wave number at every
finite grid size. Lean proves this explicitly for wave numbers 1 and 2. Its
infimum is therefore not yet the Landau critical speed of one physical
medium. The fixed-background theorem supplies an upper obstruction only.
A lower bound for *all* excitations on one background is missing. A numerical
screen suggests the fixed-background slow phase speed can fall below its
long-wave sound speed at finite pitch; the proposed shortcut of identifying
the two speeds would be unsafe.

## Claim boundary

The moving receiver is a phase comparator, not an action-derived moving
obstacle. No theorem proves emission, draglessness, nonlinear persistence,
or a quantum superfluid. Exact native modes are first variations about
occupied histories. Continuum convergence is pointwise at fixed resolved
wave number; no uniform full-band result is claimed.

The proof build and axiom audit pass with the exact pinned providers. There
are no `sorry` declarations or added axioms in the proved handoffs. Keep this
as a research result until the common-background full-spectrum and
source-transfer gates are proved; do not port it to LeanPool as Landau closure.
