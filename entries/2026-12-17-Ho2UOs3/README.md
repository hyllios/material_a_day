# Ho₂UOs₃ — a computed ordered Laves phase with uranium on the small-atom site

*A Material a Day · entry 51 · 17 December 2026 · status: **predicted, no report found***

> **In one paragraph.** Ho₂UOs₃ is a rhombohedral superstructure of the cubic Laves phase
> (Mg₂Ni₃Si type, R‑3m). Holmium fills the large-atom sites. The small-atom network is
> ordered three to one: osmium forms kagome nets and uranium links them. The unusual
> feature is uranium's place. In UOs₂, the known binary Laves phase [1, 5], uranium is the
> large atom; here it takes the site that titanium, gallium or silicon take in the known
> members of this structure type [2–4]. In the PBE table the compound sits on the convex
> hull, 65 meV/atom below HoOs₂ + Ho₅Os₂ + U₂Os, and the Materials-Project-settings table
> agrees (73 meV/atom). We found no report of it, and no report of any rare-earth–uranium–
> osmium compound. Arc-melting the elements and then annealing is how the related
> compounds are made, and is the route to try. The main caveat comes from the U–Os edge of
> the same diagram. PBE puts UOs₂, which is made by arc-melting and survives an 11-day
> anneal at 1073 K [1, 5], 79–93 meV/atom above the hull. That error is as large as the
> margin quoted here. The measured U–Os system also differs from the computed one in other
> ways. U₂Os, one of the competitors, is known, but it is monoclinic [5], not the
> orthorhombic cell on the PBE hull. U₃Os is known as well [5], and the PBE table holds no
> structure for it that reaches the hull. The study of the U–Os compounds that we read
> does not report UOs₃, the other computed competitor [5].

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured |
|---|---|---|
| Formula | Ho₂UOs₃ | none found |
| Alexandria id | `agm032233857` | |
| Space group | R‑3m (no. 166), Z = 3 (hexagonal setting) | |
| Cell | a = 5.744 Å, c = 12.385 Å (c/a = 2.156) | |
| Volume per formula unit | 117.95 Å³ | |
| Density | 16.03 g cm⁻³ | |
| Structure type | Mg₂Ni₃Si type (`AB2C3_hR18_166_a_c_d`), an ordered superstructure of MgCu₂ (C15) | |
| Formation energy | −301 meV/atom (PBE), −357 (MP settings) | |

The rhombohedral cell keeps the topology of the cubic Laves phase but is strongly
compressed along the threefold axis. An undistorted C15 cell in this setting would have
c/a = √6 = 2.449; the PBE cell has 2.156, 12 % less. A measured cell for comparison
does not exist. Two known members of the type are distorted in the same direction, but
by different amounts. Powder data for Ho₂TiAl₃ give a = 564.86, c = 1347.5 pm, so c/a =
2.386 [2]. Single-crystal data for Y₂Rh₃Ga give a = 557.1, c = 1183.1 pm, so c/a =
2.124 [3]. The CIF is [`Ho2UOs3.cif`](Ho2UOs3.cif); all numbers are in
[`structure.json`](structure.json).

**Calibration on the known neighbour.** For UOs₂ (MgCu₂ type) the PBE cell edge is
7.539 Å. The measured edge is 7.514 Å for an as-cast sample at room temperature [5],
7.5125(5) Å in an earlier powder study (as quoted in [1]) and 7.4979(2) Å at 100 K
(single crystal [1]). PBE is 0.33–0.35 % long at room temperature, the usual size of a
PBE error. The geometry of U–Os bonding is therefore not where PBE fails here
(section 5). The magnetic state is another matter. Measured UOs₂ is an itinerant
antiferromagnet with TN = 41.2 K; the magnetic entropy under the specific-heat peak is
only 0.11 R ln 2, and the electronic specific-heat coefficient is 17.0 mJ mol⁻¹ K⁻²
per uranium, with a Debye temperature of 181 K [5]. The PBE table stores UOs₂ as a
ferromagnet with 3.31 μB per primitive cell (two U). PBE does not reproduce the measured
magnetic order of the binary, a weak antiferromagnet.

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Ho–U–Os convex hull (PBE table)">
</picture>

