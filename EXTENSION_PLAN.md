# Quantitative Landau extension

Finish line: at least 1,000 qualifying Lean lines with additional action-derived spectral results, a full guarded build, and owner axiom audit. The native V3.7 action and existing statements are unchanged.

Closest providers at owner HEAD e8413e4: `resolved_speed_formula`, `resolved_speed_strict`, `critical_speed_is_glb`, `native_speed_converges`, `native_receiver_positive_below`, `native_receiver_negative_above`, and `critical_live_modes_arbitrarily_slow_speed`. LeanBogoliubov supplies the occupied dispersion. The new implications are quantitative monotonicity, a sharp wavenumber crossing for each supercritical receiver, uniform finite-band margins and their native witnesses, and fixed-critical-medium receiver intervals. Import and test the provider declarations in compiled consumers.

Required gates: derive each new bound from the exact existing dispersion and live-mode witness; hold the action, coefficient, background and receiver readout fixed; verify finite and limiting statements separately; compile and audit all modules; count nonblank noncomment proof lines.

Disallowed mechanisms: fitted critical speed, imposed drag/emission law, combining the prepared family into one medium, interpreting a growing box as a fixed measured-scale continuum, or claiming nonlinear stability.

Claim boundary: native and resolved first-variation spectral sign results, not physical superfluid transport or dissipation. The 1,000-line threshold is a submission-format gate, not a physics theorem.

Discovery: `c19.py before` aborted on the unrelated registered LeanHiggsSelfCouplingDerivation checkout's missing HEAD. That is a coverage gap. Closest local declarations and pinned providers above were inspected manually; compiled `#check` and consumer applications are required below. No theorem absence is inferred from the failed scan.
