# Te₂O₅ — ditellurium pentoxide, a mixed-valence tellurium(IV,VI) oxide

*A Material a Day · entry 58 · 28 December 2026 · status: **known***

> **In one paragraph.** Te₂O₅ is a known compound. A phase of this composition was
> reported in 1965 from heating telluric acid, H₆TeO₆, or TeO₃ to 406 °C [3]; the crystals
> whose structure was solved in 1972–73 were grown hydrothermally, from Te(OH)₆ in water at
> about 370 °C and 900 bar for five days [1, 2]. It is monoclinic P2₁, a = 5.368 Å,
> b = 4.696 Å, c = 7.955 Å, β = 104.82° [1]. Half of its tellurium is Te(VI) in TeO₆
> octahedra, which share corners in layers, and half is Te(IV) with four oxygens and a lone
> pair, in chains that join the layers. It is the oxide between TeO₂ and TeO₃. All four
> tables checked put it on the hull, but only 6–9 meV/atom below its competitors, far less
> than the error of computed formation energies. The PBE cell is 8 % too large in volume
> and PBEsol 3 %; against the measured bonds, PBE makes the Te(VI)–O bonds 2.2 % too long
> and the Te(IV)–O bonds 1.1 %. In PBE the competing TeO₃ is a layered polymorph that PBEsol
> and SCAN put above the rhombohedral TeO₃, which also keeps the known Te₄O₉ 4 meV/atom off
> the PBE hull. The hull places both oxygen-loss steps, TeO₃ → Te₂O₅ and Te₂O₅ → TeO₂, at
> higher temperature than a 2025 assessment of the Te–O system estimates them [10]. The
> computed heat capacity at room temperature is within 1.4 % of the assessed one. Its powder
> doubles the frequency of 1064 nm light about 400 times more strongly than quartz powder
> [5]. Tellurium compounds are toxic.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Te₂O₅ (ditellurium pentoxide, tellurium(IV,VI) oxide, Te(IV)Te(VI)O₅) |
| Alexandria id | `agm003215684` (PBE table; the same id in the PBE-MP, PBEsol and SCAN tables) |
| Space group | P2₁, no. 4, Z = 2 (polar and chiral) |
| Cell (PBE) | a = 5.5093 Å, b = 4.7921 Å, c = 8.1463 Å, β = 102.77°, V = 209.75 Å³ |
| Cell (PBEsol) | a = 5.461 Å, b = 4.710 Å, c = 7.968 Å, β = 103.2°, V = 199.5 Å³ |
| Cell (measured) | a = 5.3680(7) Å, b = 4.6959(8) Å, c = 7.9551(11) Å, β = 104.82(1)°, V = 193.85(5) Å³, Z = 2; powder diffractometer, calibrated with gold [1] |
| Density | 5.307 g cm⁻³ (PBE); measured 5.7 g cm⁻³ (pycnometer) against 5.735 from the X-ray cell [1] |
| Structure type | its own; database label `A2B5_mP14_4_2a_5a` |
| Formation energy | −0.914 eV/atom (PBE) |

**Calibration of the cell.**

| | PBE | PBEsol |
|---|---|---|
| a | +2.63 % | +1.73 % |
| b | +2.05 % | +0.30 % |
| c | +2.40 % | +0.16 % |
| β | −2.05° | −1.6° |
| volume | **+8.2 %** | +2.9 % |

PBE makes every axis 2–2.6 % too long and the volume 8 % too large, at the far end of
its usual 0.5–2 % per length. PBEsol is close along b and c and still 1.7 % long along a.
The measured bond lengths (section 3) say where the PBE excess sits: the Te(VI)–O bonds of
the octahedral layers are 2.2 % too long on average, the four Te(IV)–O bonds 1.1 %, and
the weak fifth Te(IV)…O contact across the channels only 0.6 %. The error is mostly in
the strong bonds of the octahedral layers, not in the weak contacts around the lone pairs.
The 1973 paper measured a density of 5.7 g cm⁻³ with
a pycnometer, in agreement with its X-ray cell [1]. The 1965 paper reports 4.14 g cm⁻³
[3, abstract], which does not fit; the 1973 paper does not say whether the 1965 phase is
the same as its crystals, and it mentions a second modification of Te₂O₅ with a different
powder pattern, made by Moret and Maurin (1968) from hydrothermal TeO₃ [1]. The
temperature of the measured cell is not stated in [1].

**Not the tellurite anion.** Most literature hits on "Te₂O₅" are compounds such as
CuTe₂O₅ [13], denningite (Mn,Ca,Zn)Te₂O₅ [11] or mackayite Fe(OH)Te₂O₅ [12], where
Te₂O₅²⁻ is a tellurite(IV) anion. The binary oxide of this entry is a different thing,
with Te(IV) and Te(VI) in equal numbers.