| phase on the PBE hull | formation energy (meV/atom) | structure |
|---|---|---|
| HoOs₂ | −264 | MgZn₂ (C14) |
| Ho₃Os | −215 | P6₃/m (hP8) |
| **Ho₂UOs₃** | **−301** | Mg₂Ni₃Si (R‑3m) |
| UOs₃ | −194 | Cu₃Au (Pm‑3m) |
| U₂Os | −189 | oC12 (Cmcm) |

- **It is the only ternary phase on the computed Ho–U–Os hull.** Its tie lines run to
  Ho₃Os, HoOs₂, UOs₃ and U₂Os. Without it, the composition would be 1.06 HoOs₂ + 0.19
  Ho₅Os₂ + 0.5 U₂Os, which lies 65 meV/atom higher. Ho₅Os₂ is 38 meV/atom above the PBE
  hull itself; it enters only as part of that competing mixture.
- **The nearest other ternaries are well above it.** Ho₂UOs₂ (Immm) is 8 meV/atom above
  the hull. The HoUOs, HoUOs₂ and HoUOs₄ orderings are 105–383 meV/atom above.
- **UOs₂ is not on the computed hull.** Its C15 form is 93 meV/atom above U₂Os + UOs₃ and
  its C14 form 65 meV/atom above (PBE). Yet C15 UOs₂ is the compound that experiment
  makes [1, 5]. A polymorph with the MgZn₂ structure has also been reported (Nishioka et al.
  1994, as quoted in [1]). This is the main limit on everything in section 5.
- **The U–Os edge, measured and computed.** Arc-melting and annealing gave four binary
  phases [5]:

  | phase | measured [5] | PBE table |
  |---|---|---|
  | U₃Os | tetragonal, a = 9.142, c = 5.778 Å, about 30–32 atoms per cell (space group not determined) | best cell triclinic, 8 atoms, 20 meV/atom above the hull; no tetragonal cell near it |
  | U₂Os | monoclinic (lattice parameters of the older literature not confirmed) | on the hull as orthorhombic oC12 (Cmcm); the lowest monoclinic cell is 46 meV/atom above |
  | U₅Os₄ | peritectic phase, not obtained single-phase | not in the table |
  | UOs₂ | MgCu₂ type, a = 7.514 Å | 93 meV/atom above the hull (65 for the MgZn₂ form) |
  | UOs₃ | not among the phases studied | on the hull (Cu₃Au type) |

  The study covers the U-rich side and UOs₂ and says nothing about compositions richer in
  osmium. It therefore neither confirms nor rules out UOs₃. It does show that the
  computed U–Os edge is incomplete. Two known phases have no structure in the table that
  reaches the hull, and the hull phase at U₂Os has the wrong crystal system. No measured
  cell of U₂Os or U₃Os is available to compare a computed one with.
- **Other structures at the same composition.** In the MP-settings table a hexagonal
  ordering (P6₃/mmc, 12 atoms) lies only 6.7 meV/atom above the R‑3m structure. It is not
  in the PBE table. Cubic and hexagonal stacking of this Laves network are therefore close
  in energy, as they are for HoOs₂, whose C15 form is 75 meV/atom above its C14 form in
  PBE.

## 3. Structure

![structure](structure.png)

*Left, a 2 × 2 × 1 block seen down c; right, the same block from the side. Ho orange,
U green, Os blue; only Os–Os (kagome) and U–Os contacts are drawn.*

| site | Wyckoff | x, y, z | coordination (to 3.75 Å) |
|---|---|---|---|
| Ho | 6c | 0, 0, 0.3760 | 16 (Frank–Kasper): 3 Os at 3.078 Å, 6 Os at 3.257, 3 U at 3.358, 1 Ho at 3.071, 3 Ho at 3.481 |
| U | 3a | 0, 0, 0 | 12 (icosahedron): 6 Os at 2.648 Å, 6 Ho at 3.358 |
| Os | 9d | ½, 0, ½ | 12 (icosahedron): 2 U at 2.648 Å, 4 Os at 2.872, 6 Ho at 3.078–3.257 |

