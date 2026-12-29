# Ba₅(VO₄)₃OH — barium vanadate hydroxyapatite

*A Material a Day · entry 59 · 29 December 2026 · status: **known***

> **In one paragraph.** Ba₅(VO₄)₃OH is the barium vanadate member of the apatite family,
> the structure of bone mineral, with vanadate tetrahedra in place of phosphate and
> hydroxide ions in channels along the hexagonal axis. It is known: dark yellow rod-shaped
> single crystals were grown from V₂O₅ in a Ba(OH)₂–NaOH melt at 700 °C in closed silver
> tubes, and the structure was solved in 2008 (hexagonal P6₃/m, a = 10.4589 Å,
> c = 7.8476 Å) [1, 2]. In that structure the O and H of the hydroxide each
> occupy an up and a down position by halves. The database instead holds one ordered arrangement in P6₃, with every O–H in
> the channel pointing the same way. With that arrangement PBE puts the compound on the
> hull of Ba–V–O–H, 25–26 meV/atom below 1.5 Ba₃V₂O₈ + 0.5 Ba(OH)₂. That margin is smaller than the error of
> computed oxide and hydroxide formation energies (scatter 50–65 meV/atom). The PBE cell
> is 3.2 % too large in volume, and the machine-learned O–H stretch is 5 % above the
> measured band at about 3515 cm⁻¹. The PBE gap is 3.9 eV, and no measured gap was found.
> The hull's route is Ba₃V₂O₈ with Ba(OH)₂ in a closed vessel; the published growth also
> uses a hydroxide melt in a closed tube, and the same melt in a loosely covered crucible
> gave Ba₃V₂O₈, the hull's competitor, instead [1]. A hand estimate says the hydroxide stays in the lattice to about 1500 K even
> under dry gas, but the database lacks the barium oxyapatite, the phase the compound
> would lose water to. Barium and vanadium(V) compounds are toxic.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Ba₅(VO₄)₃OH (pentabarium tris(vanadate) hydroxide; Ba₁₀(VO₄)₆(OH)₂ per apatite cell; database spelling Ba5V3HO13) |
| Alexandria id | `agm005286523` (PBE table; the same id in the PBE-MP table; not in the PBEsol, SCAN or MBJ tables) |
| Space group (computed) | P6₃, no. 173, Z = 2: one ordered arrangement of the O–H groups, all pointing along +c |
| Space group (measured) | P6₃/m, no. 176, Z = 2, O–H disordered up and down [1, 2] |
| Cell (PBE) | a = 10.5927 Å, c = 7.8980 Å, V = 767.47 Å³ |
| Cell (measured) | a = 10.4589 Å, c = 7.8476 Å, V = 743.43 Å³ [1, 2] |
| Density | 4.537 g cm⁻³ (PBE); 4.684 g cm⁻³ from the measured cell |
| Structure type | apatite (hydroxyapatite, Ca₅(PO₄)₃OH); database label `AB3C5D13_hP44_173_a_c_2bc_a4c` |
| Formation energy | −2.785 eV/atom (PBE) |

**Calibration of the cell.**

| | PBE | measured [2] | PBE error |
|---|---|---|---|
| a | 10.5927 Å | 10.4589 Å | +1.28 % |
| c | 7.8980 Å | 7.8476 Å | +0.64 % |
| volume per formula unit | 383.73 Å³ | 371.71 Å³ | **+3.2 %** |
| mean V–O | 1.733 Å | 1.711 Å | +1.3 % |
| Ba(2)–O(H) | 2.704 Å | 2.682 Å | +0.8 % |
| O–H stretch | 3699 cm⁻¹ (EquFlashV2, harmonic) | about 3515 cm⁻¹ [1] | +5.2 % |

PBE is long by the usual 0.5–2 % per length, more in the hexagonal plane than along the
channel. The two halide relatives behave the same way: Ba₅(VO₄)₃Cl comes out +1.33 % in a
and +0.21 % in c against its measured cell [3], Ba₅(VO₄)₃F +1.10 % and +0.52 % [4], and
Sr₅(VO₄)₃OH, grown in the same work as this compound, +1.40 % and +0.60 % (measured
a = 10.057 Å, c = 7.4349 Å, COD 9017821 [1]) (PBE cells from `agm003248926`,
`agm020791043` and `agm005263326`). The competitor Ba₃V₂O₈, also among the crystals
of [1] (COD 9017819, a = 5.7733 Å, c = 21.339 Å), comes out +1.38 % and +0.35 %. The measured
bond lengths are those of Table 3 of [1] (V–O 1.7053(19) × 2, 1.714(3), 1.718(3) Å;
Ba(2)–O(H) 2.6820(17) Å); the paper does not state the measurement temperature. The
stretch frequency is the top of the machine-learned harmonic spectrum (section 4) against
the O–H band of the measured IR absorption spectrum [1]. A harmonic O–H frequency is
expected to lie above the observed fundamental by a few per cent, because the stretch is
anharmonic (general knowledge), so the 5 % is mostly that and not a failure of the model.

