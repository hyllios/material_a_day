# RbGe₃As₃ — rubidium germanium arsenide, a layered Zintl semiconductor

*A Material a Day · entry 50 · 16 December 2026 · status: **known***

> **In one paragraph.** RbGe₃As₃ is a known compound. It was made from the elements at
> 600 °C in a sealed silica tube and its structure was solved on a single crystal at
> 193 K: orthorhombic Pnma, a = 10.1657 Å, b = 3.7595 Å, c = 19.028 Å, black needles
> [1, 2]. Corrugated [Ge₃As₃]⁻ layers of germanium–arsenic bonds, with one Ge–Ge bond per
> formula unit, are stacked along c with rubidium ions between them. It is one of four
> isostructural arsenides ATt₃As₃ (A = K, Rb; Tt = Ge, Sn) reported together [1]. All
> three Alexandria tables put it on the hull, 36 meV/atom below its competitors in PBE, 27
> in PBE-MP and 14 in SCAN. The calibration point of this entry is the cell: PBE matches
> the structure atom for atom but makes the volume **10 % too large**, mostly through c
> (+6 %). It does the same for all four members of the family. No gap has been measured;
> PBE gives 0.92 eV (indirect) and the authors' own LDA calculation 1.22 eV [1]. The
> hull's first two-reagent route is 3 GeAs + Rb; the published one is the elements, held
> at 600 °C, below the boiling point of rubidium, with yields limited by loss of
> rubidium [1]. Arsenic and its compounds are toxic.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | RbGe₃As₃ (stored in Alexandria as Rb(GeAs)₃) |
| Alexandria id | `agm003237248` (the same id in the PBE, PBE-MP, PBEsol and SCAN tables) |
| Space group | Pnma, no. 62, Z = 4, all seven sites on mirror planes (4c) |
| Cell (PBE) | a = 10.2235 Å, b = 3.8851 Å, c = 20.1765 Å, V = 801.4 Å³ |
| Cell (PBEsol) | 9.7836, 3.8413, 19.1635 Å, V = 720.2 Å³ (same axis order) |
| Cell (measured, 193 K) | a = 10.1657(19) Å, b = 3.7595(7) Å, c = 19.028(4) Å, V = 727.2(2) Å³ [1, 2] |
| Volume per formula unit | 200.35 Å³ (PBE); 181.8 Å³ (measured) |
| Density | 4.377 g cm⁻³ (PBE); 4.823 g cm⁻³ from the measured cell [2] |
| Structure type | the ATt₃As₃ type of [1]; prototype label `AB3C3_oP28_62_c_3c_3c` |
| Formation energy | −0.211 eV/atom (PBE) |
| Appearance | black needles [2]; needle-shaped crystals [1] |
| Composition (EDX, 4–5 crystals) | Rb 16(1), Ge 40(2), As 44(2) at. %, against 14.3 / 42.9 / 42.9 ideal [1] |

**Calibration of the cell.** The measured and computed structures are the same: with the
cell scaled, every atom maps onto its partner (pymatgen's structure matcher, rms
displacement 0.16 of the mean atomic spacing). The lengths are not. PBE makes a 0.6 %,
b 3.3 % and c 6.0 % too long, and the volume 10.2 % too large. Bonds inside the layer are
only 1.4–2.2 % long (Ge–As 2.455–2.561 Å against 2.421–2.505 Å measured; Ge–Ge 2.591
against 2.541 Å). The rest of the excess is between the layers: the shortest Rb–As
distance is 3.496 Å in PBE against 3.380 Å measured (+3.4 %), and one Rb–As1 contact
goes from 3.673 Å measured [1] to 4.127 Å in PBE (+12 %), so the eight-fold Rb shell of
the paper loses a member. c, the stacking axis, carries most of the error. One caveat on
"atom for atom": Ge and As scatter X-rays almost alike, and the authors could not refine
the Ge/As distribution of the Ge compounds; they assumed the ordering found in the Sn
compounds, supported by an LMTO calculation in which swapping the Ge3 and As2 sites of
KGe₃As₃ costs 0.12 eV per formula unit [1]. The match therefore checks positions, not
which atom sits on them. The measurement was made at 193 K, and cooling cannot explain
a 10 % volume difference. Section 3 shows the same error in all four members of the
family. PBEsol gets the volume within 1 % (720.2 Å³) but distributes it wrongly: a is 3.8 %
too short, b 2.2 % too long and c 0.7 % too long. Neither functional reproduces the shape
of this cell, and every computed property below was evaluated on a cell that is too large,
in PBE by 10 %.

