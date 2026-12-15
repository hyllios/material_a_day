# Ba₂ZrO₄ — barium orthozirconate, the first member of the Ruddlesden–Popper zirconates

*A Material a Day · entry 49 · 15 December 2026 · status: **known***

> **In one paragraph.** Ba₂ZrO₄ is a known compound. Its cell was published in 1993:
> tetragonal I4/mmm, a = 4.2045 Å, c = 13.587 Å at 773 K, with the K₂NiF₄ structure
> [1, 2]. In this structure, single sheets of corner-sharing ZrO₆ octahedra alternate with
> double layers of barium and oxygen arranged as in rock salt. It is the first member
> (n = 1) of the series Baₙ₊₁ZrₙO₃ₙ₊₁ that ends in the perovskite BaZrO₃. PBE reproduces
> the measured cell to within 0.4 % in a and 0.6 % in c. In all three tables checked it
> puts the compound on the hull, but only 9.7 meV/atom below BaO + Ba₃Zr₂O₇ (9.0 in SCAN),
> and 24 meV/atom below BaO + BaZrO₃. The one measured formation enthalpy, from Ba vapour
> pressures [7], puts it 154 meV/atom below BaO + BaZrO₃: PBE underbinds it by 176
> meV/atom, more than the error of 90 % of the oxides on file. That disagreement is the
> main calibration point of this entry. The measurement is indirect and the published
> estimates scatter, so it does not settle the number, but it removes the paradox of the
> draft: every sample was made at 1473–1500 K, where the phonon-corrected calculation had
> the compound above its competitors. It is made from BaCO₃ and ZrO₂ (2:1) at 1473–1500 K
> [2, 7]. It takes up water from room air within hours, intercalating it between its
> barium–oxygen layers [2], so it is handled and stored dry. Barium compounds that
> dissolve are toxic.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Ba₂ZrO₄ (dibarium zirconate, barium orthozirconate) |
| Alexandria id | `agm001074224` (PBE table; the same id in the PBE-MP, PBEsol and SCAN tables) |
| Space group | I4/mmm, no. 139, Z = 2 |
| Cell (PBE) | a = 4.2201 Å, c = 13.5028 Å |
| Cell (PBEsol) | a = 4.1804 Å, c = 13.431 Å |
| Cell (measured, 773 K) | a = 4.2045(8) Å, c = 13.587(4) Å, V = 240.19 Å³, Z = 2 [1, 2] |
| Volume per formula unit | 120.24 Å³ (PBE); 120.09 Å³ (measured at 773 K [2]) |
| Density | 5.937 g cm⁻³ (PBE); 5.944 g cm⁻³ from the measured cell |
| Formation enthalpy (measured) | −2430.7 ± 9.4 kJ/mol at 298 K, from the elements [7] |
| Structure type | K₂NiF₄ (n = 1 Ruddlesden–Popper), prototype `AB2C4_tI14_139_a_e_ce` |
| Formation energy | −3.112 eV/atom (PBE) |

**Calibration of the cell.** PBE makes a 0.37 % too long and c 0.62 % too short.
The two errors nearly cancel, and the volume per formula unit is within 0.12 % of the
measured one. The computed c/a is 3.200 against 3.232 measured. PBE usually
overestimates every length by 0.5–2 %, so a c that comes out short is unusual. The paper
[2] explains part of it: the data were collected at 773 K, on a sample heated to drive
off water, because at room temperature the compound hydrates within hours. The measured
cell therefore contains thermal expansion that the static calculation does not. It
cannot be removed here: the quasi-harmonic calculation in Alexandria failed for this
compound, because the octahedral rotation mode becomes imaginary once the cell is
expanded by 2 % in volume (−12.6 cm⁻¹; section 4). Thermal expansion shrinks the c
shortfall towards zero and makes the a excess larger than 0.4 % at 0 K. A dry
room-temperature cell would settle it. PBEsol shortens both axes, a by 0.57 % and c by
1.15 % against the 773 K cell, so it is somewhat better than these figures suggest. The
same cell is in the Crystallography Open Database [1].

No Wikipedia page about this compound was found.

