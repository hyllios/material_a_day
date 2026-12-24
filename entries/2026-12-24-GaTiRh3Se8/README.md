# GaTiRh₃Se₈ — a computed lacunar-spinel selenide with titanium and rhodium ordered on the cluster sites

*A Material a Day · entry 56 · 24 December 2026 · status: **predicted, no report found***

> **In one paragraph.** GaTiRh₃Se₈ is a computed quaternary selenide on the convex hull
> of the Alexandria PBE database. Its structure is that of the lacunar spinels, the
> GaV₄S₈ family: gallium fills half of the tetrahedral sites of a spinel in an ordered
> way, and the four octahedral metals around each empty site form a tetrahedron. Here
> that tetrahedron is one titanium and three rhodium atoms, which lowers the symmetry to
> rhombohedral R3m, a polar space group. Unlike vanadium or molybdenum in the known
> members, Ti(IV) (d⁰) and low-spin Rh(III) (d⁶) form no metal–metal bonds. The shortest
> metal–metal distance is 3.07 Å, and the compound is a nonmagnetic semiconductor with a
> PBE gap of 0.55 eV. It lies on the line Ga₂Se₃–Rh₂Se₃–TiSe₂, 25.6 meV/atom below its
> competitors in PBE (23.5 in PBE-MP). That margin is smaller than the typical error of
> chalcogenides, 83 meV/atom. On paper it can be made from the elements or from
> ½ Ga₂Se₃ + 1½ Rh₂Se₃ + TiSe₂ in a sealed silica tube near 1170 K, without excess
> selenium. No report of the compound was found in the searches listed in section 9;
> that is not evidence that nobody has made it.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | GaTiRh₃Se₈ (database spelling TiGaRh3Se8); written as a lacunar spinel, Ga(TiRh₃)Se₈ |
| Alexandria id | `agm021894293` (PBE table; the same id in the PBE-MP table; no PBEsol, SCAN or MBJ row) |
| Space group | R3m, no. 160, Z = 3 in the hexagonal cell (1 in the primitive cell) |
| Cell (PBE, hexagonal) | a = 7.4982 Å, c = 17.3623 Å, V = 845.37 Å³ |
| Cell (PBE, rhombohedral) | a = 7.2274 Å, α = 62.494° (60° for an undistorted cubic cell) |
| Pseudo-cubic cell | a = 10.407 Å from the volume (4 formula units) |
| Density | 6.235 g cm⁻³ (PBE) |
| Structure type | lacunar spinel (GaV₄S₈ type) with 1:3 Ti/Rh order on the cluster sites; prototype `ABC3D8_hR39_160_a_a_b_2a2b` |
| Formation energy | −0.646 eV/atom (PBE) |

The rhombohedral angle is 2.5° larger than the 60° of a cubic cell. The cell is
therefore compressed along the threefold axis: c/a of the hexagonal cell is 2.316,
against 2.449 for an undistorted cell.

No Wikipedia page about this compound was found.