- **The small-atom network is the Laves tetrahedral framework, ordered.** In MgCu₂ the
  small atoms form corner-sharing B₄ tetrahedra. In the Mg₂Ni₃Si type each tetrahedron
  holds three atoms of one kind and one of the other, so the majority atoms form 3.6.3.6
  kagome nets perpendicular to c and the minority atom joins the triangles of adjacent
  nets [2]. Here the kagome nets are Os₃ and the linking atom is U. Each U sits at the
  centre of a flattened Os₆ octahedron made from triangles of two neighbouring nets, and
  six Ho complete its icosahedron.
- **Uranium behaves as a small atom.** The U–Os distance (2.648 Å) is shorter than the
  Os–Os distance inside the kagome net (2.872 Å). It also equals the Os–Os contact in
  UOs₂ (2.6509 Å [1]), where U is the large atom with U–Os 3.1085 Å [1]. The cell's
  compression along c is the network contracting around this short U–Os bond.
- **The holmium atoms** fill the large cavities. They form a distorted diamond
  sublattice, as the rare-earth atoms do in RE₂TiAl₃ [2]. The distortion splits the four
  Ho–Ho contacts into one short contact along c (3.071 Å) and three longer ones (3.481 Å).
- **The family in the PBE table.** The prototype holds 5,370 entries in this space group,
  966 of them on the PBE hull. With U on the linking site and Os in the nets:

  | compound | depth below competitors (meV/atom, PBE) | note |
  |---|---|---|
  | Y₂UOs₃ | 81 | f-free analogue, on the hull |
  | Tb₂UOs₃ | 75 | on the hull |
  | **Ho₂UOs₃** | **65** | on the hull |
  | Th₂UOs₃ | 63 | on the hull |
  | Dy₂UOs₃ | 46 | on the hull |
  | Er₂UOs₃ | 37 | on the hull |
  | Pu₂UOs₃ | 16 | on the hull |
  | Nd₂UOs₃, Sm₂UOs₃, La₂UOs₃ | — | 23, 30 and 41 meV/atom above the hull |

  The heavy lanthanides do not follow a smooth trend: Tb 75, Dy 46, Ho 65, Er 37. Size
  alone would give a smooth series, so the scatter is most likely the PBE treatment of
  the 4f shell. Y₂UOs₃, with no f electrons on the large site, is the cleanest member. The
  same network also forms with the roles reversed. In U₂SiOs₃ (on the hull, 27 meV/atom
  deep) uranium is the large atom and Si links the Os nets, like U₂Ru₃Si and U₂Ru₃Ge,
  which are known in this structure type [2].

## 4. Computed properties

Ho₂UOs₃ is a metal. In the PBE table it carries a spin moment of 3.68 μB on each Ho and
almost none on U (0.03 μB), 7.35 μB per formula unit in total. The MP-settings table
treats the Ho 4f shell in the core and reports no moment. The electronic and lattice
numbers are therefore also quoted for **Y₂UOs₃** (`agm034904766`), the f-free analogue in
the same structure.