The CIF is [`Ba2ZrO4.cif`](Ba2ZrO4.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="BaO–ZrO2–BaO2 section of the computed Ba–Zr–O phase diagram">
</picture>

The figure shows the part of the Ba–Zr–O triangle between BaO, ZrO₂ and the peroxide
BaO₂, where all the zirconates lie. Along the BaO–ZrO₂ edge PBE has three ternary phases
on the hull, and they are the first members of the Ruddlesden–Popper series: Ba₂ZrO₄
(n = 1), Ba₃Zr₂O₇ (n = 2) and the perovskite BaZrO₃ (n = ∞). Ba₂ZrO₄ is the most BaO-rich
of the three. Towards the oxygen-rich side it has tie lines to Ba₂O₃ and BaO₂.

| table | Ba₂ZrO₄ | depth below competitors | competing assemblage |
|---|---|---|---|
| PBE (`energy_runs_pbe`, the reference) | on the hull | 9.7 meV/atom | ½ BaO + ½ Ba₃Zr₂O₇ |
| PBE-MP (`energy_runs_pbe_mp`, used for reactions) | on the hull | 9.7 meV/atom | ½ BaO + ½ Ba₃Zr₂O₇ |
| SCAN | on the hull | 9.0 meV/atom | BaO + Ba₃Zr₂O₇ |
| tuga-sp (machine-learned estimate) | −2 meV/atom | | |

The two PBE tables agree, and SCAN agrees to within 0.7 meV/atom. The tables differ in
one neighbour: the PBE-MP table also holds the n = 3 member Ba₄Zr₃O₁₀ (I4/mmm,
`agm005584355`) on its hull, and the reference PBE table has no entry for that
composition. Ba₄Zr₃O₁₀ does not enter the competing assemblage of Ba₂ZrO₄ in either table.

The other Ba–Zr–O compositions in the PBE table lie above the hull. Ba₄ZrO₆ is 50.4
meV/atom above, Ba₆ZrO₈ 40.3, Ba₂Zr₇O₁₆ 25.3 and Ba₂Zr₃O₈ 49.7. Every phase richer in
oxygen than the zirconates (BaZrO₄, Ba₃ZrO₆, Ba₂Zr₂O₇) is more than 200 meV/atom above.

## 3. Structure

<img src="structure.png" width="760" alt="Ba2ZrO4: ZrO6 octahedra (cyan) sharing corners in single sheets, separated by double layers of Ba (green) and O (red); view along a and an oblique view">

*Two by two by one cells, along a (left) and obliquely (right). Cyan: ZrO₆ octahedra;
green: Ba; red: O.*

| site | Wyckoff | x, y, z | coordination (PBE) |
|---|---|---|---|
| Zr | 2a | 0, 0, 0 | 6 O: 4 × 2.110 Å (in the sheet), 2 × 2.130 Å (apical) |
| Ba | 4e | ½, ½, 0.1474 | 9 O: 1 × 2.632 Å, 4 × 2.900 Å, 4 × 2.987 Å |
| O1 (apical) | 4e | ½, ½, 0.3423 | 1 Zr at 2.130 Å, 5 Ba |
| O2 (equatorial) | 4c | ½, 0, 0 | 2 Zr at 2.110 Å, 4 Ba |

Each zirconium sits in an almost regular octahedron. The four equatorial oxygens are
shared with neighbouring octahedra, making a square sheet ZrO₂ of the perovskite kind.
The two apical oxygens belong to one octahedron only. The octahedron is stretched by
1 % along c (2.130 against 2.110 Å). Barium sits above and below each sheet. Each Ba is
bonded to one apical oxygen of the next sheet across the gap at 2.632 Å and to eight
oxygens at 2.90–2.99 Å. Two Ba–O layers stacked like rock salt separate successive
perovskite sheets. Body centring shifts every second sheet by (½, ½, ½), so the
octahedra of one sheet sit over the gaps of the next.

**The family.** In `energy_runs_pbe` the prototype label `AB2C4_tI14_139_a_e_ce` covers
16,287 entries. Among the alkaline-earth oxides of this type (same label and space group),
the position on the hull depends on the size of the alkaline earth:

| compound | position in PBE (meV/atom) | |
|---|---|---|
| Ba₂ZrO₄ | 9.7 below competitors | on the hull |
| Ba₂HfO₄ | 10.0 below | on the hull |
| Ba₂SnO₄ | 69.3 below | on the hull |
| Ba₂PbO₄ | 22.5 below | on the hull |
| Sr₂TiO₄ | 4.8 above | |
| Sr₂HfO₄ | 18.1 above | |
| Sr₂ZrO₄ | 28.2 above | |
| Ba₂CeO₄ | 28.9 above | |
| Ba₂TiO₄ | 48.3 above | another Ba₂TiO₄ structure is lower |
| Ba₂ThO₄ | 74.6 above | |
| Ca₂ZrO₄ | 148.7 above | |

With Zr⁴⁺ on the B site, barium gives a compound on the hull, strontium one 28 meV/atom
above it, and calcium one far above it. Hafnium behaves like zirconium. That the large
Ba²⁺ suits the nine-coordinate site of this structure is general chemical knowledge, not
something computed here. Ba₂ZrO₄ is the only Ba₂ZrO₄ structure in the PBE table, so the
database has no polymorph to compare it with.

## 4. Computed properties

All from PBE unless stated. Ba₂ZrO₄ is a closed-shell, non-magnetic insulator (total
moment 0), so PBE is used without an f-free analogue.

**Electronic structure.**

| quantity | value | trust |
|---|---|---|
| PBE gap | 3.08 eV indirect, 3.21 eV direct | PBE underestimates oxide gaps, often by 30–50 % |
| PBEsol gap | 3.04 eV | the same failure |
| SCAN gap | 3.61 eV indirect, 3.74 eV direct | closer, still below experiment as a rule |
| tuga-sp, PBE gap | 3.23 eV | machine-learned |
| tuga-sp, MBJ gap estimate | 3.61 eV | machine-learned, mean error 0.17 eV; there is no MBJ calculation for this id |

No measured gap was found. In the same table cubic BaZrO₃ has a PBE gap of 3.23 eV, so
the n = 1 member has a gap 0.15 eV smaller than the perovskite at this level of theory.
The real gap is probably above 4 eV, but that is an expectation from how PBE behaves for
d⁰ oxides, not a retrieved number.

**Dielectric response** (PBE density-functional perturbation theory).

| quantity | value |
|---|---|
| ε∞ | 4.43 (in plane), 4.57 (along c); average 4.47 |
| refractive index n = √ε∞ | 2.12 |
| Born effective charges (trace/3) | Ba +2.69 (2.53–3.01), Zr +5.67 (5.19–5.91), O −2.76 (−4.69 to −1.77) |
| piezoelectric tensor | zero (centrosymmetric) |

ε∞ is the electronic part only, not the static dielectric constant. The Zr charge of
+5.67 is well above the formal +4. The largest oxygen component, −4.69, is the response
along the Zr–O bonds. Born charges this anomalous are the usual sign of the covalent Zr 4d –
O 2p mixing that d⁰ perovskites have; that reading is general knowledge.

**Charge transport** (PBE band structure, constant relaxation time).

| quantity | electrons | holes |
|---|---|---|
| density-of-states mass | 1.11 mₑ | 7.16 mₑ |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 0.60 mₑ | 2.02 mₑ |
| Seebeck at 10¹⁹ cm⁻³, 300 K | −301 µV/K | +504 µV/K |
| Seebeck at 10²⁰ cm⁻³, 300 K | −109 µV/K | +309 µV/K |

The branch-point energy is 1.15 eV above the valence-band maximum, about a third of the
way up the 3.07 eV gap. Electrons are light and holes heavy. The usual reading, from
general knowledge rather than computed here, is a Zr 4d conduction band and an O 2p
valence band. The large Seebeck coefficients
are what any wide-gap insulator gives on paper at these carrier concentrations. They do
not make it a thermoelectric, and nobody has doped it to 10¹⁹ cm⁻³.

**Mechanical.**

| | bulk modulus | shear modulus | Young's modulus | Poisson ratio |
|---|---|---|---|---|
| tuga-sp (machine-learned) | 108.6 GPa | 54.7 GPa | 148.0 GPa | |
| EquFlashV2 elastic tensor (MLIP) | 105.7 GPa | 55.9 GPa | 142.6 GPa | 0.275 |

The relaxed-ion elastic constants (EquFlashV2) are C₁₁ = 208.3, C₃₃ = 180.8, C₁₂ = 50.8,
C₁₃ = 63.2, C₄₄ = 44.8 and C₆₆ = 56.1 GPa. The crystal is about 13 % softer along c than
in the plane, which fits a structure whose stiff Zr–O sheets lie in the plane. Both
estimates are machine-learned and agree to within 4 %. No measured elastic constants were
found.

**Lattice dynamics.** The group's DFPT calculations (Quantum ESPRESSO, PBEsol) do not
include this compound: phonons not computed there. The EquFlashV2 harmonic phonons in
Alexandria (a machine-learned potential trained on PBE) find the structure dynamically
stable. The highest frequency is 756 cm⁻¹ and the second-moment Debye temperature
540 K. The softest branch reaches 18.9 cm⁻¹ at the zone-boundary point (½, ½, 0), which
is low. That is the wave vector at which neighbouring octahedra rotate in opposite
senses. A first-principles study found that rotation instability, followed by a polar
one, once Ba₂ZrO₄ is stretched in the plane [6]. Expanding the cell isotropically does
the same: in the quasi-harmonic set the lowest frequency at the commensurate points falls
from 18.9 cm⁻¹ at the relaxed volume to −12.6 cm⁻¹ at +2 % and −25.4 cm⁻¹ at +4 %, so
no thermal expansion could be computed. A small mesh artefact (−15 cm⁻¹, on a
fraction 8 × 10⁻⁵ of the mesh) is numerical noise, not an instability.

**Not computed:** DFPT phonons and electron–phonon coupling (an insulator; no entry),
the static dielectric constant, defects and hydration energies.

## 5. Is it stable?

| | value |
|---|---|
| depth below competitors, `energy_runs_pbe` | 9.7 meV/atom |
| depth below competitors, `energy_runs_pbe_mp` | 9.7 meV/atom |
| depth below competitors, SCAN | 9.0 meV/atom |
| competing assemblage | ½ BaO + ½ Ba₃Zr₂O₇ |
| calorimetric scatter of the class (oxides) | median bias +5, mean absolute deviation 65 meV/atom, 90th percentile 168 (82 compounds) |
| margin resolved? | **no** — 9.7 is less than 65 |
| measured depth below BaO + BaZrO₃ | 154 ± 14 meV/atom [7], against 24.3 computed |
| assessed depth below ½ BaO + ½ Ba₃Zr₂O₇ | 43 meV/atom, nearly independent of T [9], against 9.7 computed |

All three tables agree that Ba₂ZrO₄ is on the hull, within 10 meV/atom of the BaO +
Ba₃Zr₂O₇ mixture; the errors of computed oxide formation energies are several times that.

**Measured against computed.** Dash and co-workers measured the Ba vapour pressure over
Ba₂ZrO₄ + Ba₃Zr₂O₇ + oxygen-saturated zirconium at 1203–1319 K by Knudsen effusion and
obtained ΔfG = −2457.1 + 0.4719 T kJ/mol, and from it ΔfH(298 K) = −2440.0 ± 2.5
(second law) or −2421.3 ± 1.0 kJ/mol (third law), with −2430.7 ± 9.4 recommended [7].
Against that value PBE-MP underbinds Ba₂ZrO₄ by 176 meV/atom (162–190 over the two
evaluations). For the neighbours it underbinds BaO by 23 and BaZrO₃ by 56 meV/atom and
overbinds ZrO₂ by 5. The errors do not cancel:

| reaction | computed (PBE-MP) | measured [7] | difference |
|---|---|---|---|
| 2 BaO + ZrO₂ → Ba₂ZrO₄ | −182.4 meV/atom | −347 ± 14 | 164 |
| BaO + BaZrO₃ → Ba₂ZrO₄ | −24.3 meV/atom | −154 ± 14 | 129 |

The gap is twice the mean scatter of the oxide class and beyond its 90th percentile.
Three things weaken the measured side. It is not calorimetric: it rests on the same
group's Gibbs energy of Ba₃Zr₂O₇ and on a heat capacity and entropy of Ba₂ZrO₄ estimated
from the oxides. Its two evaluations differ by 19 kJ/mol (28 meV/atom). And two
estimates printed beside it, −2384.4 and −2351.0 kJ/mol, give 85 and 36 meV/atom below
BaO + BaZrO₃, the second close to PBE [7]. The thermodynamic assessment of the BaO–ZrO₂
system [9] was fitted to these enthalpies and gives Ba₂ZrO₄ −2406.7 kJ/mol (118 meV/atom
below BaO + BaZrO₃). So the computed margin against BaO + BaZrO₃ is probably too
shallow, by anything from about 10 to 140 meV/atom depending on which number is
trusted; a direct calorimetric measurement would decide.

**At temperature.** With harmonic phonons for every phase (`hull_at_T`), the margin
against BaO + Ba₃Zr₂O₇ is −6.4 meV/atom at 300 K (stable). It becomes +1.7 at 1000 K,
+6.3 at 1400 K and +9.7 at 1700 K, i.e. above the competitors. The phonon scatter for
this class is 6–15 meV/atom over that range, and the vibrations of Ba₃Zr₂O₇ are only
estimated (Neumann–Kopp from its subsystem), so this sign change is not resolved. It
disagrees with every sample: Ba₂ZrO₄ was made at 1473 K [2] and 1500 K [7], and is
reported in equilibrium with neighbouring phases at 1473–1873 K [4]. In the assessment
[9] the margin against ½ BaO + ½ Ba₃Zr₂O₇ is (−29.0 + 0.00075 T) kJ/mol, about
−43 meV/atom at any temperature up to melting, so the vibrational swing of +16 meV/atom
computed here would not close it. The error is in the 0 K margin, not in the phonons.

**Ba₃Zr₂O₇, the competitor, is disputed.** Shpanchenko and co-workers could not make it
at 1173–1873 K, and suggest that a pattern earlier assigned to it may be that of the
hydrate Ba₂ZrO₄·0.6H₂O [2]. Dash's group made it (1300 K, 400 h, dry air, as quoted in
[9]) and used it in the measurement above [7]. The assessment computes that it
decomposes to Ba₂ZrO₄ + BaZrO₃ above 1650 K, a calculated temperature not observed [9].
Without it, the competitor is BaO + BaZrO₃ and the computed margin 24.3 meV/atom.

