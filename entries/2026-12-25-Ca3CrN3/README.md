# Ca₃CrN₃ — a calcium nitridochromate built from isolated planar CrN₃ triangles

*A Material a Day · entry 57 · 25 December 2026 · status: **known***

> **In one paragraph.** Ca₃CrN₃ is a known compound. Vennos, Badding and DiSalvo
> reported it in 1990 [1], and their cell is in the Crystallography Open Database [2]:
> orthorhombic Cmcm, a = 8.503 Å, b = 10.284 Å, c = 5.032 Å. Its chromium sits in
> isolated, planar [CrN₃]⁶⁻ triangles held apart by calcium, an unusual three-coordinate
> environment for Cr(III). The 1990 paper already found it insulating and paramagnetic,
> with low-spin (S = ½) chromium and a broad susceptibility maximum at 240 K [1].
> Measurements published in 2025 [3] show that the spins form chains with an
> antiferromagnetic exchange of J = 340 K and that no magnetic order appears down to
> 0.1 K. PBE gets the cell right (volume within 0.1 % of the 1.5 K neutron cell, atomic
> positions within 0.03 Å of the 1990 refinement) and the electronic state wrong: it makes
> the compound a ferromagnetic metal with about 0.76 μB per Cr. The measured compound is
> an insulator with no long-range order [1, 3]. In energy it sits on the hull in all three
> tables checked, 41.7 meV/atom below Cr + Ca₂CrN₃ + Ca₂N in PBE (40.4 in PBE-MP, 92.9 in
> SCAN). That margin is smaller than the typical error of nitrides, 84 meV/atom. It is
> made from Ca₃N₂ and a CrN/Cr₂N mixture, sealed under argon in a steel tube or a
> molybdenum crucible (1990) or in molybdenum foil inside a steel tube (2025), at 1623 K
> for four days [1, 3]. Hydrogen at 673 K converts it into a hexagonal
> nitride hydride, Ca₃CrN₃H, which has been studied as a catalyst for ammonia synthesis
> [4]. The compound is sensitive to air and moisture.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Ca₃CrN₃ (tricalcium chromium trinitride; Ca₃[CrN₃], a nitridochromate(III)) |
| Alexandria id | `agm003215853` (PBE table; the same id in the PBE-MP, PBEsol and SCAN tables) |
| Space group | Cmcm, no. 63, Z = 4 |
| Cell (PBE) | a = 8.4326 Å, b = 10.2704 Å, c = 5.0575 Å, V = 438.0 Å³ |
| Cell (PBEsol) | a = 8.315 Å, b = 10.122 Å, c = 5.001 Å, V = 420.9 Å³ |
| Cell (measured, 1.5 K) | a = 8.493 Å, b = 10.265 Å, c = 5.027 Å, V = 438.26 Å³ (powder neutron) [3] |
| Cell (measured, 250 K) | a = 8.503 Å, b = 10.284 Å, c = 5.034 Å, V = 440.20 Å³ [3] |
| Cell (measured, 1990) | a = 8.503(2) Å, b = 10.284(2) Å, c = 5.032(1) Å, V = 440 Å³ (single-crystal X-ray, room temperature, R = 3.9 %) [1, 2] |
| Density | 3.249 g cm⁻³ (PBE); 3.243 g cm⁻³ from the 1.5 K cell, 3.234 from the 1990 cell |
| Appearance | burgundy needle crystals up to 1 mm, air-sensitive [1] |
| Structure type | isolated planar MX₃ triangles in a calcium nitride matrix; prototype `AB3C3_oC28_63_c_cg_cg`, shared with Ca₃MnN₃ and Ca₃VN₃ in the database |
| Formation energy | −0.934 eV/atom (PBE) |