| property | Ho₂UOs₃ | Y₂UOs₃ (analogue) | source |
|---|---|---|---|
| PBE gap | 0 (metal) | 0 (metal) | PBE table |
| DOS at E_F (as stored, per formula unit) | 9.50 states/eV | 8.41 states/eV | PBE table |
| Magnetic moment | 7.35 μB per f.u. (Ho) | 0 | PBE table |
| Bulk modulus B | 164 GPa | 161 GPa | machine-learned (tuga-sp) |
| Shear modulus G | 37 GPa | 47 GPa | machine-learned (tuga-sp) |
| Young's modulus E | 173 GPa | 150 GPa | machine-learned (tuga-sp) |
| B, G, E (Voigt–Reuss–Hill) | 168, 62, 166 GPa; Poisson's ratio 0.34 | 165, 62, 166 GPa; 0.33 | elastic tensor from the EquFlashV2 potential |
| C₁₁, C₁₂, C₁₃, C₃₃, C₄₄ | 244, 110, 128, 311, 53 GPa | 242, 108, 124, 304, 52 GPa | same |
| Harmonic phonons | stable; highest 189 cm⁻¹; Θ_D 202 K | stable; highest 187 cm⁻¹; Θ_D 228 K | EquFlashV2 harmonic phonons |
| λ, ω_log, Tc | 0.86, 123 K, 7.3 K | 0.58, 137 K, 6.3 K | machine-learned screening estimate |

- **Mechanical.** The two methods agree on the bulk modulus to 3 % but disagree on the
  shear modulus by almost a factor of two for the Ho compound (37 against 62 GPa). The
  tuga-sp values are three separate models and are not internally consistent: a B of 164
  and a G of 37 GPa imply E ≈ 103 GPa, not the 173 GPa that model returns. The
  elastic-tensor values (B 168, G 62, E 166 GPa) come from one tensor and are consistent.
  The lattice is stiffer along c (C₃₃ = 311 GPa) than in the plane (C₁₁ = 244 GPa), along
  the direction of the short U–Os bonds.
- **Superconductivity.** The screening models give 6–7 K for both compounds. That is a
  screening estimate from models trained on non-magnetic DFT. Ho³⁺ moments would
  suppress it, and the models know nothing of uranium 5f correlations. Y₂UOs₃ is the
  better candidate of the two if any.
- **Magnetism.** The measured series RE₂TiAl₃ in the same structure is paramagnetic with
  trivalent rare earths and orders antiferromagnetically at low temperature, at TN =
  10.3 K for Ho₂TiAl₃ [2]. Something similar would be expected here, but no magnetic
  ordering was computed.
- **Phonons not computed by DFPT**: the compound is not in the group's Quantum ESPRESSO
  calculations. The harmonic phonons above come from a machine-learned potential fitted
  to PBE. They show no imaginary mode, so the R‑3m structure is a local minimum in that
  model.
- **Not computed:** dielectric response and charge transport (a metal); the Seebeck table
  is skipped for the same reason; spin–orbit coupling, which is large for U and Os; any
  treatment of 5f correlation beyond PBE.

## 5. Is it stable?

| quantity | value |
|---|---|
| Depth below competitors, PBE table (`energy_runs_pbe`) | **65.0 meV/atom** (against HoOs₂ + Ho₅Os₂ + U₂Os) |
| Distance to the hull, MP-settings table | on the hull, **72.8 meV/atom** below its competitors |
| PBEsol and SCAN tables | not computed for this compound |
| Margin at temperature (MP-settings hull) | −74, −76, −73, −69 meV/atom at 300, 1000, 1500, 1800 K (range −77 to −62 at 1800 K) |
| Phonon scatter of the class (4f/5f) | 18 meV/atom at 1000 K, 26 at 1500 K |
| Class error of the formation energy | intermetallics are not in the calorimetric survey |
| Error seen on the U–Os edge | PBE puts the measured C15 UOs₂ 93 meV/atom (PBE) and 79 (MP settings) above the hull; the known U₃Os has no structure on the hull (20 and 25 meV/atom above), and the hull U₂Os is orthorhombic where the measured one is monoclinic [5] |

