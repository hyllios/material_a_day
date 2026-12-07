# SrMgB₂O₅ — strontium magnesium pyroborate, a known borate built from B₂O₅ pairs

*A Material a Day · entry 43 · 7 December 2026 · status: **known***

> **In one paragraph.** SrMgB₂O₅ is a known compound. Guo, Wu, Pan and co-workers grew
> crystals of it in 2014, solved its monoclinic P2₁/c structure, and found that it melts
> congruently, with one endotherm between 950 and 1025 °C [1]. A europium-doped powder
> was described in 2026 as a red phosphor [3]. The structure is built from B₂O₅ groups
> (two BO₃ triangles sharing one oxygen), magnesium and strontium. The computed cell is
> 3.6 % larger in volume than the measured one, the usual PBE excess, and the computed
> structure is the measured one. Magnesium has five oxygens in both: the paper calls the
> polyhedron an octahedron, but its own coordinates put the sixth oxygen 2.91 Å away
> (3.05 Å in PBE). The undoped compound transmits down to 190 nm, so its gap is above
> about 6.5 eV, at least 1.8 eV more than the PBE gap of 4.70 eV. PBE puts the compound on the convex hull of Sr–Mg–B–O in all three
> tables, but only 4–6 meV/atom below Mg₃(BO₃)₂ + SrB₂O₄ + Sr₂Mg(BO₃)₂. That is a tenth
> of the scatter of computed oxide formation energies against calorimetry, so the
> calculation does not settle stability; the crystals do. The published route is MgO,
> Sr(NO₃)₂ and H₃BO₃ in platinum, 500 °C and then 900 °C for three days [1]. On the
> computed hull the same charge falls 203 meV/atom once the gases have left.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | SrMgB₂O₅ (also written MgSrB₂O₅; Sr Mg [B₂O₅], strontium magnesium pyroborate or diborate) |
| Alexandria id | `agm003244562` (PBE table) |
| Space group (PBE) | P2₁/c, no. 14, Z = 4 (36 atoms in the cell) |
| Cell (PBE) | a = 6.596 Å, b = 5.380 Å, c = 12.109 Å, β = 102.32° |
| Cell (measured) | a = 6.478 Å, b = 5.327 Å, c = 12.048 Å, β = 102.805°, 296 K, single crystal [1] |
| Volume per formula unit | 104.95 Å³ (PBE); 101.35 Å³ (measured [1]) |
| Density | 3.38 g cm⁻³ (PBE); 3.50 g cm⁻³ (measured cell [1]) |
| Structure type | its own in the database (label `ABC2D5_mP36_14_e_e_2e_5e`, which it shares with unrelated compounds) |
| Formation energy | −2.731 eV/atom (PBE) |

**Calibration of the cell.** Against the single-crystal cell at 296 K [1]:

| | PBE | measured [1] | PBE − measured |
|---|---|---|---|
| a | 6.596 Å | 6.478 Å | +1.8 % |
| b | 5.380 Å | 5.327 Å | +1.0 % |
| c | 12.109 Å | 12.048 Å | +0.5 % |
| β | 102.32° | 102.81° | −0.5° |
| volume | 419.8 Å³ | 405.4 Å³ | +3.6 % |

The excess is anisotropic: most of it is along a and least along c. PBE overestimates the volumes of three
related borates by similar amounts:

| compound | measured cell (Å, °) | source | PBE volume − measured |
|---|---|---|---|
| Sr₂B₂O₅ | P2₁/c, 7.763, 5.3386, 11.875, β 92.64 (295 K) | [4] | +3.2 % |
| Mg₂B₂O₅ (suanite) | P2₁/c, 9.197, 3.1228, 12.303, β 104.26 | [5] | +2.9 % |
| CaMgB₂O₅ (clinokurchatovite) | P2₁/c, 12.329, 11.146, 5.519, β 101.62 | [6] | +1.9 % |

From these we had expected 407–412 Å³ before reading the paper; the measured 405.4 Å³
lies just below that range.

No Wikipedia page about this compound was found.