**Calibration of the cell.** Against the neutron cell at 1.5 K [3], PBE makes a 0.71 %
too short, b 0.05 % too long and c 0.61 % too long. The errors cancel in the volume,
which is 0.06 % small. Against the 250 K cell, which agrees with the 1990 X-ray cell to
within 0.002 Å on every axis, the PBE volume is 0.5 % small. PBE usually makes every
length 0.5–2 % too long, so a short a axis stands out. Against the 1990 single-crystal
refinement [1], every fractional coordinate of the PBE structure agrees to within 0.003,
that is within 0.03 Å, and every Ca–N distance to within 1 %. The one clear difference
is in the CrN₃ triangle. PBE gives Cr–N distances of 1.765 Å (×2) and 1.819 Å; the 1990
refinement gives 1.766(7) Å (×2) and 1.864(8) Å [1]. The two short bonds agree to
0.1 %, and the long bond to the apex nitrogen is 2.4 % short in PBE. The 2025 neutron
refinement quotes 1.83 and 1.86 Å [3], which would make the short bonds 3.5 % short as
well; the two measurements disagree on the short bonds by more than the 1990 error bar.
The N–Cr–N angles come out 132.3° and 113.9°, against 134.9° and 112.6° measured [1, 3].
A plausible reason for the long-bond error, not tested here, is that the stored
calculation is a ferromagnetic metal while the real compound is an antiferromagnetically
correlated insulator (section 4). PBEsol contracts the cell by 4.0 % in volume against
the 1.5 K measurement, more than it usually does.

No Wikipedia page about this compound was found.

