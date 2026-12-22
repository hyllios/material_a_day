# CsBe₂BO₃F₂ — caesium fluoroberyllium borate, the caesium member of the KBe₂BO₃F₂ layer family

*A Material a Day · entry 54 · 22 December 2026 · status: **known***

> **In one paragraph.** CsBe₂BO₃F₂ (CBBF) is a known layered borate fluoride. It has been
> made as a powder at 720 °C in air [4], and as crystals hydrothermally in silver ampoules
> [1] and from a B₂O₃–CsF flux between 800 and 650 °C, up to 30 × 30 × 2 mm³ [4]. It melts
> incongruently at 950 °C [4]. The first structure, from 1975, was refined in C2 [3]. Two
> later single-crystal studies placed it in R32 [1, 4], isostructural with KBe₂BO₃F₂
> (KBBF), the crystal used to double laser light below 200 nm [5]. Each layer is a
> honeycomb sheet of planar BO₃ triangles and BeO₃F tetrahedra. The fluorine atoms point
> out of the sheet, and caesium sits between the sheets, bonded only to six of these
> fluorines. The R32 structure is on the convex hull in both PBE tables: 34.4 meV/atom
> below Be₂BO₃F + Cs₂BeF₄ + CsBe₄(BO₃)₃ in `energy_runs_pbe`, and 35.6 meV/atom in
> `energy_runs_pbe_mp`. That margin is about the size of the scatter of computed halide
> formation energies (27 meV/atom) and below that of oxides (65). The crystals, not the
> calculation, settle that the compound exists. Against the two measured cells (a =
> 4.4575 and 4.4391 Å, c = 21.310 and 21.125 Å [1, 4]), PBE makes a 0.8–1.2 % too long and
> c 2.3–3.2 % too long: the error sits along the stacking axis, held only by Cs–F
> contacts. The PBE gap of 6.0 eV is far below the 8.21 eV of the measured transmission
> cut-off at 151 nm [4]. MBJ gives 8.96 eV. The computed static indices, n_o = 1.532 and
> n_e = 1.465, are 2.0 % and 1.5 % above the measured ones at 1014 nm (1.5015, 1.4430
> [4]), so the computed birefringence, 0.067, is 15 % above the measured 0.0585. The ratio
> to KBBF (0.74 computed, 0.73 measured at 400 nm [5]) is reproduced, and that ratio is
> why CBBF, although transparent to 151 nm, phase-matches only down to about 201 nm [4].
> The published powder synthesis, Cs₂CO₃ + BeO + NH₄HF₂ + H₃BO₃, gives CBBF as the only
> solid on the hull (−52.8 meV/atom), and its 720 °C lies inside the window proposed
> here. Beryllium compounds are toxic, and the fluorides most of all.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | CsBe₂BO₃F₂ (caesium fluoroberyllium borate, CBBF; also written CsBe₂(BO₃)F₂) |
| Alexandria id | `agm003268031` (PBE table) |
| Space group (PBE) | R32, no. 155, Z = 3 (hexagonal cell) |
| Cell (PBE, hexagonal) | a = 4.4934 Å, c = 21.808 Å |
| Cell (measured) | R32, a = 4.4575(6) Å, c = 21.310(4) Å, 293 K, single-crystal X-ray [1, 2]; a = 4.4391(6) Å, c = 21.125(4) Å, room temperature [4] |
| Volume per formula unit | 127.11 Å³ (PBE); 122.23 Å³ [1] and 120.17 Å³ [4] (measured cells) |
| Density | 3.24 g cm⁻³ (PBE); 3.37 and 3.42 g cm⁻³ from the measured cells [1, 4] |
| Structure type | KBe₂BO₃F₂ type (R32 form); prototype `ABC2D2E3_hR27_155_a_b_c_c_d` |
| Formation energy | −2.832 eV/atom (PBE) |

No Wikipedia page about this compound was found.

**Calibration of the cell.**

| | measured, 293 K [1] | measured, room T [4] | PBE (`energy_runs_pbe`), off by vs [1] / [4] |
|---|---|---|---|
| a | 4.4575 Å | 4.4391 Å | 4.4934 Å (+0.8 % / +1.2 %) |
| c | 21.310 Å | 21.125 Å | 21.808 Å (+2.3 % / +3.2 %) |
| layer spacing (c/3) | 7.10 Å | 7.04 Å | 7.27 Å |
| volume per formula unit | 122.23 Å³ | 120.17 Å³ | 127.11 Å³ (+4.0 % / +5.8 %) |
| Cs–F (×6) | 2.964 Å | — | 3.006 Å (+1.4 %) |
| Be–F (terminal) | 1.526 Å | 1.53 Å | 1.556 Å (+2.0 %) |
| Be–O (×3) | 1.644 Å | 1.63 Å | 1.656 Å (+0.7 %) |
| B–O (×3) | 1.369 Å | 1.37 Å | 1.383 Å (+1.0 %) |

