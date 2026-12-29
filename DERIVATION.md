# Landau spectral threshold from exact V3.7

## Starting point and discovery

The native law is C19Core `c4cc12f3c6b4e99cc7c6a2ce7bc9d0134d7729b7`:
the two complex triplets Ψ and χ with the sixth-power χ-density well,
directed C19 area bonds, full-vector χ spring and synchronous centered update.
No Landau dispersion, speed, or emission law is an action term. The controlling
framework is Paper 45 v40.5, also called FlatV37/V3.7 in Lean.

LeanBogoliubovDerivation `49bc04b5bfc5b7b417d068f0439aea312151efdf`
imports C19Core and LeanJeansDerivation
`2e951cf3c679f26bfd233023913093be4ff5c7f7`.
`C19Bogoliubov.bogoliubov_live_limit` yields, for each fixed positive resolved
axis wave number, an eventual exact two-field native mode whose measured slow
frequency squared converges to `soundSpeedSq*ξ²+dispersionCoefficient*ξ⁴`.
`C19Bogoliubov.bogoliubov_coefficients_positive` proves both coefficients
positive. This is a joint near-threshold preparation. It does not give one
fixed-occupation spectrum for every finite lattice pitch.

Local C19Workspace discovery ran before project creation. Its closest result
was the Bogoliubov occupied-wave theorem above. A public-source refresh
attempt could not resolve github.com from the sandbox; that is a coverage gap,
not evidence that no other formalization exists.

## Derivation and pass gates

1. Import the native action-derived Bogoliubov theorem. Compile an actual
   application of its exact live-mode witness and squared-frequency limit.
2. Derive the resolved positive-frequency-to-wave-number ratio from the
   positive coefficients, with no fitted critical speed.
3. Prove that every positive resolved wave number has ratio strictly above
   the sound speed, and that the infimum as wave number tends to zero equals
   the sound speed. This is an infimum across a jointly prepared family.
4. Transfer the statement to actual finite-grid first-variation modes in
   the correct order of quantifiers: fix the resolved wave number first,
   then enlarge the box while jointly preparing the background.
   Prove a diagonal witness if needed; do not claim uniformity over all
   wave numbers without a separate bound.
5. Red team the common-background bridge. Prove directly on the action's
   fixed critical occupied background that exact live modes exist at
   arbitrarily small positive rates and centered-time phase speeds. Derive
   the zero greatest lower bound for this native axis branch and the
   moving-phase witness for every positive speed. Keep the positive
   jointly prepared family result separate.
6. Audit axioms, source pins, units, common-history use and LeanPool
   significance. Port downstream only if the actual proved headline and
   qualifying source meet its bar. A successful local build alone is not a
   LeanPool submission gate.

The native cubes store Ψ and χ. The readout compares the centered-time
phase with a wave-number measured in lattice-coordinate units. It is a
native spectral diagnostic; an inhabitant-built clock and ruler and an SI
calibration have not been derived. The continuum object is the prepared
family's dispersion curve. The fixed critical-medium theorem instead
establishes a zero axis-branch spectral infimum on one exact history.

## Red-team boundary

The resolved curve gives a spectral Landau threshold for one branch. It
does not prove a full finite-Brillouin-zone minimum, absence of vortex or
other decay channels, an impurity coupling, drag-free motion, or quantum
many-body superfluidity. Those are separate dynamical claims.

## Verified result

`SpectralThreshold` proves the phase-speed formula, strict positive-wave-number
bound, long-wave limit and greatest-lower-bound characterization. The speed is
`sqrt(soundSpeedSq)` and no numerical value is supplied as an input.
`NativeThreshold` transfers the limit to actual live two-field mode witnesses
with the order fixed wave number, then refinement. It proves the threshold
can be approached by such native witnesses to any positive tolerance.
`MovingReceiver` proves the moving phase readout and the spectral sign change
at the derived speed. `NativeReceiver` gives exact native witnesses with the
same sign behavior on either side of the threshold.

`CommonBackground.distinct_native_preparations` proves that at any fixed
finite grid the imported family uses different χ densities for resolved
wave numbers 1 and 2. This blocks promotion of the family infimum to a
critical velocity for one native medium. The fixed-background acoustic
branches must be analyzed across the full axis band before that claim.

`FixedBackground.fixed_seed_superacoustic_witness` repairs one part of this
gap: on the same occupied background `|χ|²=144`, it proves that for every
speed above the action-derived slow long-wave speed, sufficiently large
periodic grids carry an exact live Ψ–χ mode whose moving phase rate is
negative. This is a rigorous upper obstruction on that background. It does
not supply the lower bound across every mode or prove energy emission.

`CriticalMedium` tests a second fixed, action-admissible occupied background
at the radial-restoring threshold `criticalDensity 0`. The exact acoustic
determinant is positive at zero temporal rate for any positive axis symbol
and negative at zero symbol for any small positive rate. Lean uses these
signs, continuity, the native determinant identity and the nonsingular
mode construction to prove exact live Ψ–χ modes at arbitrarily small
positive rates. It then transfers the result through the actual centered
phase readout: the native phase-speed set of this fixed axis branch has
greatest lower bound **zero**, and every positive receiver speed has a
negative-phase witness. No coefficient or speed was chosen to force zero.
The wavelength grows as the periodic box grows at fixed native lattice
spacing. This is an unbounded-box result, not a fixed-physical-scale `h → 0`
continuum theorem; an individual finite box can have a positive minimum.

The fixed critical background is marginal in its radial restoring block.
The theorem is a first-variation spectral result on one exact occupied
history. It does not establish stability of that history against all
nonlinear perturbations. It also does not derive a physical moving source
or energy emission. The earlier positive prepared-family threshold cannot
be promoted to a universal Landau velocity for the framework.

A numerical diagnostic on the fixed occupied background `|χ|²=144` found
its slow branch's phase speed decreases from about 0.622 near zero pitch to
about 0.447 at pitch 3. This is a screen, not a Lean certificate or a proved
global minimum. At the critical fixed background the slow speed trends to
zero at long wavelength in the same screen. Both checks reinforce that the
jointly prepared family infimum cannot simply be reused for a fixed medium.

The `receiverFrequency` and `nativeReceiverFrequency` definitions are phase
comparators for a chosen moving observer. They are not a new term in the
V3.7 action or a proof that a moving obstacle creates excitations. A full
finite-band spectral statement would require a different, uniform theorem.