The CIF is [`Te2O5.cif`](Te2O5.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Te–O convex hull: TeO2, Te2O5 and TeO3 on the hull between Te and O2">
</picture>

In the PBE table the Te–O hull has three oxides: TeO₂, Te₂O₅ and TeO₃. Te₂O₅ lies
halfway between the other two, and its competing assemblage is simply TeO₂ + TeO₃.
What that TeO₃ is depends on the table, and so does whether the other known mixed
oxide, Te₄O₉ (R3̄), is on the hull:

| table | Te₂O₅ | depth below competitors | Te₄O₉ | lowest TeO₃ |
|---|---|---|---|---|
| PBE (`energy_runs_pbe`, the reference) | on the hull | 6.8 meV/atom | 4.1 above | C2/m, layered |
| PBE-MP (`energy_runs_pbe_mp`, used for reactions) | on the hull | 6.8 | 4.4 above | C2/m |
| PBEsol (`energy_runs_ps`) | on the hull | 8.5 | on the hull | R3̄c |
| SCAN (single points on the PBEsol cells) | on the hull | 6.1 | on the hull | R3̄c |
| tuga-sp (machine-learned estimate) | 12.9 above | | | |

**The TeO₃ question.** Two TeO₃ structures matter. One is rhombohedral, R3̄c, with
corner-sharing TeO₆ octahedra (`agm003263777`); a recent computational paper calls the
TeO₃ of that structure β-TeO₃ [9, abstract], and the 2025 assessment of the Te–O system
takes β-TeO₃, rhombohedral R3̄c, as the TeO₃ of the phase diagram [10]; no structure paper
on TeO₃ was read here. The other is a
monoclinic C2/m polymorph (`agm003263776`) whose Te atoms all lie in layers (a
honeycomb pattern at y = 1/6, 1/3, 2/3, 5/6 of the cell), with 15.7 Å³ per atom against 12.1 Å³ in the rhombohedral one.
PBE puts the layered polymorph 21.5 meV/atom *below* R3̄c; PBEsol puts it 11.5 above,
and SCAN 47.5 above. No report of the layered form was met in this search. PBE favouring
a structure 30 % less dense is the same failure as the 8 % volume error above, and the
likely reading is that the PBE hull's TeO₃ is wrong.

It matters for Te₂O₅ only a little. With the R3̄c TeO₃ instead (energy_runs_pbe, by
hand), Te₂O₅ is 15.3 meV/atom below ⅓ Te₄O₉ + ⅔ TeO₃ and 19.1 below TeO₂ + TeO₃, and
Te₄O₉ comes onto the PBE hull, 6.3 below TeO₂ + TeO₃. In SCAN the competitors are
⅓ Te₄O₉ + ⅔ TeO₃ (R3̄c), 6.1 meV/atom up; TeO₂ + TeO₃ is 13.0 up. Every table that
contains R3̄c TeO₃ as its lowest TeO₃ has both mixed oxides on the hull, as experiment
has them [1, 7]. The 2025 assessment leaves Te₄O₉ out, following an earlier review [10],
so it says nothing on that point.

TeO₂ itself is on every hull. In PBE the lowest is the tetragonal P4₃2₁2 form
(`agm081390902`), with the orthorhombic Pbca form 7.0 meV/atom above.

## 3. Structure

<img src="structure.png" width="760" alt="Te2O5 viewed along b and along a: layers of corner-sharing Te(VI)O6 octahedra joined by chains of Te(IV)O4 units (all yellow), O red">

*Two by two by two cells, along b (left) and along a (right). Yellow: Te polyhedra
(octahedra are Te(VI), the four-coordinate units are Te(IV)); red: O.*

| site | Wyckoff | x, y, z (PBE) | x, y, z (measured [1]) | coordination (PBE) |
|---|---|---|---|---|
| Te(VI) | 2a | 0.2565, 0.5089, 0.0101 | 0.2572, 0, 0.0124 | 6 O: 1.892, 1.950, 1.962, 1.969, 1.995, 2.004 Å (mean 1.962) |
| Te(IV) | 2a | 0.1299, 0.1134, 0.3727 | 0.1416, 0.6130, 0.3817 | 4 O: 1.901, 1.948, 2.086, 2.109 Å; a fifth O at 2.723 Å |
| O1 | 2a | 0.1748, 0.7003, 0.7920 | 0.1635, 0.2039, 0.7948 | Te(IV) 1.948, Te(VI) 1.962 |
| O2 | 2a | 0.0337, 0.7736, 0.0980 | 0.0377, 0.2705, 0.0988 | Te(VI) 1.995, Te(VI) 2.004 |
| O3 | 2a | 0.5293, 0.7675, 0.0931 | 0.5355, 0.2659, 0.0935 | Te(VI) 1.950, Te(VI) 1.969 |
| O4 | 2a | 0.6723, 0.8284, 0.7781 | 0.6607, 0.3273, 0.7717 | Te(VI) 1.892, Te(IV) 2.086 |
| O5 | 2a | 0.8792, 0.9563, 0.5116 | 0.8713, 0.4679, 0.5082 | Te(IV) 1.901, Te(IV) 2.109 |

In P2₁ the origin along b is free; the PBE coordinates sit 0.5 along y from the published
ones, and the sites and their labels match one to one.

**Bond lengths, measured against computed** (Å; measured from the single-crystal
refinement, R = 0.040 on 2205 reflexions [1]):

| bond | measured [1] | PBE | PBE − measured |
|---|---|---|---|
| Te(VI)–O4 | 1.848 | 1.892 | +0.044 |
| Te(VI)–O3, O3′ | 1.907, 1.927 | 1.950, 1.969 | +0.043, +0.042 |
| Te(VI)–O1 | 1.929 | 1.962 | +0.033 |
| Te(VI)–O2, O2′ | 1.933, 1.972 | 1.995, 2.004 | +0.062, +0.032 |
| Te(VI)–O, mean | 1.919 | 1.962 | +0.043 (+2.2 %) |
| Te(IV)–O5 | 1.892 | 1.901 | +0.009 |
| Te(IV)–O1 | 1.913 | 1.948 | +0.035 |
| Te(IV)–O4 | 2.072 | 2.086 | +0.014 |
| Te(IV)–O5′ | 2.080 | 2.109 | +0.029 |
| Te(IV)–O, mean of four | 1.989 | 2.011 | +0.022 (+1.1 %) |
| Te(IV)…O2′ (fifth) | 2.706 | 2.723 | +0.017 (+0.6 %) |

PBE keeps the order of every bond and the two-short-two-long shape of Te(IV); it
lengthens all of them, the octahedral ones most. The paper itself notes that the shortest
octahedral bond, Te(VI)–O4, is short because O4 bonds only weakly to Te(IV), and that the
longer Te(VI)–O2′ goes with the weak Te(IV)…O2′ contact [1]; PBE reproduces both.

Every oxygen bridges two tellurium atoms. **Te(VI)** sits in a nearly regular
octahedron. Four of its corners (O2, O3) are shared with other octahedra, which makes
a layer of corner-sharing octahedra in the ab plane, at z ≈ 0. The other two corners (O1,
O4) are shared with Te(IV). **Te(IV)** has four oxygens, two short (1.90, 1.95 Å) and
two long (2.09, 2.11 Å), and a fifth at 2.72 Å. Two of its oxygens (O5) link it to the
next Te(IV) along b, making zigzag –Te(IV)–O–Te(IV)– chains; the other two (O1, O4)
link it to octahedra. The chains sit between the octahedral layers and join them into a
three-dimensional framework. The 1973 paper describes the same thing: [Te(VI)O₄]²ⁿ⁻
layers of corner-sharing octahedra and [Te(IV)O]²ⁿ⁺ chains between them, with the Te(IV)
lone pairs pointing into the rather wide channels between layers and chains [1]. Its text
says the chains run parallel to a; the Te(IV)–O5–Te(IV) links computed from its own
coordinates repeat along b, the screw axis, as in the PBE structure. It reads the Te(IV)
polyhedron as a trigonal bipyramid with the lone pair in one equatorial position, two
short equatorial and two longer axial bonds [1]. In the pictures the lone-pair side shows
as the open channels between the chains.

**The family.** The database label `A2B5_mP14_4_2a_5a` also covers alkali
pentasulfides (K₂S₅, Na₂S₅, Rb₂S₅, Cs₂S₅, 9–15 meV/atom above the hull), which share
only the Wyckoff pattern; Te₂O₅ is the only oxide with that label. The chemical family
is the mixed-valence lone-pair oxides. In the PBE table SbO₂ (Sb(III)Sb(V)O₄,
`agm003231881`, Pna2₁) is on the hull, and Te₄O₉ (Te(VI)Te(IV)₃O₉) is 4.1 meV/atom
above it (section 2). The selenium analogue Se₂O₅ is not in the database.

## 4. Computed properties

All from PBE unless stated. Te₂O₅ is a closed-shell, non-magnetic insulator (total
moment 0), so no f-free analogue is needed.

**Electronic structure.**

| quantity | value | trust |
|---|---|---|
| PBE gap | 1.69 eV indirect, 1.77 eV direct | PBE underestimates oxide gaps, often by 30–50 % |
| PBEsol gap | 1.81 eV indirect, 1.96 eV direct | the same failure |
| SCAN gap (on the PBEsol cell) | 2.12 eV indirect, 2.30 eV direct | closer, still below experiment as a rule |
| tuga-sp, PBE gap | 1.76 eV | machine-learned |
| tuga-sp, MBJ gap estimate | 2.02 eV | machine-learned, mean error 0.17 eV; there is no MBJ calculation for this id |

No measured gap was read. A 1986 paper on crystal growth and optical properties [4]
probably has one, but only its title was retrieved. The gap is smaller than that of
paratellurite TeO₂ in the same table (3.24 eV), which fits the Te(VI) conduction band
of tellurates sitting lower than the Te(IV) one of tellurites; that reading is general
knowledge.

**Dielectric response** (PBE density-functional perturbation theory).

| quantity | value |
|---|---|
| ε∞, principal values | 4.09, 5.00, 5.72; average 4.94 |
| refractive index n = √ε∞ | 2.22 |
| Born effective charges (trace/3, mean) | Te +5.17 (principal values 2.25 to 6.98), O −2.07 (−4.92 to −0.68) |
| piezoelectric tensor | non-zero, as P2₁ allows; largest clamped-ion component 0.50 |

ε∞ is the electronic part only, not the static dielectric constant, and the
piezoelectric number is the clamped-ion part alone, without the ionic relaxation that
usually dominates. The ε∞ principal values differ by 40 %, so the crystal is strongly
birefringent at this level of theory. The Born charges run up to 6.98, above the formal
+6 of Te(VI), the usual sign of covalent Te–O bonding (general knowledge).

**Charge transport** (PBE band structure, constant relaxation time).

| quantity | electrons | holes |
|---|---|---|
| density-of-states mass | 2.51 mₑ | 5.87 mₑ |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 1.51 mₑ | 4.22 mₑ |
| Seebeck at 10¹⁹ cm⁻³, 300 K | −381 µV/K | +510 µV/K |
| Seebeck at 10²⁰ cm⁻³, 300 K | −193 µV/K | +310 µV/K |

The branch-point energy is 0.24 eV above the valence-band maximum, near the bottom of
the 1.69 eV gap; on the usual reading this makes n-type doping the easier one. The large
Seebeck coefficients are what any insulator gives on paper at these carrier
concentrations. They do not make it a thermoelectric, and nobody has doped it.

**Mechanical.**

| | bulk modulus | shear modulus | Young's modulus | Poisson ratio |
|---|---|---|---|---|
| tuga-sp (machine-learned) | 48.1 GPa | 39.0 GPa | 88.1 GPa | |
| EquFlashV2 elastic tensor (MLIP) | 44.9 GPa | 37.7 GPa | 88.4 GPa | 0.17 |

The two estimates agree to within 7 %. The universal anisotropy index is 2.9, high, as
expected for a framework of stiff octahedral layers joined by softer Te(IV) chains. A
bulk modulus below 50 GPa is soft for an oxide; it goes with the open lone-pair
framework, and both estimates come from potentials trained on PBE, which makes the
volume 8 % too large. No measured elastic constants were found.

**Lattice dynamics.** The group's DFPT calculations (Quantum ESPRESSO, PBEsol) do not
include this compound or any other Te₂O₅ structure: phonons not computed there. The
EquFlashV2 harmonic phonons in Alexandria (a machine-learned potential trained on PBE)
find the structure dynamically stable at the commensurate points; the softest mode is
29.9 cm⁻¹ at (0, 0, ½). On the interpolation mesh a dip to −28 cm⁻¹ appears on 0.4 % of
the points, which is most likely interpolation noise but is not proof of it. The
highest frequency is 780 cm⁻¹ and the second-moment Debye temperature 759 K.

**Heat capacity, measured against computed.** The harmonic EquFlashV2 heat capacity at
300 K is 2.297 k_B per atom, 19.10 J K⁻¹ per mole of atoms. The 2025 assessment of the
Te–O system fits the heat capacity of Te₂O₅ to the adiabatic and drop calorimetry of
Cordfunke et al. (1985) and gives 19.36 J K⁻¹ per mole of atoms at 298 K [10]. The
computed value is 1.4 % lower, about what the difference between Cv and Cp and the
fit leave room for. The quasi-harmonic volume expansion coefficient at 300 K is
3.5 × 10⁻⁵ K⁻¹ (EquFlashV2); no measured value was found.

**Not computed:** DFPT phonons and electron–phonon coupling (an insulator; no entry),
the static dielectric constant, the second-harmonic coefficients, defects.

## 5. Is it stable?

| | value |
|---|---|
| depth below competitors, `energy_runs_pbe` | 6.8 meV/atom (vs TeO₂ + layered TeO₃) |
| depth below competitors, `energy_runs_pbe_mp` | 6.8 meV/atom |
| depth below competitors, PBEsol / SCAN | 8.5 / 6.1 meV/atom (vs Te₄O₉ + R3̄c TeO₃ in SCAN) |
| depth with R3̄c TeO₃, `energy_runs_pbe` (by hand) | 15.3 meV/atom |
| calorimetric scatter of the class | oxides: median bias +5, mean absolute deviation 65 meV/atom (82 compounds); p-block chalcogen class of `measured_thermo`: bias +180, scatter 150 (49 compounds) |
| margin resolved? | **no** — 6–15 meV/atom against 65–150 |
| margin at temperature (`hull_at_T`, vs TeO₂ + TeO₃) | −5.4 meV/atom at 300 K, −3.7 at 600 K, −2.8 at 800 K, −2.3 at 900 K (phonon scatter 0–6) |

Every table agrees on the sign and none on a margin that means anything: the depth is a
tenth of the scatter of computed oxide formation energies. What establishes Te₂O₅ is the
samples [1, 3, 5], not the hull. With phonons the margin shrinks slowly with temperature
and stays negative to 900 K.

**Measured against computed.** There is no measured formation enthalpy of Te₂O₅, and no
measured Gibbs energy from EMF or Knudsen-cell work either: the 2025 Calphad assessment of
the Te–O system says so after a search of the literature [10]. It sets the enthalpy of
Te₂O₅ between two DFT database values (OQMD and AFLOW) and that of TeO₃ on a single
textbook value; only TeO₂ rests on many measurements [10]. Its energies are per mole of
atoms [10]. With them:

| quantity | assessed [10] / measured | PBE | PBE-MP |
|---|---|---|---|
| ΔfH, TeO₂ (eV/atom) | −1.106 [10]; −1.115 (NBS 1982) | −1.032 | −1.491 |
| ΔfH, Te₂O₅ (eV/atom) | −1.050 (no measurement) | −0.914 | −1.407 |
| ΔfH, TeO₃ (eV/atom) | −0.923 (one textbook value) | −0.793 (R3̄c) | |
| 2 TeO₂ + ½ O₂ → Te₂O₅ (kJ/mol) | −68.8 | −20.4 | −87.0 |
| depth of Te₂O₅ below TeO₂ + TeO₃ (meV/atom) | 49 (enthalpies); 29 at 298 K, 4 at 700 K (Gibbs expressions) | 19.1 (R3̄c TeO₃) | |

Only the TeO₂ row is a calibration in the strict sense: plain PBE underbinds TeO₂ by
74–83 meV/atom and PBE-MP overbinds it by about 380. The other rows compare DFT with an
assessment that is itself anchored on DFT for Te₂O₅. On those numbers plain PBE makes the
oxidation of Te(IV) to Te(VI) far too weak, the familiar overbinding of the O₂ molecule,
and PBE-MP's correction overshoots by about 18 kJ/mol. That matters for every oxygen
boundary below, which the reaction tools compute on PBE-MP. The assessed depth of Te₂O₅
below TeO₂ + TeO₃ is larger than any computed one, but it rests on the textbook TeO₃
value and the DFT-anchored Te₂O₅ value, and the enthalpies and the Gibbs expressions of
the assessment give 49 and 29 meV/atom at room temperature: it does not settle the
margin. (The Gibbs expressions are evaluated here by hand from those printed in [10].)

## 6. How to make it

**Routes from the hull** (no byproduct, ranked by R6: fewest reagents, then least driving
force; 2 routes found):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | TeO₂ + TeO₃ | −6.8 | the competing assemblage read backwards |
| 2 | ⅓ Te + ⁵⁄₃ TeO₃ | −138.5 | Te reduces TeO₃ |

Both need TeO₃, which the tool finds no record of manufacture for (weak evidence). For
TeO₂ + TeO₃ at 700 K the first-product check is undecided: Te₂O₅ and TeO₃ lie within
38 meV/atom (kinetic control).

**The route in practice.** The published routes are ones the hull does not rank.
The single crystals of the structure determination grew hydrothermally: 0.8 g Te(OH)₆
and 2 g water in a temperature-gradient autoclave for five days, at an average of about
370 °C with a gradient of 50 °C and a pressure estimated at about 900 bar, with a little
TeO₃ beside them [1]. The authors chose water under pressure after finding that Te₂O₅
does not dissolve in ordinary solvents at atmospheric pressure, and mapped the
solubilities of TeO₂, Te₂O₅ and TeO₃ in water at 1–1000 bar and 25–450 °C [1]. Chemical
analysis gave 76 % Te and 24 % O by weight, Te₂O₅ within ±2 %, and vibrational
spectra showed no water [1]. A dry route, losing oxygen, is the 1965 one: telluric acid or TeO₃
heated to 406 °C gave a phase of composition Te₂O₅, stable in air at room temperature
[3]; only its abstract was read, so its atmosphere and time are not known here, and
whether it is the phase of [1] is open (section 1). The oxide nanowires of [6] came from
oxidising tellurium powder, from the other side. In the hull's terms:

- **Oxygen sets the window, and the hull sets it too hot.** With every phase at 680 K,
  Te₂O₅ beats TeO₂ and TeO₃ only in a narrow band of oxygen pressure, about
  10⁻⁵–10⁻⁴ bar, and by at most 3.3 meV/atom; at the 25 meV/atom tolerance the band is
  10⁻⁷–0.09 bar at 700 K. In air (0.21 bar) the hull would oxidise Te₂O₅ to TeO₃ at this
  temperature, and `decomposition_T` puts TeO₃ → Te₂O₅ + ½ O₂ at 889 K in air and 946 K
  under 1 bar of oxygen (DFT with a class bias, scatter ±590–635 K). The assessment
  estimates the decomposition of TeO₃ at 703–723 K and that of Te₂O₅ to TeO₂ at
  773–793 K, and calls both estimates [10]. Its Gibbs expressions, evaluated here, put
  the TeO₂/Te₂O₅ boundary at 764 K under 1 bar of oxygen, 709 K in air, and at 680 K at
  0.08 bar, where the hull has it below 10⁻⁵ bar. So the hull places the TeO₃/Te₂O₅
  boundary some 170–240 K too hot and favours Te₂O₅ over TeO₂ down to oxygen pressures
  some four orders of magnitude too low. Both shifts point the same way as the PBE-MP
  overbinding of the oxidation found in section 5. The 406 °C (679 K) of the 1965
  preparation and the 370 °C of the hydrothermal growth both lie just below the assessed
  decomposition range.
- **Window, bottom.** The Tammann temperature of TeO₂ is 503 K (T_m 1006 K, curated);
  that of TeO₃ is estimated at about the same. Laboratories fire charges of such melting
  points at about 1077 ± 223 K, which here would melt TeO₂: this chemistry is done well
  below the habit.
- **Window, top.** Te₂O₅ loses oxygen to TeO₂ at an estimated 773–793 K [10], well
  below the 1006 K at which TeO₂ melts [10] and some 450 K below the top of the computed
  0 K window in air (1231 K).
- **Container.** Gold and silica are inert to Te₂O₅ (tie lines). Alumina reacts on
  paper (−75 meV/atom, to Al₂TeO₆ + TeO₂), MgO (−95, to MgTeO₄) and zirconia (−14).
  Platinum reacts on paper (−65, to Pt₃O₄); the Pt reference of the PBE-MP table is a
  suspected artefact, which inflates exactly such numbers, so this is not trusted.
  Use gold or silica.
- **Atmosphere.** Oxygen or air at a controlled oxygen pressure. Hydrogen reduces it
  (−325 meV/atom, to TeO₂ + H₂O); CO₂ is inert; water gives −8 meV/atom, within the
  error.
- **Flux.** NaCl, LiF, BaCl₂, Na₂SO₄, K₂SO₄, NaNO₃, KNO₃, LiNO₃ and B₂O₃ are inert to
  it; KCl and NaF react by 7 meV/atom (within the error), KF by 52, CsCl by 32.

**Metathesis, tested.**

| charge | outcome | ΔE (meV/atom) |
|---|---|---|
| Na₂TeO₄ + TeOCl₂ | **Te₂O₅ + 2 NaCl** | −97.3 |
| 2 Na₂TeO₄ + TeCl₄ | Te₂O₅ + TeO₃ + 4 NaCl (TeO₃ left over) | −59.9 |
| K₂TeO₄ + TeOCl₂ | fails: KTe₂O₆ + K₂TeCl₆ + KCl + TeO₂ | −160.9 |

The sodium exchange works on paper, and NaCl has a tie line with Te₂O₅, so it could be
washed out. TeOCl₂ has no record of manufacture (weak evidence) and would have to be
made first. With potassium the products are a potassium tellurate and a
chlorotellurate instead. No reservoir route is needed: closed routes exist, and the
reservoir search found none with tellurium as the only solid element.

**Powder lines** (Cu Kα, PBE atomic positions placed in the *measured* cell; the PBE cell
puts every line about 0.4–1.5° lower):

| 2θ | hkl | I |
|---|---|---|
| 11.51° | 001 | 21 |
| 17.09° | 100 | 22 |
| 22.18° | 011 | 23 |
| 23.00° | 101 | 29 |
| 23.13° | 002 | 17 |
| 25.58° | 110 | 18 |
| 26.22° | 11̄1 | 100 |
| 29.93° | 111 | 16 |
| 30.04° | 012 | 27 |
| 36.49° | 2̄02 | 19 |
| 37.71° | 112 | 26 |

What each impurity means: TeO₃ (strongest line of the R3̄c form at 24.4° in the PBE
cell), a charge not heated long or hot enough, or cooled in too much oxygen; TeO₂
(paratellurite, strongest at 21.3° in the PBE cell), too hot or too little oxygen;
Te₄O₉, the next oxide on the TeO₂ side, the same. The PBE impurity lines are also too low
in angle.

**Hazards.** Tellurium compounds are toxic, and Te(VI) oxides are oxidisers. Handle as a
toxic powder. These statements are general knowledge.

## 7. What it is good for

No present use was found in what was read. What the sources show:

- **Second-harmonic generation.** In a powder test at 1064 nm, Te₂O₅ doubled the
  frequency about 400 times more strongly than SiO₂ and was phase-matchable, against 5
  times and not phase-matchable for TeO₂ [5, abstract]. That is the expected consequence
  of a polar, acentric structure with lone pairs (general knowledge). The computed ε∞
  anisotropy (section 4) points the same way. Single crystals were grown and their
  optical properties studied in 1986 [4], but only the title was retrieved.
- **Gas sensing.** Nanowires of Te₂O₅, plain and doped with Pt and Ag, responded to
  acetone at 150 °C [6, abstract].
- **Te–O thermodynamics.** The phase is part of the Te–O system that has been assessed
  because tellurium is a fission product in nuclear fuel, interacts with cladding and
  steels, and because TeO₂ is a glass former [10]. The interest there is in the oxygen
  potential of the Te/TeO₂ and TeO₂/Te₂O₅ couples, not in Te₂O₅ as a material.

## 8. How this could be wrong

- **The margin is not resolved.** 6–15 meV/atom against an oxide scatter of 65 meV/atom
  (150 for the p-block class): the hull cannot say whether Te₂O₅ is stable. The samples
  say it exists [1, 3].
- **The PBE competitor may be the wrong TeO₃.** The PBE and PBE-MP hulls use a layered
  C2/m TeO₃ that PBEsol and SCAN put 11.5 and 47.5 meV/atom above the rhombohedral one.
  This also keeps the known Te₄O₉ off the PBE hull. Every reaction energy in section 6
  inherits it.
- **The oxygen boundaries are off.** The hull puts the TeO₃ → Te₂O₅ step 170–240 K
  above the assessed estimate and the Te₂O₅/TeO₂ boundary at far too low an oxygen
  pressure [10]; PBE-MP overbinds the oxidation of TeO₂ by about 18 kJ/mol against the
  assessment. The assessment is not a measurement for Te₂O₅ and TeO₃: their enthalpies
  rest on DFT values and a textbook value, and the decomposition temperatures are
  estimates [10].
- **The cell is 8 % too large** in PBE, with the octahedral Te(VI)–O bonds 2.2 % long.
  Every PBE-derived property (gaps, ε∞, Born charges, moduli from PBE-trained potentials)
  belongs to an expanded crystal.
- **Not everything was read in full.** The structure paper [1] and the assessment [10]
  were; the first report [2], the 1965 preparation [3] and the optical paper [4] were
  not. A measured gap, the atmosphere of the 1965 preparation, and whether that phase is
  the one of [1], are therefore missing.
- **Machine-learned numbers.** Moduli and phonons come from machine-learned potentials;
  no measurement checks them.
- **Favourable is not fast.** Every reaction energy here is 0 K thermodynamics, and these
  are margins of a few meV/atom.

## 9. Literature

**Queries** (OpenAlex unless noted; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| `Te2O5 ditellurium pentoxide` | 2 | [1], [2] |
| `crystal structure of ditellurium pentoxide Lindqvist Moret` (OpenAlex, Crossref) | 12 | [1], [2], [7] |
| `tellurium oxide Te4O9 Te2O5 mixed valence synthesis` | 0 | |
| `thermal decomposition telluric acid TeO3 Te2O5 Te4O9 TeO2` | 0 | |
| `tellurium pentoxide` | 10 | none |
| `Te2O5 Raman spectroscopy tellurium oxides TeO2 Te4O9` | 1 | [8] |
| `tellurium(IV,VI) oxide hydrothermal synthesis crystal` | 10 | none |
| `tellurium trioxide decomposition oxygen TeO2 thermal stability` | 10 | none |
| `Te2O5 first-principles electronic structure` | 10 | [9] (on TeO₃) |
| `Te2O5` (OpenAlex, arXiv, Crossref) | 25 | [3]–[5], [6], [11]–[12]; most hits are Te(IV) tellurites |
| `TeO2-TeO3 system tellurium oxides oxygen pressure phase equilibria` | 10 | [10], [13] |
| `Te2O5 nanowires thermal oxidation tellurium powder` | 1 | none |
| `ditellurium pentoxide single crystal growth optical nonlinear` | 0 | |

Wikipedia was searched for Te2O5, ditellurium pentoxide, tellurium pentoxide,
tellurium(IV,VI) oxide and tellurium oxide. The only match is a disambiguation page;
no page about this compound exists.

**Result.** Te₂O₅ is known: a phase of that composition prepared in 1965 [3], crystals
grown hydrothermally and the structure solved in 1972–73 [1, 2], crystals grown in 1986
[4], its nonlinear optical response measured in 2001 [5], and assessed thermodynamically
in 2025 [10]. [1] and [10] were read in full; [3], [5], [6], [8], [9] and [13] as
abstracts; [2], [4], [7], [11] and [12] as metadata only. A paper on TeO₃, Te₂O₅ and
Te₄O₉ in *Russian Journal of Inorganic Chemistry* (1981, Demina et al.), which [10]
cites as confirming Te₂O₅ and TeO₃, was found without a DOI and not read. The 1985
calorimetry of Cordfunke et al. and the 1968 work of Moret and Maurin are quoted only as
[10] and [1] report them.

**References.**

1. O. Lindqvist, J. Moret, "The crystal structure of ditellurium pentoxide, Te₂O₅",
   *Acta Crystallogr. B* **29**, 643–650 (1973), https://doi.org/10.1107/s0567740873003092;
   Crystallography Open Database entry 2107044,
   https://www.crystallography.net/cod/2107044.html. *Read: full text (the table of
   structure factors not checked).*
2. O. Lindqvist, J. Moret, C. Rømming, "On the crystal structure of ditellurium
   pentoxide, Te₂O₅", *Acta Chem. Scand.* **26**, 829 (1972),
   https://doi.org/10.3891/acta.chem.scand.26-0829. *Read: metadata only.*
3. J. Rosický, J. Loub, J. Pavel, "Über die thermische Zersetzung der Orthotellursäure
   und die Verbindung Te₂O₅", *Z. Anorg. Allg. Chem.* **334** (1965),
   https://doi.org/10.1002/zaac.19653340512. *Read: abstract.*
4. J. Alaoui Hafidi, J. C. Peuzin, M. Couchaud et al., "Te₂O₅: Crystal growth and optical
   properties", *Mater. Res. Bull.* (1986), https://doi.org/10.1016/0025-5408(86)90007-3.
   *Read: metadata only.*
5. Y. Porter, K. M. Ok, N. S. P. Bhuvanesh et al., "Synthesis and Characterization of
   Te₂SeO₇: A Powder Second-Harmonic-Generating Study of TeO₂, Te₂SeO₇, Te₂O₅, and
   TeSeO₄", *Chem. Mater.* (2001), https://doi.org/10.1021/cm001414u. *Read: abstract.*
6. S. Park, G.-J. Sun, H. Kheel et al., "Sensing properties of networked
   catalyst-metal-codoped Te₂O₅ nanowire sensors", *J. Korean Phys. Soc.* **67**, 648
   (2015), https://doi.org/10.3938/jkps.67.648. *Read: abstract.*
7. O. Lindqvist, W. Mark, J. Moret, "The crystal structure of Te₄O₉", *Acta Crystallogr.
   B* (1975), https://doi.org/10.1107/s0567740875005018. *Read: metadata only.*
8. A. Plat, thesis on tellurium(VI) oxide materials, Limoges (2014),
   https://doi.org/10.70675/eb809177z3707z4fdcz97fez22d0e394d8ea. *Read: abstract (the
   full text refused automated access).*