**The firing window.** In oxygen, the target is within 25 meV/atom of the best assemblage
for μ_O up to −0.48 eV; above that, phases of the peroxide side of the diagram win. In
air that limit corresponds to about 700 K, so on cooling in air below roughly 700 K the
0 K thermodynamics favours oxygen uptake. There is no lower limit in oxygen within the
scanned range. In barium the window is open at both ends within 25 meV/atom. In
zirconium it closes on the zirconium-rich side at μ_Zr = −0.23 eV.

## 6. How to make it

**Routes from the hull** (no byproduct, ranked by R6: fewest reagents, then least driving
force; 62 routes found):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | ½ BaO + ½ Ba₃Zr₂O₇ | −9.7 | the competing assemblage read backwards; Ba₃Zr₂O₇ is not a bottle |
| 2 | ⅔ BaO + ⅓ Ba₄Zr₃O₁₀ | −14.3 | Ba₄Zr₃O₁₀ only in the PBE-MP table |
| 3 | BaO + BaZrO₃ | −24.3 | BaZrO₃ is a catalogue ceramic |
| 4 | 2 BaO + ZrO₂ | −182.4 | first route of manufactured reagents only |

**The route in practice.** BaO picks up CO₂ and water in air (general knowledge; the
contact table below gives the same answer for Ba₂ZrO₄ itself). The practical form of route 4 is therefore
2 BaCO₃ + ZrO₂, with CO₂ leaving. After the CO₂ has gone the charge has the composition of
route 4, so that is where its energy is read (R18).