The two measurements, both single-crystal X-ray at room temperature, differ by 0.4 % in a
and 0.9 % in c, which is the yardstick for the calculation. [1] is the more precise
refinement (R1 = 0.016 against 0.029 in [4]); its crystals grew hydrothermally, those of
[4] from a flux. The in-plane edge is set by the B–O and Be–O bonds of the sheet, and PBE
gets it within about 1 %. Along c PBE overshoots by two to three times as much, and the
bond lengths show where: the bonds that point along c, Be–F and Cs–F, are 1.4–2.0 % too
long, those within the sheet 0.7–1.0 %. We read that as the usual PBE underbinding of soft,
largely ionic contacts with no dispersion term. That reading is general knowledge, not
something computed here. The measurements are at room temperature and the calculation at
0 K. The KBBF family is reported to contract in the plane on heating [6], so part of the
in-plane difference may be thermal. How much was not established.

The measured F–Cs–F angles are 82.5° and 97.5° [1], so the caesium octahedron is
trigonally flattened, less so than the potassium one in KBBF (73.1°). From K to Cs the
measured c grows by 13.8 % and a by 0.8 % [1]: the larger cation goes almost entirely
into the stacking axis.

An earlier determination (1975) reported a monoclinic C2 cell, a = 7.695 Å, b = 4.446 Å,
c = 7.544 Å, β = 109.7° [3]. In the 2009 redetermination the data refined better in R32
(R1 = 0.016 with 17 parameters, against 0.021 in C2 with 44), with a regular BO₃
triangle in place of the distorted one of the C2 solutions, and PLATON recommended the
change [1]. The CIF is [`CsBe2BO3F2.cif`](CsBe2BO3F2.cif), and all structural
numbers are in [`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Be2BO3F–CsBeF3–CsF section of the computed Cs–Be–B–O–F phase diagram">
</picture>

Cs–Be–B–O–F has five elements, so the figure is a section: the triangle Be₂BO₃F–CsBeF₃–CsF
(`energy_runs_pbe`, 38 hull phases in the full system). CsBe₂BO₃F₂ lies on the
Be₂BO₃F–CsF edge at 1 : 1, which is the chemist's description of it: a Be₂BO₃F sheet with
CsF between the sheets. It has tie lines to Be₂BO₃F, CsF, CsBeF₃ and Cs₂BeF₄. Formed from
Be₂BO₃F + CsF it lies 63.5 meV/atom below the edge.

| table | position of CsBe₂BO₃F₂ (R32) | competing phases | depth |
|---|---|---|---|
| `energy_runs_pbe` | on the hull | 0.4 Be₂BO₃F + 0.4 Cs₂BeF₄ + 0.2 CsBe₄(BO₃)₃ | 34.4 meV/atom |
| `energy_runs_pbe_mp` | 0.6 meV/atom above an R‑3c polymorph | same assemblage | 35.6 meV/atom (R‑3c), 35.0 (R32) |
| `energy_runs_scan` | on the hull | — | 27.6 meV/atom |

The depth in `energy_runs_pbe` was checked by hand from the formation energies of the
three competitors. In `energy_runs_pbe_mp` a centrosymmetric R‑3c stacking of the same
layers (`agm011114183`, 18 atoms) lies 0.6 meV/atom below R32. That difference is far
below anything the method resolves (see section 5). The measured crystals are acentric:
they double light, with phase matching measured for fundamentals from 1080 to 470 nm
[4], and both single-crystal refinements are in R32 with the single-stack c of
21.1–21.3 Å, not the doubled c of the R‑3c stacking [1, 4].

The family in `energy_runs_pbe`:

| compound | structure | position | depth below competitors | PBE gap |
|---|---|---|---|---|
| KBe₂BO₃F₂ | R‑3c (`agm003222847`) and R32 (`agm003267974`, +0.02 meV/atom) | on hull | 35.5 meV/atom | 6.08 eV |
| RbBe₂BO₃F₂ | R32 (`agm003268030`) | on hull | 36.6 meV/atom | 5.97 eV |
| CsBe₂BO₃F₂ | R32 | on hull | 34.4 meV/atom | 5.98 eV |
| Be₂BO₃F | R‑3c (`agm003216005`) | on hull | 86.6 meV/atom | 6.35 eV |

The Na, Tl and NH₄ members are absent from `energy_runs_pbe`.

## 3. Structure

<img src="structure.png" width="760" alt="CsBe2BO3F2 viewed along a (left) and obliquely (right): BeO3F tetrahedra in yellow, BO3 triangles, Cs between the layers">

*Left: three cells along a, with the c axis vertical. Right: an oblique view. Yellow
tetrahedra are BeO₃F, the small red-pink atoms in the sheet are boron, red are oxygen,
pale green are fluorine and purple are caesium.*

| site | Wyckoff | coordination (PBE) |
|---|---|---|
| Cs | 3a (0, 0, 0) | 6 F at 3.006 Å (trigonally flattened octahedron) |
| Be | 6c (0, 0, 0.1923) | 3 O at 1.656 Å + 1 F at 1.556 Å (tetrahedron) |
| B | 3b (⅓, ⅔, ⅙) | 3 O at 1.383 Å (planar triangle) |
| O | 9e | 1 B + 2 Be |
| F | 6c (0, 0, 0.2637) | 1 Be (terminal), 3 Cs |

Each [Be₂BO₃F₂] sheet is one formula unit thick. The BO₃ triangles lie flat in the plane,
and every oxygen bridges one boron and two berylliums. Each beryllium tetrahedron has three
oxygen corners in the sheet and its fluorine corner pointing straight out along c, half up
and half down. The result is a honeycomb sheet with fluorine on both faces. There are no
bonds between the sheets except Cs–F. Every caesium sits in an octahedron of three
fluorines from the sheet above and three from the sheet below. Three sheets per cell are
stacked rhombohedrally. R32 has no centre of inversion, which is what allows frequency
doubling. The R‑3c variant in the `pbe_mp` table has a doubled c axis (18 atoms in the
primitive cell against 9) and differs in how the sheets are stacked.

This is the KBe₂BO₃F₂ type. The K, Rb, Cs and Tl compounds share it [1], and so does the
NH₄ compound (listed in [5]). The Na compound has the same sheets but is monoclinic
(C2): sodium is too small to bond to all six fluorines [1]. Going from K to Cs the cation gets bigger, the sheets move
apart, and the BO₃ triangles get more dilute per unit volume. A first-principles study of
the family [7] links that volume effect to the smaller birefringence of the larger cations.

**Powder pattern** (Cu Kα, from the PBE cell; the 00l lines will sit 2–3 % higher in
2θ in a measured pattern because the computed c is too long): 12.18° (0003, 23), 23.22°
(10‑11, 65), 24.29° (10‑12, 37), 24.49° (0006, 38), **28.17° (10‑14, 100)**, 30.79°
(10‑15, 29), 40.14° (2‑1‑10, 32), 42.10° (2‑1‑13, 44). The strong basal reflections and
the platy habit mean preferred orientation will distort the measured intensities.

## 4. Computed properties

### Electronic structure

| | PBE | SCAN | MBJ | tuga‑sp (ML, PBE / MBJ) | measured |
|---|---|---|---|---|---|
| gap (indirect / direct) | 5.98 / 5.99 eV | 6.69 / 6.71 eV | 8.96 / 8.97 eV | 5.90 / 8.90 eV | transmission cut-off 151 nm = 8.21 eV [4] |

The measured value is the short-wavelength cut-off of a 0.10 mm plate, which transmits
about 80 % above 200 nm [4]; the compilation in [5] lists it as 8.23 eV. A cut-off is
not a fitted absorption gap, but for so thin a plate the two are close. PBE is 2.23 eV
(27 %) short, as usual for a wide-gap fluoride–borate. SCAN closes a third of that
difference. MBJ overshoots by 0.75 eV (9 %). The KBBF analogue, computed the
same way, has PBE 6.07 eV against a compiled measurement of 8.45 eV [5]. The order K > Rb
≈ Cs is the same in the calculation and in the compiled measurements. The compound is
closed-shell and non-magnetic.

### Dielectric response (PBE, DFPT)

| | CsBe₂BO₃F₂ | KBe₂BO₃F₂ (R32, same method) |
|---|---|---|
| ε∞ (along c / in plane) | 2.145 / 2.347 | 1.988 / 2.254 |
| refractive index n (from mean ε∞) | 1.51 | 1.47 |
| n_e, n_o (√ε∞ along c, in plane) | 1.465, 1.532 | 1.410, 1.501 |
| measured n_e, n_o at 1014 nm [4] | 1.4430, 1.5015 | — |
| birefringence n_o − n_e (static limit) | 0.067 | 0.091 |
| measured Δn at 1014 nm [4] | 0.0585 | — |
| measured Δn at about 400 nm | 0.0637 at 405 nm [4]; 0.064 [5] | 0.088 [5] |
| Born charges (trace/3) | Cs 1.32, Be 1.83, B 2.00, O −1.59, F −1.10 | K 1.20, Be 1.78, B 1.98, O −1.57, F −1.02 |
| largest clamped-ion piezoelectric coefficient | 0.23 C m⁻² | 0.26 C m⁻² |

The birefringence is the calibration point of this entry. The computed values are
static-limit electronic numbers, so the fair comparison is the longest wavelength
measured, 1014 nm, where dispersion is smallest [4]. There PBE puts n_o 2.0 % and n_e
1.5 % too high (ε∞ 4.1 % and 3.0 % too high, the direction expected from a gap that is
too small), and the birefringence, 0.067, is 15 % above the measured 0.0585. The
measured Δn rises to 0.0637 at 405 nm and 0.0727 at 254 nm [4], so the near agreement
with the 400 nm value is the PBE overestimate cancelling against dispersion. The ratio
to KBBF is the robust part: 0.74 computed against 0.73 measured, both measurements at
400 nm [5]; no long-wavelength KBBF value was read. That ratio is the
whole story of the family's usefulness [5]. The principal values of the boron Born charge run
from 0.57 to 2.71. We take the small one to be the direction normal to the sheet, as
expected for a planar BO₃ group, but the directions were not extracted. The planar BO₃
groups carry the optical anisotropy [7]. ε∞ is the electronic response only. It is not the static dielectric
constant.

### Charge transport (PBE band structure, constant relaxation time)

Electron DOS mass 0.84, hole DOS mass 6.82 (flat O/F 2p valence band). The branch point
is 1.9 eV above the valence-band maximum in the 6.0 eV PBE gap. The Seebeck coefficients
at 10¹⁹ cm⁻³ (−214 and +512 μV K⁻¹) are in [`properties.json`](properties.json). For an
insulator with an 8 eV gap they describe a doping level nobody will reach, and they say
nothing about thermoelectric use.

### Mechanical (machine-learned, from the PBE structure)

tuga‑sp: bulk modulus 55 GPa, shear modulus 17 GPa, Young's modulus 51 GPa. These are
isotropic averages for a strongly layered crystal, which will be much softer along c than
in the plane. No measured moduli were retrieved.

### Lattice dynamics

The group's DFPT phonon set has no calculation for this compound or its formula. The
machine-learned harmonic phonons in the Alexandria table `phonons_pbe_equflashv2`
(EquFlashV2 potential) find the R32 structure dynamically stable, as they do for the K
and Rb compounds. That is an MLIP result, not DFT.

### Not computed

DFT phonons and electron–phonon coupling (no hit in the group's PBEsol set), nonlinear
optical coefficients (measured: d₁₁ = 0.5 pm V⁻¹ [4]), frequency-dependent refractive indices, thermal expansion (the
in-plane contraction reported for the family [6] was not checked against the
quasi-harmonic table, which is flagged unreliable for layered solids).

## 5. Is it stable?

- **`energy_runs_pbe`:** on the hull, 34.4 meV/atom below 0.4 Be₂BO₃F + 0.4 Cs₂BeF₄ +
  0.2 CsBe₄(BO₃)₃.
- **`energy_runs_pbe_mp`:** the composition is on the hull, 35.6 meV/atom deep. The R32
  structure is 0.6 meV/atom above an R‑3c stacking polymorph, which is not a resolvable
  difference. The two tables agree on the depth to 1.2 meV/atom.
- **SCAN:** on the hull, 27.6 meV/atom deep.
- **Class error.** The calorimetry tool classes the compound with the halides: median
  bias +1 meV/atom, mean absolute deviation 27 meV/atom (27 compounds). For oxides the
  scatter is 65 meV/atom. A borate fluoride sits between the two. The 34–36 meV/atom depth
  is about the halide scatter and about half the oxide scatter, so **the calculation by
  itself does not resolve the margin.** That the compound exists is settled by the
  crystals [1, 2, 4] and by the single-phase powder made at 720 °C [4].
- **At temperature** (`hull_at_T`, `pbe_mp` hull): the margin grows on heating, −43.6
  meV/atom at 300 K, −53.0 at 800 K, −56.7 at 1000 K and −60.3 at 1200 K. Vibrational
  scatter is 8 meV/atom at 1000–1200 K and 19 meV/atom at 1273 K in the firing-window
  output. The target's own vibrations are a Neumann–Kopp estimate, not phonons, so the
  sign is more trustworthy than the size.
- **Firing window (0 K):** none of the five elements bounds it at both ends within the
  range scanned (to −4 eV). It loses to an oxidised assemblage only within 4 meV of
  μ_O = 0, and to fluorine-, boron- and beryllium-richer phases only near their elemental
  potentials. It is not a compound that needs a controlled atmosphere for its own sake, and the published powder was indeed
  fired in air [4].
- **Family:** K, Rb and Cs members are all on the hull with depths of 34–37 meV/atom. In
  the contact table, Cs is the cation the family holds least strongly: KCl, KBr, KI and
  RbCl exchange with CBBF to give KBBF or RBBF and the caesium halide (−4 to −15 meV/atom).

## 6. How to make it

**How it has been made.**

- *Powder, solid state* [4]: Cs₂CO₃ + 4 BeO + 2 NH₄HF₂ + 2 H₃BO₃ → 2 CsBe₂BO₃F₂ + CO₂ +
  5 H₂O + 2 NH₃, weighed stoichiometric, heated slowly to 720 °C (993 K) and held 48 h in
  air. Single phase by powder X-ray diffraction.
- *Crystals, flux* [4]: B₂O₃–CsF self-flux (proportions not given) with CBBF powder in a
  covered platinum crucible, 70 mm across. Held at 800 °C for at least 50 h with
  stirring, cooled in a day to the saturation temperature of 750 °C, then at 0.5–2 °C per
  day to 650 °C by spontaneous nucleation, then to room temperature in 2 days. The flux
  was dissolved in dilute acid. Crystals up to 30 × 30 × 2 mm³, and a polished plate
  2.3 mm thick along c.
- *Crystals, hydrothermal* [1]: spontaneous nucleation in silver ampoules from CBBF powder
  with 1 M fluoride solutions as mineraliser, giving colourless micaceous hexagonal
  plates. The temperatures are in an earlier paper by the same authors (J. Cryst. Growth
  310, 2033, 2008), which was not retrieved. The micaceous habit weakens from K to Cs [1].
- *Melting* [4]: one endothermic DSC peak at 950 °C (1223 K), and the melted residue is
  no longer CBBF by X-ray diffraction. The compound melts incongruently, so crystals have
  to be grown from a flux below that temperature.

**The published powder charge on the hull.** ½ Cs₂CO₃ + 2 BeO + NH₄HF₂ + H₃BO₃ gives
CBBF as the only solid, −52.8 meV/atom of the whole mixture (22 atoms, volatiles
included). At 0 K the volatiles appear as water and ammonium carbamate; at 993 K they
leave as H₂O, CO₂ and NH₃. The size of that number is inside the oxide scatter; the
qualitative result, CBBF alone, is what agrees with [4].

**What the hull proposes.** 28 byproduct-free routes from phases of the system:

| rank (R6) | reagents | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | ⅔ CsBeF₃ + ⅓ CsBe₄(BO₃)₃ | −46.2 | neither is a bottle |
| 2 | CsF + Be₂BO₃F | −64.2 | Be₂BO₃F must be made first |
| 3 | 0.4 Be₂BO₃F + 0.4 Cs₂BeF₄ + 0.2 CsBe₄(BO₃)₃ | −35.6 | the decomposition reversed |
| — | **CsF + ½ BeF₂ + 1½ BeO + ½ B₂O₃** (four bottles) | **−132.1** | gives CBBF alone |
| — | ½ Cs₂O + BeF₂ + BeO + ½ B₂O₃ (= Cs₂CO₃ after CO₂ leaves, R18) | −317.9 | gives CBBF alone |

The route error from the calorimetry tool for the four-bottle charge is 43 meV/atom
(root sum square), dominated by B₂O₃ (154 meV/atom off in the `pbe_mp` table). That is
well inside the 132 meV/atom driving force, so the conclusion that this charge goes to
CBBF is resolved. A charge one fluorine too rich (CsF + BeF₂ + BeO + ½ B₂O₃) gives
CBBF + Be₂BO₃F + CsBeF₃ + CsBF₄ instead. That is the impurity signature of a weighing error
on the fluoride side.

**One route in practice (a proposal, set beside the published one).** Weigh CsF, BeF₂,
BeO and B₂O₃ in 1 : ½ : 1½ : ½ in a dry box, since CsF and BeF₂ take up water. Seal in a
platinum tube and fire at 970–1170 K. The published powder route [4] fires at 993 K,
inside this window, but brings the fluoride in as NH₄HF₂ and caesium as the carbonate,
and at that temperature it works in air without a sealed tube. The CsF + BeF₂ charge
proposed here was not found in the papers read.
- *Bottom of the window.* Bulk diffusion through BeO would need its Tammann temperature,
  1390 K. B₂O₃ (m.p. 723 K), BeF₂ (825 K) and CsF (976 K) all melt below that, so the
  reaction can run through a melt. Laboratories fire such charges at 1195 ± 223 K
  (`kinetic_floor`).
- *Top of the window.* BeF₂ boils at 1432 K and CsF at 1524 K, so an open crucible loses
  fluoride and the tube must be sealed. CBBF itself melts incongruently at 1223 K [4],
  so the top of the window, 1170 K, stays 50 K below it.
- *Container.* The contact table finds Pt, Au, Ag, Ni, Cu, BeO, BN, graphite, SiO₂ and
  ZrO₂ inert; platinum (flux [4]) and silver (hydrothermal [1]) are what was used. Al₂O₃ reacts weakly (−7.9 meV/atom, inside the error). Ti, Zr, Nb, Ta and Al
  metals reduce it.
- *Fluxes.* NaCl, CsCl, NaF, KF and LiF coexist with CBBF at 0 K. K and Rb halides
  exchange the caesium out (see section 5), B₂O₃ in excess attacks it (−27.5 meV/atom), and
  so do LiCl, MgCl₂ and CaCl₂. A potassium-containing flux would give KBBF. The
  published flux is B₂O₃–CsF [4]. A 1 : 1 : 1 charge of CBBF, CsF and B₂O₃ at 0 K keeps
  five sixths of the CBBF and turns the rest into Cs₂BeF₄ and caesium borates
  (−45.9 meV/atom). That is a solid assemblage, while the flux is a melt at 650–800 °C
  in proportions not given, so it says only that the flux takes some beryllium into
  solution, which is what a flux has to do.
- *Water.* H₂O coexists with CBBF at 0 K, which fits the hydrothermal growth from
  fluoride solutions [1] and the removal of the flux in dilute acid [4].

**Metathesis, tested:**

| charge | result | ΔE (meV/atom) | verdict |
|---|---|---|---|
| CsCl + NaF + Be₂BO₃F | CBBF + NaCl | −9.1 | runs, but the margin is below the halide scatter (27): not resolved |
| CsCl + KF + Be₂BO₃F | KBBF + CsCl | −41.0 | makes the potassium compound instead |
| CsCl + LiF + Be₂BO₃F | no reaction | 0 | LiF is too stable |
| KBe₂BO₃F₂ + CsCl | no reaction | 0 | exchange from K to Cs is uphill |

Metathesis is not a useful route. The one charge that gives CBBF does so by a margin the
method cannot resolve, and it needs Be₂BO₃F, which is not a bottle.

**Impurities and what they mean.** CsBeF₃ or Cs₂BeF₄: too much CsF, or B₂O₃ lost.
Be₂BO₃F: too little caesium fluoride. CsBF₄: too much fluorine overall. Unreacted BeO:
too cold or too short. CsBe₄(BO₃)₃: too little fluoride.

**Hazards.** Beryllium compounds are toxic and carcinogenic by inhalation, and BeF₂ is
also soluble in water. Work in a glove box with HEPA extraction and keep all dusts
contained. Fluorides heated with moisture give HF, and NH₄HF₂ gives it off on heating.
These statements are general chemical knowledge, not retrieved; [4] says that BeO is
toxic and that all its work was done in a ventilated system.

## 7. What it is good for

CBBF was grown and characterised as an ultraviolet nonlinear optical crystal [4]. Its
measured properties: UV transmission down to 151 nm; refractive indices at eleven
wavelengths from 254 to 1014 nm, fitted with Sellmeier equations; d₁₁ = 0.5 pm V⁻¹ by
Maker fringes, taking d₃₆(KDP) = 0.39 pm V⁻¹, so about 1.3 × KDP ([5] lists it as d₂₂,
another axis convention); type-I phase-matching angles measured for fundamentals from
1080 to 470 nm, for example 24.97° for 1064 → 532 nm and 48.59° for 532 → 266 nm, within
0.4° of the Sellmeier values [4]. The Sellmeier equations put the shortest
second-harmonic wavelength at 201 nm [4] (202 nm in [5]). KBBF reaches 161 nm and RBBF
174 nm [5]. Because its birefringence is smaller, CBBF cannot phase-match below 200 nm,
and [5] classes it as a "pseudo" deep-UV crystal. What [4] offers in its favour is
thickness: KBBF is hard to grow thick along c because of its layer habit, and CBBF was
grown more than 2 mm thick. Its practical interest is in the UV above 200 nm, and as the
end member that shows how the interlayer
cation tunes the family. No commercial use was found in the sources read.

## 8. How this could be wrong

- **The margin is not resolved by the calculation.** The 34–36 meV/atom depth is about
  the halide scatter and below the oxide scatter. Existence rests on the crystals.
- **R32 or R‑3c.** One table puts a centrosymmetric stacking 0.6 meV/atom lower. The
  calculation cannot choose; the measured frequency doubling and the single-stack c of
  both refinements say R32 [1, 4]. The
  same question has been argued for KBBF itself (general knowledge, not retrieved here).
- **c is 2.3–3.2 % too long in PBE**, depending on which measured cell is taken; the two
  measurements differ by 0.9 %. Interlayer distances, the powder 00l positions and the
  mechanical anisotropy inherit that error.
- **Birefringence.** Static-limit PBE ε∞ against measurements at finite wavelength. At
  1014 nm PBE is 15 % too high. The K/Cs ratio is checked only against 400 nm values
  from a compilation [5].
- **The gap is compared with a transmission cut-off**, not with a fitted absorption edge.
- **The four-bottle route is a proposal.** The published powder route fires in the same
  window from other reagents [4]; the CsF + BeF₂ charge itself was not found published.
- **Phonons are machine-learned.** No DFT phonon calculation exists for this compound.
- **Hull at temperature** uses a Neumann–Kopp estimate for the target's vibrations.

## 9. Literature

**Searches** (OpenAlex unless stated; hits returned, relevant ones in brackets):
"CsBe2BO3F2 deep-ultraviolet nonlinear optical crystal" 4 [Kang 2012, Chen 2016 chapter];
"cesium beryllium borate fluoride CBBF synthesis structure" 1 [0];
"CsBe2BO3F2 crystal growth" (OpenAlex, Crossref) 14 [McMillen thesis 2007];
"RbBe2BO3F2 CsBe2BO3F2 hydrothermal growth" 2 [the same thesis];
"CsBe2BO3F2 second harmonic generation absorption edge birefringence" (Crossref, OpenAlex)
11 [0]; "caesium fluoroberyllium borate" (Crossref, OpenAlex) 11 [ref. 1];
"Ultraviolet nonlinear optical crystal: CsBe2BO3F2" (Crossref) 8 [0, although that is
the exact title of ref. 4]; "KBe2BO3F2 family RbBe2BO3F2 CsBe2BO3F2 flux growth
spontaneous nucleation" (Crossref) 8 [KBBF growth papers only]; "CsBe2BO3F2" 12 [refs. 4,
6, 7]; "CBBF crystal deep ultraviolet harmonic generation Cs" 8 [ref. 5];
"isotropic area negative thermal expansion KBe2BO3F2 RbBe2BO3F2 CsBe2BO3F2" 1 [ref. 6];
"Podberezskaya beryllium borate-fluorides MBe2(BO3)F2 structure" (Crossref, OpenAlex) 6
[ref. 3]. The Crystallography Open Database holds two CsBe₂BO₃F₂ entries (1511452,
2104393). Wikipedia was searched under CsBe2BO3F2, caesium beryllium fluoroborate, cesium
fluoroberyllium borate and CBBF, with no page about the compound.

**Result.** The compound is known: structure 1975 [3], redetermined in R32 in 2009 [1],
powder, flux-grown crystals and optical constants 2011 [4]. The published solid-state
route uses Cs₂CO₃, BeO, NH₄HF₂ and H₃BO₃ [4]. The CsF + BeF₂ + BeO + B₂O₃ charge proposed
above was not found in what was read, which does not show that it has never been used.

1. C. D. McMillen, J. Hu, D. G. VanDerveer, J. W. Kolis, *Trigonal structures of
   ABe₂BO₃F₂ (A = Rb, Cs, Tl) crystals*, Acta Cryst. B **65**, 445–449 (2009).
   [doi:10.1107/S0108768109024161](https://doi.org/10.1107/S0108768109024161).
   **Full text read.** Hydrothermal spontaneous nucleation in Ag ampoules with 1 M
   fluoride mineraliser; CBBF in R32, a = 4.4575(6) Å, c = 21.310(4) Å, R1 = 0.016,
   Flack 0.09(7); bond lengths and F–Cs–F angles; R32 against C2; trends from K to Cs.
2. Crystallography Open Database, entry 2104393, CsBe₂BO₃F₂, from reference 1.
   [cod/2104393](https://www.crystallography.net/cod/2104393.html). **Index record
   read:** R32, a = 4.4575 Å, c = 21.31 Å, V = 366.69 Å³, Z = 3, 293 K (the paper gives
   c = 21.310(4) Å, V = 366.68(10) Å³).
3. I. A. Baidina, V. V. Bakakin, L. R. Batsanova et al., *X-ray structural study of
   borato-fluoroberyllates with the composition MBe₂(BO₃)F₂ (M = Na, K, Rb, Cs)*, J. Struct.
   Chem. **16**, 1050–1053 (1975).
   [doi:10.1007/BF00747870](https://doi.org/10.1007/BF00747870). **Metadata read**, with
   COD entry [1511452](https://www.crystallography.net/cod/1511452.html) (index record):
   C2, a = 7.695 Å, b = 4.446 Å, c = 7.544 Å, β = 109.7°.
4. H. Huang, C. Chen, X. Wang et al., *Ultraviolet nonlinear optical crystal:
   CsBe₂BO₃F₂*, J. Opt. Soc. Am. B **28**, 2186–2190 (2011).
   [doi:10.1364/JOSAB.28.002186](https://doi.org/10.1364/JOSAB.28.002186).
   **Full text read.** Solid-state powder at 720 °C in air; B₂O₃–CsF flux growth from
   800 to 650 °C in Pt; incongruent melting at 950 °C (DSC); R32, a = 4.4391(6) Å,
   c = 21.125(4) Å (its table gives Z = 4, which does not fit cell and formula; Z = 3);
   UV cut-off 151 nm; n_o and n_e at 11 wavelengths with Sellmeier fits; type-I
   phase-matching angles; d₁₁ = 0.5 pm V⁻¹.
5. L. Kang, Z. Lin, *Deep-ultraviolet nonlinear optical crystals: concept development
   and materials discovery*, Light Sci. Appl. **11**, 201 (2022).
   [doi:10.1038/s41377-022-00899-1](https://doi.org/10.1038/s41377-022-00899-1).
   **Full text read in part (pages 3, 5, 6).** Table 1, experimental rows: CBBF E_g 8.23
   eV, d₂₂ 0.50 pm V⁻¹, Δn (400 nm) 0.064, λ_UV 151 nm, λ_PM 202 nm; KBBF 8.45 eV, 0.088,
   147 nm, 161 nm; RBBF 8.18 eV, 0.078, 152 nm, 174 nm. CBBF's Δn is 3/4 of KBBF's and it
   cannot reach deep-UV phase matching.
6. X. Jiang, M. S. Molokeev, W. Li et al., *The mechanism of the area negative thermal
   expansion in KBe₂BO₃F₂ family crystals: a first-principles study*, J. Appl. Phys.
   (2016). [doi:10.1063/1.4941266](https://doi.org/10.1063/1.4941266). **Abstract read.**
   States that the K, Rb and Cs members show isotropic area negative thermal expansion over
   a wide temperature range (from an earlier study it cites), driven by distortion of the
   BeO₃F tetrahedra.
7. L. Kang, S. Luo, H. Huang et al., *Ab initio studies on the optical effects in the deep
   ultraviolet nonlinear optical crystals of the KBe₂BO₃F₂ family*, J. Phys.: Condens.
   Matter **24**, 335503 (2012).
   [doi:10.1088/0953-8984/24/33/335503](https://doi.org/10.1088/0953-8984/24/33/335503).
   **Abstract read.** The birefringence difference in the family depends on the volume
   density of BO₃ groups.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, properties,
  hull, family), `energy_runs_pbe_mp` (second hull; routes, contact, window and
  temperature tools), `energy_runs_scan`, `energy_runs_mbj`, `dielectric_pbe`,
  `el_transport_pbe`, `phonons_pbe_equflashv2`. Measured cells and bond lengths from
  references 1, 3 and 4; measured refractive indices, cut-off, phase matching and
  synthesis from reference 4; the KBBF and RBBF optical values from the compilation in
  reference 5. The measured volumes and densities were computed here from the cells in
  references 1 and 4.
- **Tools.** The group's reaction-graph tools (routes, window, contact, metathesis, hull
  at temperature, calorimetric error, kinetic floor), tuga‑sp property models, pymatgen,
  POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