No Wikipedia page about this compound was found; the *Apatite* page is about the mineral
group. The CIF is [`Ba5V3HO13.cif`](Ba5V3HO13.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Section BaO–Ba2V2O7–Ba(OH)2 of the computed Ba–V–O–H hull: Ba5(VO4)3OH inside the triangle, tied to BaO, Ba2V2O7, Ba3V2O8 and Ba(OH)2">
</picture>

*Section BaO–Ba₂V₂O₇–Ba(OH)₂ of the four-element hull (PBE). The tie line Ba(OH)₂–Ba₂V₂O₇
is drawn by the section but is not a tie line of the full hull; the equilibrium leaves
the plane there.*

The compound is a hydroxide-oxide of barium and vanadium(V). Written in oxides it is
5 BaO · 1.5 V₂O₅ · 0.5 H₂O, or, as the hull reads it, 1.5 Ba₃V₂O₈ + 0.5 Ba(OH)₂. That pair is the
competing assemblage in both PBE tables:

| table | Ba₅(VO₄)₃OH | depth below 1.5 Ba₃V₂O₈ + 0.5 Ba(OH)₂ |
|---|---|---|
| PBE (`energy_runs_pbe`, the reference) | on the hull | 25.9 meV/atom |
| PBE-MP (`energy_runs_pbe_mp`, used for reactions) | on the hull | 25.3 meV/atom |
| PBEsol, SCAN | not computed | |
| tuga-sp (machine-learned estimate) | 4.9 meV/atom below the hull | |

The two PBE tables agree to 0.6 meV/atom. The other Ba–V–O–H phases in the PBE table are
Ba₂V₃HO₉ (on the hull, a vanadium(IV) compound), Ba₂VHO₃ (29 meV/atom above) and three
more 70–220 meV/atom above. In the Ba–V–O system the hull holds Ba₃V₂O₈, Ba₂V₂O₇,
Ba₃V₄O₁₃, BaV₂O₆ and several reduced vanadates. One phase is absent from the database:
the barium oxyapatite Ba₁₀(VO₄)₆O (Ba₅V₃O₁₂.₅), the product a hydroxyapatite gives when
it loses water. Its calcium analogue Ca₁₀(VO₄)₆O is present and on its hull
(`agm003248293`).
Without it the hull sends water loss to Ba₃V₂O₈ + BaO (section 6).

## 3. Structure

<img src="structure.png" width="760" alt="Ba5(VO4)3OH along c (left) and along a (right): isolated VO4 tetrahedra (grey), Ba (green), and O–H groups in the channels at the cell corners">

*Left: two by two cells along c; the hydroxide channels are at the cell corners. Right:
the same block along a, two cells high; the O–H groups stack along the channel. Grey:
VO₄ tetrahedra; green: Ba; red: O; white: H. Ba–O bonds are not drawn.*

| site | Wyckoff (P6₃) | x, y, z (PBE) | coordination (PBE) |
|---|---|---|---|
| Ba1a | 2b | ⅓, ⅔, 0.5003 | 9 O: 3 × 2.771, 3 × 2.777, 3 × 3.070 Å |
| Ba1b | 2b | ⅔, ⅓, 0.4989 | 9 O: 3 × 2.741, 3 × 2.743, 3 × 3.163 Å |
| Ba2 | 6c | 0.2585, 0.0122, 0.25 | 7 O: 2.661, 2.704 (OH), 2.712, 2.724, 2.806, 2.849, 2.972 Å |
| V | 6c | 0.3666, 0.4008, 0.2513 | 4 O: 1.725, 1.728, 1.738, 1.741 Å |
| O(H) | 2a | 0, 0, 0.2989 | H 0.976 Å, 3 Ba2 2.704 Å |
| H | 2a | 0, 0, 0.4224 | O 0.976 Å; next O along the channel 2.973 Å |
| O1–O4 | 6c | (structure.json) | each 1 V; 2–3 Ba |

| site | measured [1, 2] (P6₃/m) | coordination ([1], Table 3) |
|---|---|---|
| Ba1 | 4f, ⅓, ⅔, 0.0005 | 9 O: 3 × 2.730, 3 × 2.738, 3 × 3.078 Å |
| Ba2 | 6h, 0.2589, 0.0157, ¼ | 6 O: 2.646, 2 × 2.697, 2 × 2.828, 2.905 Å, and O(H) 2.682 Å |
| V | 6h, 0.3674, 0.4008, ¼ | 4 O: 2 × 1.705, 1.714, 1.718 Å |
| O(H), H | 4e, z = 0.1832 and 0.076, each half occupied | O–H 0.84 Å (X-ray, restrained) |

The single-crystal refinement [1] reached R1 = 0.016 on 803 independent reflections. The
oxygen in the channel was found as residual density after the Ba₅(VO₄)₃ framework was
refined; its occupancy refined to 0.507(9) and was fixed at ½. The hydrogen was placed on
the highest remaining peak, 0.84 Å from it, with its position restrained; an X-ray O–H
distance is short because the electron of H is pulled into the bond, so the PBE 0.976 Å
is not in conflict with it (general knowledge). Energy-dispersive analysis found no
silver or sodium in the crystals [1].

This is the apatite framework. Isolated VO₄ tetrahedra are held together by two kinds of
barium. **Ba1** sits in columns on the threefold axes, with nine oxygens in a tricapped
trigonal prism. **Ba2** forms triangles around the sixfold axis, and these triangles
line a channel about 2.7 Å from its centre. The channel holds the OH⁻ ion, bonded to
three Ba2 at 2.70 Å (measured 2.68 Å). The vanadium is vanadium(V), d⁰, and the
compound is non-magnetic (total moment 0).

**Ordered in the database, disordered in the crystal.** In the stored structure each
O–H sits just above a Ba2 triangle, with H pointing up the channel towards the next
oxygen, 2.97 Å away. Every channel in the crystal is then polar, and the space group drops
from P6₃/m to P6₃. The measured structure has the O(H) and H positions half occupied
above and below the mirror plane [2], which is the average of up and down groups.
The real crystal is disordered in this way, or it has ordered domains of both senses.
The database cell has only one channel, so it cannot represent channels of opposite
sense. The energy of the measured, disordered state relative to the computed one is
not known here. Ordering of this kind in calcium hydroxyapatite gives a monoclinic cell
with antiparallel channels; that is general knowledge, not retrieved.

**The family** (same label, `energy_runs_pbe`, all on their hulls): Ca₅(VO₄)₃OH
(40.1 meV/atom deep), Sr₅(VO₄)₃OH (42.6), Pb₅(VO₄)₃OH (17.8), Ca₅(PO₄)₃OH (42.7),
Ba₅(PO₄)₃OH (26.3), Ca₅(AsO₄)₃OH (69.3), Ba₅(AsO₄)₃OH (26.5). The barium members are the
shallowest after lead. The halide vanadate apatites Ba₅(VO₄)₃X are on the hull in
P6₃/m (label `AB3C5D12_hP42_176`): F 25.3, Cl 30.9, Br 29.0, I 16.3 meV/atom deep. The
chromium(V) analogue Ba₅(CrO₄)₃OH has a reported single-crystal structure [5] (metadata
only), and the strontium vanadate hydroxyapatite was grown in the same work as this
compound (COD 9017821 [1]).

## 4. Computed properties

All from PBE unless stated.

**Electronic structure.**

| | gap |
|---|---|
| PBE (`energy_runs_pbe`) | 3.857 eV indirect, 3.859 eV direct |
| PBE-MP (GGA+U on V) | 4.047 eV indirect |
| tuga-sp, PBE estimate | 4.08 eV |
| tuga-sp, MBJ estimate (MAE 0.17 eV) | 4.21 eV |
| measured | none found |

The direct and indirect gaps differ by 2 meV; the bands are flat (below). The gap lies between filled O 2p
states and empty V 3d states of the vanadate group, which is the usual picture for d⁰
vanadates (general knowledge). PBE usually underestimates such gaps. The MBJ estimate is
a machine-learned number, not a calculation. No measured gap of this compound or of its
halide relatives was read. The only optical observation is the colour: the crystals are
dark yellow, while those of Sr₅(VO₄)₃OH from the same work are colourless [1]. A yellow
colour means some absorption in the blue, below about 2.8 eV, which is under even the
PBE gap; it may come from an absorption tail or from defects such as a little
vanadium(IV). The paper reports no spectrum in that range, so this is not a gap
measurement.

**Dielectric response** (PBE density-functional perturbation theory).

| | |
|---|---|
| ε∞ (principal values) | 3.395, 3.506, 3.506 |
| ε∞ (average), refractive index | 3.469, n = 1.863 |
| Born charges (trace/3) | Ba 2.81, V 3.12, O −1.82, H 0.26 |
| piezoelectric (clamped-ion, largest) | 0.0057 (C m⁻²) |

The electronic response is nearly isotropic. These are high-frequency values; the static
dielectric constant also needs the lattice part, which was not computed. The P6₃ cell is
polar, so a piezoelectric response is allowed. Its clamped-ion value is close to zero,
and the measured P6₃/m structure is centrosymmetric and has none.

**Charge transport** (PBE band structure, constant relaxation time). The bands at both edges are flat: density-of-states masses
14.3 mₑ (electrons) and 13.1 mₑ (holes), conductivity masses about 18 and 34 mₑ at
10²⁰ cm⁻³. The branch-point energy is 1.28 eV above the valence-band maximum, in the
lower half of the 3.86 eV gap. With masses this heavy and a gap this wide, it is an
insulator. The Seebeck coefficients in `properties.json` (±370–670 µV K⁻¹ at
10¹⁹–10²⁰ cm⁻³) describe a doped band structure and do not make it a thermoelectric.

**Mechanical.**

| | bulk | shear | Young's | Poisson |
|---|---|---|---|---|
| tuga-sp (ML, from the PBE structure) | 49.5 GPa | 25.2 GPa | 54.1 GPa | |
| EquFlashV2 (MLIP elastic tensor, relaxed ions) | 55.2 GPa | 25.1 GPa | 65.4 GPa | 0.30 |

C₁₁ = 85.5, C₃₃ = 104.7, C₄₄ = 24.9 GPa (EquFlashV2): stiffer along the channels than
across them. The two machine-learned estimates agree on the shear modulus and differ by
10 % on the bulk modulus. Neither is a DFT number, and no measured moduli were found.

**Lattice dynamics.** The group's DFPT calculations (Quantum ESPRESSO, PBEsol) do not
include this compound or another structure of the same composition. The EquFlashV2 MLIP
harmonic phonons (table `phonons_pbe_equflashv2`, on a 1 × 1 × 2 supercell) find the
stored P6₃ structure dynamically stable: lowest frequency at a commensurate point
41.2 cm⁻¹ at (0, 0, ½), no imaginary modes on the mesh. The spectrum reaches 3699 cm⁻¹, the O–H stretch;
the measured IR absorption spectrum has the O–H band at about 3515 cm⁻¹ [1] (+5.2 %,
section 1). The paper shows the spectrum only from 1000 to 3700 cm⁻¹, so the vanadate
modes are not compared.
Zero-point energy 0.067 eV/atom, vibrational entropy 3.23 k_B/atom at 300 K. These are
machine-learned force constants, not DFT.

**Not computed:** DFPT phonons and electron–phonon coupling (an insulator; no entry);
PBEsol, SCAN and MBJ calculations of this entry; the lattice part of the dielectric
constant; the energy of the disordered or antiparallel O–H arrangements.

## 5. Is it stable?

On the hull in both PBE tables: **25.9 meV/atom** (`energy_runs_pbe`) and **25.3 meV/atom**
(`energy_runs_pbe_mp`) below 1.5 Ba₃V₂O₈ + 0.5 Ba(OH)₂. They agree, so there is no
disagreement to report.

**Against the error of the chemistry.** For oxides, the calorimetry survey of the PBE-MP
table gives a mean absolute deviation of 65 meV/atom between computed and measured
formation enthalpies (bias +5). For hydrogen-bearing compounds (hydrates, hydroxides) it gives
a bias of +183 meV/atom with a scatter of 51 meV/atom, from 503 compounds. Ba(OH)₂ itself is computed
95 meV/atom more stable than measured (−2.053 against −1.958 eV/atom). The 25 meV/atom
margin is **smaller than the class error**, so the computation does not decide whether
the compound is stable. The samples do: the crushed crystals were a single phase by a
profile fit of the powder pattern [1]. One thing points in the compound's favour.
The competitor Ba(OH)₂ is overbound in PBE-MP, so if the compound's own hydroxide is not
overbound to the same degree, the true margin is larger than 25 meV/atom, by up to
11 meV/atom (0.5 × 5 atoms × 95 meV/atom over 22 atoms). This is arithmetic on the survey
numbers, not a measurement.

**At temperature** (`hull_at_T`, harmonic phonons): the margin stays at −26.0 (300 K),
−25.5 (600 K), −24.8 (900 K), −24.4 (1100 K) and −24.1 meV/atom (1300 K), with a
vibrational scatter of up to 15 meV/atom. Ba₃V₂O₈ is priced by a Neumann–Kopp estimate.
Heating changes almost nothing in the closed system. Loss of water to the gas is
a different question (section 6).

**The family** sits in the same place: all seven hydroxyapatites with this label are on
their hulls, 18–69 meV/atom deep, and the barium ones are 26 meV/atom deep whatever the
tetrahedral anion (P, V, As).

## 6. How to make it

**Routes from the hull** (no byproduct, ranked by R6: fewest reagents, then least driving
force; energies per atom of the mixture, which here is one formula unit of target):

| rank | route | ΔE (meV/atom) |
|---|---|---|
| 1 | 1.5 Ba₃V₂O₈ + 0.5 Ba(OH)₂ | −25.3 |
| 2 | 0.25 BaO + 1.5 Ba₃V₂O₈ + 0.25 Ba(OH)₂·H₂O | −33.6 |
| 4 | 0.5 BaO + 1.5 Ba₃V₂O₈ + 0.5 H₂O | −43.6 |
| 5 | 1.5 BaO + 1.5 Ba₂V₂O₇ + 0.5 Ba(OH)₂ | −124.3 |
| 23 | 4.5 BaO + 0.5 Ba(OH)₂ + 1.5 V₂O₅ (all manufactured) | −447.9 |

Rank 1 is the competing assemblage read backwards: it makes the compound from the phases
it would otherwise fall apart into, and the 25 meV/atom it gains is the margin itself.
By R7 the margin belongs to the target alone and no choice of precursors changes it.

**What was done** [1]. V₂O₅ (0.5 mmol), Ba(OH)₂·8H₂O (3 g) and NaOH (1 g) were loaded
into a 0.5-inch silver tube sealed at one end, whose open end was crimped and folded
three times. The tube was heated at 10 °C/min to 700 °C (973 K), held 12 h, cooled to
600 °C in 1 h and then left to cool with the furnace off. The flux was dissolved in water
with sonication, leaving dark yellow rods, millimetres long in the electron micrograph. The charge
is a large excess of barium: Ba:V is 9.5:1 against 5:3 in the product, and NaOH is
25 mmol. NaOH acted only as a solvent; no sodium entered the crystals. The product was
single-phase by powder diffraction.

The container decides the product. The same charge in a silver crucible with a loose lid
gave dark yellow crystals of Ba₃V₂O₈, the compound's first competitor; in a sealed tube,
or without NaOH, the apatite formed instead (major phase, with a minor unidentified
one) [1]. The paper does not say why. Read against the hull, a loose lid lets water
leave the melt, and without it the compound's competing assemblage loses its Ba(OH)₂ and
leaves Ba₃V₂O₈; air reaching the melt could also play a part. This is an interpretation, not a
finding of [1].

Checked against the reaction table (`reactions_reaction`): 1.5 V₂O₅ + 5 Ba(OH)₂ gives
Ba₅(VO₄)₃OH + 4.5 H₂O cleanly (−175.5 meV/atom of mixture), and the published ratio
(V₂O₅ : Ba(OH)₂ : NaOH = 1 : 19 : 50, hydrate water left out) ends as the target beside
Ba(OH)₂, NaOH and NaOH·H₂O, with no sodium vanadate (−18.2 meV/atom of mixture). Silver
is inert to the compound in `contact`. The published route and the hull's rank 1 agree
on the essentials: the hydroxide comes from Ba(OH)₂, molten hydroxide is the medium, and
the vessel is closed. The hull's preformed Ba₃V₂O₈ is not needed; V₂O₅ dissolves in the
melt.

**The route in practice, from the hull** (the alternative for a powder, untested). First make Ba₃V₂O₈ from BaCO₃ and V₂O₅ (the
pathway check names Ba₃V₂O₈, Ba₂V₂O₇ and Ba₃V₄O₁₃ as the close first products of that pair at
873 K, so the ratio matters). Then react it with Ba(OH)₂ in a closed silver, gold or nickel
container above the melting point of anhydrous Ba(OH)₂, 681 K, where the CEA tables start
its liquid; the published growth at 973 K sits inside this window. The window:
- *bottom*: the hydroxide melt is the transport medium, so the solid-state Tammann
  estimate does not apply. With Ba(OH)₂ liquid above 681 K the reaction has a liquid
  phase. The kinetic-floor tool lists Ba(OH)₂ at 351 K, which is the melting point of the
  octahydrate, not of the anhydrous hydroxide;
- *top*: Ba(OH)₂ itself loses water at 1284 K under 1 bar of H₂O (CEA, measured),
  and much earlier under flowing dry gas. A closed container keeps the water in.

**Will the hydroxide stay in?** The tools disagree, and this is the one route question
the hull cannot settle:
- `decomposition_T` finds no water loss below 2000 K at 1 and at 0.01 bar of H₂O, pricing the compound with the
  oxide class bias (+5 meV/atom);
- `reaction_pathway` (873 K, 10⁻³ bar) puts Ba₅(VO₄)₃OH 149 meV/atom above
  Ba₃V₂O₈ + Ba(OH)₂. It appears to apply the hydrate class bias, +183 meV/atom, to every
  atom of the compound, although only 1 atom in 22 is hydrogen. Repeating the arithmetic with that bias
  gives +143 meV/atom, and with the oxide bias −35. The 149 is therefore not used here;
- by hand: combining the PBE-MP margin over Ba(OH)₂ (0.556 eV = 53.6 kJ per formula unit)
  with the measured free energy of Ba(OH)₂(l) → BaO + H₂O(g) from the CEA tables, the
  reaction Ba₅(VO₄)₃OH → 1.5 Ba₃V₂O₈ + 0.5 BaO + 0.5 H₂O(g) costs 54 kJ/mol at 1273 K under
  1 bar of H₂O, 30 kJ/mol under 0.01 bar and 17 kJ/mol under 10⁻³ bar. On that estimate
  the compound keeps its hydroxide up to about 1550 K even under dry gas. The 53.6 kJ/mol carries the
  65 meV/atom oxide scatter, which is 140 kJ/mol per formula unit, so the
  sign is not secure. The estimate also ignores the barium oxyapatite, which is missing from the database and would take
  the water loss at a lower temperature.
- from experiment: [1] reports no thermal analysis. The loosely covered crucible that gave
  Ba₃V₂O₈ at 973 K is a different situation (a melt that can lose water, not the solid
  compound being heated), so it does not test the estimate.

**Metathesis, tested** (`reactions_reaction`):

| charge | products | ΔE (meV/atom) |
|---|---|---|
| 3 Na₃VO₄ + 5 BaCl₂ + NaOH | Ba₅(VO₄)₃OH + 10 NaCl | −59.9 |
| 3 K₃VO₄ + 5 BaCl₂ + KOH | Ba₅(VO₄)₃OH + 10 KCl | −132.2 |
| 3 Na₃VO₄ + 4 BaCl₂ + Ba(OH)₂ | Ba₅(VO₄)₃OH + 8 NaCl + NaOH | −49.3 |

All three give the target and the salt cleanly, and `contact` finds Ba₅(VO₄)₃OH
coexisting with NaCl and KCl. On paper metathesis works. The objection is chemical, not
computed: chloride and hydroxide share the apatite channel, and Ba₅(VO₄)₃Cl is on the hull
(30.9 meV/atom deep), so a chloride-rich melt would probably give a Cl/OH mixed apatite.
That this would happen is general knowledge about apatites; the 0 K table does not see
solid solutions. A reservoir route makes the same point from the other side. With the
chloride apatite, Ba₅(VO₄)₃Cl + H₂O → Ba₅(VO₄)₃OH + HCl is favourable at 1273 K
(−25.0 meV/atom) only if the HCl is carried away, holding μ_Cl below −0.58 eV.

**Container and atmosphere** (`contact`): coexists with Ag, Au, Pt, Pd, Ni, Cu, Fe, Al₂O₃,
MgO, ZrO₂, Y₂O₃, H₂O, NaCl, KCl, BaCl₂, K₂SO₄ and Na₂CO₃. Ba(OH)₂ coexists with
Ag, Au, Pt and Ni. Silica and titania react, though weakly (−3.8 and −4.0 meV/atom, to
Ba₂V₂O₇ + silicate or titanate + H₂O). **CO₂ reacts**:
Ba₅(VO₄)₃OH + 3 CO₂ → 3 BaCO₃ + 2 Ba₂V₂O₇ + H₂O, −63.6 meV/atom at 0 K. So does a CaCl₂
flux, which would replace the barium (−72.2), and LiF, which would give the fluorapatite (−3.0).
Hydrogen reduces the vanadium (−34.1). A practical choice is a sealed silver or gold
tube, or nickel, and a dry CO₂-free atmosphere if the product is heated in the open.

**Powder lines** (Cu Kα; computed from the measured structure [2], O(H) half occupied, no
H): 28.44° (100, (211) and (112) together), 29.59° (55, (300)), 41.50° (36, (222)),
43.54° (35, (213)), 26.03° (32, (210)), 24.73° (29, (102)), 19.60° (23, (200)), 22.66°
(17, (002)). From the PBE cell the same lines fall about 0.3° lower (28.11°, 29.21°).

*What each impurity means:*
- **Ba₃V₂O₈** (R3̄m; strongest lines 27.26° (015) and 30.55° (110), PBE cell, so expect
  them slightly higher): too little hydroxide, or water lost by heating too hot or too
  dry, or an open vessel, as in the crucible run of [1]. It is also the first-ranked
  competitor.
- **BaCO₃**: CO₂ was not excluded (contact, above).
- **Ba₂V₂O₇ or Ba₃V₄O₁₃**: vanadium-rich charge, or the carbonate reaction above.
- **Ba(OH)₂ or its hydrates**: excess flux, which washes out with water (solubility of
  Ba(OH)₂ in water is general knowledge).

**Hazards.** Soluble barium compounds, including Ba(OH)₂, are toxic, and vanadium(V)
compounds are toxic; molten hydroxides are corrosive. This is general knowledge, not
retrieved here. Handle with gloves and avoid dust.

## 7. What it is good for

No use of Ba₅(VO₄)₃OH itself was found. What its relatives are used for or studied for,
from abstracts:
- **Hosts for Mn⁵⁺ luminescence.** Mn⁵⁺-doped Sr₅(VO₄)₃Cl and Ba₅(VO₄)₃Cl are luminescent
  thermometers, read from their Mn⁵⁺ emission [6]. The hydroxide analogue is a candidate host of the same
  kind, untested.
- **Hydroxide-ion conduction.** Hydroxyl-ion conductivity was measured in the barium
  phosphate apatite Ba₅(PO₄)₃OH [7] (metadata only); the vanadate's OH channel is the same
  geometry, 2.97 Å from O to the next H.
- **Band-gap tuning.** Sulfur substituted into the vanadate groups of Ba₅(VO₄)₃X moves the
  absorption towards the visible [8].

These are candidates by analogy, not results.

## 8. How this could be wrong

- **The margin is below the error.** 25–26 meV/atom against an oxide scatter of
  65 meV/atom and a hydroxide scatter of 51 meV/atom. The hull alone does not show the
  compound is stable; the 2008 crystals do.
- **The stored structure is an ordered model of a disordered crystal.** The P6₃ cell puts
  every O–H in the same direction; the crystal has them up and down [2]. The energy of the
  real arrangement, and so the margin, could differ from the stored one by an amount not
  computed here. Every property that depends on polarity (piezoelectric tensor, the
  direct-indirect gap pair) belongs to the model, not to the measured P6₃/m crystal.
- **The dehydration product is missing.** Barium oxyapatite Ba₁₀(VO₄)₆O is not in the
  database, so every statement about water loss uses Ba₃V₂O₈ + BaO as the product. If
  the oxyapatite exists and is stable, the compound loses water at a lower temperature
  than the estimate in section 6.
- **The tools disagree on water loss** (section 6). The disagreement traces to which
  class bias is applied, and none of the three numbers is a measurement.
- **One functional.** Only PBE (two settings) covers the compound; there are no PBEsol,
  SCAN or MBJ rows, and no DFT phonons.
- **Gap.** PBE underestimates gaps; the 4.2 eV MBJ figure is a machine-learned estimate,
  and no measured gap was read.
- **One report.** All measured data come from one paper [1]: the structure, the colour,
  the O–H band and phase purity. There is no measured gap, modulus or thermal stability.
- **Favourable is not fast.** All reaction energies are 0 K thermodynamics.

## 9. Literature

**Queries** (OpenAlex unless noted; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| barium vanadate hydroxyapatite Ba5(VO4)3OH | 0 | |
| Ba5(VO4)3OH crystal structure (OpenAlex + Crossref) | 11 | [5] (the Cr analogue) |
| barium hydroxyvanadate apatite synthesis | 0 | |
| Ba10(VO4)6(OH)2 (OpenAlex + Crossref) | 18 | none on this compound; [9] |
| barium vanadate apatite hydroxide | 15 | [9] |
| alkaline earth vanadate hydroxyapatite strontium barium calcium | 15 | none on this compound |
| Crystal growth of alkaline earth vanadates from hydroxide fluxes | 8 | [1] |
| barium vanadate apatite Ba5(VO4)3Cl structure | 5 | [6] |
| barium vanadate hydroxylapatite Ba5(VO4)3(OH) hydrothermal precipitation (+ arXiv) | 16 | [7] |
| Ba5V3O12OH OR Ba5V3O13H apatite | 0 | |
| web search: "Ba5(VO4)3OH" OR "Ba5(VO4)3(OH)" OR "Ba10(VO4)6(OH)2" | 9 | [1] |
| COD index: Ba–V–O–H, Ba–V–O–X apatites, the records of [1] | 4 records of [1]; 4 halide records | [2], [3], [4] |
| Wikipedia: Ba5(VO4)3OH, Ba5(VO4)3(OH), Ba5V3HO13, barium vanadate hydroxide, barium hydroxyvanadate, barium vanadate apatite | no page on this compound | |

**Result.** Ba₅(VO₄)₃OH is known: crystals grown from a hydroxide flux and the structure
solved by Mugavero, Bharathy, McAlum and zur Loye (2008) [1, 2]. Only one report was
found; besides the structure it gives the colour, the O–H band of the IR absorption
spectrum and phase purity, and no optical gap or thermal data. The group of compounds is well worked,
and the halide members have recent optical studies [6, 8].

**References.**

1. S. J. Mugavero, M. Bharathy, J. McAlum, H.-C. zur Loye, "Crystal growth of alkaline
   earth vanadates from hydroxide fluxes", *Solid State Sci.* **10**, 370–376 (2008),
   https://doi.org/10.1016/j.solidstatesciences.2007.12.027. *Read: full text.*
2. COD 9017820 (AMCSD 0019960), the structure of Ba₅(VO₄)₃OH from [1],
   https://www.crystallography.net/cod/9017820.html. *Read: the full CIF record (cell,
   space group, atomic coordinates and occupancies).*
3. Y.-H. Roh, S.-T. Hong, "Apatite-type Ba₅(VO₄)₃Cl", *Acta Crystallogr. E* **61**, i140
   (2005), https://doi.org/10.1107/S1600536805018854; cell from COD 2206572. *Read: COD
   index record (cell, space group).*
4. K. Oka, W. Nishiki, M. Takasu, N. Noma, M. Iwasaki, "Site preference of fluoride anion
   and potential ionic conductivity in fluorapatites A₅(VO₄)₃F (A = Pb, Sr, and Ba)",
   *J. Ceram. Soc. Jpn.* **130**, 35 (2022), https://doi.org/10.2109/jcersj2.130.P1-1;
   cell from COD 1565928. *Read: COD index record (cell, space group).*
5. Hj. Mattausch, Hk. Müller-Buschbaum, "Kristallstruktur von Ba₅(CrO₄)₃OH",
   *Chem. Informationsdienst* (1973), https://doi.org/10.1002/chin.197337013. *Read:
   abstract (one sentence).*
6. A. L. Mullins, A. Krimovs, Z. Ristić et al., "High-Sensitivity and High-Precision
   … Luminescence Thermometry Using Mn⁵⁺-Activated Sr₅(VO₄)₃Cl and Ba₅(VO₄)₃Cl-Based
   Phosphors" (title shortened), *Chem. Mater.* (2026),
   https://doi.org/10.1021/acs.chemmater.6c00822. *Read: abstract.*
7. C.-J. Duan, X.-Y. Wu, W. Liu, "X-ray excited luminescent properties of apatitic
   compounds Ba₅(PO₄)₃X (X: OH⁻, Cl⁻, Br⁻); structure and hydroxyl ion conductivity of
   barium hydroxylapatite", *J. Alloys Compd.* (2005),
   https://doi.org/10.1016/j.jallcom.2004.11.064. *Read: metadata only.*
8. B. Almoussawi, S. Sen, S. Saitzek et al., "Designing Visible-Light Photoactive
   Thioapatites Using Thiovanadate Groups: The Ba₅(VO₄−αSα)₃X (X = F, Cl, I) Phases",
   *Inorg. Chem.* (2023), https://doi.org/10.1021/acs.inorgchem.3c02592. *Read: abstract.*
9. B. Puzio, M. Manecki, "The prediction method for standard enthalpies of apatites using
   the molar volume, lattice energy, and linear correlations from existing experimental
   data", *Contrib. Mineral. Petrol.* (2022),
   https://doi.org/10.1007/s00410-022-01964-z. *Read: abstract (the compilation of
   measured apatite enthalpies it describes was not reached).*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, the dielectric and transport tables, and the EquFlashV2 elastic
  and phonon tables. Reaction energies, routes, contact, margins at temperature and the
  calorimetric errors come from the hull and reaction table built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph`
  repository). Measured thermochemistry of Ba(OH)₂, BaO and H₂O from the NASA CEA tables
  through the same tools. Measured structure, synthesis, colour and O–H band from [1] and
  its COD record [2].
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gaps.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