- **Path.** At 1473 K, with the formation energies on the measured scale, the first
  product of BaCO₃ + ZrO₂ is not decided by energy. BaZrO₃ (−363.7 meV per atom of
  product), Ba₄Zr₃O₁₀ (−360.7) and Ba₃Zr₂O₇ (−357.7) lie within 6 meV/atom of each
  other, ahead of Ba₂ZrO₄ (−303.8). So the perovskite and the n = 2, 3 members are the
  intermediates to expect. Ba₂ZrO₄ forms afterwards, from them and the remaining BaO,
  with a computed driving force of only 10–25 meV/atom (routes 1–3); the measured
  enthalpy [7] makes the last step much larger (section 5). BaCO₃ + ZrO₂ charges
  calcined below 1473 K in the Ba–Zr–Ti system show exactly this mixture, BaCO₃, ZrO₂,
  BaZrO₃ and Ba₂ZrO₄, before turning into a single phase [5].
- **As published.** Shpanchenko and co-workers annealed BaCO₃ + ZrO₂ at 1473 K for
  6–24 h in air [2]. Dash and co-workers fired the 2:1 mixture at 1500 K for 800 h in dry
  air in an alumina boat, with repeated intermediate grinding [7]. Both match the route
  proposed here in reagents, ratio and temperature; the second shows how slow the last
  step can be.