The CIF is [`SrMgB2O5.cif`](SrMgB2O5.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="SrO–MgO–B2O3 section of the computed Sr–Mg–B–O phase diagram">
</picture>

The figure is the SrO–MgO–B₂O₃ section of the Sr–Mg–B–O system, the plane that holds
every borate of Sr²⁺ and Mg²⁺. SrMgB₂O₅ sits on the line between Sr₂B₂O₅ and Mg₂B₂O₅
(the two pyroborates), halfway along it. It has tie lines to five phases: Sr₂B₂O₅,
Mg₂B₂O₅, SrB₂O₄, Mg₃(BO₃)₂ and Sr₂Mg(BO₃)₂.

| table | position of SrMgB₂O₅ | competing phases |
|---|---|---|
| PBE (`energy_runs_pbe`) | **5.4 meV/atom below** its competitors | Mg₃(BO₃)₂ + SrB₂O₄ + Sr₂Mg(BO₃)₂ |
| PBE with Materials-Project settings (`energy_runs_pbe_mp`) | **5.6 meV/atom below** | the same |
| SCAN (`energy_runs_scan`) | **4.5 meV/atom below** | — |

The three tables agree. The obvious split, ½ Sr₂B₂O₅ + ½ Mg₂B₂O₅, lies 7.3 meV/atom
above it (pbe_mp); MgO + SrB₂O₄ lies 14.4 meV/atom above.

**Neighbours in the section** (PBE, depth below their own competitors): Sr₂Mg(BO₃)₂
(C2/m, 8.3 meV/atom) is the only other Sr–Mg borate on the hull. No Sr–Mg borate richer
in B₂O₃ than SrMgB₂O₅ is on the hull; the B₂O₃-rich side of the section is held by
SrB₂O₄, SrB₄O₇ and SrB₆O₁₀ against Mg₂B₂O₅.

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" width="760" alt="SrMgB2O5 viewed along b and along a: MgO5 polyhedra, B2O5 groups and strontium">
</picture>

*MgO₅ polyhedra (orange), boron (blue), oxygen (red) and strontium (green), viewed along
b (left) and along a (right); 2 × 2 × 1 cells.*

| site | Wyckoff | coordination | distances (Å) |
|---|---|---|---|
| Sr | 4e | 9 O | 2.556, 2.571, 2.596, 2.598, 2.652, 2.686, 2.838, 2.948, 3.014 |
| Mg | 4e | 5 O (sixth at 3.050) | 2.009, 2.011, 2.047, 2.068, 2.076 |
| B1 | 4e | 3 O, triangle | 1.355, 1.377, 1.436 |
| B2 | 4e | 3 O, triangle | 1.364, 1.372, 1.425 |
| O (5 sites) | 4e | one bridging (2 B), four terminal (1 B + Mg and/or Sr) | — |

Each boron sits in a flat BO₃ triangle. Two triangles share one oxygen (B–O 1.425 and
1.436 Å, angle B–O–B 128.7°) to make an isolated B₂O₅⁴⁻ pyroborate group. The terminal
B–O bonds are shorter, 1.355–1.377 Å. Magnesium has five oxygens between 2.01 and
2.08 Å. Two MgO₅ polyhedra share an edge to form an Mg₂O₈ pair (Mg–Mg 3.05 Å). The
pairs and the B₂O₅ groups lie in sheets at z ≈ 0 and ½, and strontium (nine
oxygens within 3.02 Å) sits between the sheets. The structure paper describes the same
arrangement, [Mg₂B₄O₁₀] layers bridged by strontium [1].

**Against the measured structure.** We rebuilt the structure from the published
coordinates [1]; a structure matcher maps it onto the computed one. Distance by
distance:

| | PBE | measured [1] | PBE − measured |
|---|---|---|---|
| Mg–O, five bonds | 2.009–2.076 Å, mean 2.042 | 1.982–2.054 Å, mean 2.022 | +1.0 % |
| Mg–O, sixth oxygen | 3.050 Å | 2.912 Å (from the coordinates) | +0.14 Å |
| Sr–O, nine bonds | 2.556–3.014 Å, mean 2.718 | 2.535–2.969 Å, mean 2.689 | +1.1 % |
| B–O bridging, mean | 1.431 Å | 1.424 Å | +0.5 % |
| B–O terminal, mean | 1.367 Å | 1.355 Å | +0.9 % |

The paper calls the magnesium polyhedron an MgO₆ octahedron, but the range and the mean
it quotes for the Mg–O bonds are those of five bonds, and the sixth oxygen in its own
coordinates is 2.91 Å away, too far to count. Magnesium is five-coordinate in the
measured structure as well; PBE lengthens the long contact by 0.14 Å but does not change
the coordination. The 2026 paper describes MgO₅ square pyramids [3].

**Polymorphs in the database.** Only this one SrMgB₂O₅ structure is in the PBE table.

**Relatives.** The b and c axes of SrMgB₂O₅ are within 0.5 % of those of computed
Sr₂B₂O₅ (5.389 and 12.046 Å), and a is shorter (6.60 against 7.82 Å). Replacing half of
the strontium by magnesium shortens one axis and leaves the other two unchanged. Even
so, a structure matcher does not map one structure onto the other, so they are related,
not identical. The family of alkaline-earth–divalent-metal pyroborates AMB₂O₅ in the
same table (depth below competitors, or height above the hull):

| compound | PBE structure | position | measured |
|---|---|---|---|
| SrMgB₂O₅ | P2₁/c, 36 atoms | 5.4 meV/atom below | known [1] |
| CaMgB₂O₅ | P2₁/c, 72 atoms (the clinokurchatovite cell) | 2.0 meV/atom **above** (Mg₂B₂O₅ + Ca₂B₂O₅) | the minerals kurchatovite and clinokurchatovite [6, 7] |
| SrCdB₂O₅ | Pbca, 72 atoms; C2/c, 36 atoms | Pbca 2.5 below; C2/c 0.5 above the hull | both known, α (Pbca) and β (C2/c) [8, 9] |
| SrBeB₂O₅ | P2₁/c, 36 atoms | 9.0 below | not searched |
| BaMgB₂O₅ | — | not in the table | — |

CaMgB₂O₅ is a useful check on the method. It occurs in nature as two minerals, yet PBE
puts it 2 meV/atom above the hull, well inside the error, so a few meV/atom either way
says nothing about whether a pyroborate exists.

## 4. Computed properties

### Electronic structure

| | gap |
|---|---|
| PBE (database) | 4.70 eV indirect, 4.71 eV direct |
| SCAN (database) | 5.45 eV indirect, 5.45 eV direct |
| PBE (machine-learned, tuga-sp) | 4.85 eV |
| MBJ (machine-learned estimate from the structure, MAE 0.17 eV) | 6.65 eV |
| PBE (CASTEP, 2014 paper) | 4.90 eV indirect [1] |
| measured, undoped powder | absorption edge below 190 nm, so above about 6.5 eV (diffuse reflectance, 190–2600 nm) [1] |
| measured, 1.5 mol% Eu³⁺ powder | 4.79 eV (Tauc plot, direct transition assumed) [3] |

SrMgB₂O₅ is a closed-shell insulator; no moment was found. The measurement that bears
on the host is the undoped one: the reflectance shows no edge down to 190 nm, the limit
of the instrument, so the gap is above about 6.5 eV but not measured [1]. Against that
bound PBE (4.70 eV) is at least 1.8 eV low, SCAN (5.45 eV) at least 1.1 eV low, and the
machine-learned MBJ estimate (6.65 eV) is consistent with it. The 2014 paper calls its
own PBE gap of 4.90 eV in good agreement with experiment, which the bound does not
support. The 4.79 eV of the europium-doped nanopowder [3] lies well inside the bound, so
it cannot be the gap of the host; it is more likely absorption by the dopant or by
defects, which the paper does not discuss. Its agreement with PBE is a coincidence.

### Dielectric response (PBE, DFPT)

| | value |
|---|---|
| ε∞ (principal) | 2.67, 2.96, 2.99; average 2.87 |
| refractive index n = √ε∞ | 1.70 |
| Born charges (trace/3) | Sr +2.50, Mg +2.12, B +2.00 (principal values 0.60 to 2.89), O −1.73 (−2.87 to −0.74) |
| piezoelectric tensor | zero (centrosymmetric) |

ε∞ is the electronic response only, not the static dielectric constant. The axis with
the smallest ε∞ (2.67) is presumably the one normal to the planes of the BO₃ triangles;
we did not check the orientation. The principal values give refractive indices of 1.63
to 1.73, a spread of 0.095; the 2014 paper computed a birefringence of about 0.08 in
the visible [1], also with PBE, so the two calculations agree and neither is a
measurement. The 2026 paper quotes a refractive index of 2.03 for the doped powder [3],
but it is not measured: it is calculated from the 4.79 eV gap with an empirical
gap–index relation (Dimitrov–Sakka), so it is no comparison either.

### Charge transport (PBE band structure, constant relaxation time)

| | electrons | holes |
|---|---|---|
| density-of-states mass | 0.93 | 6.25 |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 0.47 | 5.92 |
| Seebeck, 10¹⁹ cm⁻³, 300 K | −206 μV/K | +494 μV/K |
| Seebeck, 10²⁰ cm⁻³, 300 K | −60 μV/K | +294 μV/K |

The branch-point energy lies 1.81 eV above the valence-band maximum. In a 4.7 eV (PBE)
insulator none of this makes a conductor or a thermoelectric; the numbers are listed
for completeness.

### Mechanical (machine-learned, from the PBE structure)

| | tuga-sp | EquFlashV2 elastic tensor (database) |
|---|---|---|
| bulk modulus | 78.8 GPa | 80.1 GPa |
| shear modulus | 33.9 GPa | 34.7 GPa |
| Young's modulus | 153 GPa | 90.9 GPa |
| Poisson ratio | — | 0.31 |
| universal anisotropy index | — | 2.44 |

The two models agree on the bulk and shear moduli. tuga-sp's Young's modulus is not
consistent with its own bulk and shear moduli, which give 89 GPa for an isotropic solid,
so we take 91 GPa. The anisotropy index of 2.4 is large: a layered borate is stiffer
in some directions than in others. Nothing measured to compare.

### Lattice dynamics (EquFlashV2 machine-learned potential, database)

The structure is dynamically stable in the harmonic approximation. The lowest
frequency is 51 cm⁻¹, and the highest is 1418 cm⁻¹, from the B–O stretches of the
triangles. The Debye-like temperature is 1196 K. The vibrational absorption spectrum measured on a
KBr pellet has the BO₃ stretching band at 1300–1500 cm⁻¹, the B–O–B stretch at
1150–1200 cm⁻¹ and bending bands between 492 and 849 cm⁻¹ [1]; the computed top of the
spectrum lies inside the stretching band. We did not compute absorption intensities, so
this is a check of range, not of individual modes.

### Not computed

- **Phonons and electron-phonon coupling (DFT):** not computed; the compound is not in
  the group's PBEsol DFPT set.
- MBJ gap (only the machine-learned estimate above). Neither paper we read measures an
  elastic or dielectric property.

## 5. Is it stable?

On the computed hull, yes, narrowly: 5.4 meV/atom below Mg₃(BO₃)₂ + SrB₂O₄ +
Sr₂Mg(BO₃)₂ in `energy_runs_pbe`, 5.6 in `energy_runs_pbe_mp` and 4.5 in
`energy_runs_scan`.

**Against the error.** Computed formation energies of oxides scatter by 65 meV/atom
against calorimetry (median deviation; bias +5 meV/atom, 82 compounds). The calorimetry
tool files borates in its boride class, with a bias of −73 and a scatter of 97 meV/atom
over only 9 compounds; B₂O₃ itself comes out 154 meV/atom less bound than measured. On
either number the margin of 5 meV/atom is not resolved. All the competitors are borates
of the same two cations, so much of the error should cancel, but by how much we cannot
say. The 2014 crystals, and a powder that stays single-phase after melting and slow
cooling, settle existence [1]; the calculation adds nothing to that. The
CaMgB₂O₅ minerals, which PBE puts 2 meV/atom above the hull, show the same point from
the other side.

**At temperature.** Vibrational free energy deepens the margin slightly: 6.2 meV/atom
below the competitors at 300 K, 8.3 at 873 K, 8.9 at 1073 K and 9.6 at 1273 K. Above
about 870 K the competing assemblage changes to Mg₃(BO₃)₂ + SrB₂O₄ + Sr₂B₂O₅. The phonon
scatter for the class is 9–18 meV/atom at these temperatures, as large as the margin.

**Oxygen.** SrMgB₂O₅ has no oxygen limit anywhere in the scanned range (oxygen potential
−4 to 0 eV), so air, nitrogen and argon are equally suitable. There is nothing to
reduce or oxidise.

## 6. How to make it

**What is published.** The powder was made by solid-state reaction [1]: a
stoichiometric mixture of MgO, Sr(NO₃)₂ and H₃BO₃, ground in agate, in a platinum
crucible, heated to 500 °C (773 K) for 24 h, then to 900 °C (1173 K) for 72 h with
several intermediate grindings. Its X-ray pattern matched the one calculated from the
crystal structure. The crystals grew from a boron-rich melt, MgO : Sr(NO₃)₂ : H₃BO₃ =
1 : 1 : 4 (twice the boron of the compound), held at 1000 °C for a day and cooled at
1 °C h⁻¹ to 900 °C, then faster to room temperature. Thermal analysis (alumina crucible,
nitrogen) shows one endotherm between 950 and 1025 °C (1223–1298 K) and no loss of
mass; a powder melted at 1050 °C and cooled slowly gave SrMgB₂O₅ again with a little of
an unidentified phase, which is why the authors call the melting congruent [1]. The
2026 phosphor was made by solution combustion: Mg(NO₃)₂, Sr(NO₃)₂, Eu(NO₃)₃, H₃BO₃ and
urea put into a furnace at 550 °C, and the foam annealed at 800 °C [3].

**Routes on the hull** (closed system, no byproduct, ranked by fewest reagents then
least driving force; 68 routes found):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | ½ Sr₂B₂O₅ + ½ Mg₂B₂O₅ | −7.3 | the two pyroborates; neither is a bottle |
| 2 | MgO + SrB₂O₄ | −14.4 | SrB₂O₄ is not a common bottle either |
| — | SrO + MgO + B₂O₃ | −203.4 | what the published charge becomes once NO₂/O₂ and H₂O have left (or CO₂, from SrCO₃) |

**Published route against the hull.** The first two routes on the hull start from
pre-made borates; the published route starts from the oxide and two salts that lose
gas. The hull's first choices are gentler, but the published one is what anyone with
standard reagents would do, and it works [1].

**One route in practice.** Mix SrCO₃ (or Sr(NO₃)₂), MgO and H₃BO₃ in the ratio
1 : 1 : 2 and fire in platinum, as published [1]. On the computed contact table
SrMgB₂O₅ coexists with Pt, Au, Ag, Ni, ZrO₂ and BN. It reacts slightly with Al₂O₃
(−17.7 meV/atom, to MgAl₂O₄ + SrB₂O₄) and SiO₂ (−14.4), so alumina and silica crucibles
are not inert at 0 K. The thermal analysis was run in alumina [1]; the paper reports no
mass loss but does not say whether the crucible was attacked. On the reagents:
- H₃BO₃ loses water from 327 K, and the B₂O₃ left behind has a Tammann temperature of
  362 K and is the mobile component.
- Sr(NO₃)₂ melts at 843 K and decomposes at 945 K. SrCO₃ decomposes at 1496 K under
  1 bar CO₂, but reacts with molten B₂O₃ well before that.
- MgO is the refractory member (Tammann temperature 1543 K). The reaction therefore runs
  through a borate melt, not by solid-state diffusion into MgO.
- The top of the window is the melting of the product: estimated at 1233 ± 401 K from
  its computed phonons and moduli, against a measured endotherm at 1223–1298 K [1]. The
  estimate is 0–75 K off, much better than its stated uncertainty.
- Laboratories typically fire such a charge near 1360 K (± 223 K). For this compound
  that would be above the melting point; the published 1173 K sits 50 K below it.

A two-stage firing is the natural choice, and it is what was done [1]: we had
suggested about 870 K to drive off the gases, the paper used 773 K for a day, then
regrinding and firing below the melting point (1173 K, three days, with intermediate
grindings). The pathway model, which prices phases on the
measured scale with a class bias, expects the reagents to pair off first. MgO + H₃BO₃
should give MgB₄O₇ (thermodynamic control, 211 meV/atom ahead of the next product).
SrCO₃ + H₃BO₃ gives one of four strontium borates, SrB₂O₄ among them (kinetic control).
SrCO₃ + MgO does not react. So the target forms from those intermediates, not
directly. Regrinding and a second firing are the usual remedy. B₂O₃ is volatile at
high temperature (general chemical knowledge, not retrieved), so a small excess of
H₃BO₃ is common practice for borates.

**Metathesis (tested).**

| charge | products | ΔE (meV/atom) |
|---|---|---|
| Sr₂B₂O₅ + MgCl₂ | SrMgB₂O₅ + SrCl₂ | −93.0 |
| 1.2 Sr₂B₂O₅ + MgCl₂ (Sr₂B₂O₅ in excess) | SrMgB₂O₅ + Sr₂Mg(BO₃)₂ + Sr₂B₅O₉Cl + SrCl₂ | −81.5 |
| SrCl₂ + MgO + B₂O₃ | Mg₂B₂O₅ + MgB₄O₇ + SrCl₂ | −67.2, fails |
| SrCl₂ + Mg₂B₂O₅ | no reaction | 0 |

The exchange runs one way only: magnesium chloride takes strontium out of Sr₂B₂O₅ and
leaves SrMgB₂O₅. SrCl₂ is too stable to give strontium to a magnesium borate, so the
reverse pairing fails. SrMgB₂O₅ coexists with SrCl₂, which therefore does not attack it,
but excess MgCl₂ does (−69.7 meV/atom, to Mg₃(BO₃)₂ and a strontium chloroborate), so
the ratio must be exact. Washing the SrCl₂ out with water is less simple than it
looks: the computed hull has SrMgB₂O₅ reacting with water to hydroxyborates
(−9.7 meV/atom). That is 0 K thermodynamics and says nothing about the rate. The route
has no advantage over the direct one; it is a paper option.

**What the X-ray pattern would show.** The strongest computed lines (Cu Kα) are at
2θ = 32.39° (210, 100), 31.87° (21-1, 92), 27.69° (200, 88), 34.18° (021, 87) and
28.05° (013, 85), with a low-angle line at 14.98° (002, 67). Calculated from the
measured structure [1] the same lines are at 32.97°, 32.38°, 28.26°, 34.53°, 28.28° and
15.08°: the PBE lines sit 0.1° (002) to 0.6° (200, 210) too low in angle, because the
PBE cell is too long, mostly along a. Use the measured cell to index a pattern. The
2014 powder pattern agrees with the one calculated from the crystal structure [1]. The
2026 paper calls its doped powder phase-pure, but its pattern, as far as can be read
from the figure, shows only a few strong lines (near 21°, 29°, 33.5°, 42° and 45°)
rather than the dense group between 27° and 36° of the compound [3]; we cannot judge its
phase content from the figure. Impurities read as follows:
- Sr₂Mg(BO₃)₂ or Mg₃(BO₃)₂ means too little boron, for example lost as B₂O₃ vapour.
- SrB₂O₄ with Mg₂B₂O₅ means too much boron or incomplete reaction.
- MgB₄O₇ or a strontium polyborate means the intermediates have not reacted further.

**Hazards.** Boric acid and borates are classified as reproductive toxicants in the EU,
and soluble strontium salts and nitrates call for ordinary care (general chemical
knowledge, not retrieved). Nothing here is unusually dangerous.

## 7. What it is good for

**As a host for europium** [3]. Under excitation at 393 or 464 nm, Eu³⁺-doped
SrMgB₂O₅ emits at 594, 616, 654 and 701 nm. The emission is strongest at 1.5 mol% Eu³⁺
and quenches above it; the mean decay time is 2.65 ms. The authors propose it as the red
component of white light-emitting diodes, and the 701 nm line for lighting matched to
the far-red absorption of plant phytochrome. After beta irradiation the powder shows
thermoluminescence peaks at 67 and 215 °C, with a response close to linear between 3
and 7 Gy and a trap depth of 0.59 eV for the 215 °C peak, hence the proposal for beta
dosimetry. No quantum efficiency, thermal quenching data or comparison with a
commercial phosphor or dosimeter is given, so these are proposals, not demonstrations.

**As a wide-gap borate crystal** [1]. The 2014 paper reports transparency down to
190 nm, congruent melting (so the crystals can be grown from their own melt) and a
computed birefringence of about 0.08, and states that growth of large crystals was in
progress. It is centrosymmetric, so it has no second-order nonlinear response.

Two papers from 2026 use multiphase powders that contain SrMgB₂O₅ among several borates
and carbon to adsorb dyes from water [10, 11]; what SrMgB₂O₅ itself contributes is not
established.

## 8. How this could be wrong

- **The structure.** Settled: the computed and measured structures match, magnesium
  is five-coordinate in both, and the cell volume is 3.6 % too large in PBE. The
  moduli, phonons and dielectric constants are computed in that expanded cell and will
  be somewhat softer than in the real crystal.
- **The margin.** 5 meV/atom against an oxide scatter of 65 meV/atom (or 97 for the
  tool's boride class); not resolved by the calculation. The relatives show it can
  fall either side of zero for a real compound.
- **The firing window.** The measured melting range (1223–1298 K) comes from one DSC
  trace; the paper gives no onset or peak temperature, only the range.
- **The gap.** Only a lower bound (above about 6.5 eV) is measured for the undoped
  compound; PBE and SCAN fall short of it, and the 4.79 eV of the doped powder cannot be
  the host's gap.
- **Container, water and metathesis** conclusions are 0 K energies and say nothing
  about rates. All reaction energies are 0 K thermodynamics: favourable is not fast.

## 9. Literature

Searches (OpenAlex unless stated): "SrMgB2O5" (OpenAlex and Crossref, 0 hits);
"MgSrB2O5" (OpenAlex and Crossref, 7 hits: references 1, 2, 3, 10, 11, a 2014 Chinese
master's thesis by the first author of reference 1, abstract seen, and an unrelated
Ba–Ca borate); "strontium magnesium diborate SrMg(B2O5)" (OpenAlex and Crossref, 10
hits: reference 1 and its digest, the rest unrelated); "SrMgB2O5 crystal structure
pyroborate" (OpenAlex and Crossref, 10 hits, none on this compound: Mg₂B₂O₅, Fe₂B₂O₅,
Sr₂B₂O₅ and Cu pyroborates); "strontium magnesium borate SrO-MgO-B2O3 phase diagram"
(10 hits, none relevant); "strontium magnesium pyroborate luminescence" (10 hits, none
on this compound); "MgSrB2O5 phosphor doped luminescence" (0); "Sr2Mg(BO3)2 phosphor SrO
MgO B2O3 system compounds" (0); "kurchatovite CaMgB2O5 crystal structure" (2 hits:
references 6 and 7); "SrCdB2O5 polymorphs density evolution" (1 hit: reference 9). The
Crystallography Open Database index was searched for every borate of Sr and Mg (with
Ca, Ba, Be, Zn, Cd); it holds no SrMgB₂O₅ entry. Wikipedia was searched under SrMgB2O5,
MgSrB2O5, strontium magnesium borate, magnesium strontium diborate, strontium magnesium
pyroborate and strontium magnesium diborate; no page on this compound exists.

