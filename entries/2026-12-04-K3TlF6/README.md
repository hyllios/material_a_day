# K₃TlF₆ — potassium hexafluorothallate(III), a cryolite-family fluoride

*A Material a Day · entry 42 · 4 December 2026 · status: **known***

> **In one paragraph.** K₃TlF₆ is a known compound. Bode and Voss made it in 1957 by
> passing fluorine over KCl and TlCl at about 573 K. From its X-ray powder pattern they
> gave a cubic cell (Fd-3, a = 17.86 Å, 32 formula units) and a model in which the TlF₆
> octahedra are rotated by 16° [1]. Grannec, Portier and Hagenmuller placed it in 1971 as
> the most KF-rich of five potassium thallium(III) fluorides [3]. It is built from
> isolated TlF₆ octahedra (Tl³⁺) and potassium, the arrangement of cryolite, Na₃AlF₆.
> PBE puts a monoclinic cryolite-type structure on the convex hull, 24.7 meV/atom below
> KF + K₂TlF₅ in both PBE tables. That margin is about the size of the 27 meV/atom scatter
> of computed halide formation energies, and K₂TlF₅ was not found in the 1971 study,
> whose neighbour phase, K₅Tl₃F₁₄, is not in the database. The samples settle that
> K₃TlF₆ exists; the calculation does not. The computed volume is 8.7 % larger than the
> measured one, twice the PBE error for KF, but the same as for the other potassium,
> rubidium and caesium cryolites we compared (7–11 %). The published 1971 route is KF
> + Tl₂O₃ under fluorine, then annealed in a sealed gold tube at 773–823 K. That is the
> container the calculation proposes, at a temperature 25–75 K above the bracket it
> suggests. Thallium compounds are highly toxic.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | K₃TlF₆ (K₃[TlF₆], potassium hexafluorothallate(III)) |
| Alexandria id | `agm003568630` (PBE table) |
| Space group (PBE) | P2₁/n, no. 14 (stored in the P2₁/c setting), Z = 2 |
| Cell (PBE, P2₁/n setting) | a = 6.384 Å, b = 6.655 Å, c = 9.114 Å, β = 90.66° |
| Cell (PBE, as stored, P2₁/c) | a = 6.384 Å, b = 6.655 Å, c = 11.067 Å, β = 124.57° |
| Cell (measured) | cubic, Fd-3 (no. 203), a = 17.86 Å, Z = 32, X-ray powder [1]; confirmed in [3] |
| Volume per formula unit | 193.6 Å³ (PBE); 178.0 Å³ (measured cell) |
| Density | 3.74 g cm⁻³ (PBE); 4.05 from the measured cell [1]; 3.92 [1] and 3.96 ± 0.05 [3] measured by pycnometer |
| Structure type (PBE) | cryolite (Na₃AlF₆), prototype `AB3C6_mP20_14_a_de_3e` |
| Formation energy | −2.453 eV/atom (PBE) |

**Calibration of the cell.** The measured cell is a cubic supercell of the double
perovskite: 17.86 Å is twice a double-perovskite cell edge of 8.93 Å. The computed
monoclinic cell has the same volume as a cube of edge 9.18 Å per four formula units,
2.8 % longer, so the computed volume is 8.7 % larger than the measured one. The computed
density is 7.7 % below the X-ray density and 4.7–5.6 % below the two pycnometer values
[1, 3]. For KF the same table gives a = 5.415 Å against 5.3437 Å measured [4], 1.3 % in
length and 4.1 % in volume, the usual size of the PBE error. K₃TlF₆ is off by twice that.
The same comparison for its relatives gives:

| compound | measured volume per formula unit | source | PBE (P2₁/n) | PBE − measured |
|---|---|---|---|---|
| KF | 38.15 Å³ | [4], Fm-3m | 39.69 Å³ | +4.1 % |
| K₃TlF₆ | 178.0 Å³ | [1], 1957, Fd-3 | 193.6 Å³ | +8.7 % |
| Rb₃TlF₆ | 197.9 Å³ | [1], 1957, I4/mmm | 216.9 Å³ | +9.6 % |
| Cs₃TlF₆ | 222.2 Å³ | [1], 1957, I4/mmm | 246.4 Å³ | +10.9 % |
| K₃InF₆ | 173.6 Å³ | [1], 1957, Fd-3 | 186.2 Å³ | +7.2 % |
| K₃GaF₆ | 157.1 Å³ | [5], 300 K, I4₁/a | 170.4 Å³ | +8.4 % |
| K₃GaF₆ | 162.6 Å³ | [5], 550 K, Fm-3m | 170.4 Å³ | +4.8 % (against the hot cell) |
| K₃AlF₆ | 150.7 Å³ | [6], I4₁/a | 162.4 Å³ | +7.8 % |