No Wikipedia page about this compound was found. (A page on arsenidogermanates as a class
exists; it is not about this compound.)

The CIF is [`Rb(GeAs)3.cif`](Rb%28GeAs%293.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Rb–Ge–As phase diagram (PBE)">
</picture>

The Rb–Ge–As triangle in `energy_runs_pbe` has 16 phases on the hull. RbGe₃As₃ sits close
to the Ge–As edge, above GeAs. It shares tie lines with Ge, GeAs, GeAs₂, Rb₃As₁₁, Rb₂As₃
and Rb₂GeAs₂ (all computed).

| phase | space group | depth below competitors, PBE (meV/atom) | PBE gap (eV) |
|---|---|---|---|
| RbGe₃As₃ | Pnma | 36 | 0.92 |
| Rb₂GeAs₂ | Ibam (72) | 49 | 0.77 |
| Rb₅GeAs₃ | Pnma (62) | 39 | 0.16 |
| GeAs | C2/m (12) | 9 | 0.64 |
| GeAs₂ | Pbam (55) | 18 | 0.80 |
| Rb₃As₁₁ | Pbcn (60) | 57 | 1.51 |
| Rb₂As₃ | Fmmm (69) | 42 | 0.56 |
| RbGe | I4₁/acd (142) | 133 | 0.87 |

The PBE-MP table, which the route tools use, has one more Rb–As phase on its hull, Rb₃As₇
(Pbca, no. 61), and it is in RbGe₃As₃'s competing assemblage there:
⅔ GeAs + 7⁄3 Ge + ⅓ Rb₃As₇.

## 3. Structure

<img src="structure.png" width="640" alt="Crystal structure of RbGe3As3: corrugated Ge–As layers (Ge cyan, As light violet) with Rb (violet) between them; right, looking along the short axis">

*Two views of the computed (PBE) cell. Right: the stacking of the layers along c, looking
down the 3.89 Å axis. Ge cyan, As light violet, Rb violet.*

| site | Wyckoff | x, y, z (PBE) | nearest neighbours (PBE, Å) |
|---|---|---|---|
| Rb | 4c | 0.25, 0.2566, 0.5489 | As 3.496, 3.536 ×2, 3.791 ×2; Ge 3.755 ×2 |
| Ge1 | 4c | 0.25, 0.3458, 0.8379 | As 2.455, 2.458, 2.499 ×2 (tetrahedron) |
| Ge2 | 4c | 0.25, 0.3784, 0.2455 | As 2.514, 2.524 ×2; Ge3 2.591 |
| Ge3 | 4c | 0.25, 0.4820, 0.3627 | As 2.561 ×2; Ge2 2.591 (three bonds) |
| As1 | 4c | 0.25, 0.0072, 0.3607 | Ge 2.499 ×2, 2.514 |
| As2 | 4c | 0.25, 0.1520, 0.9100 | Ge 2.458, 2.561 ×2 |
| As3 | 4c | 0.25, 0.2722, 0.7220 | Ge 2.455, 2.524 ×2 |

(Coordinates in the tool's setting, with the 3.89 Å axis first.)

**How the units connect.** Every germanium and every arsenic is bonded only to
germanium and arsenic, and these bonds build corrugated layers that run through the cell
and are stacked along c. Ge1 is tetrahedral (four As). Ge2 and Ge3 are joined by a
2.591 Å Ge–Ge bond: Ge2 has three As besides, Ge3 only two. Every As has three Ge
neighbours. The paper describes the layer as five-membered Ge1–As3–Ge2–Ge3–As2 rings
decorated with As1 "handles" [1]. Rubidium sits between the layers. The paper gives it
six As in a distorted octahedron plus two Ge, a bicapped trigonal prism (CN 8) [1]; in
the PBE cell one of those As has moved out to 4.127 Å and the shell within 3.8 Å is
seven-fold (As and Ge at 3.50–3.79 Å).

**Electron count.** Count each two-centre bond as shared. A four-bonded Ge and a
three-bonded As are then formally neutral, and a three-bonded Ge carries a lone pair and a
charge of −1. Ge3 is that atom, so each layer is [Ge₃As₃]⁻ and the electron count closes
with Rb⁺. The paper gives the same formal charges, and with oxidation states instead
reads the three Ge sites as +4, +3 and +1, a mixed-valent compound (bond valence sums 4.0,
3.4 and 2.3 for the Ge sites of KGe₃As₃) [1]. The count predicts a closed-shell
semiconductor, and PBE agrees (section 4).

**The measured structure.** The model of [1, 2] has the same seven sites and the same
connectivity, with Ge–As 2.421–2.505 Å and Ge–Ge 2.541 Å. Its rubidium has a very large
displacement parameter along the short axis (U₂₂ = 0.259 Å², against 0.041 and 0.049 Å²
for U₁₁ and U₃₃, and 0.016–0.022 Å² U_eq for Ge and As). The authors also refined Rb split
over two half-occupied positions 0.6 Å apart off the mirror plane (U₂₂ then 0.077 Å², with
slightly worse agreement factors). They read it as rubidium being pushed off its ideal
site by a short Rb–Rb contact: the b axis, which is the Rb–Rb distance, is 3.76 Å, well
below the 4.32 Å sum of metallic radii [1]. PBE makes b 3.885 Å; whether the excess in b
is the same strain relieved is my reading, not computed. The data set of RbGe₃As₃ is the
weakest of the four (R_int 0.136, R(F) 0.062) [1].

**The family.** Joining `energy_runs_pbe` on the prototype label and space group returns
51 entries, most of them other structures (Ca₃AlAs₃, La₃S₃N, Ga₃Te₃I, Sc₃Si₃Ir, ...). The
label groups structures by Wyckoff count, not by connectivity. Four entries are this
structure, the four compounds of [1]. All four are on the PBE hull, and the PBE cell
error is the same in each:

| compound | depth (PBE, meV/atom) | PBE gap (eV) | LDA gap [1] (eV) | measured cell (Å) [1] | PBE error a / b / c / V |
|---|---|---|---|---|---|
| KGe₃As₃ | 39 | 0.92 | 0.71 | 9.9931, 3.7664, 18.607 (193 K) | +1.5 / +2.8 / +6.1 / +10.6 % |
| RbGe₃As₃ | 36 | 0.92 | 1.22 | 10.1657, 3.7595, 19.028 (193 K) | +0.6 / +3.3 / +6.0 / +10.2 % |
| KSn₃As₃ | 44 | 0.54 | 0.50 | 10.199, 4.084, 19.24 (173 K) | +3.5 / +1.9 / +3.6 / +9.2 % |
| RbSn₃As₃ | 54 | 0.60 | 0.73 | 10.3211, 4.0917, 19.57 (173 K) | +3.2 / +2.0 / +4.2 / +9.7 % |

(The LDA gaps are TB-LMTO-ASA calculations of the authors, not measurements.)

A 9–11 % volume excess is two to three times what PBE usually makes on a semiconductor
(this is general experience, not a number retrieved here). That it is the same across
K/Rb and Ge/Sn points to the functional's handling of the interlayer region, not to one
bad entry. No Cs or Na member, no phosphide or antimonide analogue (Cs(GeAs)₃,
Na(GeAs)₃, Cs(SnAs)₃, K(GeP)₃, Rb(GeP)₃, Rb(GeSb)₃) and no RbSi₃As₃ is in the PBE table
at all. The same reactions with sodium gave no Na member: they gave NaGe₆As₆ or NaSn₂As₂
instead [1]. KSi₃As₃ is on the PBE hull in a different, Pbam structure; the paper confirms
that KSi₃As₃ is a layered compound not isostructural with this family, and that NaGe₃P₃
shares the colouring of the layers but stacks them in a polar arrangement [1].

## 4. Computed properties

All PBE on the PBE cell (10 % too large) unless stated.

**Electronic structure.** A closed-shell, nonmagnetic semiconductor.

| method | gap (eV) |
|---|---|
| PBE (MatPES settings), PBE cell | 0.92 indirect, 0.98 direct |
| PBEsol, PBEsol cell | 0.56 indirect, 0.70 direct |
| SCAN on the PBEsol cell | 0.76 indirect, 0.90 direct |
| tuga-sp, PBE gap model | 0.81 |
| tuga-sp, MBJ model (MAE 0.17 eV) | 0.71 |
| LDA, TB-LMTO-ASA, authors' calculation [1] | 1.22 |
| measured | none reported [1] |

The gap depends on the cell. The PBEsol cell has the right volume, and on it PBE-type
functionals give a gap 0.36 eV smaller than on the PBE cell, while SCAN reopens it to
0.76 eV. PBE usually underestimates gaps, but here the expanded PBE cell works the other
way, so the PBE number is not a lower bound. The authors' LMTO calculation gives 1.22 eV,
and for the K compound 0.71 eV, a 0.5 eV widening from K to Rb that PBE does not show
(0.92 eV for both). Atomic-sphere LDA carries its own errors, so this is a disagreement
between two calculations, not a calibration. The paper reports no optical, transport or
other physical measurement; the authors write that the syntheses and the air sensitivity
have to be worked out first [1]. A gap below about 1.2 eV fits black crystals [2].

**Dielectric response** (DFPT, PBE). ε∞ = 6.6, 12.0, 13.5 along the principal axes (mean
10.7), refractive index 3.27. This is the electronic part only, not the static constant.
The ratio of 2 between the smallest and largest component reflects the layers. Born
charges are anomalous, as is usual in covalent networks: Ge from −1.08 to +2.07 and As
from −2.23 to −0.37 depending on site and direction. Rb averages +1.56 (0.98–2.26), above
its nominal +1. No piezoelectric response (centrosymmetric).

**Charge transport** (PBE bands, constant relaxation time). Density-of-states masses
1.22 (electrons) and 2.56 (holes); conductivity masses at 10¹⁹ cm⁻³ 0.51 (electrons) and
1.24 (holes). The branch-point energy is 0.42 eV above the valence-band maximum, near the
middle of the 0.90 eV gap, so neither carrier type is favoured. Seebeck coefficients at
300 K: n-type −297 µV/K at 10¹⁹ cm⁻³ and −113 at 10²⁰; p-type +412 and +219. With a gap
this small the numbers matter mainly at the lower dopings and lower temperatures.

**Mechanical** (machine-learned; neither is a DFT number).

| | bulk (GPa) | shear (GPa) | Young (GPa) |
|---|---|---|---|
| tuga-sp | 27.9 | 20.8 | 38.6 |
| EquFlashV2 elastic tensor (VRH) | 17.1 | 12.1 | 29.3 |

The two models disagree by 40–60 %. The EquFlashV2 tensor is very anisotropic (universal
anisotropy index 3.0). It is stiff along the 3.89 Å axis (C₂₂ = 79 GPa, in the tool's axis
order) and soft both across the layers and along a (C₁₁ = 24, C₃₃ = 23 GPa), with a small
shear constant C₆₆ = 4.9 GPa. Poisson's ratio is 0.21. Read these as a description of the
anisotropy, not as values, and note they are on the PBE cell.

**Lattice dynamics.** Phonons not computed in the group's DFPT set for this structure.
(The set holds one other RbGe₃As₃ polymorph, a cubic Pm-3n structure, `agm005400483`,
200 meV/atom above the hull, with imaginary modes; it is not this compound.) The
EquFlashV2 machine-learned harmonic phonons in Alexandria find the PBE structure
dynamically stable: no imaginary modes, lowest optical mode 13.8 cm⁻¹, highest mode
276 cm⁻¹, Debye temperature θ_D2 298 K. This is a potential, not DFT, on the oversized
cell, so the soft modes are probably softer here than in the real crystal. The large Rb
displacement measured along the short axis [1, 2] is read by the authors as static
displacement off a crowded site (section 3); a soft Rb mode would fit it too, but that
connection was not computed.

**Magnetism.** None (zero moment, closed shell).

**Not computed.** DFPT phonons, the static dielectric constant, an HSE or GW gap, the
measured-cell gap with PBE, the exfoliation energy of a layer.

## 5. Is it stable?

| table | distance above hull | depth below competitors |
|---|---|---|
| `energy_runs_pbe` (reference) | 0 | 35.6 meV/atom |
| `energy_runs_pbe_mp` (route tools) | 0 | 26.5 meV/atom, against ⅔ GeAs + 7⁄3 Ge + ⅓ Rb₃As₇ |
| `energy_runs_scan` (on PBEsol cells) | — | 14.3 meV/atom |
| `energy_runs_ps` (PBEsol) | 0 | — |

The tables agree that it is on the hull. The margin is small and shrinks from PBE to SCAN.
The calorimetric survey of the route tools has no class for arsenides. For the nearest
classes, sulfides and nitrides, the scatter of computed against measured formation
enthalpies is 83–84 meV/atom (median absolute deviation). The 14–36 meV/atom margin is
smaller than that, so **the margin is not resolved** against absolute errors of that
size. Two things reduce the worry. The competitors are other Ge–As and Rb–As phases, so
errors largely cancel. And the compound was made as the major phase after 10 days at
873 K [1], which is the experimental answer to whether it is stable at that temperature.

**At temperature** (`hull_at_T`, phonons with measured element data). The margin holds
at −26.5 meV/atom (300 K), −28.3 (600 K), −28.5 (900 K) and −26.2 (1100 K). The
vibrational scatter for this class is 7 meV/atom at 900 K and above. At 1273 K the
margin is −18.9 meV/atom, with Ge in the melt among the competitors. Heating does not
change the sign.

The harmonic phonons are stable (section 4). The cell error says that the PBE energy
landscape around this structure is not accurate. It does not say the compound is
unstable.

## 6. How to make it

**As published** [1]. Rb, Ge and As in a 1 : 3 : 3 ratio, loaded in an argon glovebox
into an alumina crucible inside a fused-silica tube, evacuated and sealed. Heated to
600 °C (873 K) over 2 days, held 10 days, cooled over 2 days. The K compounds were fired
at 650 °C; the Rb ones were kept at 600 °C to limit evaporation of rubidium, which boils
at 688 °C. The product was the title compound as the major phase, typically with
unreacted Ge as a minor phase. Yields varied because some alkali metal was lost from the
charge, which browned the silica. The authors suggest excess alkali metal or a welded
metal tube as remedies.

**What the hull proposes.** There are 103 byproduct-free routes from the phases of the
Rb–Ge–As system. Ranked by R6 (fewest reagents, then least driving force):

| route | ΔE (meV/atom of mixture) | note |
|---|---|---|
| 3 GeAs + Rb | −172.6 | the only two-reagent route |
| ⅔ GeAs + 7⁄3 Ge + ⅓ Rb₃As₇ | −26.5 | the competing assemblage read backwards |
| 8⁄3 Ge + ⅓ GeAs₂ + ⅓ Rb₃As₇ | −28.4 | |
| 3 Ge + ⅓ Rb₃As₇ + ⅔ As | −35.0 | |
| 1.5 GeAs + 1.5 Ge + ½ Rb₂As₃ | −42.5 | |
| Rb + 3 Ge + 3 As (the elements) | −211.0 | the published route [1] |

The R6 first choice, 3 GeAs + Rb, uses the same elements as the published route with Ge
and As already combined. It may help, because GeAs does not lose arsenic as easily as
elemental arsenic does (general knowledge, not computed). It does not address the problem
the authors actually met, which was loss of rubidium, not of arsenic [1].

**The path** (`reaction_pathway`, 900 K, elements). Every pair is under kinetic control.
Rb + As can give Rb₂As₃, RbAs, Rb₃As₇ or Rb₅As₄ (within 60 meV/atom of each other).
Ge + As gives GeAs₂ or GeAs (2 meV/atom apart). Rb + Ge gives RbGe or Rb₄Ge₂₃. None of
the first products uses up the driving force to the target. The direct reaction is
−284 meV/atom of target at 900 K on the measured scale.

**One route in practice.**
- **Charge**: Rb + 3 Ge + 3 As, or 3 GeAs + Rb. Load under argon; rubidium is liquid
  above 312 K and burns in air.
- **Container**: an alumina crucible (inert in the 0 K contact table, and the container
  of [1]) inside an evacuated, sealed silica ampoule. SiO₂, BN and C are also on tie
  lines with the compound. Nb (−252 meV/atom), Ta (−115), Ni, Fe, Pt, Pd and Mo all
  react with the product in the contact table. That bears on the welded metal tube the
  authors propose [1]: the usual Nb and Ta tubes are not inert to RbGe₃As₃ on paper, so a
  tube would still need the alumina liner.
- **Temperature**: bottom, Ge's Tammann temperature, 606 K (the highest in the charge).
  Laboratories fire charges like this one at 1028 ± 223 K. Top: arsenic boils (sublimes)
  at 887 K, so above it the charge is held only by the sealed tube. The published 873 K
  lies just below that line, and well below rubidium's boiling point (961 K), which is
  the limit the authors chose it by [1]. Ge melts at 1211 K. The margin at 1273 K is
  still −18.9 meV/atom, but that is closed-system thermodynamics with Ge liquid.
- **Window in the open elements** (0 K, 25 meV/atom level). In μ_As it runs from
  −0.33 to −0.015 eV, so it reaches almost to arsenic saturation and extends 0.3 eV to
  the arsenic-poor side. It is −1.38 to −0.66 eV in μ_Rb. On the Ge side it is open above, so excess Ge
  coexists.
- **Atmosphere**: none, sealed vacuum. Oxygen reacts strongly (−589 meV/atom, to Rb₂GeO₃,
  GeAs and GeAs₂). Nitrogen and CO₂ react on paper, so do not fill with them.

**Impurities and what each means** (from the competing assemblages):
removing Rb from RbGe₃As₃ leaves Ge₃As₃, so a rubidium-poor charge ends as the target plus
GeAs (my arithmetic on the tie lines). GeAs or GeAs₂ with a Rb–As phase (Rb₃As₇,
Rb₃As₁₁) means a germanium-poor or under-reacted charge. Elemental Ge means arsenic was
lost to the gas phase or the reaction did not finish. Rb₂GeAs₂ means a rubidium-rich
charge. The published products held unreacted Ge, and the authors saw rubidium lost to
the silica [1]; the two together point to incomplete reaction rather than to a clean
loss of one element.

**Powder lines.** Computed on the PBE cell, Cu Kα: 002 at 8.77° (66), 024 at 24.80° (43),
016 at 27.93° (33), 121 at 29.21° (100), 122 at 30.22° (33), 200 at 46.76° (31), 145 at
48.22° (52). Because PBE makes c 6 % long, the real lines are at higher angle. 002 falls at
9.29° on the measured cell (my calculation from [1, 2]). Match against the measured cell,
not these positions. The authors identified their products by powder diffraction (Cu Kα₁)
[1].

**Metathesis (tested).** On paper it works:

| charge | products | ΔE (meV/atom) |
|---|---|---|
| RbCl + NaGeAs + 2 GeAs | RbGe₃As₃ + NaCl | −18.7 |
| RbF + NaGeAs + 2 GeAs | RbGe₃As₃ + NaF | −63.2 |
| RbCl + KGe₃As₃ | RbGe₃As₃ + KCl | −2.4 |

NaCl and NaF are on tie lines with the target in the contact table, so the salt would not
attack the product. NaGeAs is a computed hull phase that would have to be made first; its
literature was not checked. The fluoride charge has the clearer margin. The K → Rb
exchange is −2.4 meV/atom and not resolved; KI and KBr in fact run it backwards
(RbGe₃As₃ + KI → KGe₃As₃ + RbI, −4.2). Whether the salt can be washed out without
hydrolysing the arsenide was not checked. The 0 K contact table puts water on a tie line
with the compound, but that says nothing about acids or surfaces.

**Hazards.** Arsenic and its compounds are toxic and carcinogenic. Rubidium ignites in air
and reacts violently with water. Arsenides can release arsine with acids. These are
general chemical knowledge, not retrieved here. Open ampoules in a fume hood.

## 7. What it is good for

No use has been demonstrated. The paper [1] is structural; it motivates the search with
the general case that small-gap Zintl phases are candidates for thermoelectrics, but
measures no property of these compounds. Its outlook names three things to try:
photoelectron or Mössbauer spectroscopy to test the mixed valence of the tetrel atoms, ion
exchange of the alkali metal (done in KSi₃As₃), and physical property measurements once
the synthesis is optimised and the air sensitivity known. The computed Seebeck
coefficients of section 4 are the relevant numbers for the thermoelectric case, and they
rest on the PBE cell. Related layered Zintl pnictides of a different family (ATt₂Pn₂,
e.g. NaSn₂As₂) have been exfoliated [6]. Whether RbGe₃As₃ can be is unknown; its layers
are charged and held by Rb⁺, not by van der Waals gaps.

## 8. How this could be wrong

- **The cell.** PBE overestimates the volume by 10 %. Every computed property was
  evaluated on that cell: gaps, ε∞, masses, phonons and moduli. The gap changes by
  0.36 eV between the PBE and PBEsol cells. The moduli and soft modes are probably too
  low.
- **The gap.** No gap has been measured [1]. The PBE number is not a lower bound here,
  because the expanded cell may open it, and the computed values span 0.56–1.22 eV.
- **The margin.** 14–36 meV/atom, below the 83 meV/atom scatter of the nearest classes
  on file. There is no arsenide class to quote, so this error is borrowed.
- **The Rb site.** The measured Rb displacement is very large along the short axis, and
  the paper models it either on the mirror plane or split over two half-occupied
  positions 0.6 Å apart [1]. The site stays fully occupied in both, so the composition
  is the ideal one, but the real Rb is not where the computed cell puts it.
- **The Ge/As ordering.** It was assumed, not refined, in the Ge compounds [1]. The
  atom-for-atom match of section 1 does not test it.
- **The literature.** One paper [1] holds everything measured on this compound, and it
  reports structure and composition only.
- **The routes** are 0 K thermodynamics, and favourable is not fast. The pathway is under
  kinetic control at every pair.
- **Machine-learned numbers** (moduli, MBJ gap, phonons) are screening estimates. The two
  modulus models disagree by up to 60 %.

## 9. Literature

**Queries** (OpenAlex unless stated), with the number of results:

| query | hits | relevant |
|---|---|---|
| Ternary arsenides ATt3As3 K Rb Ge Sn layered structures | 5 | [1], [3], [4] |
| RbGe3As3 | 0 | — |
| rubidium germanium arsenide | 10 | [4] only, family |
| Khatun Mar arsenide germanium potassium rubidium | 0 | — |
| Mansura Khatun thesis alkali metal tetrel arsenides | 0 | — |
| KGe3As3 layered arsenide | 2 | [1], [4] |
| alkali metal germanium arsenide Zintl layered semiconductor | 10 | [4], [6], family only |
| Wikipedia: RbGe3As3, rubidium germanium arsenide, Rb(GeAs)3 | — | no page on the compound |

**Result.** The compound is known. It was reported in 2016 with its three siblings,
structure from single crystals [1, 2]. The paper reports synthesis, structure,
composition and LDA band structures; no measured gap, transport or other property.
Nothing else on RbGe₃As₃ itself was found.

**References**

1. M. Khatun, S. S. Stoyko, A. Mar, "Ternary arsenides ATt₃As₃ (A = K, Rb; Tt = Ge, Sn)
   with layered structures", *J. Solid State Chem.* **238**, 229–235 (2016),
   https://doi.org/10.1016/j.jssc.2016.03.035. *Read: full text* (the supplementary data
   were not read).
2. Crystallography Open Database, entry 1561510 (the structure of [1]),
   https://www.crystallography.net/cod/1561510.html. *Read: the deposited CIF (cell,
   temperature, colour, habit, atomic coordinates and displacement parameters); the
   reflection list and the end of the file were not read.* The cells of KGe₃As₃,
   KSn₃As₃ and RbSn₃As₃ in section 3 are also in COD entries 1561509, 1561511 and 1561512
   (index records of the same paper; *read: cell and temperature only*) and agree with
   Table 1 of [1].