The CIF is [`Ca3CrN3.cif`](Ca3CrN3.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Ca–Cr–N phase diagram with Ca3CrN3 marked between Ca2N, Ca3N2, Ca5CrN5, Ca2CrN3 and Cr">
</picture>

The Ca–Cr–N triangle of `energy_runs_pbe` has 12 phases on the hull. Ca₃CrN₃ lies on
the line from Ca₃N₂ to CrN. It is exactly Ca₃N₂ + CrN, the reaction that makes it
(section 6). Its triangles connect it to Ca₂N, Ca₂CrN₃, Ca₅CrN₅ and Cr.

| phase | space group | depth below competitors (meV/atom, PBE) | PBE gap (eV) |
|---|---|---|---|
| Ca₃CrN₃ | Cmcm | 41.7 | 0 (metal, ferromagnetic) |
| Ca₂CrN₃ | P-1 | 102.6 | 0.84 |
| Ca₃CrN₄ | Pnma | 17.8 | 1.43 |
| Ca₅CrN₅ | Pbcm | 17.0 | 0 |
| Ca₃N₂ | Ia-3 | 83.9 | 1.11 |
| Ca₂N | R-3m | 97.5 | 0 |
| CaN₂ | C2/c | 70.1 | 0 |
| CrN | P6₃/mmc | 234.4 | 0 |
| Cr₂N | P-31m | 49.0 | 0 |

The competing assemblage, the mixture Ca₃CrN₃ would fall into if it were removed, is
0.25 Cr + 0.75 Ca₂CrN₃ + 0.75 Ca₂N, which is a disproportionation of Cr(III) into the
metal and a more oxidised nitride. Whether Ca₂CrN₃, Ca₃CrN₄ and Ca₅CrN₅ have been made
was not checked; a search on the two formulas returned nothing (section 9). The CrN in
`energy_runs_pbe` is a hexagonal structure. Measured CrN is rock salt (general
knowledge), so the
database's lowest CrN is itself suspect, but CrN is not among the competitors of this
compound.

## 3. Structure

<img src="structure.png" width="760" alt="Ca3CrN3: planar CrN3 triangles (Cr orange, N blue) and Ca (green), viewed along c and obliquely; only Cr–N bonds are drawn">

*Only the Cr–N bonds are drawn. Left: view along c, two by two cells; right: oblique.*

| site | Wyckoff | coordination (PBE, Å) |
|---|---|---|
| Ca1 | 8g | 5 N: 2.422, 2.510, 2.537 ×2, 2.752 |
| Ca2 | 4c | 5 N: 2.402, 2.537 ×2, 2.610 ×2 |
| Cr | 4c | 3 N: 1.765 ×2, 1.819 (planar) |
| N1 | 4c | 1 Cr at 1.819 + 5 Ca |
| N2 | 8g | 1 Cr at 1.765 + 5 Ca |

Every atom lies on one of two mirror planes, z = ¼ and z = ¾. Each chromium has three
nitrogens in its own plane, forming an isosceles triangle: two short bonds and one
long. No nitrogen is shared between two chromium atoms, so the [CrN₃]⁶⁻ units are
isolated, and the shortest Cr–Cr distance is 4.751 Å (4.726(1) Å measured in 1990 [1],
4.72 Å in 2025 [3]; PBE is 0.5 % long). Each nitrogen has five calcium neighbours in
addition to its chromium, completing a distorted octahedron, as Vennos et al. describe
it [1]. Calcium has five nitrogens within 2.8 Å; the 1990 paper describes the 4c
calcium as a square pyramid and counts six nitrogens around the 8g calcium [1], which
the 1990 coordinates computed here do not reproduce within 3.2 Å. The 1990 paper
describes the structure as sheets of triangles pointing the same way, with neighbouring
sheets displaced by c/2 and the triangles reversed [1]. Kautzsch et al. [3] describe the
calcium–nitrogen part as chains of 2 × 1 rock-salt-type CaN blocks along c, with the
triangles between them. Successive layers along c are displaced and rotated, so the
triangles of neighbouring layers form zig-zag chains along c. Those chains carry the
magnetic exchange [3]; Vennos et al. had already proposed the same zig-zag path, with
the caveat that the next Cr–Cr distances are only 0.3 Å longer [1].

**Polymorphs.** `energy_runs_pbe` holds only this structure. `energy_runs_pbe_mp` also
holds a hexagonal P6₃/m polymorph (`agm077642687`, the Sr₃CrN₃/Ba₃CrN₃ type), 11.9
meV/atom above it, with a = 7.293 Å and c = 5.013 Å. That polymorph has been made: Cao
et al. [4] removed the hydrogen from Ca₃CrN₃H under vacuum at up to 1073 K and obtained a
hexagonal Ca₃CrN₃ with a = 7.2967 Å and c = 5.0608 Å at 703 K. It did not return to the
orthorhombic form on cooling. The computed cell matches it to 0.05 % in a and 0.9 % in
c, although the measurement is at 703 K. The orthorhombic form being the more stable
one agrees with what Cao et al. report from their own DFT [4]. A metastable polymorph
that persists on cooling is what an 11.9 meV/atom difference allows. That margin is well
below the nitride error, so the computed ordering of the two forms rests on error
cancellation between two structures of one composition.

**Family.** The same prototype and space group in `energy_runs_pbe` holds 46 entries.
The nitrides on the hull are Ca₃VN₃ (depth 27.1, gap 0.70 eV), Ca₃MnN₃ (64.1),
Ca₃CrN₃, and the 4d/5d members Ca₃TcN₃, Ca₃RuN₃, Ca₃ReN₃, Ca₃OsN₃, Sr₃RuN₃, Sr₃TcN₃,
Sr₃OsN₃ and Ba₃TcN₃. The oxides K₃FeO₃, Rb₃FeO₃, K₃RuO₃ and Rb₃RhO₃ and the carbides
Y₃CrC₃ and Th₃OsC₃ share the type. For the strontium and barium chromium, manganese and
iron nitrides, the database puts the hexagonal P6₃/m structure on the hull instead.
This matches the split Cao et al. describe, orthorhombic for calcium and hexagonal for
strontium and barium [4]. The database's lowest Ca₃FeN₃ is also hexagonal. Each match
was taken from the prototype label and space group and was not checked picture by
picture.

## 4. Computed properties

All values are from `energy_runs_pbe` unless stated otherwise; the full tables are in
[`properties.json`](properties.json).

**Electronic structure and magnetism.** This is where the calculation and the
measurement part ways.

| quantity | computed | measured |
|---|---|---|
| ground state | ferromagnetic metal (PBE, PBEsol, SCAN) | insulating paramagnet, no order above 30 K [1]; antiferromagnetic chain correlations, no order to 0.1 K [3] |
| conduction | metal | pressed pellet 45 kΩ (two-point, 4.5 mm × 3 mm) [1]; black [3], burgundy crystals [1] |
| moment | 0.755 μB on each Cr (PBE); 0.95 μB per formula unit | S = ½ (low-spin Cr³⁺) [1, 3]; μ_eff 1.86 μB per Cr at 750 K against 1.73 for spin ½ [1] |
| susceptibility maximum | not computed | 240 K, 6.85 × 10⁻⁴ emu/mol [1] |
| gap | 0 (PBE, PBEsol, SCAN); direct 0.028 eV (PBE) | not measured |
| exchange | not computed | J = 185 ± 5 K from the maximum [1]; J = 340 K along the chains [3] |

The two exchange constants differ by a factor of 1.8. Part of that may be the
convention of the spin Hamiltonian (J or 2J), which was not checked. The 1990 value is
read from the temperature of the maximum alone; the 2025 value is a Bonner–Fisher fit
[3]. The 1990 maximum (240 K) also lies above the one measured in 2025 (about 220 K)
[3]. The 1990 measurement ran from 30
to 750 K in a Faraday balance and found the susceptibility field-independent at room
temperature [1].

The three functionals agree with each other: PBE (total moment 1.90 μB per two formula
units), PBEsol (1.60) and SCAN (2.01) all give a ferromagnetic metal. The moment of
about one unpaired electron per chromium agrees with the measured low-spin state [1, 3], so
the stored calculations get the spin state right. They miss the ordering and the gap. Alexandria
starts every calculation ferromagnetic, and Kautzsch et al. [3] found with PBE+U
(U = 2 eV on Cr) that the antiferromagnetic arrangement of their zig-zag chains is lower
in energy and opens a gap of 0.29 eV, while the ferromagnetic state is metallic. The
same paper reports a band gap only for U above 0, so the gap needs electron correlation
beyond plain PBE. The machine-learned MBJ estimate from the structure (tuga-sp) is
0.29 eV, with an error of 0.17 eV. No MBJ calculation is stored. Neither paper reports
a measured gap. The 1990 pellet resistance and the black powder and burgundy crystals
are consistent with a small gap [1, 3]. The database's
density of states at the Fermi level (2.74) and the Seebeck table belong to the
metallic ferromagnet and are not quoted as properties of the real compound.

Bader charges: Ca +1.34 to +1.37, Cr +0.81, N −1.61 to −1.66. The small charge on
chromium fits the strong Cr–N covalency that Kautzsch et al. [3] invoke to explain
the low-spin state.

**Dielectric response and transport.** Not quoted. The dielectric table has no entry,
and the transport tables describe a metal that the compound is not.

**Mechanical (machine-learned).**

| | bulk (GPa) | shear (GPa) | Young (GPa) | Poisson |
|---|---|---|---|---|
| tuga-sp (from the structure) | 86.3 | 51.8 | 132.5 | |
| EquFlashV2 elastic tensor (Alexandria) | 84.2 | 50.0 | 125.2 | 0.252 |

The two estimates agree within 5 %. The EquFlashV2 tensor is nearly isotropic
(universal anisotropy 0.05; C₁₁, C₂₂, C₃₃ = 155, 152, 163 GPa). No measured moduli
were found. Both models were trained on PBE data for the stored, ferromagnetic state.

**Lattice dynamics.** The group's DFPT set (Quantum ESPRESSO, PBEsol) has no calculation
for this compound or this composition: phonons and electron–phonon coupling were not
computed there. Alexandria's EquFlashV2 (machine-learned) harmonic phonons find the
structure dynamically stable: lowest frequency 81 cm⁻¹ on the band path at (½, ½, 0),
22.5 cm⁻¹ on the sampling mesh, no imaginary modes, top of the spectrum 772 cm⁻¹, Debye
temperature θ_D2 = 642 K. These are machine-learned numbers on the PBE cell, not DFT.

**Not computed.** DFPT phonons and electron–phonon coupling (not in the group's set);
any antiferromagnetic or DFT+U calculation; MBJ; dielectric response.

## 5. Is it stable?

| table | above hull (meV/atom) | depth below competitors (meV/atom) |
|---|---|---|
| `energy_runs_pbe` (reference) | 0 | 41.7 |
| `energy_runs_pbe_mp` (reaction hull) | 0 | 40.4 |
| `energy_runs_scan` | 0 | 92.9 |

The competing assemblage is 0.25 Cr + 0.75 Ca₂CrN₃ + 0.75 Ca₂N in PBE-MP. The two PBE
tables agree to 1.3 meV/atom, and SCAN doubles the depth.

**The error that goes with it.** For nitrides, the computed formation enthalpies in
`energy_runs_pbe_mp` differ from the measured ones by a median of +35 meV/atom, with a
mean absolute scatter of 84 and a 90th percentile of 188 (14 nitrides on file). A
depth of 40–42 meV/atom is smaller than that scatter, so the calculation alone does not
establish that Ca₃CrN₃ is stable. The scatter covers errors of whole formation
enthalpies. Errors partly cancel in a difference between nitrides of the same elements,
but there is no measured enthalpy for Ca₃CrN₃ or Ca₂CrN₃ to check by how much. Of the
binaries, Ca₃N₂ is computed 28.6 meV/atom too stable and CrN 115 meV/atom too stable
against measured values. That such calculations misplace CrN by more than the depth of
this compound is a reason for caution, even though CrN is not a competitor here.
The stronger evidence is experimental: the compound has been made several times,
at 1623 K in 1990 [1] and again in 2025 [3]. The phonon calculation adds that it is not
dynamically unstable in the stored structure.

**At temperature.** With phonon free energies (`hull_at_T`), the margin is −42.3
meV/atom at 300 K, −43.2 at 1000 K, −43.8 at 1300 K and −44.5 at 1623 K (range −44.5 to
−42.0). The phonon scatter for nitrides at those temperatures is 15–30 meV/atom.
Temperature leaves the margin essentially unchanged. At 1623 K the competing assemblage
becomes Ca + Ca₂CrN₃, with calcium liquid.

## 6. How to make it

**As published.** Kautzsch et al. [3] mixed Ca₃N₂ with chromium nitride (CrN/Cr₂N,
Ca:Cr = 3:1), pressed pellets and wrapped them in molybdenum foil. They sealed them under
argon in a 316 stainless-steel tube and heated them for 96 h at 1623 K, cooling at 60
K/h to 1323 K and then with the furnace. All handling was in an argon glovebox. The
product was well crystallised and air-sensitive. Their neutron sample contained Ca₂N
(1.2 %), CrN (8 %) and CaO (1.7 %); they attributed the oxide to air exposure during
loading.

The 1990 synthesis [1] is the same chemistry. The compound was first found as needle
crystals in a reaction of Ca₃N₂ with tin in a stainless-steel tube: the chromium came
from the steel. Vennos et al. then made the chromium nitride from chromium powder in
flowing N₂ at 1073 K (one day, ground and refired), which gave CrN and Cr₂N in about
equal parts, and Ca₃N₂ from calcium in flowing N₂ at 1273 K for three days. Two charges
were fired at 1623 K for four days under argon, cooled to 1323 K in 5 h and then to room
temperature in 12 h:

| 1990 charge | container | Ca : Cr | what the hull gives | what was found [1] |
|---|---|---|---|---|
| 0.6011 g Ca₃N₂ + 0.2048 g CrN/Cr₂N | sealed stainless-steel tube | 3.7 | 2.83 Ca₃CrN₃ + 1.84 Ca₂N + 0.50 Cr (−152 meV/atom) | nearly pure product, burgundy needles, one unidentified impurity (strongest line 6 %); no Ca₃N₂ left, tube brittle |
| 0.5070 g Ca₃N₂ + 0.3103 g CrN/Cr₂N, pressed pellet | sealed Mo crucible | 2.0 | 3.40 Ca₃CrN₃ + 1.67 Cr + 0.05 Ca₂N (−183 meV/atom) | only impurity Cr metal, under 3 wt % |

The hull reproduces the second charge: the target plus chromium metal, nothing else
worth mentioning. The amount differs. The hull leaves about 11 wt % chromium, the
measurement under 3 wt %, and Vennos et al. concluded that most of the chromium
alloyed with the molybdenum crucible [1]. For the first, calcium-rich charge the hull
leaves Ca₂N, while the paper reports that the excess calcium nitride reacted with the
steel tube and made it brittle [1]. The hull's container check is for the target
against the wall, not for an excess of Ca₃N₂, so it does not contradict this. Both
groups used the same nitrogen-poor CrN/Cr₂N reagent; the 2025 neutron sample also
contained CrN, which the hull would not leave in a charge with Cr₂N in it, so some
CrN there did not react.

**What the hull proposes.** 39 byproduct-free routes exist (combinations of up to three
phases of the system). By R6 (fewest reagents, then least driving force):

| rank | route | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | 0.4 Cr + 0.6 Ca₅CrN₅ | −54.9 | Ca₅CrN₅ is not a bottle |
| 2 | Ca + Ca₂CrN₃ | −69.5 | Ca₂CrN₃ is not a bottle |
| 3 | **Ca₃N₂ + CrN** | **−207.2** | both reagents sold; the published route |
| — | Ca₃N₂ + ½ Cr₂N | −137.0 | gives ⅔ Ca₃CrN₃ + ⅓ Cr + ½ Ca₂N |

The first route that uses reagents one can buy is the published one, and the hull
predicts its impurity. Cr₂N carries too little nitrogen. A charge that contains some
Cr₂N in place of CrN should end with chromium metal and Ca₂N beside the product, and
Ca₂N is what Kautzsch et al. found. That their reagent was a CrN/Cr₂N mixture is stated
in the paper (about 50:50 in 1990 [1]); that this explains the Ca₂N is my reading, not
theirs.

**Which product forms first.** For Ca₃N₂ + CrN at 1623 K, the pathway check finds two
products within 60 meV/atom: Ca₂CrN₃ (−174.6 meV/atom on the measured scale) ahead of
Ca₃CrN₃ (−132.4), so the outcome is under kinetic control. Ca₂CrN₃ is the intermediate
to look for in a short or cool firing. It is also a member of the competing assemblage.

**Firing window.**

- *Nitrogen.* At 0 K the target is the phase you get for μ_N between −2.54 and −1.46 eV
  (at R9's 25 meV/atom level). With every phase priced at 1623 K, that is a nitrogen
  pressure between 1 × 10⁻⁸ and 0.04 bar. Above it the hull has the cation mixture take
  up nitrogen and become Ca₅CrN₅ + Ca₂CrN₃, oxidising the chromium. One bar of N₂ at
  1623 K (μ_N = −1.32 eV) is outside the window. A sealed argon-filled tube, in which the
  only nitrogen is that of the nitrides, is inside it. This is what was done [1, 3].
  The edge is 0.1–0.2 eV from 1 bar, which is comparable to the error, so this is a
  reason to prefer argon, not proof that nitrogen fails. Cao et al. watched
  orthorhombic Ca₃CrN₃ under N₂ up to 1073 K by in-situ diffraction and saw no change
  [4]. The 0 K hull places 1 bar of N₂ at 1073 K (μ_N = −0.77 eV) well outside the
  window. Either nitrogen uptake is slow on the scale of that experiment, or the
  nitride error moves the edge. Favourable is not fast, and this experiment cannot
  tell the two apart.
- *Calcium.* μ_Ca between −0.66 and −0.05 eV: too much calcium gives Ca₂N, too little
  gives Ca₂CrN₃. Calcium boils at 1757 K, so a closed container keeps the charge's
  calcium (general knowledge).
- *Chromium.* No upper limit; the target coexists with chromium metal.

**Temperature.** No melting point is on file for Ca₃N₂ or CrN. Estimated melting points
(1400 ± 493 K and 2673 ± 941 K) put the Tammann temperatures at about 700 and 1340 K, and
laboratories fire such charges at 1455 ± 223 K. The published 1623 K is at the top of
that bracket, and the 96 h hold is consistent with a slow solid-state reaction.

**Container.** The contact table says the target coexists with Mo, Fe, Cr, Cu and Ru,
with CaO and AlN, and with carbon. The published Mo foil inside a steel tube is
therefore a container the hull also endorses. Nickel, part of 316 steel, reacts mildly
(−23 meV/atom, to Ca₅Ni₁₉ + Ca₂CrN₃), and the foil keeps the charge off the steel. A
bare steel tube was used in 1990 and lost chromium to the charge and its ductility to
the excess Ca₃N₂ [1]; a bare Mo crucible took up excess chromium [1]. Pt
(−250), Au (−142), Ta (−115) and Nb (−68) react, as do alumina (−244), silica (−300),
MgO (−27) and BN (−43).

**Atmosphere.** Water (−349 meV/atom, to CaO + NH₃ + CrN), CO₂ (−590) and oxygen
(−1113) all destroy it, so it is made and kept under argon. Hydrogen also reacts.
The hull gives CaH₂ + Ca₂CrN₃ (−171), but the real product at 673 K is the nitride
hydride Ca₃CrN₃H [4], which is not in the database. So a hydrogen-containing gas has to
be avoided above about 670 K if the nitride is wanted.

**Metathesis, tested.** Three charges were tried. All fail:

| charge | ΔE (meV/atom) | what forms |
|---|---|---|
| 1.5 Ca₃N₂ + CrCl₃ | −622.3 | Ca₂NCl + CaCl₂ + Cr + Ca₂CrN₃ |
| 2 Li₃N + 3 CaCl₂ + CrN | −157.2 | LiCl + Ca₂NCl + Li₆CrN₄ + Cr + Ca₂CrN₃ |
| Mg₃N₂ + 3 CaCl₂ + CrN | −8.2 | CaCl₂ + Mg₃N₂ + Cr₂N + MgCrN₂ (no exchange) |

The chloride does not leave the nitride alone: it is captured as the nitride chloride
Ca₂NCl, and chromium is reduced to the metal. The contact table agrees: Ca₃CrN₃
itself reacts with CaCl₂ (−35 meV/atom) and LiCl (−10). It coexists with NaCl, KCl,
RbCl, CsCl, LiF, NaBr, KBr, NaI, KI and BaCl₂, so a metathesis that threw off one of
those salts would leave the product intact, if a pair of reagents could be found that
yields it. None of the three tried does. A reservoir route was not needed, since
closed routes exist.

**Powder lines (PBE cell, Cu Kα).** 221 at 32.69° (100), 002 at 35.50° (72), 040 at
34.95° (35), 131 at 33.34° (30), 310 at 33.04° (24), 400 at 42.90° (22), 111 at 22.25°
(18). The measured cell has a 0.7 % longer a and c 0.6 % shorter, so the h00 lines
shift to slightly lower angle and the 00l lines to higher angle. What each impurity means:
Ca₂N with Cr metal, nitrogen-poor charge (Cr₂N in the reagent); Ca₂CrN₃, a reaction
that has not finished or a charge that took up nitrogen; CrN, unreacted reagent or calcium
lost; CaO, air or moisture.

**Hazards.** Ca₃N₂ and the product react with water and release ammonia (computed above;
the hazard itself is general knowledge). Chromium(III) nitrides are not the soluble
Cr(VI) compounds, but oxidising residues in air or with nitrates can produce Cr(VI),
which is toxic and carcinogenic (general knowledge). Handle under argon.

## 7. What it is good for

- **A model quantum spin chain.** Kautzsch et al. [3] report S = ½ chains with J = 340 K
  and no order or spin freezing down to 0.1 K, a ratio J/T_order above 3400 that they
  call a record for spin-chain materials. They trace the exchange to a Cr–N···Ca···N–Cr
  path through the diamagnetic calcium. The 1990 paper had already found the broad
  maximum, assigned it to low-dimensional antiferromagnetic exchange and called the
  compound the first unambiguous low-spin Cr³⁺ compound [1]. This is a property for
  physics, not yet a use.
- **The parent of an ammonia-synthesis catalyst.** Hydrogen at 673 K converts it into
  hexagonal Ca₃CrN₃H, which produced ammonia continuously under N₂/H₂/Ar [4]. A later
  paper studies the mechanism [6] (abstract only) and another the hydride positions by
  neutron spectroscopy [5]. The catalyst is the hydride, not this compound.
- No commercial use was found.

## 8. How this could be wrong

- **The stored electronic state is not the real one.** Every table holds a ferromagnetic
  metal, while the measured compound is an insulator with antiferromagnetic chain
  correlations [3]. Energies, moduli and phonons are all computed for that ferromagnet.
  Kautzsch et al. report the ferromagnet of their PBE+U model 19 meV per formula unit
  above the antiferromagnetic state, about 3 meV/atom. That is small against the 41.7 meV/atom
  depth, but the competitors were not recomputed with the same treatment.
- **The margin is inside the error.** 40–42 meV/atom (93 in SCAN) against a nitride
  scatter of 84 meV/atom. That the compound is stable rests on the fact that it has
  been made, not on the calculation.
- **The firing-window edge is within the error.** The prediction that 1 bar of N₂
  oxidises it at 1623 K sits within the calculation's error, and N₂ at 1073 K did not
  touch it in an in-situ experiment [4].
- **The hydride is missing from the database.** A hull without Ca₃CrN₃H gets the
  product of a reaction with hydrogen wrong.
- **The cell agreement is partly luck.** The volume matches to 0.06 %, but a is short,
  c is long and the apical Cr–N bond is 2.4 % short. The axis errors cancel in the volume.
- **The two measured structures disagree on the short Cr–N bonds** (1.766 Å by X-ray
  [1], 1.83 Å as quoted from neutrons [3]). Which PBE matches depends on which is right;
  the 2025 refinement tables were not compared in detail.
- **The exchange constant depends on the paper.** 185 K [1] and 340 K [3]; the
  convention behind each was not checked.
- **The family was matched by label.** Isostructural members were matched on prototype
  and space group, not checked one by one.

## 9. Literature

**Queries** (OpenAlex; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| `Ca3CrN3` | 10 | [1], [3], [4], [6], [8]; a Landolt–Börnstein data entry on its magnetism; a DFT paper on Sr₃CrN₃-type electrides |
| `calcium chromium nitride trigonal planar CrN3 nitridochromate` | 2 | [7] (Cr(IV) analogues) |
| `nitridochromate(III) alkaline earth CrN3 6- anion` | 3 | [7] |
| `Ca3CrN3H ammonia synthesis catalyst hydride` | 6 | [4], [5], [6] |
| `Ca-Cr-N ternary nitride Ca2CrN3 Ca5CrN5` | 0 | |

Wikipedia was searched for Ca3CrN3, calcium chromium nitride and tricalcium chromium
trinitride. No page about this compound exists.

**Result.** Ca₃CrN₃ is known. It was made and its structure solved in 1990 [1, 2],
it was made again and measured in detail in 2025 [3], and it is the starting material
of a nitride-hydride catalyst [4, 5]. The 1990 paper [1] was read in full, the 2025
paper [3] and the 2022 hydride paper [4] in full (main text; supporting information
not read), the hydride neutron paper [5] in part.

**References.**

1. D. A. Vennos, M. E. Badding, F. J. DiSalvo, the first synthesis, structure and
   properties of Ca₃CrN₃, *Inorg. Chem.* **29**, 4059–4062 (1990),
   https://doi.org/10.1021/ic00345a030. *Read: full text (supplementary tables not
   read).*
2. Crystallography Open Database entry 1005045 (deposited from [1]),
   https://www.crystallography.net/cod/1005045.html. *Read: the record (cell, space
   group, R = 0.039).*
3. L. Kautzsch, A. B. Georgescu, L.-D. Yuan, K. M. Taddei, A. Reilly, R. Seshadri,
   J. M. Rondinelli, S. D. Wilson, "Spin Chains with Highly Quantum Character through
   Strong Covalency in Ca₃CrN₃", *J. Am. Chem. Soc.* **147** (2025),
   https://doi.org/10.1021/jacs.4c11629. *Read: full text (the open copy at
   escholarship.org/uc/item/2126v5m2); supporting information not read.*
4. Y. Cao, M. A. Kirsanova, M. Ochi et al., "Topochemical Synthesis of Ca₃CrN₃H Involving
   a Rotational Structural Transformation for Catalytic Ammonia Synthesis", *Angew.
   Chem. Int. Ed.* **61**, e202209187 (2022), https://doi.org/10.1002/anie.202209187.
   *Read: full text of the communication; supporting information not read.*
5. L. Fine, R. Lavén, Z. Wei et al., "Configuration and Dynamics of Hydride Ions in the
   Nitride-Hydride Catalyst Ca₃CrN₃H", *Chem. Mater.* **37**, 489–496 (2025),
   https://doi.org/10.1021/acs.chemmater.4c02897. *Read: introduction and experimental
   section.*
6. Y. Cao, E. Toshcheva, W. Al Maksoud et al., "Ammonia Synthesis via an Associative
   Mechanism on Alkaline Earth Metal Sites of Ca₃CrN₃H", *ChemSusChem* (2023),
   https://doi.org/10.1002/cssc.202300234. *Read: abstract.*
7. N. Gloriozova, Yu. M. Prots' et al., "Nitridochromate(IV): LiSr₂[CrN₃]", *Inorg. Chem.*
   (2023), https://doi.org/10.1021/acs.inorgchem.3c01697, and "Nitridochromate(IV)
   fluoride – LiCa₈[CrN₃]₂N₂F", *Dalton Trans.* (2024),
   https://doi.org/10.1039/d4dt00283k. *Read: abstracts. Planar [CrN₃]⁵⁻ units with
   chromium(IV), the oxidised relatives of the [CrN₃]⁶⁻ unit here.*
8. Materials Project record for Ca₃CrN₃, https://doi.org/10.17188/1311734. *Read: the
   abstract (a computed description of the same Cmcm structure).*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, moments, the reference),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`, the transport
  table, and the EquFlashV2 elastic and phonon tables. Reaction energies, routes,
  contact, firing window, pathway and margins at temperature come from the hull and
  reaction table built on `energy_runs_pbe_mp` (the `reactions` tools of the group's
  `reaction_graph` repository). Measured cells from [1], [2] and [3]; the 1990 atomic
  coordinates [1] were rebuilt into a structure with pymatgen for the distance
  comparison in section 1; measured formation
  enthalpies of Ca₃N₂ and CrN from the group's measured-thermochemistry tables
  (`calorimetry`). The group's DFPT set was searched and has no entry for this compound.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gap.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
