# KNbO₃ — potassium niobate, a perovskite ferroelectric in its low-temperature rhombohedral form

*A Material a Day · entry 47 · 11 December 2026 · status: **known***

> **In one paragraph.** KNbO₃ is a well-known perovskite ferroelectric. Between 691 K and
> 263 K it passes through the same sequence of structures as BaTiO₃, from cubic to
> tetragonal to orthorhombic, and below 263 K it is rhombohedral (R3m), with niobium
> displaced towards a face of its oxygen octahedron, along the cube diagonal [1, 2]. This
> rhombohedral form is the structure the PBE database puts on the convex hull. It sits
> 57.1 meV/atom below K₃NbO₄ + KNb₃O₈ in `energy_runs_pbe` and 24.6 meV/atom below
> K₃NbO₄ + K₄Nb₆O₁₇ in `energy_runs_pbe_mp`. The two tables disagree because K₄Nb₆O₁₇, a
> phase seen in the laboratory, is missing from the first. The measured K₂O–Nb₂O₅ phase
> diagram has K₃NbO₄ and K₄Nb₆O₁₇ as the neighbours of KNbO₃ [12], which is the
> `pbe_mp` assemblage. Both margins are within the
> 65 meV/atom scatter of computed oxide formation energies, so the samples settle that
> KNbO₃ exists and the calculation does not. Measured against the 1973 neutron structure
> [1], PBE makes the cell 5.5 % too large in volume and the niobium off-centring about
> 10 % too large. The group's PBEsol phonon calculation lands within 1 % of the measured
> volume. The PBE table also lacks the orthorhombic room-temperature form and holds only
> an exaggerated tetragonal one, with c/a = 1.33 against a measured 1.02. KNbO₃ is made from K₂CO₃ + Nb₂O₅ at
> 1120–1370 K [2, 4] and melts incongruently at 1312 K [12]. The difficulty in practice is potassium loss, which leaves the
> hygroscopic K₄Nb₆O₁₇ [4]. That is the same phase the reaction tools predict to form
> first.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | KNbO₃ (potassium niobate, potassium metaniobate) |
| Alexandria id | `agm003128371` (PBE table) |
| Space group (PBE) | R3m, no. 160, Z = 1 (rhombohedral cell), 3 (hexagonal cell) |
| Cell (PBE, hexagonal setting) | a = 5.772 Å, c = 7.107 Å |
| Cell (PBE, rhombohedral) | a = 4.089 Å, α = 89.79° |
| Cell (measured, 230 K) | rhombohedral R3m, a = 4.016 Å, α = 89.817(9)°, neutron powder [1] |
| Volume per formula unit | 68.34 Å³ (PBE); 64.14 Å³ (PBEsol); 64.77 Å³ (measured cell [1]) |
| Density | 4.37 g cm⁻³ (PBE); 4.62 g cm⁻³ from the measured cell |
| Structure type | perovskite, rhombohedral (R3m) form, as in low-temperature BaTiO₃; prototype `ABC3_hR15_160_a_a_b` |
| Formation energy | −2.435 eV/atom (PBE) |