3. ChemInform abstract of [1], *ChemInform* (2016),
   https://doi.org/10.1002/chin.201628003. *Read: abstract*; superseded by the full text
   of [1].
4. J. Mark et al., "Two-dimensional and three-dimensional tetrel-arsenide frameworks
   templated by Li and Cs cations", *Chem. Mater.* (2021),
   https://doi.org/10.1021/acs.chemmater.1c01053. *Read: abstract.* Li₁.₀₈Ge₄.₉₂As₇ and
   Cs₀.₁₁Zn₀.₀₅Si₀.₉₅As, other layered or framework tetrel arsenides.
5. J. Mark et al., "Chemical and electrochemical lithiation of van der Waals
   tetrel-arsenides", *Chem. Eur. J.* (2019), https://doi.org/10.1002/chem.201900339.
   *Read: abstract.* Layered Li₀.₉Ge₂.₉As₃.₁ (Pbam).
6. M. Q. Arguilla et al., "NaSn₂As₂: an exfoliatable layered van der Waals Zintl phase",
   *ACS Nano* (2016), https://doi.org/10.1021/acsnano.6b04609. *Read: abstract.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`, the dielectric and
  transport tables, and the EquFlashV2 elastic and phonon tables. Reaction energies,
  routes, contact, firing window, pathway and margins at temperature come from the hull
  and reaction table built on `energy_runs_pbe_mp` (the `reactions` tools of the group's
  `reaction_graph` repository). The group's DFPT phonon set (Quantum ESPRESSO, PBEsol)
  was searched and does not hold this structure. Measured cells, distances, synthesis
  and composition from [1], structure files from the Crystallography Open Database [2].
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gaps; pymatgen's structure matcher for the comparison with
  the measured structure.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge or on my own reading of the structure,
  the text says so.