- **Window, bottom.** The Tammann temperature of BaCO₃ (T_m/2) is 817 K, below which
  nothing moves. That of ZrO₂ is 1477 K, the temperature a reaction needs if zirconia
  itself has to diffuse. Laboratories fire charges of these melting points at about
  1550 ± 223 K.
- **Window, top.** BaCO₃ releases CO₂ at 1 bar only at 1830 K (measured thermochemistry;
  the curated value is 1633 K). Under flowing gas and against ZrO₂ it goes much earlier.
  Ba₂ZrO₄ itself melts incongruently, to liquid + BaZrO₃, at about 2673 K, and with
  excess BaO a liquid appears at the eutectic, 1608 K (measured values as tabulated in
  the assessment [9], which computes 2621 and 1612 K). So a charge with excess barium
  must stay below 1608 K; the published firings at 1473–1500 K do.
- **Composition.** Weigh out 2 BaCO₃ : 1 ZrO₂. Intermediate grinding and repeated
  firings are what the published preparation used [7].
- **Container.** Platinum, MgO and Y₂O₃ are inert to Ba₂ZrO₄ (tie lines). Alumina reacts
  (−84 meV/atom, to BaAl₂O₄ + ZrO₂), and so does silica (−144, to BaSiO₃ + ZrO₂).
  Zirconia also reacts (−94, to BaZrO₃), so a zirconia crucible drags the composition
  towards the perovskite. Use platinum or MgO. The 800 h preparation in an alumina
  boat [7] does not report whether the boat was attacked, so it neither confirms nor
  contradicts the computed reaction.