**Both PBE tables agree, and neither number is resolved.** The two tables treat the Ho 4f
shell differently (in the core for MP settings, in the valence for PBE) and still agree to
8 meV/atom. The 4f question therefore moves this margin less than it moves the
heavy-lanthanide family in section 3. The larger problem is uranium. The calorimetric
survey has no class error for intermetallics, but the U–Os binary gives a direct check:
UOs₂ is made by arc-melting and survives an 11-day anneal at 1073 K [1, 5], yet PBE puts
it 79–93 meV/atom above UOs₃ + U₂Os. Either PBE underbinds UOs₂ or it overbinds UOs₃ and
U₂Os. The U–Os study we read [5] makes U₂Os real, though in a monoclinic structure that
the table does not have on the hull, and does not report UOs₃; it did not look at the
Os-rich side, so the existence of UOs₃ is still unconfirmed. The same study shows that
the computed edge lacks a known phase (U₃Os, 20 meV/atom above the PBE hull in the best
cell the table holds, probably because its real structure was never computed), and PBE
gets the magnetic order of UOs₂ wrong (section 1). The problems on this edge are
therefore not confined to UOs₂. Both possibilities
bear on Ho₂UOs₃. U₂Os is one of its competitors, and in its own structure uranium has
an environment closer to UOs₃'s (twelve neighbours, short U–Os bonds) than to UOs₂'s
(sixteen neighbours). If PBE systematically favours compact Os-rich environments for
uranium, the same bias that pushes UOs₂ off the hull would deepen Ho₂UOs₃. This is our
reading, not a calculation. **The margin (65–73 meV/atom) is no larger than the error
visible on the U–Os edge (79–93 meV/atom). It is not resolved.**

**Temperature.** The margin hardly moves: −74 meV/atom at 300 K to −69 at 1800 K. At
1500 K and above, the competing assemblage becomes HoOs₂ + U + Ho with liquid uranium.
A real melt dissolves osmium and holmium, so the target's advantage is overstated
there. The phonon scatter of the 4f/5f class (18–26 meV/atom) is well below the margin.
The 0 K error is not.

## 6. How to make it

**In practice.** Nobody has reported making it, as far as we found. The related compounds
show what to try. The RE₂TiAl₃ series (RE = Y, Gd–Tm, Lu), including Ho₂TiAl₃, was made by
arc-melting the elements under about 800 mbar argon, remelting several times, and
annealing in evacuated silica tubes at 923 or 1123 K for 7 to 12 days [2]. Mass losses
were below 0.5 %, and the products were X-ray pure. RE₂Rh₃Ga and RE₂Rh₃Ge were made by
arc-melting and annealing as well, the germanides also in sealed niobium ampoules
[3, 4]. UOs₂ was made from the metal powders in an arc furnace and annealed in a tantalum
ampoule at 1073 K for 11 days [1]. In the U–Os study [5] all four binaries were
arc-melted from the elements under purified argon. The authors call UOs₂ and U₃Os
eutectic phases; UOs₂ was used as cast, with under 1 % impurities. U₂Os and U₅Os₄ are
peritectic and were annealed, U₂Os for two weeks at 1123 K (about 5 % U₃Os left) and U₅Os₄ for
48 h at 1523 K (never single-phase). U₃Os was annealed for one week at 1123 K.

**What the hull proposes.** Seventeen byproduct-free routes (MP-settings hull, meV per atom
of mixture); the first few by R6:

| route | ΔE | comment |
|---|---|---|
| UOs₃ + 2 Ho | −250 | R6 rank 1; UOs₃ is a computed hull phase, not among the U–Os phases reported in [5] |
| 1.06 HoOs₂ + 0.19 Ho₅Os₂ + 0.5 U₂Os | −73 | the competing assemblage read backwards |
| 1.5 HoOs₂ + U + 0.5 Ho | −110 | HoOs₂ is the first product of Ho + Os |
| 2 Ho + U + 3 Os | −357 | the elements |

For an arc-melted intermetallic the practical route is the elements; the rest is the
anneal.

- **Firing window.** At the bottom, the Tammann temperatures are 703 K for U, 867 K for Ho
  and 1653 K for Os. Below about 1650 K osmium barely diffuses, so the reaction needs the
  arc melt to mix it first. Laboratories fire charges of these melting points at about
  1500 ± 220 K. At the top, uranium melts at 1405 K and holmium at 1734 K, and above
  about 1500 K the computed competitors include liquid U. An anneal at 1070–1270 K,
  between the published anneals of the relatives (923–1123 K [2], 1073 K [1], 1123 K
  for U₂Os and U₃Os [5]) and the melting of U, is the natural first choice.