Wikipedia: [Potassium niobate](https://en.wikipedia.org/wiki/Potassium_niobate)

**Calibration of the cell.** The measured and computed rhombohedral cells, and the Nb–O
distances, compare as follows:

| | measured, 230 K [1] | PBE (`energy_runs_pbe`) | PBEsol (group DFPT run) |
|---|---|---|---|
| a (rhombohedral) | 4.016 Å | 4.089 Å (+1.8 %) | 4.003 Å (−0.3 %) |
| α | 89.817° | 89.79° | 89.89° |
| volume per formula unit | 64.77 Å³ | 68.34 Å³ (+5.5 %) | 64.14 Å³ (−1.0 %) |
| Nb–O, three short / three long | ≈ 1.890 / 2.141 Å | 1.914 / 2.190 Å | 1.900 / 2.113 Å |
| difference long − short | ≈ 0.25 Å | 0.28 Å | 0.21 Å |

The measured Nb–O distances were calculated here from Hewat's displacements along [111]
(Nb +0.078 Å, O −0.140 Å from the cubic positions [1]) with an undistorted octahedron and
the 0.18° shear neglected, so they carry about ±0.01 Å. PBE overshoots in the familiar
way for ferroelectric perovskites: a cell that is too large leaves more room for the
niobium to move off centre, and the off-centring and the volume feed each other. PBEsol
undershoots the off-centring a little. The error in the cell edge, 1.8 %, is at the top of the 0.5–2 % by which the
database documentation says PBE cells run long, and the coupling is the reason. The measurement is at
230 K and the calculations at 0 K, which accounts for a small part of the difference.

The CIF is [`KNbO3.cif`](KNbO3.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="K2O–Nb2O5–NbO section of the computed K–Nb–O phase diagram">
</picture>

The figure is the part of the K–Nb–O triangle between K₂O, Nb₂O₅ and NbO, which holds every
phase with K⁺ and niobium in oxidation states +2 to +5 (`energy_runs_pbe`). On the
K₂O–Nb₂O₅ edge PBE has four potassium niobates on the hull: K₃NbO₄, KNbO₃, KNb₃O₈ and
KNb₁₃O₃₃. KNbO₃ has tie lines to K₃NbO₄ and KNb₃O₈ along the edge, and to the reduced
niobates KNb₄O₆ and KNb₁₀O₁₈ inside the triangle.

| table | position of KNbO₃ | competing phases |
|---|---|---|
| PBE (`energy_runs_pbe`) | **57.1 meV/atom below** its competitors | K₃NbO₄ + KNb₃O₈ |
| PBE with Materials-Project settings (`energy_runs_pbe_mp`) | **24.6 meV/atom below** | K₃NbO₄ + K₄Nb₆O₁₇ |
| SCAN (`energy_runs_scan`, on PBEsol cells) | R3m not computed; the orthorhombic Amm2 form is lowest, 145.6 meV/atom below its competitors | — |

**Why the PBE tables disagree.** K₄Nb₆O₁₇ is on the `pbe_mp` hull (10.9 meV/atom deep)
and absent from `energy_runs_pbe`. With it, 7 KNbO₃ → K₃NbO₄ + K₄Nb₆O₁₇ is the reaction
that limits the margin, and the margin is smaller. Without it, the limiting reaction is
4 KNbO₃ → K₃NbO₄ + KNb₃O₈. K₄Nb₆O₁₇ is a real phase: it is the hygroscopic impurity that
forms when KNbO₃ loses potassium [4], and in the measured phase diagram it is the
neighbour of KNbO₃ on the niobium-rich side [12]. The `pbe_mp` number is therefore the one taken
against the right assemblage, and the `energy_runs_pbe` number is too deep by the
missing phase. The `pbe_mp` hull also holds Nb₁₂O₂₉, and its lowest Nb₂O₅ is a
different structure.

**Neighbours** (PBE, depth below their own competitors): K₃NbO₄ (Pmn2₁, 261.7 meV/atom),
KNb₃O₈ (Cmcm, 22.7), KNb₁₃O₃₃ (C2/m, 5.8), KNb₄O₆ (P4/mmm, 26.3) and KNb₁₀O₁₈ (P2₁/c, 29.8).
Near the hull: K₃Nb₈O₂₁ (2.4 meV/atom above), KNb₈O₁₄ (5.0 above) and K₄Nb₂O₇ (22.6 above).

**Against the measured phase diagram.** Reisman and Holtzberg mapped the K₂CO₃–Nb₂O₅
system by differential thermal analysis (about 500 runs, temperatures to ±5 °C) and found
five compounds [12]. They identified them by composition only; the structures were left
for later work.

| measured [12] (mol % K₂O) | melting | `energy_runs_pbe` | `energy_runs_pbe_mp` |
|---|---|---|---|
| K₃NbO₄ (75) | congruent, about 950 °C (extrapolated; K₂O volatile) | on the hull | on the hull |
| KNbO₃ (50) | incongruent, 1039 °C (1312 K) | on the hull | on the hull |
| K₄Nb₆O₁₇ (40) | congruent, 1163 °C | **absent** | on the hull |
| KNb₃O₈ (25) | incongruent, 1234 °C | on the hull | on the hull |
| 3K₂O·22Nb₂O₅ (≈ 12, placed within 11.5–12.5) | incongruent, 1279 °C | no K₂O–Nb₂O₅ entry near this composition within 30 meV/atom of the hull | the same |
| — | — | KNb₁₃O₃₃ (7.1) on the hull | KNb₁₃O₃₃ on the hull |

On the potassium-rich side the measured diagram shows a eutectic between KNbO₃ and
K₃NbO₄ at 66.5 mol % and 845 °C, and one between K₃NbO₄ and K₂CO₃ at 89 mol % and 794 °C.
The measured neighbours of KNbO₃ are K₃NbO₄ and K₄Nb₆O₁₇, the assemblage that sets the
`pbe_mp` margin. `pbe_mp` holds all four of the well-defined compounds; `energy_runs_pbe`
misses K₄Nb₆O₁₇, which melts higher than KNbO₃ and is not a marginal phase. Neither table
has the niobium-rich phase near 12 mol %. Both put KNb₁₃O₃₃ (5.8 meV/atom deep in
`energy_runs_pbe`) in the range 0–12 mol %, where the 1955 diagram shows only Nb₂O₅ and
the 12 % phase. Samples from 0 to 16 mol % were examined by X-ray diffraction, which
placed that phase between 11.5 and 12.5 mol % without fixing it, and no second compound
was reported below it. A margin of 5.8 meV/atom is far inside the oxide error, so this is
a disagreement to note, not a verdict on KNb₁₃O₃₃; later work on this corner was not
searched. KNb₅O₁₃
(16.7 mol %) and K₃Nb₇O₁₉ (30 mol %), 5.0 and 2.2 meV/atom above the `pbe_mp` hull, were
not seen in 1955 either.

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" width="760" alt="KNbO3 (R3m) viewed along a and along the polar c axis: corner-sharing NbO6 octahedra and potassium">
</picture>

*NbO₆ octahedra (cyan) and potassium (purple), viewed along the hexagonal a axis (left,
polar axis vertical) and down the polar axis (right); hexagonal cell, 2 × 2 × 1. K–O
contacts are not drawn.*

| site | Wyckoff (hexagonal) | coordination | distances (Å, PBE) |
|---|---|---|---|
| K | 3a | 12 O | 2.797 ×3, 2.889 ×6, 2.999 ×3 |
| Nb | 3a | 6 O, octahedron | 1.914 ×3, 2.190 ×3 |
| O | 9b | 2 Nb + 4 K | — |

The structure is a perovskite: NbO₆ octahedra share all six corners in three directions,
and potassium fills the twelve-coordinate cavities. The octahedra are not tilted. What
lowers the symmetry from cubic is a shift of niobium along one body diagonal of the
pseudocubic cell (the hexagonal c axis), which gives three short and three long Nb–O bonds,
and a smaller shift of potassium. All the niobium atoms move the same way, so the
crystal is polar. Hewat found that the oxygen octahedron moves as a rigid unit in all
three ferroelectric phases. The shift is along [001] in the tetragonal phase, along [011]
in the orthorhombic one and along [111] in the rhombohedral one [1].

**Polymorphs in the database.** Twenty-eight KNbO₃ structures are in the PBE table. The
ones within 20 meV/atom of the hull:

| structure | PBE, meV/atom above R3m | TugaFF, meV/atom above R3m | measured |
|---|---|---|---|
| R3m perovskite | 0 | 0 | below 263 K [1, 2] |
| R-3, ilmenite type (30 atoms) | 1.9 | — | none found |
| Cmcm (40 atoms) | 2.4 | — | — |
| Pnma (20 atoms) | 3.3 | — | — |
| Amm2 perovskite | **not in the PBE tables** | 0.2 | 263–498 K, the room-temperature form [1, 2] |
| P4mm, c/a = 1.04 | **not in the PBE tables** | 2.5 | 498–691 K [2] |
| P4mm, c/a = 1.33 (stored) | 6.8 | 14.5 | — |
| Pm-3m | not in the PBE tables (one unrelaxed entry, 3.4 eV above) | 14.1 | above 691 K [2] |
| P2₁/m | 17.2 | — | — |

The TugaFF column was computed here: the machine-learned potential relaxed the stored
R3m and P4mm structures, the Amm2 structure from the PBEsol table, a tetragonal and a
cubic perovskite. On that potential the four perovskite forms come in the measured order,
rhombohedral lowest, then orthorhombic, tetragonal and cubic. The differences, 0.2 to 14
meV/atom, are smaller than the potential's 9 meV/atom error against PBE, but they are
differences between nearly identical structures, which such potentials usually order
better than that. The only tetragonal entry in the PBE table is something else: a
"supertetragonal" cell with c/a = 1.335 and a volume of 78.5 Å³, 21 % above the measured
tetragonal cell (P4mm, a = 3.996 Å, c = 4.063 Å, c/a = 1.017 [7]). The orthorhombic form
is in the PBEsol table (`agm002563730`, a = 3.996 Å, b = 5.722 Å, c = 5.739 Å), 1.4 %
above the measured room-temperature volume (Bmm2 setting, a = 5.697 Å, b = 3.971 Å,
c = 5.72 Å [8]). The ilmenite-type R-3 form at 1.9 meV/atom is the structure PBE also puts
lowest for NaNbO₃. We found no report of it for KNbO₃; it sits within the error of the
perovskite.

**The family.** The rhombohedral R3m structure is on the PBE hull for BaTiO₃ (29.1
meV/atom deep), the one other perovskite with the same sequence of phases as KNbO₃ [3].
It is also on the hull for SrTiO₃ (36.5 meV/atom). SrTiO₃ is not ferroelectric in
experiment (general knowledge, not retrieved), so its R3m entry is a PBE artefact of the
same kind as the exaggerated off-centring here. KTaO₃ is cubic on the PBE hull, NaNbO₃
is ilmenite-type R-3, LiNbO₃ is in its own R3c type, and RbNbO₃ and CsNbO₃ are
non-perovskite structures.

## 4. Computed properties

### Electronic structure

| | gap |
|---|---|
| PBE (database) | 2.36 eV indirect, 3.20 eV direct |
| PBE (machine-learned, tuga-sp) | 2.44 eV |
| MBJ (machine-learned estimate from the structure, MAE 0.17 eV) | 3.21 eV |
| MBJ, SCAN, PBEsol (database) | not computed for this structure |
| measured, room temperature (orthorhombic) | 3.15–3.25 eV by absorption, ellipsometry and diffuse reflectance, collected in [3]; 3.22 eV [4] |

KNbO₃ is a closed-shell insulator (Nb⁵⁺, 4d⁰) with a gap between O 2p and Nb 4d states.
PBE underestimates the gap by about 0.9 eV against the measured value. The machine-learned
MBJ estimate, 3.21 eV, falls in the measured range. The measured gaps belong to the
orthorhombic room-temperature phase, not the rhombohedral one. A hybrid-functional study
quoted in [3] puts the rhombohedral gap 0.2 eV above the orthorhombic one, so the
comparison is not exact.

### Dielectric response (PBE, DFPT)

| | value |
|---|---|
| ε∞ (principal) | 4.96 (along the polar axis), 5.55, 5.55; average 5.35 |
| refractive index n = √ε∞ | 2.31 |
| Born charges (trace/3) | K +1.19, Nb +7.66 (6.73 to 8.12), O −2.95 (−5.98 to −1.42) |
| largest clamped-ion piezoelectric component | 0.31 C/m² |
| ε∞ in the PBEsol DFPT run | 5.62, 5.62, 5.21 |

The Born charges are the signature of a ferroelectric perovskite. Niobium carries +7.7
against a formal +5, and the oxygen in line with a Nb–O chain carries −6.0. Hewat
estimated "apparent ionic charges" of K +1.8 ± 0.3, Nb +7.5 ± 1.2 and O −3.1 ± 0.3 from
lattice-dynamics fits, and used them with his measured displacements to account for the
spontaneous polarization [1]. Niobium and oxygen agree with the DFPT values within his
error; potassium does not (1.19 against 1.8 ± 0.3). ε∞ is the electronic response only.
Because the PBE gap is too small, ε∞ is probably too large, and no measured refractive
index was retrieved to check it. The static permittivity of the rhombohedral phase is
measured at 200–300 [3]; that includes the lattice and is not comparable with ε∞.

### Charge transport (PBE band structure, constant relaxation time)

| | electrons | holes |
|---|---|---|
| density-of-states mass | 3.24 | 7.03 |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 1.21 | 1.75 |
| Seebeck, 10¹⁹ cm⁻³, 300 K | −424 μV/K | +516 μV/K |
| Seebeck, 10²⁰ cm⁻³, 300 K | −226 μV/K | +329 μV/K |

The branch-point energy lies 0.84 eV above the valence-band maximum. In a 3.2 eV
insulator these numbers say little about real conduction, which in KNbO₃ crystals is set
by defects and impurities. Crystals of different colour differ in conductivity: white
crystals grown from a potassium-rich melt had a resistivity of 5 × 10⁸ Ω cm, and the
coloured, partly reduced ones conducted better [12].
They are listed for completeness.

### Mechanical (machine-learned, from the PBE structure)

| | tuga-sp | EquFlashV2 elastic tensor (database) |
|---|---|---|
| bulk modulus | 104.7 GPa | 102.9 GPa |
| shear modulus | 29.9 GPa | 29.3 GPa (Voigt 48.6, Reuss 10.0) |
| Young's modulus | 82.1 GPa | 80.3 GPa |
| Poisson ratio | — | 0.37 |

The two models agree on the averages. The tensor is very anisotropic (universal
anisotropy index 19, smallest eigenvalue 4.4 GPa): one shear of the relaxed-ion tensor is
almost free. That is what one expects in a ferroelectric whose polarization can rotate
between nearly degenerate directions. It is also why the Reuss and Voigt shear moduli
differ fivefold. No measured elastic constants were retrieved; the measured ones would
belong to the orthorhombic phase in any case.

### Lattice dynamics (DFPT, PBEsol)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phonons_dark.png">
  <img src="phonons_light.png" width="640" alt="Phonon dispersion and projected density of states of rhombohedral KNbO3 (PBEsol, DFPT)">
</picture>

The group's DFPT calculation (Quantum ESPRESSO, PBEsol, on a PBEsol-relaxed cell) finds
the R3m structure dynamically stable in the harmonic approximation. The lowest frequency
on the grid, −2.7 cm⁻¹, is numerical noise. The top of the spectrum is 897 cm⁻¹ with the
LO–TO splitting included; the transverse optical modes at Γ lie between 177 and 567 cm⁻¹.
The machine-learned EquFlashV2 phonons on the PBE structure agree that it is stable
(highest frequency 861 cm⁻¹, Debye-like temperature 670 K). These numbers are PBEsol;
the rest of the entry is PBE. As a structure check, the PBEsol cell is 1.0 % below the
measured volume (section 1). The rhombohedral Raman spectrum has been measured [3], but
mode frequencies were not retrieved for a comparison.

### Not computed

- Electron–phonon coupling: not applicable (insulator).
- The spontaneous polarization from a Berry-phase calculation. Hewat's estimate for the
  rhombohedral phase from his displacements and apparent charges is 42 ± 4 μC cm⁻² [1].
- MBJ, SCAN and PBEsol properties of the R3m structure; the properties of the orthorhombic
  form, which is the one measured at room temperature.

## 5. Is it stable?

On the computed hull, yes. KNbO₃ is 24.6 meV/atom below K₃NbO₄ + K₄Nb₆O₁₇ in
`energy_runs_pbe_mp` and 57.1 meV/atom below K₃NbO₄ + KNb₃O₈ in `energy_runs_pbe`. The
second table lacks K₄Nb₆O₁₇ (section 2), so 24.6 is the better number. SCAN, on PBEsol
cells, has the orthorhombic form 145.6 meV/atom below its competitors, but it did not
compute the R3m structure.

**Against the error.** Computed formation energies of oxides scatter by 65 meV/atom
against calorimetry (median deviation; bias +5 meV/atom, 82 compounds). Both margins are
smaller than that, so the calculation alone does not decide. Nb₂O₅ itself is overbound by
224 meV/atom in `pbe_mp`. This does not enter the margin of KNbO₃ against K₃NbO₄ +
K₄Nb₆O₁₇, but it does enter every route that starts from Nb₂O₅. No measured formation
enthalpy of KNbO₃ was found to check the error directly. The preparations [2, 4] settle
that it exists.

**At temperature.** The tool that adds vibrational free energy turns the margin around.
It gives −12.2 meV/atom at 300 K, then +12.6 at 873 K, +21.1 at 1073 K and +29.5 at
1273 K above K₃NbO₄ + K₄Nb₆O₁₇, with a phonon scatter of 7–18 meV/atom. Taken literally,
KNbO₃ would decompose above roughly 600 K. That is contradicted by experiment. KNbO₃
is calcined at 1123–1373 K [2, 4], and the measured phase diagram has it as a solid
between K₃NbO₄ and K₄Nb₆O₁₇ from room temperature up to its incongruent melting at
1312 K [12]. The cause is visible in the
output. K₄Nb₆O₁₇ has no phonons in the database, and its vibrational free energy is a
Neumann–Kopp estimate built from its neighbours. The result therefore says nothing about
KNbO₃ beyond the 0 K margin.

**Oxygen and potassium potentials.** At 0 K, KNbO₃ is stable down to the lowest oxygen
potential scanned (−4 eV), so a reducing furnace gas does not reduce it on these numbers.
In practice KNbO₃ loses a little oxygen near its melting point: crystals grown there lost
about 0.1 % in weight and came out dark blue to black, and slow cooling in oxygen gave
pale yellow to white crystals [12]. A hull of line compounds cannot describe so small an
oxygen deficit, so the two statements do not conflict.
The upper end, −0.05 eV, is set by potassium polyoxides (KO₈, KO₄) on the computed hull.
We read those as a property of the table rather than of the chemistry: no potassium oxide
richer in oxygen than KO₂ is known (general knowledge, not retrieved). The same phases
make the contact table call air "reactive" and the reagent profile call K₂CO₃ unstable in
air. In potassium the window is wide, from −3.65 to −0.54 eV.

## 6. How to make it

**What is published.** The standard route is the solid-state reaction of K₂CO₃ with Nb₂O₅:

- Kawamura and co-workers mixed K₂CO₃ and Nb₂O₅ in the stoichiometric ratio, precalcined
  at 1173 K for 1 h and calcined at 1373 K for 1 h, and refined the four structures from
  that powder [2].
- Pascual-González dried both reagents at 473 K for 24 h, ball-milled them in propanol,
  calcined twice at 1123 K for 4 h in covered alumina crucibles in air, and sintered
  at 1358 K [4]. The thesis states the two difficulties. Potassium evaporates during
  firing, and when K/Nb departs from 1 the hygroscopic phase K₄Nb₆O₁₇ forms. The sintering
  temperature is also close to the melting point [4].
- The melting is incongruent, at 1039 °C (1312 K), and the liquidus rises steeply on the
  niobium-rich side, so a charge short of potassium melts higher. Reisman and Holtzberg
  traced earlier, higher melting points to wet K₂CO₃ and to reaction with porcelain
  thermocouple sheaths [12].
- Single crystals cannot be grown from a melt of their own composition. Reisman and
  Holtzberg found 50–67 mol % K₂O (as K₂CO₃) the only suitable range, and grew their
  best crystals from 55 mol % in platinum, with oxygen bubbled through the melt [12].
  Platinum was attacked by melts above 67 mol %, where they used gold. Flux growth from
  KBO₂ in platinum has also been reported (abstract of a 2024 paper, not read in
  full [9]).

**Against the computed route.** The computed chemistry agrees with practice on the
reagents and on the problem.

**Routes on the hull** (closed system, no byproduct; 174 found; R6 order):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | K₃NbO₄ + K₄Nb₆O₁₇ | −24.6 | the decomposition read backwards; neither is a bottle |
| 2 | K₃NbO₄ + KNb₃O₈ | −57.9 | not bottles |
| 5 | K₃NbO₄ + Nb₂O₅ | −99.8 | |
| 8 | **K₂O + Nb₂O₅** | −357.4 | the composition of K₂CO₃ + Nb₂O₅ after CO₂ has left (R18) |

Fired as a closed charge, ½ K₂CO₃ + ½ Nb₂O₅ goes to KNb₃O₈ + K₂CO₃ + K₂C₂O₅ (−17.1
meV/atom), because the CO₂ cannot leave. That is why the carbonate route has to be
priced on its composition after the gas has gone, as K₂O + Nb₂O₅. The open crucible of
practice does exactly that.

**The path.** For K₂CO₃ + Nb₂O₅ at 1073 K the pathway model picks K₄Nb₆O₁₇ as the first
product (−357.9 meV per atom of target against −295.6 for KNbO₃, on the measured scale
with the oxide bias). The tool returned no residual driving force from that intermediate to the
target, which marks it as a possible dead end. In practice this is the phase
that appears when potassium is lost [4]. The model's pricing of K₄Nb₆O₁₇ rests on the same
Neumann–Kopp estimate as in section 5, so the agreement is suggestive, not a test.

**One route in practice.** Dry K₂CO₃ and Nb₂O₅, weigh them 1 : 1 with a small excess of
K₂CO₃, and calcine in a covered crucible in air. On the computed numbers:

- *Bottom of the window.* The Tammann temperature of K₂CO₃ is 582 K, and that of Nb₂O₅,
  the less mobile reagent, is 882 K. Laboratories fire charges of this kind at about
  1245 ± 223 K. The published calcinations, 1123–1373 K [2, 4], are in that range.
- *Top of the window.* K₂CO₃ melts at 1164 K and KNbO₃, incongruently, at 1312 K [12].
  The estimate from the computed phonons and shear modulus, 1211 ± 394 K, is consistent
  with the measured value. A calcination above 1164 K is a reaction with molten
  carbonate. With excess potassium a liquid appears already at 1118 K, the KNbO₃–K₃NbO₄
  eutectic [12], so the excess of carbonate should stay small.
- *Volatility.* At 1073 K in humid air, potassium leaves the carbonate as KOH and K₂(OH)₂
  vapour at a level the tool calls significant (an upper bound, with K₂O at unit
  activity). That is the potassium loss of practice [4]. A lid, dried reagents and a few
  percent excess of K₂CO₃ are the remedies.
- *Container.* On the contact table, KNbO₃ coexists with Pt, Au, Ag, Ni, ZrO₂ and MgO.
  Alumina reacts by −10.8 meV/atom, to K₄Nb₆O₁₇ + KAl₁₁O₁₇ + NbAlO₄. That is far inside
  the oxide error, and covered alumina crucibles are used in practice [4], so we read it
  as unresolved, with a hint that alumina may take up some potassium. Silica reacts by
  −33 meV/atom (to KNbSi₂O₇). Platinum is the safe choice, and it is what crystal growers
  use [9, 12], up to about 67 mol % K₂O in the melt; richer alkali melts attack it [12].
  The contact table covers solid KNbO₃ only and says nothing about those melts.
- *Margin at the firing temperature.* Not usable (section 5).

**Metathesis (tested).**

| charge | products | ΔE (meV/atom) |
|---|---|---|
| Nb₂O₅ + 2 KCl | no reaction | 0 |
| NaNbO₃ + KCl | no reaction | 0 |
| KNbO₃ + NaCl (the reverse) | NaNbO₃ + KCl | −34.2 |
| NbCl₅ + 3 K₂O | KNbO₃ + 5 KCl | −1012 |
| K₃NbO₄ + ½ NbOCl₃ + ¼ Nb₂O₅ | ½ KNbO₃ + 1.5 KCl + ¼ K₄Nb₆O₁₇ | −238.8 |

Halide exchange runs the wrong way. Potassium chloride does not convert Nb₂O₅ or NaNbO₃,
and KNbO₃ in a sodium chloride melt turns into NaNbO₃. A KCl flux is inert towards KNbO₃,
while NaCl, LiCl, CaCl₂ and BaCl₂ fluxes attack it. The only exchanges that run start from
niobium chlorides and a strong potassium base. K₂O is not a practical reagent and NbCl₅
hydrolyses in air (general knowledge, not retrieved), so metathesis is not a useful route
here.

**What the X-ray pattern would show.** The strongest computed lines of the R3m structure
(Cu Kα, hexagonal indexing) are at 2θ = 30.87° (101̄2, 100), 30.99° (21̄1̄0, 97), 21.74°
(101̄1, 87) and 44.31° (202̄2, 79). These lines belong to the low-temperature phase.
At room temperature the powder is orthorhombic [2, 4], and its pattern has to be compared
with the measured orthorhombic cell [8]. Impurities read as follows. K₄Nb₆O₁₇ means
potassium was lost, from too hot, too long or an open crucible [4]. K₃NbO₄, the computed
potassium-rich neighbour, would mean too much carbonate. Unreacted Nb₂O₅ means too cool.

**Hazards.** KNbO₃, K₂CO₃ and Nb₂O₅ are of low toxicity as powders, but the dusts are
irritants and K₂CO₃ is caustic when wet (general knowledge, not retrieved).

## 7. What it is good for

KNbO₃ is studied and used for three properties:

- **Piezoelectric ceramics without lead.** It is one end member of (K,Na)NbO₃, the most
  studied lead-free piezoceramic system [2, 3]. Ceramics of KNbO₃ alone are hard to
  densify for the reasons in section 6 [3, 4].
- **Nonlinear optics.** Phase-matched second-harmonic generation in KNbO₃ crystals was
  shown in 1968 [6]. Frequency doubling and sum-frequency mixing of semiconductor laser
  diodes into the blue (430–490 nm) has been demonstrated [5]. A metastable monoclinic phase
  stabilized by domain-wall strain in bulk crystals gives a second-harmonic response more
  than five times that of the orthorhombic phase [10].
- **Photorefractive and photoferroelectric work.** Iron-doped crystals are studied for
  photorefractive two-beam coupling [11], and solid solutions with a narrowed gap for the
  bulk photovoltaic effect [3, 4].

These uses all rest on the orthorhombic room-temperature phase. The rhombohedral phase of
this entry is the low-temperature ground state; its static permittivity is lower than
that of the other ferroelectric phases [3].

## 8. How this could be wrong

- **The margin.** 24.6 meV/atom (`pbe_mp`) or 57.1 meV/atom (`pbe`), against an oxide
  scatter of 65; not resolved by the calculation. The `pbe` margin is taken against the
  wrong assemblage, because K₄Nb₆O₁₇ is missing from that table.
- **The temperature dependence.** The sign change of the margin above about 600 K comes
  from an estimated vibrational free energy for K₄Nb₆O₁₇ and is contradicted by experiment.
  The firing-temperature margin should not be used.
- **The structure.** PBE exaggerates the polar distortion (volume +5.5 %, Nb–O spread
  0.28 against about 0.25 Å). Every property computed on the PBE structure inherits this:
  the gap, ε∞, the Born charges and the moduli. The PBE tables also lack the orthorhombic
  form and an ordinary tetragonal one. The energy order of the four perovskite phases was
  checked only with a machine-learned potential.
- **The measured comparisons.** The measured gaps and the uses refer to the orthorhombic
  phase. The rhombohedral cell is from 1973 at 230 K [1]; the Nb–O distances quoted for
  it were derived here from the published displacements. The measured phase diagram [12]
  is from 1955, by thermal analysis; it identifies its compounds by composition, not
  structure, and leaves the composition of the niobium-rich phase near 12 mol % uncertain.
- **Phonons** are PBEsol on a PBEsol cell; the other properties are PBE. The two cells
  differ by 6 % in volume.
- **Container and atmosphere** conclusions are 0 K energies, and the oxygen-rich end of
  the window rests on potassium polyoxides that we take to be artefacts of the table.
  All reaction energies are 0 K thermodynamics: favourable is not fast.

## 9. Literature

Searches (OpenAlex unless stated): "Hewat cubic tetragonal orthorhombic rhombohedral
ferroelectric transitions perovskite potassium niobate neutron powder profile refinement"
(5 hits; a 2017 DFT study of five KNbO₃ phases, abstract only, and reference 2);
"Hewat 1973 potassium niobate neutron powder Journal of Physics C" (Crossref, 5 hits:
reference 1 and Hewat's tetragonal paper); "KNbO3 rhombohedral phase low temperature
structure" (8 hits: calculations, ESR of defects in the rhombohedral phase, neutron
scattering on the orthorhombic phase, a 2017 study of a monoclinic phase in bulk crystals,
reference 10); "potassium niobate KNbO3 band gap optical absorption edge single crystal"
(8 hits: references 3, 4 and 9's sister paper on top-cooled solution growth); "enthalpy of
formation alkali niobates KNbO3 calorimetry" (4 hits, none with a measured enthalpy);
"thermochemistry enthalpy of formation KNbO3 NaNbO3 high temperature oxide melt solution
calorimetry" (0); "potassium niobate standard enthalpy of formation" (OpenAlex and
Crossref, 12 hits, none relevant); "K2O-Nb2O5 phase diagram KNbO3 melting K4Nb6O17" (4
hits: reference 9); "ilmenite-type KNbO3 non-perovskite polymorph" (6 hits, none on an
ilmenite KNbO₃); "KNbO3 nonlinear optical coefficients second harmonic generation single
crystal" (5 hits: references 5 and 6). The Crystallography Open Database index was
searched for KNbO₃ (five entries: tetragonal, orthorhombic, monoclinic nanowires, a
KNb₄O₆-type cell; no rhombohedral entry). Wikipedia was searched under KNbO3, potassium
niobate, potassium niobium oxide and potassium metaniobate; the page on potassium niobate
is linked under *Identity*.

1. A. W. Hewat, *Cubic–tetragonal–orthorhombic–rhombohedral ferroelectric transitions in
   perovskite potassium niobate: neutron powder profile refinement of the structures*,
   J. Phys. C **6**, 2559–2572 (1973).
   [doi:10.1088/0022-3719/6/16/010](https://doi.org/10.1088/0022-3719/6/16/010).
   **Full text read.** Rhombohedral R3m at 230 K (below the transition at 263 K):
   a = 4.016 Å (from Shirane et al. 1954), α = 89.817(9)°; displacements along [111]
   Nb +0.078, O −0.140, K −0.013(32) Å; rigid oxygen octahedra in all phases; orthorhombic
   Amm2 at 22 °C, a = 3.973, b = 5.695, c = 5.721 Å; apparent ionic charges K 1.8 ± 0.3,
   Nb 7.5 ± 1.2, O −3.1 ± 0.3; estimated polarization of the rhombohedral phase
   42 ± 4 μC cm⁻².
2. S. Kawamura, E. Magome, C. Moriyoshi, Y. Kuroiwa et al., *Electronic polarization in
   KNbO₃ visualized by synchrotron radiation powder diffraction*, Jpn. J. Appl. Phys.
   **52**, 09KF04 (2013).
   [doi:10.7567/jjap.52.09kf04](https://doi.org/10.7567/jjap.52.09kf04).
   **Full text read (pages 1–4).** Synthesis from K₂CO₃ + Nb₂O₅, 900 °C 1 h then 1100 °C
   1 h; structures at 800, 550, 300 and 140 K; transitions quoted at 691, 498 and 263 K.
3. D. Wang, G. Wang, Z. Lu, Z. Al-Jlaihawi, A. Feteira, *Crystal structure, phase
   transitions and photoferroelectric properties of KNbO₃-based lead-free ferroelectric
   ceramics: a brief review*, Front. Mater. **7**, 91 (2020).
   [doi:10.3389/fmats.2020.00091](https://doi.org/10.3389/fmats.2020.00091).
   **Full text read in part (pages 1–5 and 8–10).** History; transitions on heating at
   −10, 220 and 420 °C and on cooling at −55, 200 and 410 °C (Shirane et al. 1954);
   permittivity 200–300 in the rhombohedral phase; melting point 1039 °C from Reisman and
   Holtzberg (1955), whose K₂CO₃–Nb₂O₅ phase diagram it reproduces; measured gaps 3.15,
   3.2 and 3.25 eV; hybrid-functional gaps by phase (Schmidt et al. 2017).
4. C. Pascual-González, *Processing–composition–structure effects on the optical band gap
   of KNbO₃-based ceramics*, PhD thesis, Sheffield Hallam University (2017).
   [doi:10.7190/shu-thesis-00006](https://doi.org/10.7190/shu-thesis-00006).
   **Read in part (abstract, pages 34, 74 and 77).** Gap of KNbO₃ 3.22 eV; potassium loss
   gives hygroscopic K₄Nb₆O₁₇; reagents dried at 200 °C, calcined 850 °C + 850 °C in
   covered alumina in air, sintered 1085 °C; melting point quoted from Reisman and
   Holtzberg.
5. D. Fluck, P. Günter, *Efficient blue light generation by frequency doubling and
   sum-frequency mixing of laser diodes in KNbO₃*, CLEO/Europe (1996).
   [doi:10.1364/cleo_europe.1996.cfi2](https://doi.org/10.1364/cleo_europe.1996.cfi2).
   **Abstract read.**
6. S. K. Kurtz, T. T. Perry, *A powder technique for the evaluation of nonlinear optical
   materials*, J. Appl. Phys. (1968).
   [doi:10.1063/1.1656857](https://doi.org/10.1063/1.1656857). **Abstract read**:
   phase-matched second-harmonic generation in single-crystal KNbO₃ among others.
7. Crystallography Open Database, entry 1531431, KNbO₃, from reference 1 (tetragonal
   phase, measured at 270 °C). [cod/1531431](https://www.crystallography.net/cod/1531431.html). **Index record
   read**: P4mm, a = 3.996 Å, c = 4.063 Å.
8. Crystallography Open Database, entry 2310011, from L. Katz, H. D. Megaw, *The structure
   of potassium niobate at room temperature*, Acta Cryst. **22**, 639 (1967),
   [doi:10.1107/S0365110X6700129X](https://doi.org/10.1107/S0365110X6700129X).
   [cod/2310011](https://www.crystallography.net/cod/2310011.html). **Index record read**:
   Bmm2, a = 5.697 Å, b = 3.971 Å, c = 5.72 Å.
9. T. T. Doan, J. G. Fisher, J.-S. Lee et al., *Growth of KNbO₃ single crystals by the flux
   method using KBO₂ as a flux*, Inorganics **12**, 151 (2024).
   [doi:10.3390/inorganics12060151](https://doi.org/10.3390/inorganics12060151).
   **Abstract read.**
10. T. T. A. Lummen, J. Leung, A. Kumar et al., *Emergent low-symmetry phases and large
    property enhancements in ferroelectric KNbO₃ bulk crystals*, Adv. Mater. (2017).
    [doi:10.1002/adma.201700530](https://doi.org/10.1002/adma.201700530). **Abstract
    read.**
11. M. Amonson, *Multiple charge carrier species and their effects in photorefractive
    two-beam coupling in potassium niobate*, thesis, University of Dayton (2017).
    [OhioLINK ETD](https://etd.ohiolink.edu/acprod/odb_etd/ws/send_file/send?accession=dayton1512494096366019&disposition=inline).
    **Abstract read.**
12. A. Reisman, F. Holtzberg, *Phase equilibria in the system K₂CO₃–Nb₂O₅ by the method
    of differential thermal analysis*, J. Am. Chem. Soc. **77**, 2115–2119 (1955).
    [doi:10.1021/ja01613a025](https://doi.org/10.1021/ja01613a025). **Full text read.**
    Five compounds: K₃NbO₄ (congruent, about 950 °C extrapolated), KNbO₃ (incongruent,
    1039 °C), K₄Nb₆O₁₇ (congruent, 1163 °C), KNb₃O₈ (incongruent, 1234 °C), 3K₂O·22Nb₂O₅
    (incongruent, 1279 °C); eutectics KNbO₃–K₃NbO₄ 66.5 mol %, 845 °C and K₃NbO₄–K₂CO₃
    89 mol %, 794 °C; K₂CO₃ 891 °C, Nb₂O₅ 1486 °C; temperatures ±5 °C; crystal growth
    from 50–67 mol %, best at 55 mol %; resistivity of white crystals 5 × 10⁸ Ω cm; oxygen
    loss about 0.1 % near the peritectic.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, properties,
  hull, family, polymorphs), `energy_runs_pbe_mp` (second hull; routes, contact, window
  and temperature tools), `energy_runs_ps` and `energy_runs_scan` (the orthorhombic form),
  `dielectric_pbe`, `el_transport_pbe`, `elastic_pbe_equflashv2`,
  `phonons_pbe_equflashv2`. Phonons from the group's Quantum ESPRESSO DFPT calculations
  (PBEsol). Measured cells, transitions, gaps and preparations from references 1–4, 7 and
  8; the measured phase diagram, melting points and crystal growth from reference 12; the measured volume, density and Nb–O distances were computed here from reference 1.
  The perovskite polymorphs were relaxed with the TugaFF potential (tuga-ff-elec-v1).
- **Tools.** The group's reaction-graph tools (routes, pathway, window, contact,
  metathesis, hull at temperature, calorimetric error, melting estimate, volatility),
  tuga-sp property models, TugaFF, pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