9. T. Wang, T. Nagafuji, K. Hanzawa et al., "Tellurium trioxide as an n-type wide-gap
    semiconductor with ultrahigh work functions from first principles", *Acta Mater.*
    (2026), https://doi.org/10.1016/j.actamat.2026.122872. *Read: abstract (a
    computational paper).*
10. S. Gossé, "Tellurium Oxides: Thermodynamics and Phase Relations in the Te–O System",
    *J. Phase Equilib. Diffus.* **46**, 20–30 (2025),
    https://doi.org/10.1007/s11669-025-01175-6. *Read: full text.*
11. E. M. Walitzi, "Die Kristallstruktur von Denningit, (Mn,Ca,Zn)Te₂O₅",
    *Mineral. Petrol.* (1965), https://doi.org/10.1007/bf01128633. *Read: metadata only.*
12. F. Pertlik, "Hydrothermalsynthese, Formel und Struktur von Mackayit, Fe(OH)[Te₂O₅]",
    *Mineral. Petrol.* (1969), https://doi.org/10.1007/bf01081561. *Read: metadata only.*
13. M. Weil, E. J. Baran, "Polymorphism of the Transition Metal Oxidotellurates NiTeO₄
    and CuTe₂O₅", *Crystals* **15**, 183 (2025), https://doi.org/10.3390/cryst15020183.
    *Read: abstract.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`, the dielectric
  and transport tables, and the EquFlashV2 elastic and phonon tables. Reaction energies,
  routes, contact, firing window and margins at temperature come from the hull and
  reaction table built on `energy_runs_pbe_mp` (the `reactions` tools of the group's
  `reaction_graph` repository). Measured cell, atomic positions and bond lengths from [1]
  (the bond lengths recomputed from its coordinates agree with its Table 6); measured
  enthalpy of TeO₂ from the group's measured-thermochemistry tables (NBS 1982); assessed
  enthalpies, Gibbs energies, heat capacity and decomposition temperatures from [10].
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gaps.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