- **Pairwise first products** (at 1500 K): Ho + Os goes first to HoOs₂ (−220 meV/atom).
  U + Os is under kinetic control between UOs₃ and U₂Os. Ho and U form no compound. The
  residual driving force after HoOs₂ was not returned. A melt avoids the question; a
  powder anneal from the elements would probably pass through HoOs₂.
- **Composition window** (0 K). The Ho potential has a window 684 meV wide and the Os
  potential one 583 meV wide. Uranium may be in excess: the compound coexists with U-rich
  phases up to the pure metal.
- **Container and atmosphere.** At 0 K it is inert towards W, Mo, Cr and CaO, and towards
  molten NaCl, KCl, LiCl, CsCl, CaCl₂, BaCl₂, NaF and LiF. It reacts with silica (−517
  meV/atom), alumina (−230), Ta (−126), Nb (−80) and with Pt, Pd, Rh, Au and Ir. The
  silica tube of [2] and the Ta and Nb ampoules of [1, 4] are therefore not inert to
  this compound. Wrapping the button in Mo or W foil inside evacuated silica is the
  obvious fix. The water-cooled Cu hearth of an arc furnace is a small risk (−15 meV/atom
  at 0 K, and it stays cold). With Y₂O₃ the only reaction is a Ho/Y exchange towards
  Y₂UOs₃ (−14 meV/atom). Oxygen, water, nitrogen and hydrogen all attack it (oxygen
  −2394, water −441, nitrogen −1062, hydrogen −334 meV/atom), so work under purified
  argon and anneal in vacuum.
- **Metathesis, tested.**
  2 HoCl₃ + U + 3 Os + 6 Li → Ho₂UOs₃ + 6 LiCl, −320 meV/atom;
  Ho₂O₃ + UO₂ + 3 Os + 5 Ca → Ho₂UOs₃ + 5 CaO, −237 meV/atom;
  2 HoF₃ + UF₄ + 3 Os + 5 Ca → Ho₂UOs₃ + 5 CaF₂, −477 meV/atom.
  All three end in the target and a salt or oxide. LiCl and CaO are inert towards it in
  the contact table; CaF₂ was not tested. On paper, therefore, the reductions work. In
  practice they bring no advantage here. The osmium enters as the metal in every case,
  so it still has to diffuse, and the reductions run in containers that the product
  attacks. They are recorded because the series tests them, not as a recommendation.
- **Reservoir routes** were not run: closed routes exist.
- **Reading the powder pattern** (Cu Kα, from the PBE cell; PBE cells usually run long, so
  measured lines would sit slightly higher in angle). The strongest lines are (2‑1‑13)
  at 38.2°, (20‑22) at 39.0°, (20‑21) at 36.9°, (10‑15) at 40.7° and (2‑1‑10) at 31.1°, with
  weaker lines at 19.2° (10‑11) and 34.1° (10‑14). In the published relatives the
  rhombohedral distortion shows as a splitting of the cubic Laves reflections [2]; here
  the distortion is large (section 1), so the splitting should be obvious. An unsplit
  cubic Laves pattern means U and Os did not order on the small-atom sites. The
  competing assemblage is the impurity list: hexagonal HoOs₂ with Ho₅Os₂ or Ho₃Os means
  uranium was lost or the reaction is incomplete; U₂Os means uranium in excess or
  holmium lost (to oxide, for example). Identify U₂Os from a measured pattern: it is
  monoclinic [5], not the orthorhombic cell of the computed hull. Cubic UOs₂ (a = 7.514 Å
  [5]) is the other U–Os phase to look for, since it forms directly from the melt.
- **Hazards.** Uranium is radioactive (an α emitter) and chemically toxic; depleted
  uranium needs a licence and a controlled area in most countries, and its fine powder
  is pyrophoric. Osmium metal, especially as powder, oxidises in air to volatile,
  highly toxic OsO₄, which harms the eyes and lungs. Melt and anneal only under argon or
  vacuum and grind under inert gas. Holmium is of low toxicity. The product contains
  uranium and must be handled as a radioactive material.