The CIF is [`TiGaRh3Se8.cif`](TiGaRh3Se8.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Ga2Se3–Rh2Se3–TiSe2 section of the Ga–Ti–Rh–Se system with GaTiRh3Se8 marked inside the triangle, joined to all three corners and to GaRhSe3">
</picture>

The quaternary Ga–Ti–Rh–Se system has 41 phases on the PBE hull. The diagram is the
section through the three selenides whose cations keep their usual charges, Ga₂Se₃,
Rh₂Se₃ and TiSe₂. GaTiRh₃Se₈ is exactly ½ Ga₂Se₃ + 1½ Rh₂Se₃ + TiSe₂, and it is joined
to all three corners and to the ternary GaRhSe₃. One line of the section, GaRhSe₃–Rh₂Se₃,
is not a tie line of the full hull: there the equilibrium leaves the plane.

| phase | space group | depth below competitors (meV/atom, PBE) | PBE gap (eV) |
|---|---|---|---|
| GaTiRh₃Se₈ | R3m | 25.6 | 0.55 |
| Ga₂Se₃ | I-42m | 14.8 | 1.64 |
| GaRhSe₃ | Pnma | 5.9 | 1.09 |
| Rh₂Se₃ | Pbcn | 19.2 | 0 |
| TiSe₂ | P-3m1 | 169.9 | 0 |
| RhSe₂ | Pnma | 38.0 | 0 |
| Rh₃Se₈ | R-3 | 27.4 | 0 |
| GaRh | Pm-3m | 116.8 | 0 |

The competing assemblage in PBE-MP, the mixture the compound would fall into if it were
removed, is ⅓ GaRh + ⅔ GaRhSe₃ + 2 RhSe₂ + TiSe₂. That mixture has rhodium both in a
richer selenide (RhSe₂) and in an intermetallic (GaRh). Whether GaRhSe₃ and Rh₃Se₈ have
been made was not checked.

## 3. Structure

<img src="structure.png" width="760" alt="GaTiRh3Se8: GaSe4 tetrahedra (red), RhSe6 octahedra (cyan) and TiSe6 octahedra (grey), seen from the side of the hexagonal cell and down the threefold axis">

*Left: the hexagonal cell from the side, threefold axis vertical. Right: down the
threefold axis. Red, GaSe₄ tetrahedra; cyan, RhSe₆ octahedra; grey, TiSe₆ octahedra;
yellow, Se.*

| site | Wyckoff | coordination (PBE, Å) |
|---|---|---|
| Ga | 3a | 4 Se: 2.483, 2.497 ×3 (tetrahedron) |
| Ti | 3a | 6 Se: 2.424 ×3, 2.823 ×3 (off-centre octahedron) |
| Rh | 9b | 6 Se: 2.472, 2.492 ×2, 2.547 ×2, 2.556 |
| Se1 | 3a | Ga + 3 Rh |
| Se2 | 9b | Ga + 2 Rh + Ti (the long Ti–Se bond) |
| Se3 | 3a | 3 Rh |
| Se4 | 9b | Ti + 2 Rh (the short Ti–Se bond) |

**The spinel underneath.** Selenium is close packed. Rhodium and titanium sit in
octahedral holes, gallium in tetrahedral ones, as in a spinel AB₂X₄. A spinel with eight
selenium atoms would hold two A cations; here there is one gallium and an ordered empty
tetrahedral site. This is the arrangement of the lacunar spinels AM₄X₈, of which GaV₄S₈,
GaV₄Se₈, GaMo₄Se₈ and GaNb₄Se₈ are studied examples [1–3]. Along the threefold axis
the side view shows the usual spinel stacking: layers of edge-sharing RhSe₆ octahedra
(a kagome net of rhodium, seen in the right panel) alternate with layers holding the
GaSe₄ tetrahedra and the TiSe₆ octahedra.

**The tetrahedra of metals.** The sixteen octahedral metals of a spinel form a pyrochlore
lattice of corner-sharing tetrahedra. In the lacunar spinels, half of those tetrahedra
contract into metal–metal bonded M₄ clusters, which carry the magnetism and the
structural transitions of the vanadium, molybdenum and niobium compounds [1–3]. Here the
pattern is the same but the distances are not those of bonds:

| | Ti–Rh (Å) | Rh–Rh (Å) |
|---|---|---|
| small tetrahedron (TiRh₃) | 3.073 | 3.632 |
| large tetrahedron | 4.186 | 3.866 |

Rhodium metal has Rh–Rh 2.69 Å (general knowledge), so 3.6 Å is not a bond. This fits
the electron count: Ti⁴⁺ has no d electrons and low-spin Rh³⁺ has a filled t₂g shell,
so there is nothing to put into cluster orbitals (charge assignment mine, consistent with
the zero moment and the gap of the calculation). The structure is a "breathing"
pyrochlore lattice without clusters. Each small tetrahedron holds one titanium and three
rhodium atoms, and that ordering is what makes the symmetry rhombohedral.

**Titanium is off-centre.** Its octahedron has three short bonds (2.424 Å) to the
selenium inside the small tetrahedron and three long ones (2.823 Å) to the selenium it
shares with gallium. The two bond lengths differ by 0.40 Å along the polar axis.
Off-centring of this kind is familiar for d⁰ Ti⁴⁺ in oxides (general knowledge), and in
a polar space group it is allowed by symmetry. Whether it would switch, as in a ferroelectric, was not computed.

**Polymorphs.** `energy_runs_pbe` has no other structure of this composition, so no
other ordering of Ti and Rh, and no disordered spinel, was compared (section 8).

**Family.** The same prototype and space group in `energy_runs_pbe` holds 43 entries.
Almost all are quaternary members of the same scheme, AM′Rh₃X₈ or AM′Cr₃X₈ with one
metal on the threefold axis. The rhodium selenides and sulfides on the hull:

| compound | depth (meV/atom) | PBE gap (eV) | the metal on the axis |
|---|---|---|---|
| TiGaRh₃S₈ | 38.6 | 0.88 | Ti⁴⁺, d⁰ |
| TiInRh₃Se₈ | 32.1 | 0.54 | Ti⁴⁺, d⁰ |
| NbZnRh₃Se₈ | 27.5 | 0.51 | Nb⁵⁺, d⁰ |
| **TiGaRh₃Se₈** | **25.6** | **0.55** | Ti⁴⁺, d⁰ |
| VZnRh₃Se₈ | 22.1 | 0.44 | V⁵⁺, d⁰ |
| NbCdRh₃Se₈ | 11.8 | 0.41 | Nb⁵⁺, d⁰ |
| TiAlRh₃Se₈ | 6.4 | 0.61 | Ti⁴⁺, d⁰ |
| NbGaRh₃Se₈ | 8.9 | 0 | Nb⁴⁺, d¹ |
| VGaRh₃Se₈ | 6.8 | 0 | V⁴⁺, d¹ |
| NbInRh₃Se₈ | 12.1 | 0 | Nb⁴⁺, d¹ |

Every member on the hull whose axial metal is d⁰ is a semiconductor, and every member with
a d¹ axial metal is a metal (oxidation states assigned by me from charge balance). The
pattern supports reading the compound as an ordered spinel of closed-shell ions. These
entries were matched on prototype and space group and were not checked picture by
picture. Gallium lacunar spinels with V, Mo and Ta, GaV₄S₈, GaMo₄S₈ and GaTa₄Se₈, are in
the database only as the cubic F-43m high-temperature form, 7.9, 48.7 and 15.5 meV/atom
above the hull.

## 4. Computed properties

All values are from `energy_runs_pbe` unless stated otherwise; the full tables are in
[`properties.json`](properties.json). The compound is nonmagnetic (zero moment) and has
no f electrons, so no analogue is needed.

**Electronic structure.**

| | gap (eV) |
|---|---|
| PBE (MatPES settings) | 0.546, direct |
| PBE (Materials Project settings) | 0.383 |
| PBE band edges, BoltzTraP interpolation | 0.454 |
| tuga-sp, machine-learned PBE gap | 0.418 |
| tuga-sp, machine-learned MBJ gap (error 0.17) | 0.57 |

No MBJ, SCAN or hybrid calculation is stored. PBE usually underestimates gaps, so the
real gap is probably larger than 0.55 eV, but by how much is not known: the
machine-learned MBJ estimate is barely above the PBE value. No measurement exists to
calibrate against.

**Dielectric response (PBE, DFPT, electronic only).** ε∞ = 15.5 along the threefold axis
and 17.1 perpendicular to it (mean 16.6), refractive index n = 4.07. These are
clamped-ion values at optical frequencies, not the static dielectric constant. The Born
effective charges (mean of the principal values) are Ti +1.93, Ga +2.33, Rh −0.23 and
Se −0.45. The small, slightly negative charge on rhodium indicates strongly covalent
Rh–Se bonding. R3m is polar, so a piezoelectric tensor is allowed; its clamped-ion part
reaches 0.150 C m⁻². The ionic part was not computed.

**Charge transport (PBE, constant relaxation time, 300 K).** Density-of-states masses
1.98 mₑ for electrons and 5.97 mₑ for holes. The branch-point energy lies 0.09 eV above
the valence-band maximum, which as a rule of thumb makes p-type doping the easier one (general knowledge).

| carriers (cm⁻³) | Seebeck, n-type (µV/K) | Seebeck, p-type (µV/K) |
|---|---|---|
| 10¹⁹ | −302 | +509 |
| 10²⁰ | −130 | +307 |

A large Seebeck coefficient at a given carrier density follows from the heavy masses. It
does not make the compound a thermoelectric, which would need the conductivity and the
lattice thermal conductivity as well.

**Mechanical (machine-learned).**

| | bulk (GPa) | shear (GPa) | Young (GPa) | Poisson |
|---|---|---|---|---|
| tuga-sp (from the structure) | 74.2 | 25.2 | 84.3 | |
| EquFlashV2 elastic tensor (Alexandria) | 57.1 | 26.6 | 69.1 | 0.298 |

The two disagree by 30 % on the bulk modulus, more than they usually do. The EquFlashV2
tensor shows why the number is fragile. The internal relaxation is large: C₁₁ is
182 GPa with the atoms clamped and 109 GPa once they relax, and C₃₃ falls from 118 to 85
GPa. A soft internal coordinate of this size is what the off-centre titanium suggests.
Universal anisotropy 0.43. No measured moduli exist.

**Lattice dynamics.** The group's DFPT set (Quantum ESPRESSO, PBEsol) has no calculation
for this compound or this composition. Alexandria's EquFlashV2 (machine-learned)
harmonic phonons find the stored structure dynamically stable: lowest frequency
40.4 cm⁻¹ at the commensurate point (½, ½, ½), 12.5 cm⁻¹ on the interpolated mesh,
lowest optic mode at Γ 80.9 cm⁻¹, top of the spectrum 326 cm⁻¹, θ_D2 = 342 K. These are
machine-learned numbers on the PBE cell, not DFT.

**Not computed.** DFPT phonons and electron–phonon coupling (not in the group's set);
MBJ, SCAN or hybrid gaps; the ionic dielectric and piezoelectric response; whether the
titanium displacement can be reversed; other Ti/Rh or Ga/vacancy orderings.

## 5. Is it stable?

| table | above hull (meV/atom) | depth below competitors (meV/atom) |
|---|---|---|
| `energy_runs_pbe` (reference) | 0 | 25.6 |
| `energy_runs_pbe_mp` (reaction hull) | 0 | 23.5 |
| `energy_runs_ps`, `energy_runs_scan` | no entry | — |

The two PBE tables agree to 2 meV/atom. The machine-learned hull estimate (tuga-sp)
puts it 3.9 meV/atom below the hull, consistent with both.

**The error that goes with it.** The measured-thermochemistry survey has no selenide
class. The nearest class is the sulfides, where `energy_runs_pbe_mp` formation enthalpies
differ from measured ones by a median of −10 meV/atom, with a mean absolute scatter of
83 and a 90th percentile of 304 (11 compounds). A depth of 24–26 meV/atom is well
inside that scatter: **the calculation does not establish that the compound is
stable.** The scatter is for whole formation enthalpies. Errors partly cancel between
selenides of the same elements, but no measured enthalpy of any phase in the section was
on file to check by how much.

**At temperature.** With phonon free energies (`hull_at_T`), the margin is −22.7
meV/atom at 300 K, −21.1 at 800 K, −20.3 at 1000 K, −19.5 at 1173 K and −19.1 at
1273 K. The phonon scatter quoted for the class is 2–16 meV/atom over that range. From
800 K the competing assemblage becomes 0.43 GaRh + 0.29 Ga₂Se₃ + 2.57 RhSe₂ + TiSe₂.
Heating erodes the margin slowly but does not remove it. Configurational entropy is not
in these numbers, and it favours disorder (section 8).

## 6. How to make it

**What the hull proposes.** 55 byproduct-free routes of up to three reagents exist.
Ranked by R6 (fewest reagents, then least driving force):

| route | ΔE (meV/atom of mixture) | note |
|---|---|---|
| TiGa + Rh₃Se₈ | −248.5 | R6 rank 1; neither is a stock reagent |
| TiGaRh + 2 RhSe₄ | −295.4 | RhSe₄ lies 44 meV/atom above the hull |
| GaRhSe₃ + Rh₂Se₃ + TiSe₂ | −34.1 | three neighbours in the section |
| **½ Ga₂Se₃ + 1½ Rh₂Se₃ + TiSe₂** | **−41.4** | the corners of the section |
| 3 RhSe₂ + TiSe₂ + Ga | −91.1 | |
| Ti + Ga + 3 Rh + 8 Se (four reagents) | −939.0 | the elements; outside the three-reagent list |

The routes from binaries in the section release very little energy, 34–41 meV/atom of
mixture. By R6 that is a selective route, but it is also a weak driving force for a
reaction between solids. The pathway check at 1173 K found no binary intermediate
between the pairs it could price (Ga₂Se₃ + Rh₂Se₃ does not react on its own) and could
not price the pairs with TiSe₂.

**A route in practice.** Grind Ga, Ti, Rh and Se in the ratio 1 : 1 : 3 : 8 (or the
three binary selenides) and seal them in an evacuated silica tube. Heat slowly through
the melting and boiling of selenium (Se boils at about 958 K; general knowledge), then
hold near 1170 K with intermediate regrinding. This is the usual way of making spinel
and lacunar-spinel chalcogenides (general knowledge; not taken from a paper on this
compound).

- *Bottom of the window.* The elements' Tammann temperatures range from 151 K (Ga) to
  1119 K (Rh, the limiting solid). Laboratories fire charges with these melting points
  at 1164 ± 223 K. For the binary route no melting point is on file. The estimates put
  the Tammann temperatures at 578 K (Ga₂Se₃), 503 K (TiSe₂) and 910 K (Rh₂Se₃).
- *Top of the window.* No melting or decomposition point is known for the target. The
  margin at temperature stays negative to 1273 K, the highest temperature computed. The
  estimated melting point of Ga₂Se₃ (1155 ± 277 K) means a binary charge may be partly
  molten at 1170 K. That helps mixing but was not assessed.

**Selenium has to be weighed exactly.** The firing window is closed at both ends in every
element: within R9's 25 meV/atom, μ_Se from −1.09 to −0.56 eV, μ_Ga from −1.51 to
−0.75 eV, μ_Ti from −3.29 to −2.11 eV, μ_Rh from −1.18 to −0.10 eV. Liquid selenium
(μ_Se = 0) is outside the window. Two extra selenium atoms per formula unit convert the
target into ½ Ga₂Se₃ + ¼ Rh₃Se₈ + 2¼ RhSe₂ + TiSe₂ (−87.5 meV/atom). The common practice
of adding a few per cent of excess chalcogen to a sealed tube would therefore work
against this compound, if the hull is right. Half a gallium extra per formula unit gives
GaRh + Ga₂Se₃ + TiSe₂ beside the target (−30.0 meV/atom). Extra TiSe₂ simply coexists.

**Container and atmosphere.** The contact table says the target coexists with silica,
alumina, zirconia, BN, AlN and carbon, so a silica tube, carbon-coated or not, is
compatible. It reacts with Pt (−90.7 meV/atom), Mo (−95.7), Ta (−186.7) and Nb (−192.4),
which take up selenium. Oxygen destroys it (−747.7, to Ga₂O₃ + TiO₂ + rhodium
selenides), and CO₂ reacts (−149.5). Water and hydrogen are listed as inert at 0 K.

**Metathesis, tested.** Three charges were tried. All three give the target and a salt
and nothing else:

| charge | ΔE (meV/atom) | what forms |
|---|---|---|
| 3 RhCl₃ + GaCl₃ + TiSe₂ + 6 Na₂Se | −468.5 | GaTiRh₃Se₈ + 12 NaCl |
| 3 RhCl₃ + ½ Ga₂Se₃ + TiSe₂ + 4½ Li₂Se | −389.0 | GaTiRh₃Se₈ + 9 LiCl |
| 1½ Rh₂Se₃ + GaCl₃ + TiSe₂ + 1½ Na₂Se | −190.6 | GaTiRh₃Se₈ + 3 NaCl |

The contact table lists NaCl and LiCl as inert towards the target, so the salt would not
attack the product, and it would wash out with water, to which the target is also inert
at 0 K. On paper metathesis is therefore viable. In practice, GaCl₃ is volatile and
hygroscopic and the alkali selenides are air-sensitive (general knowledge). The driving
force of the first charge (−468 meV/atom) is large enough that selectivity, not
thermodynamics, would decide the product. A reservoir route was not needed, since closed
routes exist.

**Powder lines (PBE cell, Cu Kα).** 20-24 at 34.50° (100), 4-2-20 at 48.57° (50),
20-28 at 50.59° (38), 0003 at 15.31° (31), 10-11 at 14.56° (21), 20-21 at 27.96° (20),
40-44 at 60.93° (17), 20-27 at 46.05° (16). The pair at 14.56° and 15.31° is the
pseudo-cubic (111) line split in two by the rhombohedral distortion. In GaMo₄Se₈ the
(111) line splits in the same way at the transition to R3m [1]. A product with Ti and Rh
disordered over the octahedral sites would be cubic and show a single line there, so
this pair is the first thing to look for. PBE usually makes cells 0.5–2 % too large,
which would put the measured lines at slightly higher angles.

What each impurity would mean: RhSe₂, Rh₃Se₈ and Ga₂Se₃ together, too much selenium;
GaRh with Ga₂Se₃, too much gallium or selenium lost to the tube; RhSe₂, GaRh, Ga₂Se₃ and
TiSe₂ together, the competing assemblage, so the target did not form or is less stable
than computed; a cubic spinel pattern, the right composition without the order.

**Hazards.** Selenium and its compounds are toxic. Selenides release hydrogen selenide
with acids, and a sealed tube with free selenium can burst if heated quickly through
its boiling point (general knowledge). Rhodium is costly. No radioactive element is
involved.

## 7. What it is good for

Nothing yet: it has not been made. As candidates only:

- **A test of the lacunar-spinel structure without clusters.** If the compound forms
  ordered, it would show the lacunar-spinel arrangement held together by cation order
  rather than metal–metal bonds. The magnetism and skyrmion phases of the V and Mo
  members [1, 2] need the unpaired cluster electrons, and this compound has none, so
  none of that physics is expected here.
- **A polar small-gap semiconductor.** R3m allows a spontaneous polarisation and
  piezoelectricity. Whether that polarisation can be switched, which is what would make
  it a ferroelectric, was not computed.

## 8. How this could be wrong

- **The order may not survive.** Ti⁴⁺ and Rh³⁺ are different ions, so the order is not
  the congener mixing that the solid-solution check flags. But no other arrangement was
  computed. A disordered spinel (Ga₀.₅□₀.₅)(Ti₀.₂₅Rh₀.₇₅)₂Se₄, or another order of Ti, Rh,
  Ga and the vacancy, could be close in energy. Configurational entropy at 1170 K
  favours disorder, and the margin is only 20–26 meV/atom.
- **The margin is inside the error.** 24–26 meV/atom against an 83 meV/atom scatter for
  sulfides, the nearest class with measurements. No selenide is in the survey.
- **Only one family of tables.** There is no PBEsol, SCAN or MBJ calculation, so the
  cross-table check of the hull distance and the gap could not be made.
- **The competitors are computed too.** GaRhSe₃ and Rh₃Se₈ sit in the competing set, and
  whether either has been made was not checked. A real Ga–Rh–Se or Ti–Rh–Se phase
  missing from the database would lower the hull under the target.
- **A family generated by substitution.** Most of the 43 entries of this prototype are
  substitutions into one template. Being on the hull of such a set says the substitution
  is favourable against the phases in the database, not that the template is the right
  structure for these elements.
- **The phonons and moduli are machine-learned.** The two moduli models disagree by 30 %
  on the bulk modulus, and the large internal relaxation makes the tensor sensitive.

## 9. Literature

**Queries** (OpenAlex unless stated; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| `GaTiRh3Se8` | 0 | |
| `TiGaRh3Se8 OR GaTiRh3Se8 OR "Ga Ti Rh3 Se8" rhombohedral` (OpenAlex, Crossref, arXiv) | 10 | none |
| `gallium titanium rhodium selenide spinel` | 7 | none |
| `lacunar spinel rhodium selenide GaM4X8` | 0 | |
| `thiospinel rhodium titanium selenide Rh2Se3 TiSe2 Ga2Se3 quaternary` | 0 | |
| `Ga Rh Se ternary compound gallium rhodium selenide` | 6 | none |
| `quaternary rhodium chalcogenide spinel gallium` | 5 | none |
| `rhodium selenide spinel CuRh2Se4 structure` | 0 | |
| `AM4X8 lacunar spinel mixed metal cluster substitution GaV4-xMoxS8` | 0 | |
| `lacunar spinel GaV4S8 structure tetrahedral clusters` | 6 | [1], [2], [3] (the family) |

The Crystallography Open Database has no entry containing rhodium, selenium and either
gallium or titanium. Wikipedia was searched for GaTiRh3Se8, TiGaRh3Se8, "gallium titanium
rhodium selenide" and "lacunar spinel". No page about this compound exists.

**Result.** No report of GaTiRh₃Se₈ was found, nor of any lacunar spinel with rhodium on
the cluster sites. The searches were in English-language indexes. Older literature on
spinel chalcogenides, and the structural databases a person can query (ICSD, Pearson's),
were not checked, so a database check by a person is still owed. The family references
below were read for the structure type only.

**References.**

1. E. C. Schueller, D. A. Kitchaev, J. L. Zuo et al., "Structural evolution and
   skyrmionic phase diagram of the lacunar spinel GaMo₄Se₈", *Phys. Rev. Materials* **4**,
   064402 (2020), https://doi.org/10.1103/PhysRevMaterials.4.064402. *Read: abstract,
   introduction and the first part of the results (pages 1–3 of the arXiv preprint
   2005.06662).*
2. S. Widmann, E. Ruff, A. Günther et al., "On the multiferroic skyrmion-host GaV₄S₈",
   *Philos. Mag.* (2016), https://doi.org/10.1080/14786435.2016.1253885. *Read: abstract.*
3. S. Kitou, M. Gen, Y. Nakamura et al., "Cluster Rearrangement by Chiral Charge Order in
   Lacunar Spinel GaNb₄Se₈", *Chem. Mater.* (2024),
   https://doi.org/10.1021/acs.chemmater.4c00118. *Read: abstract.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, `dielectric_pbe`, `el_transport_pbe` and its grid, and the
  EquFlashV2 elastic and phonon tables. Reaction energies, routes, contact, firing window,
  pathway and margins at temperature come from the hull and reaction table built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph`
  repository). The class error is from the group's measured-thermochemistry survey
  (`calorimetry`). The group's DFPT set was searched and has no entry for this compound.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/wikipedia.py`, `tools/card.py`;
  tuga-sp for the machine-learned moduli, gaps and hull estimate.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