The 1957 cell of K₃TlF₆ is therefore not suspect on this count: the modern structures of
K₃GaF₆ and K₃AlF₆ show the same 8 % excess, and the rubidium and caesium thallates of the
same paper show 10–11 %. For K₃GaF₆ and K₃AlF₆, the room-temperature phase is tetragonal,
I4₁/a with 80 formula units, and two fifths of the octahedra are rotated by about 45°,
which replaces corner sharing between the K and M octahedra by edge sharing and packs the
structure more densely [5, 6]. The database holds only small-cell orderings, so its
lowest K₃TlF₆ is probably not the structure in the bottle (section 8). For K₃AlF₆, the
database does hold a 50-atom I4/m structure of the kind K₃GaF₆ adopts between 460 and
510 K [5]; it is 3.6 meV/atom above the monoclinic one and its volume is 6.0 % above the
measured one, closer than the monoclinic 7.8 %. There is no such entry for K₃TlF₆.

No Wikipedia page about this compound was found.

The CIF is [`K3TlF6.cif`](K3TlF6.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="KF–TlF3–TlF section of the computed K–Tl–F phase diagram">
</picture>

The figure is the part of the K–Tl–F triangle between KF, TlF₃ and TlF, which holds
every phase with K⁺, Tl³⁺ and Tl⁺. Along the KF–TlF₃ edge PBE has three potassium
thallium(III) fluorides on the hull: K₃TlF₆, K₂TlF₅ and KTlF₄. K₃TlF₆ is the most
KF-rich; it has tie lines to KF, K₂TlF₅, KTl₃F₆ and TlF, so it coexists with
thallium(I) fluoride as well as with its thallium(III) neighbours.

| table | position of K₃TlF₆ | competing phases |
|---|---|---|
| PBE (`energy_runs_pbe`) | **24.7 meV/atom below** its competitors | KF + K₂TlF₅ |
| PBE with Materials-Project settings (`energy_runs_pbe_mp`) | **24.7 meV/atom below** | KF + K₂TlF₅ |
| SCAN (`energy_runs_scan`) | this structure not computed; a cubic Pn-3 polymorph is on the SCAN hull, 15.7 meV/atom below its competitors | — |

**Neighbours on the KF–TlF₃ edge** (PBE, depth below their own competitors): K₂TlF₅
(Pnma, 5.0 meV/atom), KTlF₄ (P3₁, 26.1 meV/atom). KTl₂F₇ (Cmmm) lies 0.8 meV/atom above
the hull. K₅TlF₆, K₄TlF₅ and K₃TlF₄, which would contain thallium(I), lie 3–6 meV/atom
above the hull. **Inside the triangle**, KTl₃F₆ (5.0 meV/atom) has the cryolite structure
of K₃TlF₆ with thallium(I) on the large sites, potassium on the small octahedral site and
thallium(III) in the TlF₆ octahedra; the TlF–TlF₃ edge carries four mixed-valence
fluorides (Tl₂F₃, Tl₃F₅, TlF₂, Tl₃F₇) at 2–14 meV/atom.

**Against the measured KF–TlF₃ system.** Grannec, Portier and Hagenmuller prepared the
KF–TlF₃ system from KF and Tl₂O₃ under fluorine and found five phases [3]:

| phase | measured [3] | PBE |
|---|---|---|
| K₃TlF₆ | cubic, a = 17.86 Å (Bode and Voss's cell), density 3.96 ± 0.05 | on the hull, 24.7 meV/atom deep |
| K₅Tl₃F₁₄ | chiolite type, tetragonal, a = 8.122 Å, c = 11.802 Å, Z = 2 | not in the database |
| KTlF₄ | pattern not indexed; melts at 843 ± 10 K, a transformation begins near 813 K | on the hull (P3₁), 26.1 meV/atom deep |
| KTl₂F₇ | pattern not indexed; a thermal event near 833 K | 0.8 meV/atom above the hull (Cmmm) |
| K₂Tl₇F₂₃ | three forms, transitions at 763 and 833 K; related to α-UO₃ | not in the database |

K₂TlF₅, the computed partner of K₃TlF₆, was not found. Its computed depth, 5.0 meV/atom, is
far inside the error, so its absence is not a contradiction in itself. It does mean
that the reaction the margin of K₃TlF₆ is measured against is not the one in the
laboratory. On the measured diagram K₃TlF₆ would decompose to KF + K₅Tl₃F₁₄, and that
margin cannot be computed because the chiolite phase is not in the database. KTlF₄ is
observed and on the computed hull; KTl₂F₇ is observed and 0.8 meV/atom above it, which is
agreement within the error. Neither paper mentions a K–Tl(I)–Tl(III) fluoride such as the
computed KTl₃F₆.

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" width="760" alt="K3TlF6 viewed along b and along a: TlF6 octahedra and potassium">
</picture>

*TlF₆ octahedra (red) and potassium (purple), viewed along b (left) and along a
(right); 2 × 2 × 1 cells. The K–F contacts are drawn as bonds.*

| site | Wyckoff | coordination | distances (Å) |
|---|---|---|---|
| Tl | 2a | 6 F, octahedron | 2.201 ×2, 2.211 ×2, 2.217 ×2 |
| K1 | 2d | 6 F, octahedron | 2.594 ×2, 2.661 ×2, 2.673 ×2 |
| K2 | 4e | 7 F | 2.670, 2.692, 2.695, 2.717, 2.904, 3.048, 3.194 |
| F1, F2, F3 | 4e | 1 Tl + 3 or 4 K | — |

The structure is a double perovskite A₂BB′X₆ in which one of the two B sites holds
potassium: K₂(K)TlF₆. TlF₆ and K1F₆ octahedra alternate in three directions, as Na and
Al do in cryolite, and share corners. The octahedra are tilted, which pulls the large
cations (K2) from the twelve fluorines of an ideal perovskite cavity down to seven
within 3.2 Å. Every fluorine is bound to one thallium only, so the TlF₆ units are
isolated from one another; each is close to regular, with Tl–F spanning 0.016 Å.

**The measured structure model.** Bode and Voss indexed the powder pattern on a cubic
cell twice the edge of the cubic (NH₄)₃FeF₆ type, Fd-3 with 32 formula units, because of
weak extra reflections [1]. Their model keeps all cations on the (NH₄)₃FeF₆ positions (Tl
on 16c and 16d, K on 8a, 8b, 32e and 48f) and rotates each TlF₆ octahedron by 16° about
one of its threefold axes, with the axes ordered so that the cell doubles. They fitted
three fluorine parameters (x = 0.11, y = 0.02, z = −0.015) by Fourier syntheses and trial
and error to the powder intensities, with assumed temperature factors, and reached R =
0.142. They called the choice between the possible arrangements of the second fluorine set
uncertain, because the superstructure reflections overlap [1]. The model gives Tl–F =
2.02 Å, 0.18–0.20 Å (8–9 %) shorter than the computed 2.20–2.22 Å. That is three times
the 2.8 % by which the computed cell edge is too long, so it is more than a PBE error. We
read it as a limit of the 1957 model.

We built that model and relaxed it, keeping its symmetry, with the TugaFF machine-learned
potential (80-atom primitive cell; typical error 9 meV/atom against PBE). It relaxes to
a = 18.57 Å, with Tl–F = 2.206 Å, and lies 19.7 meV/atom above the monoclinic structure
relaxed with the same potential. Its volume, 200.1 Å³ per formula unit, is larger than
both the monoclinic structure's (194.9 Å³ with TugaFF) and the measured one (178.0 Å³).
The published fluorine arrangement is therefore neither the low-energy nor the dense one
on this potential. That says the 1957 fluorine positions are probably not right in detail.
It does not say that the Fd-3 cell is wrong, because another arrangement of octahedra in
that cell was not tried. No later refinement of K₃TlF₆ was found.

**Polymorphs in the database.** Eight K₃TlF₆ structures are in the PBE table. The
monoclinic cryolite type is lowest; a triclinic and a C2/m variant follow at 8.2 and
8.6 meV/atom, a rhombohedral R-3c one at 12.7, a cubic Pn-3 one with 40 atoms at 18.4,
and the untilted cubic elpasolite (Fm-3m, a = 9.380 Å) at 65.8 meV/atom. The differences
among the tilted forms are well inside the error of the method, and neither the measured
Fd-3 supercell nor the large tetragonal cells of K₃AlF₆ and K₃GaF₆ are among them. In
the elpasolites studied by Khaïroun and co-workers, the forms below the transitions are
tetragonal or monoclinic P2₁/n, the computed type of K₃TlF₆, and the form above them is
cubic Fm-3m [9].

**The family.** The same structure type is on or near the PBE hull for most A₃MF₆
with a trivalent M, and K₃TlF₆ is in the middle of its series (depth below competitors,
meV/atom):

| | Al | Ga | Sc | In | Tl |
|---|---|---|---|---|---|
| K₃MF₆ | 43.0 | 44.0 | 22.3 | 26.3 | 24.7 |

| | Na | K | Rb | Cs |
|---|---|---|---|---|
| A₃TlF₆ | 7.5 above the hull | 24.7 | 28.4 | 29.5 |

Na₃TlF₆ in this type lies 7.5 meV/atom above the hull (another polymorph is lower).
Rb₃TlF₆ and Cs₃TlF₆ were indexed in 1957 on small tetragonal cells (I4/mmm, Z = 2) [1],
and Na₃TlF₆ in 1971 on a monoclinic cryolite cell with a transition at 893 ± 10 K [3].

## 4. Computed properties

### Electronic structure

| | gap |
|---|---|
| PBE (database) | 3.74 eV indirect, 3.82 eV direct |
| PBE (machine-learned, tuga-sp) | 3.85 eV |
| MBJ (machine-learned estimate from the structure, MAE 0.17 eV) | 5.57 eV |
| MBJ, SCAN, PBEsol (database) | not computed for this structure |

K₃TlF₆ is a closed-shell insulator: Tl³⁺ is 5d¹⁰6s⁰, and no moment was found. PBE
underestimates gaps of fluorides, so the real gap is probably well above 3.7 eV; the
machine-learned MBJ number points to about 5.6 eV, but it is an estimate and no measured
gap was found.

### Dielectric response (PBE, DFPT)

| | value |
|---|---|
| ε∞ (principal) | 2.12, 2.14, 2.15; average 2.13 |
| refractive index n = √ε∞ | 1.46 |
| Born charges (trace/3) | K +1.19, Tl +2.83, F −1.06 (from −1.54 to −0.79) |
| piezoelectric tensor | zero (centrosymmetric) |

ε∞ is the electronic response only, not the static dielectric constant. The Born
charges are close to the formal ones, as expected for an ionic fluoride; Tl at +2.83
is slightly below its formal +3.

### Charge transport (PBE band structure, constant relaxation time)

| | electrons | holes |
|---|---|---|
| density-of-states mass | 1.30 | 18.3 |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 1.05 | 16.7 |
| Seebeck, 10¹⁹ cm⁻³, 300 K | −302 μV/K | +646 μV/K |
| Seebeck, 10²⁰ cm⁻³, 300 K | −124 μV/K | +448 μV/K |

The conduction band is light and the valence band very flat, the pattern of a fluoride
whose valence band is fluorine 2p. The branch-point energy lies 0.51 eV above the
valence-band maximum. In a 3.7 eV (PBE) insulator none of this makes a conductor or a
thermoelectric; the numbers are listed for completeness.

### Mechanical (machine-learned, from the PBE structure)

| | tuga-sp | EquFlashV2 elastic tensor (database) |
|---|---|---|
| bulk modulus | 29.8 GPa | 28.4 GPa |
| shear modulus | 12.3 GPa | 11.8 GPa |
| Young's modulus | 32.5 GPa | 31.0 GPa |
| Poisson ratio | — | 0.32 |

The two models agree to 5 %. It is a soft solid, as alkali fluorometallates with
isolated octahedra usually are. Nothing measured to compare.

### Lattice dynamics (EquFlashV2 machine-learned potential, database)

The monoclinic structure is dynamically stable in the harmonic approximation (lowest
frequency 8.5 cm⁻¹, highest 421 cm⁻¹, Debye-like temperature 373 K). The quasi-harmonic
thermal expansion could not be computed: modes become unstable when the volume is
changed, which is what one expects from a framework that can tilt and rotate its
octahedra in several nearly equivalent ways.

### Not computed

- **Phonons and electron-phonon coupling (DFT):** not computed; the compound is not in
  the group's PBEsol DFPT set.
- MBJ, SCAN and PBEsol properties of this structure; the I4₁/a-type structure of the
  potassium cryolites; any measured property beyond the cell and the density.

## 5. Is it stable?

On the computed hull, yes: K₃TlF₆ is 24.7 meV/atom below KF + K₂TlF₅ in both PBE tables
(`energy_runs_pbe` and `energy_runs_pbe_mp`), which agree to 0.01 meV/atom. SCAN was not
run on this structure; it puts a cubic Pn-3 polymorph on its hull 15.7 meV/atom deep,
so SCAN also has a stable K₃TlF₆, in another structure.

**Against the error.** Computed formation energies of halides scatter by 27 meV/atom
against calorimetry (median deviation; bias +1 meV/atom, 27 compounds). The margin,
24.7 meV/atom, is the same size, so the calculation alone does not decide. The
calorimetry tool puts thallium compounds in its "heavy p-block" class instead, with a
bias of +332 meV/atom and a scatter of 116 (9 compounds); that class is dominated by
oxides of Bi, Pb and Ag, and the competitors here are thallium(III) fluorides as well,
so most of such a bias would cancel in the margin. No measured formation enthalpy of a
K–Tl(III) fluoride was found to check either way. The margin is also taken against
K₂TlF₅, which was not observed [3]; the observed neighbour K₅Tl₃F₁₄ is not in the
database (section 2). The preparations of 1957 and 1971 [1, 3] settle existence; the
calculation adds nothing to it.

**At temperature.** Vibrational free energy deepens the margin: 34.4 meV/atom at 300 K,
43.2 at 573 K, 49.6 at 773 K and 56.0 at 973 K below KF + K₂TlF₅, with a phonon scatter
of 0–11 meV/atom for the class. The competing assemblage does not change. Neither paper
reports a melting point or a phase transition of K₃TlF₆ [1, 3], and the 1988 study of
transitions in the family [9] does not treat thallium compounds.

**Fluorine potential.** At the 0 K energies K₃TlF₆ is stable for fluorine potentials
between −3.05 and −0.56 eV relative to F₂. Below the window it reduces to 3 KF + TlF;
F₂ at 10⁻³⁰ bar and 773 K still delivers −2.80 eV, so an inert atmosphere does not
reduce it on these numbers. Both published preparations anneal or cool the product under
fluorine or argon without reduction [1, 3], which agrees. The upper end is set by
potassium polyfluorides (KF₃ to KF₇) in the computed table, which we did not check
against the literature. We read that end as a property of the table rather than of the
compound: both preparations ran under elemental fluorine and gave K₃TlF₆, not a
polyfluoride [1, 3].

## 6. How to make it

**What is published.** Two preparations:

- Bode and Voss passed elemental fluorine over KCl + TlCl mixtures, 3 : 1 and 4 : 1, at
  about 573 K [1]. The weight change (−6.0 and −5.9 % found, −6.0 % expected for the 3 : 1
  charge) and the analysis (Tl 42.3 %, F 27.5 % found against 41.4 % and 26.9 %
  expected for K₃TlF₆ + KF) fix the composition. Both charges gave the same X-ray
  pattern, the excess KF did not show in it, and the KF-rich product hydrolysed more
  slowly.
- Grannec, Portier and Hagenmuller fluorinated KF + Tl₂O₃ under 1 atm of F₂ at 623 K,
  then annealed the product for 24 h under argon in sealed gold tubes at 773–823 K [3].

**Against the computed route.** Neither preparation uses TlF₃: both make Tl(III) in
place, one by oxidising a Tl(I) chloride with fluorine, the other by fluorinating
Tl₂O₃. The final composition is the same as the computed 3 KF + TlF₃, so the route
agrees in what is mixed but not in the reagents. The closed-system route list does not
contain these gas–solid reactions, which release Cl₂ or O₂. The container agrees: gold, which the contact table
had among the inert metals. The temperature does not quite agree: the 1971 anneal sits
25–75 K above the top of the computed bracket (600–750 K) and inside the uncertainty of
the estimated melting point, 880 ± 149 K. No melting point of K₃TlF₆ is reported, so that
estimate stays untested. The excess of KF that the calculation suggested as a precaution
is what Bode and Voss used in their 4 : 1 charge [1]. The measured melting point of
KTlF₄, 843 ± 10 K [3], is now on file for the reaction tools.

**Routes on the hull** (closed system, no byproduct, ranked by fewest reagents then
least driving force; 268 routes found):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | KF + K₂TlF₅ | −24.7 | K₂TlF₅ is itself not a bottle, and was not found in [3] |
| 2 | 2 KF + KTlF₄ | −56.9 | KTlF₄ is a known phase [3], not a bottle |
| 3 | **3 KF + TlF₃** | −121.4 | the obvious route; both reagents can be bought |
| — | Tl₂O₃ + 6 KHF₂ → 2 K₃TlF₆ + 3 H₂O | −11.9 | water must leave (open crucible or flow); the product hydrolyses [1] |

**One route in practice.** Grind 3 KF + TlF₃ (or a small excess of KF) in a dry box and
fire in a sealed gold or platinum tube. On the computed contact table K₃TlF₆ coexists
with Pt, Au, Ag, Pd and Ir, while Ni (−131 meV/atom), Cu (−19), Fe and Co reduce Tl(III)
to TlF, so the usual nickel or copper fluoride containers are not inert here. The bottom
of the window is the Tammann temperature of KF, 563 K (KF melts at 1126 K); TlF₃ has no
melting point on file (estimated 921 ± 156 K, so its Tammann temperature would be near
460 K). The top is the melting of the product itself, estimated at 880 ± 149 K from its
computed phonons and shear modulus. The computed bracket was 600 to 750 K; the 1971
anneal at 773–823 K [3] shows that it was cautious, and the published temperature is the
one to use. The pathway model, which prices the phases on the measured scale with the
class bias, finds three products within 60 meV/atom of one another for KF + TlF₃ (KTlF₄
first, then K₃TlF₆ and K₂TlF₅) and calls the outcome kinetically controlled; an excess
of KF and regrinding are the natural precautions. The pathway model's direct driving
force (−5 meV/atom) is far below the hull's (−121); that disagreement is the
heavy-p-block bias, which is not established for thallium(III) fluorides.

**Metathesis (tested).** Chloride–fluoride exchange works on paper:

| charge | products | ΔE (meV/atom) |
|---|---|---|
| TlCl₃ + 6 KF | K₃TlF₆ + 3 KCl | −71.6 |
| K₃TlCl₆ + 6 KF | K₃TlF₆ + 6 KCl | −34.8 |
| TlF₃ + 3 KCl (the reverse) | ½ K₃TlF₆ + ½ K₃TlCl₆ | −83.2 |

The exchange runs towards the fluoride, and K₃TlF₆ shares a tie line with KCl, so the
salt it throws off does not attack it. The KCl cannot be washed out with water, because
K₃TlF₆ hydrolyses [1]; the contact table, which has it inert to H₂O at 0 K, misses
this. TlCl₃ is not a robust reagent (general chemical knowledge, not retrieved), so this
route stays a paper option. The fluorination of chlorides with F₂ [1] is the practical
form of the same idea.

**What the X-ray pattern would show.** The strongest computed lines (Cu Kα, P2₁/c
indexing of the stored cell) are at 2θ = 16.5° (100), 27.4° (81), 27.7° (78), 19.3° (77)
and 17.1° (48). These belong to the monoclinic structure. The measured pattern is indexed
on the cubic 17.86 Å cell, with weak superstructure reflections (h + k + l odd) on top of
the strong lines of the cubic (NH₄)₃FeF₆ subcell; its largest observed structure factors
belong to 800, 844, 880 and 440 [1]. Impurities read as follows: KF (lines at 28.9° and 33.5° from
its measured cell [4]) means too KF-rich or incomplete reaction, though Bode and Voss did
not see their excess KF [1]; K₅Tl₃F₁₄ or KTlF₄ means too TlF₃-rich [3]; TlF means the
thallium was reduced, by the container or by moisture and heat.

**Hazards.** Thallium compounds are highly toxic by ingestion, inhalation and skin
contact, and soluble fluorides are toxic as well; Tl(III) is an oxidant, and K₃TlF₆
hydrolyses in moisture [1]. Work in a glove box or fume hood, keep it dry, and treat all
waste as thallium waste (general chemical knowledge, not retrieved, except the
hydrolysis). Both published routes use elemental fluorine.

## 7. What it is good for

We found no use of K₃TlF₆ in the literature we retrieved; the 1957 and 1971 papers treat
it as a member of a structural series and of a phase diagram [1, 3]. Its relatives K₃GaF₆
and K₃InF₆ are studied as hosts for luminescent rare-earth ions [7, 8], and the cryolite
and elpasolite fluorides as a family for their octahedral-tilt phase transitions [5, 6,
9]. K₃TlF₆ would be a heavy-atom member of that family; the toxicity of thallium makes it
unlikely to be more than that.

## 8. How this could be wrong

- **The structure.** The database's lowest K₃TlF₆ is a 20-atom monoclinic cryolite. The
  measured cell is a 320-atom cubic supercell [1], and the two lighter potassium cryolites
  with modern refinements form 800-atom tetragonal cells with some octahedra rotated by
  45° [5, 6]. If K₃TlF₆ adopts a structure like those, the computed structure, its X-ray
  pattern, its moduli and its stability margin all belong to a polymorph that is not the
  real one. The margin against KF + K₂TlF₅ would most likely grow, since the real
  structure is lower in energy by definition, but the competitors may have the same
  problem.
- **The 1957 model.** It rests on powder intensities, three fitted fluorine parameters
  and assumed temperature factors (R = 0.142); its Tl–F of 2.02 Å is 8–9 % shorter than
  computed, and on the TugaFF potential the model relaxes to a structure 19.7 meV/atom
  above the monoclinic one and less dense than both. The cell is probably right; the
  fluorine positions probably are not. The measurement temperature is not stated.
- **The competitors.** The computed partner K₂TlF₅ was not observed, and the observed
  K₅Tl₃F₁₄ and K₂Tl₇F₂₃ are not in the database [3]; the computed margin is taken against
  the wrong assemblage.
- **The margin.** 24.7 meV/atom against a halide scatter of 27; not resolved by the
  calculation.
- **The firing bracket** rested on two estimated melting points (TlF₃ and K₃TlF₆), each
  uncertain by about 150 K; the published anneal lies above it.
- **The gap** is PBE and a machine-learned MBJ estimate; nothing measured.
- **Container and atmosphere** conclusions are 0 K energies and say nothing about rates.
  All reaction energies are 0 K thermodynamics: favourable is not fast.

## 9. Literature

Searches (OpenAlex unless stated): "K3TlF6" (OpenAlex and Crossref, 6 hits: a
Landolt–Börnstein data sheet, two Materials Project records, a NIMS phonon record,
reference 3, and an unrelated indium chloride paper); "potassium hexafluorothallate(III)
structure phase transition" (0); "Strukturen der Hexafluorometallate(III) Bode Voss"
(OpenAlex and Crossref, 14 hits: reference 1 and a 1956 paper by the same authors on
Ni(IV) and Cr(IV) fluorides); "Grannec thallium(III) fluorides alkali fluorothallates"
(0); "hexafluorothallates cryolite elpasolite thallium(III) fluoride" (OpenAlex and
Crossref, 15 hits: reference 9 and a 2004 review of ferroelastic transitions in the
family, abstract seen, which does not mention thallium; nothing on K₃TlF₆); "K3TlF6 phase
transition cryolite thallium" (0); "système KF-TlF3 fluorothallates potassium" (10 hits,
none relevant); "thallium trifluoride TlF3 alkali fluoride complex KTlF4 K2TlF5" (10
hits, none relevant); "205Tl NMR thallium(III) fluoride complexes solid state" (10 hits,
none relevant); "fluorothallate(III) potassium thallium fluoride complex synthesis" (10
hits, none relevant); "Tl3+ hexafluoride octahedra alkali thallium(III) fluorides crystal
structure" (0). The Crystallography Open Database index was searched for K–Tl–F and
related K₃MF₆ entries. Wikipedia was searched under K3TlF6, potassium
hexafluorothallate, potassium hexafluorothallate(III) and tripotassium
hexafluorothallate; no page on this compound exists.

1. H. Bode, E. Voss, *Strukturen der Hexafluorometallate(III)*, Z. anorg. allg. Chem.
   **290**, 1–16 (1957).
   [doi:10.1002/zaac.19572900102](https://doi.org/10.1002/zaac.19572900102).
   **Full text read.** Preparation of K₃TlF₆, Rb₃TlF₆ and Cs₃TlF₆ by fluorinating
   alkali chloride + TlCl at about 573 K, with weight changes and analyses; K₃TlF₆ cubic
   Fd-3, a = 17.86 Å, Z = 32, X-ray density 4.05 and pycnometric density 3.92 g cm⁻³;
   powder structure model (octahedra rotated 16° about threefold axes, Tl–F 2.02 Å,
   R = 0.142); K₃InF₆ isotypic, a = 17.71 Å; Rb₃TlF₆ and Cs₃TlF₆ tetragonal I4/mmm,
   a = 6.51 and 6.79 Å, c = 9.34 and 9.64 Å, Z = 2.
2. Crystallography Open Database, entry 1529650, K₃TlF₆, from reference 1.
   [cod/1529650](https://www.crystallography.net/cod/1529650.html). **Index record
   read**: space group Fd-3, a = 17.86 Å, Z = 32. Coordinates not read; the model was
   taken from reference 1.
3. J. Grannec, J. Portier, P. Hagenmuller, *Les systèmes MF–TlF₃ (M = Li, Na, K)*,
   J. Solid State Chem. **2**, 227–233 (1971).
   [doi:10.1016/0022-4596(71)90032-6](https://doi.org/10.1016/0022-4596(71)90032-6).
   **Full text read.** Preparation from alkali fluoride + Tl₂O₃ under 1 atm F₂ at 623 K,
   annealed 24 h under argon in sealed gold tubes at 773–823 K; phases of the KF–TlF₃
   system K₃TlF₆ (density 3.96 ± 0.05), K₅Tl₃F₁₄ (chiolite type), KTlF₄ (melts at
   843 ± 10 K), KTl₂F₇ and K₂Tl₇F₂₃; Na₃TlF₆ cryolite type with a transition at
   893 ± 10 K. No melting or transition temperature is given for K₃TlF₆.
4. Crystallography Open Database, entry 1010978, KF, from E. Broch, I. Oftedal, A. Pabst,
   *Neubestimmung der Gitterkonstanten von KF, CsCl und BaF₂*.
   [cod/1010978](https://www.crystallography.net/cod/1010978.html). **Index record
   read**: Fm-3m, a = 5.3437 Å.
5. G. King, on non-cooperative octahedral tilting and the phase transitions of K₃GaF₆,
   Acta Cryst. B **76** (2020).
   [doi:10.1107/s2052520620009695](https://doi.org/10.1107/s2052520620009695).
   **Abstract read.** α-K₃GaF₆ I4₁/a, a = 19.1124(3) Å, c = 34.4165(6) Å, Z = 80 at 300 K,
   two fifths of the octahedra rotated by about 45°; I4/m above about 460 K; Fm-3m,
   a = 8.6649(1) Å at 550 K, above about 510 K.
6. A. M. Abakumov, G. King, V. K. Laurinavichyute, M. G. Rozova, P. M. Woodward,
   E. V. Antipov, *The crystal structure of α-K₃AlF₆: elpasolites and double perovskites
   with broken corner-sharing connectivity of the octahedral framework*, Inorg. Chem.
   **48** (2009). [doi:10.1021/ic9013043](https://doi.org/10.1021/ic9013043).
   **Abstract read.** I4₁/a, a = 18.8385(3) Å, c = 33.9644(6) Å, Z = 80; two fifths of the
   AlF₆ octahedra rotated by about π/4, giving edge sharing between K and Al polyhedra.
7. Y. Guo, X. Pan, Y. Zhang et al., *Crystal phase and morphology control for enhanced
   luminescence in K₃GaF₆:Er³⁺*, Nanomaterials **15**, 318 (2025).
   [doi:10.3390/nano15040318](https://doi.org/10.3390/nano15040318). **Abstract read.**
8. M. Gaudon, I. Andron, A. Demourgues et al., *Emission colours of bistable
   photochromic compounds: Ce-doped alkaline (Rb, K, Na)–indium fluorides*, Mater. Adv.
   (2022). [doi:10.1039/d2ma00840h](https://doi.org/10.1039/d2ma00840h).
   **Abstract read.**
9. S. Khaïroun, A. Tressaud, J. Grannec, J. M. Dance, A. Yacoubi, *Structural phase
   transitions in elpasolite- and cryolite-type fluorides*, Phase Transitions **13**,
   157–163 (1988).
   [doi:10.1080/01411598808206823](https://doi.org/10.1080/01411598808206823).
   **Full text read.** Transitions in Rb₂KMF₆ and Rb₂NaMF₆ (M = Al, Cr, Fe, Y, Bi, Ni,
   Pd, In) between 77 and 1000 K, from a low tolerance factor or a Jahn–Teller ion; the
   low-temperature forms are tetragonal or monoclinic P2₁/n, the high-temperature form
   cubic Fm-3m; EPR of Ni(III) and Pd(III). No thallium compound is treated, so it says
   nothing about K₃TlF₆.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, properties,
  hull, family, the Rb and Cs thallates), `energy_runs_pbe_mp` (second hull; routes,
  contact, window and temperature tools), `energy_runs_scan` (third hull),
  `dielectric_pbe`, `el_transport_pbe`, `elastic_pbe_equflashv2`,
  `phonons_pbe_equflashv2`. Measured cells, densities and preparations from references
  1, 3, 4, 5 and 6; the measured volumes per formula unit were computed here from those
  cells. The 1957 structure model was built from the parameters of reference 1 and
  relaxed with the TugaFF potential (tuga-ff-elec-v1).
- **Tools.** The group's reaction-graph tools (routes, pathway, window, contact,
  metathesis, hull at temperature, calorimetric error, melting estimate), tuga-sp
  property models, TugaFF, pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