1. X. Guo, H. Wu, S. Pan et al., *Synthesis, Crystal Structure, and Characterization of a
   Congruent Melting Compound Magnesium Strontium Diborate MgSrB₂O₅*, Z. anorg. allg.
   Chem. **640**, 1805–1809 (2014).
   [doi:10.1002/zaac.201400043](https://doi.org/10.1002/zaac.201400043). **Full text read** (the supporting information was not
   retrieved). Single-crystal cell and coordinates at 296 K (R1 = 0.023); powder
   synthesis at 500 and 900 °C in Pt; crystal growth from a boron-rich melt; one DSC
   endotherm at 950–1025 °C and congruent melting; UV edge below 190 nm; vibrational bands; a
   CASTEP PBE gap of 4.90 eV and birefringence of about 0.08. The text calls the Mg
   polyhedron an octahedron, while its bond list and coordinates give five Mg–O bonds.
2. ChemInform digest of reference 1, ChemInform (2014).
   [doi:10.1002/chin.201436013](https://doi.org/10.1002/chin.201436013). **Abstract
   only**; superseded by reference 1, which was read in full.
3. K. V. Sahu, S. P. Puppalwar, K. T. Tingane et al., *Synthesis of Red-Emitting
   MgSrB₂O₅:Eu³⁺ Phosphor for w-LEDs and Beta Radiation Dosimetry*, Luminescence **41**,
   e70534 (2026). [doi:10.1002/bio.70534](https://doi.org/10.1002/bio.70534). **Full text
   read.** Solution combustion with urea at 550 °C, annealed at 800 °C; the cell quoted
   is that of reference 1, not refined from the powder; gap 4.79 eV from a Tauc plot of
   the 1.5 mol% Eu³⁺ sample, refractive index 2.03 calculated from that gap;
   Eu³⁺ emission, decay time and thermoluminescence. Its description of the structure
   (MgO₅ pyramids, Mg–O 2.01–2.08 Å, Sr–O 2.55–3.00 Å) matches the bond lengths of the
   computed structure rather than the measured ones of reference 1.
4. S. Volkov, M. Dušek, R. Bubnova et al., on the orientational order–disorder
   transitions of Sr₂B₂O₅, Acta Cryst. B (2017).
   [doi:10.1107/S2052520617012689](https://doi.org/10.1107/S2052520617012689).
   **Index record read** (Crystallography Open Database, entry 2021889): P2₁/c,
   a = 7.763, b = 5.3386, c = 11.875 Å, β = 92.64°, 295 K.
5. G.-C. Guo, W.-D. Cheng, J.-T. Chen et al., *Monoclinic Mg₂B₂O₅*, Acta Cryst. C (1995).
   [doi:10.1107/s0108270195008298](https://doi.org/10.1107/s0108270195008298). **Index
   record read** (COD 2004240): P2₁/c, a = 9.197, b = 3.1228, c = 12.303 Å, β = 104.26°.
6. A. M. Callegari, F. Mazzi, C. Tadini, *Modular aspects of the crystal structures of
   kurchatovite and clinokurchatovite*, Eur. J. Mineral. (2003).
   [doi:10.1127/0935-1221/2003/0015-0277](https://doi.org/10.1127/0935-1221/2003/0015-0277).
   **Abstract and index record read** (COD 9010722): clinokurchatovite P2₁/c,
   a = 12.329, b = 11.146, c = 5.519 Å, β = 101.62°, Z = 8; B₂O₅ groups, Mg octahedra and
   seven-coordinate Ca.
7. Y. A. Pankova, S. V. Krivovichev, I. V. Pekov et al., *Kurchatovite and
   Clinokurchatovite, Ideally CaMgB₂O₅: An Example of Modular Polymorphism*, Minerals
   **8**, 332 (2018). [doi:10.3390/min8080332](https://doi.org/10.3390/min8080332).
   **Abstract read.**
8. J. Cao, J. Gao, S. Pan et al., on the synthesis, crystal structure and properties of
   strontium cadmium diborate SrCdB₂O₅, Inorg. Chim. Acta (2012).
   [doi:10.1016/j.ica.2012.03.012](https://doi.org/10.1016/j.ica.2012.03.012).
   **Index record read** (COD 1512657): Pbca, a = 12.01, b = 5.795, c = 12.677 Å.
9. X. Zhang, Z. Zhou, H. Wu et al., *An unusual density evolution between SrCdB₂O₅
   polymorphs*, Dalton Trans. (2015).
   [doi:10.1039/c5dt00915d](https://doi.org/10.1039/c5dt00915d). **Abstract read.**
   The high-temperature β phase is denser than α and reported as energetically favoured.
10. N. S. Al-Kadhi, E. A. Abdelrahman, S. A. Aljlil, J. Saudi Chem. Soc. (2026).
    [doi:10.1007/s44442-026-00110-9](https://doi.org/10.1007/s44442-026-00110-9).
    **Abstract read.** Pechini-derived MgSrB₂O₅/PbB₂O₄/SrB₂O₄/C composites as dye
    adsorbents.
11. M. T. Basha, N. S. Al-Kadhi, R. K. Shah et al., J. Sci.: Adv. Mater. Devices (2026).
    [doi:10.1016/j.jsamd.2026.101210](https://doi.org/10.1016/j.jsamd.2026.101210).
    **Abstract read.** Multiphase borate/carbon composites, one phase MgSrB₂O₅, as dye
    adsorbents.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, properties,
  hull, family), `energy_runs_pbe_mp` (second hull; routes, contact, window and
  temperature tools), `energy_runs_scan` (third hull, SCAN gap), `dielectric_pbe`,
  `el_transport_pbe`, `elastic_pbe_equflashv2`, `phonons_pbe_equflashv2`. Measured cells
  from references 1 and 4–6; the volume comparisons were computed here from those
  cells. The measured structure of SrMgB₂O₅ was rebuilt from the coordinates of
  reference 1, and its bond lengths, powder lines and the structure match to the
  computed one were computed here with pymatgen.
- **Tools.** The group's reaction-graph tools (routes, pathway, window, contact,
  metathesis, hull at temperature, calorimetric error, melting estimate), tuga-sp
  property models, pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