- **Atmosphere.** Dry, CO₂-free air or oxygen. CO₂ reacts strongly (−194 meV/atom, to
  BaCO₃ and a zirconium carbonate in the closed solve). Water reacts (−41, to BaZrO₃ and a
  barium hydroxide hydrate). Cool in dry gas and store in a desiccator or glove box.
  What water actually does was measured [2], and the product is not the computed one:
  in room air Ba₂ZrO₄ turns in about two hours into the layered hydrate
  Ba₂ZrO₄·2.15H₂O (a = 4.1936 Å, c = 17.365 Å, c varying up to 17.429 Å with the water
  content), with water between neighbouring Ba–O layers and the ZrO₆ sheets intact. On
  heating it loses water in steps, through Ba₂ZrO₄·1.7H₂O (115–220 °C; a = 4.1670 Å,
  c = 8.536 Å, P4/m) and Ba₂ZrO₄·0.6H₂O (265 °C; a = 4.1909 Å, c = 21.811 Å), and is
  Ba₂ZrO₄ again at about 450 °C. The database holds none of these hydrates, so the
  contact table could only predict decomposition; the sign was right, the product
  wrong. A first-principles paper also describes its tendency to take up water and
  CO₂ [6].
- **Flux.** NaCl and KCl are inert to it (tie lines); BaCl₂ is not (−18 meV/atom, to
  Ba₃Zr₂O₇ + Ba₄Cl₆O).

**Metathesis, tested.**

| charge | outcome | ΔE (meV/atom) |
|---|---|---|
| 2 BaCl₂ + Na₄ZrO₄ | **Ba₂ZrO₄ + 4 NaCl** | −107.7 |
| 2 BaCl₂ + Li₄ZrO₄ | fails: 2 BaCl₂ + ½ Li₂O + ½ Li₆Zr₂O₇ | −21.7 |
| 2 BaF₂ + Li₄ZrO₄ | fails: 2 BaF₂ + ½ Li₂O + ½ Li₆Zr₂O₇ | −21.7 |
| BaCl₂ + BaO + Li₂ZrO₃ | fails: BaZrO₃ + Ba₄Cl₆O + Li oxides | −49.1 |

The sodium version works on paper. NaCl has a tie line with Ba₂ZrO₄, so it can be washed
out, although a water wash is exactly what Ba₂ZrO₄ does not survive. A non-aqueous wash
would be needed. Na₄ZrO₄ has no record of manufacture in the EU registry (weak
evidence), so it would have to be made first. With lithium the exchange runs the wrong
way: Li₆Zr₂O₇ and Li₂O are more stable than Ba₂ZrO₄ beside LiCl or BaF₂, and LiCl
attacks Ba₂ZrO₄ (−72 meV/atom). No reservoir route is needed: closed routes exist.

**Powder lines** (Cu Kα, from the PBE cell; the measured c, at 773 K, is 0.6 % longer, so
lines with large l move to slightly lower angle):

| 2θ | hkl | I |
|---|---|---|
| 26.40° | 004 | 5 |
| 29.00° | 103 | 100 |
| 29.94° | 110 | 63 |
| 40.07° | 006 | 14 |
| 40.34° | 114 | 15 |
| 42.86° | 200 | 32 |
| 50.82° | 116 | 18 |
| 52.58° | 213 | 39 |
| 60.11° | 206 | 16 |
| 62.22° | 220 | 10 |

The in-plane a of Ba₂ZrO₄ equals the cubic cell edge of BaZrO₃ (PBE 4.220 against
4.227 Å). The strongest BaZrO₃ line therefore falls on the 110 line of Ba₂ZrO₄ (computed
29.87° against 29.94°), and its 200 line on the 200 line. Unreacted perovskite shows up
as a 110 line too strong for the 103 line, not as a line of its own. What each impurity
means: BaZrO₃ or Ba₃Zr₂O₇, a charge short of barium or not fired long enough; BaCO₃,
CO₂ not driven off or taken up again on cooling; the hydrate Ba₂ZrO₄·nH₂O, whose
long c (about 17.4 Å) puts its first lines well below 2θ = 26°, moisture. A room-
temperature pattern of a sample exposed to air for an hour or more is that of the
hydrate, not of Ba₂ZrO₄ [2].

**Hazards.** Soluble barium compounds are toxic, and Ba₂ZrO₄ reacts with water towards
barium hydroxide (contact table). Handle as a toxic, moisture-sensitive powder. BaCO₃ is
harmful if swallowed. These hazard statements are general knowledge.

## 7. What it is good for

No present use was found in what was read. What the sources do show:

- Ba₂ZrO₄ has served as the parent of a fluorinated K₂NiF₄-type phase. At 250 °C it
  reacts with NH₄F, CuF₂ or ZnF₂ to give Ba₂ZrO₃F₂·xH₂O (x ≈ 0.5), with the extra anions
  between the rock-salt layers and c expanded to 16.38 Å [3].
- It turns up as an intermediate when barium zirconate titanate ceramics are made from
  BaCO₃, ZrO₂ and TiO₂, and disappears after firing at 1573 K [5]. Knowing its lines
  (section 6) is how it is recognised there.