## 7. What it is good for

Nothing yet: it has not been made. The candidates are questions, not uses.

- **A test of where uranium can sit.** Uranium as the minority atom on the small-atom site
  of a Laves network, with U–Os shorter than Os–Os, would be a structural statement
  about itinerant 5f bonding. A diffraction pattern of Y₂UOs₃ or Ho₂UOs₃ would settle
  whether it happens.
- **A calibration of PBE for uranium intermetallics.** The U–Os binary, where PBE misses the
  known Laves phase by about 90 meV/atom, has no hull structure for the known U₃Os and
  gives U₂Os the wrong crystal system [5], and this ternary, where PBE predicts a deep
  hull phase nobody has reported, fail or succeed for presumably the same reason. One
  synthesis tests both.
- **Magnetism on a distorted diamond lattice.** If it forms, the Ho moments sit on a
  distorted diamond sublattice, as in RE₂TiAl₃, which orders antiferromagnetically at
  10–26 K [2]. Here the network around them would carry the 5f states of uranium. The
  shortest U–U distance in the PBE cell is 5.30 Å, far beyond the 3.5 Å "Hill limit"
  below which direct 5f overlap is taken to prevent local uranium moments; the U–Os
  binaries, with U–U distances below that limit, show weak itinerant magnetism at most
  [5]. Here any uranium moment would be set by the short U–Os bonds, not by U–U overlap.
  PBE gives uranium almost none (0.03 μB).

## 8. How this could be wrong

1. **The margin is no larger than the error on the U–Os edge.** PBE misplaces the known
   UOs₂ by 79–93 meV/atom; Ho₂UOs₃ is 65–73 meV/atom deep. Intermetallics have no class
   error in our calorimetric survey, so the binary is the only check.
2. **The competitors are only partly right.** U₂Os exists, but it is monoclinic [5],
   not the orthorhombic cell on the computed hull; the real phase may lie higher or lower
   than the computed one. UOs₃ (Cu₃Au type) is not among the U–Os phases of [5], which
   did not study the Os-rich side; its existence is unconfirmed. If it is a PBE artefact,
   part of the hull around Ho₂UOs₃ is drawn against a phase that is not there.
3. **5f and 4f electrons are treated by plain PBE.** No spin–orbit coupling, no +U, no
   orbital polarisation. The heavy-lanthanide members of the family scatter by tens of
   meV/atom with no trend in size, which is a sign of that.
4. **The stacking is not settled.** A hexagonal ordering of the same composition lies
   6.7 meV/atom above in the MP-settings table, and HoOs₂ itself prefers the hexagonal
   C14 stacking in PBE. A real sample might choose an intergrowth or the hexagonal
   variant.
5. **Order on the small-atom sites is assumed.** The calculation compares ordered cells.
   A U/Os anti-site disorder at the anneal temperature, or a cubic (Ho)(U,Os)₂ solid
   solution, was not computed.
6. **The machine-learned numbers disagree with each other.** The shear modulus differs by a
   factor of two between models, and the superconducting estimates ignore magnetism and
   correlation.
7. **The literature may have it.** Much of the actinide intermetallic literature is old and
   in reports that are poorly indexed. A search of a structural database by a person is
   still owed.

## 9. Literature

**Queries** (OpenAlex unless stated): "Ho2UOs3" (0 hits); "holmium uranium osmium ternary
intermetallic" (8; none on the system); "Mg2Ni3Si type structure rare earth uranium osmium"
(0); "UOs2 Laves phase uranium osmium" (4; [1], [5], and a review of uranium–platinum-metal
thermodynamics, not read); "rare earth uranium
osmium Laves pseudobinary (R,U)Os2" (0); "ternary osmium uranium rare earth compounds
crystal structure" (8; none on R–U–Os); "HoOs2 Laves phase MgZn2 holmium osmium" (0);
"Mg2Ni3Si crystal structure rhombohedral ordered Laves" (6; [2], [3], [4]); "uranium
osmium ternary Laves phase rare earth ordered superstructure" (OpenAlex and Crossref, 11;
none on R–U–Os); "Y2UOs3 OR Th2UOs3 OR Tb2UOs3" (0); "holmium osmium HoOs2 crystal
structure" (OpenAlex and Crossref, 6; a Ho–Os phase-diagram data sheet, not read).
Wikipedia: no page for Ho₂UOs₃ or for the Mg₂Ni₃Si type; the Laves-phase page is about
the structure family, not this compound.