- A first-principles study proposed that its uptake of water and CO₂ deserves study for
  carbon capture [6]. That is a motivation stated in a computational paper, not a
  demonstrated use.
- Its thermodynamics was measured because barium and zirconium, both fission products,
  combine into mixed oxides in oxide nuclear fuel [7]. That makes it a compound to know
  rather than one to use.
- It hydrates reversibly and topotactically [2]: water enters between the Ba–O layers
  and leaves again below 450 °C without breaking the Zr–O sheets. No application of
  this was proposed in what was read.

## 8. How this could be wrong

- **The computed margin is probably far too shallow.** PBE-MP underbinds Ba₂ZrO₄ by
  176 meV/atom against the one measured enthalpy [7], several times its error for BaO,
  BaZrO₃ and ZrO₂. The measurement is indirect (Ba vapour pressure, chained to the Gibbs
  energy of Ba₃Zr₂O₇ and to estimated heat capacities), and published estimates lie
  between it and PBE. The computed 9.7 and 24.3 meV/atom should not be used as the
  stability of this compound; the samples [2, 7] and the phase relations [4, 9] are what
  establish it.
- **The computed margin at temperature has the wrong sign.** `hull_at_T` puts Ba₂ZrO₄
  above BaO + Ba₃Zr₂O₇ from about 1000 K, yet it was made at 1473–1500 K [2, 7] and is
  observed up to 1873 K [4]. The assessment [9] keeps it about 43 meV/atom deep at all
  temperatures. The likeliest reason is the 0 K margin above, not the phonons, although
  the vibrations of Ba₃Zr₂O₇ are estimated and the harmonic phonons miss the soft
  rotation mode at (½, ½, 0).
- **Ba₃Zr₂O₇ and Ba₄Zr₃O₁₀ may be the wrong competitors.** One group could not make
  Ba₃Zr₂O₇ at 1173–1873 K [2]; another made it and measured over it [7]; the assessment
  has it decomposing above 1650 K, a calculated temperature [9]. Ba₄Zr₃O₁₀ was not met in
  any source read. Without them, Ba₂ZrO₄ competes with BaO + BaZrO₃.
- **The cell is compared at two temperatures.** The measured cell was collected at
  773 K to keep the sample dry [2]; the computed one is static. Thermal expansion would
  account for some of the short c and makes the long a worse, but it could not be
  computed (the rotation mode goes imaginary on expansion). A dry room-temperature cell
  is not in what was read.
- **Machine-learned numbers.** Moduli and phonons come from machine-learned potentials.
  The two elastic estimates agree, but no measured value checks them.
- **Gaps** are PBE and SCAN. Neither is a measured gap.
- **Favourable is not fast.** Every reaction energy here is 0 K thermodynamics. The last
  step, BaO + BaZrO₃ → Ba₂ZrO₄, releases 24 meV/atom in PBE (154 measured [7]), and one
  published preparation still took 800 h at 1500 K [7].

## 9. Literature

**Queries** (OpenAlex unless noted; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| `Ba2ZrO4` | 19 | [2], [3], [4], [5], [6], [7]–[12] |
| `Ba2ZrO4 synthesis structure` | 10 | [3] |
| `Ba2ZrO4 and its crystalline hydrates Shpanchenko Antipov Kovba` | 2 | none |
| `BaO-ZrO2 phase diagram Ruddlesden-Popper Ba3Zr2O7` | 0 | |
| `barium orthozirconate K2NiF4 type` | 0 | |
| `BaCO3 ZrO2 solid state reaction kinetics BaZrO3 Ba2ZrO4 intermediate` | 1 | none |
| `Ba2ZrO4 hydration water uptake layered zirconate` | 2 | none |
| `Ba2ZrO4 CO2 absorption carbonation high temperature` | 0 | |
| `Sr2ZrO4 Ba2HfO4 Ruddlesden-Popper zirconate hafnate stability` | 0 | |
| `Ba2ZrO4 Raman optical phonons A2ZrO4` | 1 | [11] |
| `Thermodynamic investigation of ZrO2-BaO system Gong Chen Jin` (OpenAlex, Crossref) | 20 | [9], [12] |

Wikipedia was searched for Ba2ZrO4, barium zirconate, barium orthozirconate and dibarium
zirconate. No page about this compound exists.

**Result.** Ba₂ZrO₄ is known: its structure was refined in 1993 [1, 2], its Gibbs
energy of formation was measured at least twice [7, 10], and the BaO–ZrO₂ system has
been assessed thermodynamically [9, 12]. The structure and hydrate paper [2], the
vapour-pressure measurement [7] and the assessment [9] were read in full; the other
thermodynamic papers [8, 10, 12] only as metadata.

**References.**

1. R. V. Shpanchenko, E. V. Antipov, L. M. Kovba, "Ba2ZrO4 and its crystalline hydrates",
   *Zh. Neorg. Khim.* **38**, 599–605 (1993); Crystallography Open Database entry 1534861,
   https://www.crystallography.net/cod/1534861.html. *Read: the COD record (cell, space
   group); the journal paper itself not read. Same cell as [2].*
2. R. V. Shpanchenko, E. V. Antipov, L. M. Kovba, "Ba2ZrO4 and its Hydrates", *Mater.
   Sci. Forum* **133–136**, 639–644 (1993), https://doi.org/10.4028/www.scientific.net/msf.133-136.639.
   *Read: full text.*
3. P. R. Slater, R. K. B. Gover, synthesis and structure of the oxide fluoride
   Ba2ZrO3F2·xH2O (x ≈ 0.5), *J. Mater. Chem.* **11**, 2035 (2001),
   https://doi.org/10.1039/b103891p. *Read: abstract.*
4. K. Mwamba, P.-H. Duvigneaud, "Phase Relationships in the Pseudoternary BaO-ZrO2-MoO3
   System", *Key Eng. Mater.* **206–213**, 791 (2001),
   https://doi.org/10.4028/www.scientific.net/kem.206-213.791. *Read: abstract.*
5. T. Bongkarn, N. Phungjitt, N. Vittayakorn, "Effect of Calcination Temperatures on
   Microstructure and Phase Formation of Ba(Zr0.25Ti0.75)O3 Powders", *Adv. Mater. Res.*
   **55–57**, 205 (2008), https://doi.org/10.4028/www.scientific.net/amr.55-57.205.
   *Read: abstract.*
6. L. Louis, S. M. Nakhmanson, "Structural, vibrational, and dielectric properties of
   Ruddlesden-Popper Ba2ZrO4 from first principles", *Phys. Rev. B* **91**, 134103 (2015),
   https://doi.org/10.1103/physrevb.91.134103. *Read: abstract (a computational paper).*
7. S. Dash, Z. Singh, R. Prasad et al., "The determination of the standard molar Gibbs
   free energy of formation of Ba2ZrO4(s)", *J. Chem. Thermodyn.* **26**, 745–750 (1994), https://doi.org/10.1006/jcht.1994.1088.
   *Read: full text.*
8. T. Matsui, "Thermodynamic properties of ternary barium oxides", *Thermochim. Acta*
   (1995), https://doi.org/10.1016/0040-6031(94)02019-k. *Read: metadata only.*
9. W. Gong, T. Chen, Z. Jin, "Thermodynamic investigation of ZrO2-BaO system", *Trans.
   Nonferrous Met. Soc. China* **17**, 232–237 (2007),
   https://doi.org/10.1016/s1003-6326(07)60077-6. *Read: full text. Measured invariant
   temperatures quoted from its table, which cites the original measurements.*
10. G. Róg, M. M. Bućko, A. Kozłowska-Róg, "Determination of the standard Gibbs free
    energies of formation of barium zirconates in the temperature range (1073 to 1273) K",
    *J. Chem. Thermodyn.* (2007), https://doi.org/10.1016/j.jct.2007.06.001.
    *Read: metadata only.*
11. N. Saini, R. Jindal, A. Tripathi et al., "Study of Optical Phonons of Monolayered
    Ruddlesden-Popper Compounds A2ZrO4 (A = Sr, Ba)", *J. Inorg. Organomet. Polym. Mater.*
    (2023), https://doi.org/10.1007/s10904-023-02892-6. *Read: metadata only.*
12. Q. Feng, M. Lv, C. Liu, "Phase relations at 1573 K and 1673 K and thermodynamic
    assessment of ZrO2-SrO-BaO system", *Calphad* (2024),
    https://doi.org/10.1016/j.calphad.2024.102754. *Read: metadata only.*

A paper by G. Pfaff on barium zirconates made by decomposing peroxide precursors,
*Mater. Lett.* (1995), https://doi.org/10.1016/0167-577x(95)00122-0, was also found
(metadata only). Its title points to a low-temperature route, which was not checked.

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`, the dielectric and
  transport tables, and the EquFlashV2 elastic and phonon tables. Reaction energies,
  routes, contact, firing window and margins at temperature come from the hull and
  reaction table built on `energy_runs_pbe_mp` (the `reactions` tools of the group's
  `reaction_graph` repository). Measured cell from [2] (also in the
  Crystallography Open Database); measured formation enthalpies of BaO, ZrO₂ and BaZrO₃
  from the group's measured-thermochemistry tables (`measured_thermo`, `calorimetry`),
  that of Ba₂ZrO₄ from [7]. The quasi-harmonic set (`thermal_expansion_pbe_equflashv2`)
  was queried for the expansion and has no fit for this entry.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gaps.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