**Result.** No report of Ho₂UOs₃, of the other R₂UOs₃ members, or of any rare-earth–
uranium–osmium compound was found. The structure type is well established for
rare-earth compounds with Ti, Ga, Ge or Si on the linking site [2–4], and for uranium
compounds with U on the large site (U₂Ru₃Si, U₂Ru₃Ge, as listed in [2]). A failed search
is not evidence that the compound is unknown; a search of a structural database by a
person is still owed.

1. S. I. Ivlev, M. Conrad, C. Wolf, F. Kraus, "Refinement of the crystal structure of UOs₂
   from single-crystal X-ray diffraction data", *IUCrData* 11, x260691 (2026).
   https://doi.org/10.1107/S2414314626006917. **Full text read** (open copy in Europe PMC,
   PMC13446488): synthesis, cell at 100 K, interatomic distances, earlier cell values
   and the reported MgZn₂-type polymorph as quoted from the earlier literature.
2. E. C. J. Gießelmann, S. Engel, I. M. El Saudi, L. Schumacher, M. Radzieowski,
   J. M. Gerdes, O. Janka, "On the RE₂TiAl₃ (RE = Y, Gd–Tm, Lu) series — the first
   aluminum representatives of the rhombohedral Mg₂Ni₃Si type structure", *Solids* 4,
   166–180 (2023). https://doi.org/10.3390/solids4030011. **Full text, passages read**
   (pages 1–4, 6–7, 9 and 12): synthesis, structure description, lattice parameters,
   magnetic data, list of known Mg₂Ni₃Si-type compounds.
3. S. Seidel, O. Janka, C. Benndorf et al., "Ternary rhombohedral Laves phases RE₂Rh₃Ga
   (RE = Y, La–Nd, Sm, Gd–Er)", *Z. Naturforsch. B* (2017).
   https://doi.org/10.1515/znb-2016-0265. **Abstract read.**
4. J. A. Baldauf, J. Kösters, R. Pöttgen, "Rhombohedral Laves phases — the germanides
   RE₂Rh₃Ge (RE = La, Nd, Dy, Tm, Yb, Lu) and the solid solutions Gd₂Rh₃Ge₁₋ₓGaₓ",
   *Z. Naturforsch. B* (2026). https://doi.org/10.1515/znb-2026-0031. **Abstract read.**
5. S. A. M. Mentink, G. J. Nieuwenhuys, J. A. Mydosh, "Crystal structure and magnetic
   properties of U–Os intermetallic compounds", *J. Magn. Magn. Mater.* 104–107, 697–698
   (1992). https://doi.org/10.1016/0304-8853(92)90990-6. **Full text read**: preparation
   and anneals of U₃Os, U₂Os, U₅Os₄ and UOs₂, crystal systems and cells, resistivity,
   susceptibility and specific heat, the antiferromagnetic order of UOs₂.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, quoted structure, family),
  `energy_runs_pbe_mp`, `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2`
  (machine-learned elastic tensor and harmonic phonons). The compound is not in the
  PBEsol or SCAN tables, nor in the group's DFPT calculations.
- **Tools.** The group's reaction-graph tools (hull, routes, firing window, contact,
  pairwise first products, margin at temperature), tuga-sp property models, pymatgen,
  POV-Ray. The phase-diagram table uses the PBE table; routes, the composition window,
  contact and the margin at temperature use the hull built on the MP-settings table.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
