# NdHfF₇ — a corner-linked fluoride of the SmZrF₇ type

*A Material a Day · entry 61 · 31 December 2026 · status: **known** (its crystal structure was not found)*

> **In one paragraph.** NdHfF₇ is the 1:1 compound of NdF₃ and HfF₄: HfF₆ octahedra and
> NdF₈ polyhedra that share only corners. A thermal-analysis and X-ray study of the
> NdF₃–HfF₄ system reported an RHfF₇ phase in 2000; no measured cell or atomic structure
> of the neodymium compound was found. The calculation places it on the convex hull,
> 17–20 meV/atom below its competitors, in space group P2₁/c. That is the space group
> to which the parent structure, SmZrF₇, was corrected in 1994 after 21 years in P2₁.
> PBE prefers the corrected structure for NdHfF₇ and for 20 other LnZrF₇ and LnHfF₇
> compounds, but only by 1–5 meV/atom, which is below what the method can resolve on
> its own. The measured cell of the zirconium twin, NdZrF₇, is reproduced to about 1 % per
> axis. That compound was made in 1972 from the two fluorides in a sealed metal tube at
> about 800 °C, and the same route is proposed here.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured |
|---|---|---|
| Formula | NdHfF₇ | an RHfF₇ phase of variable composition, R = La–Nd and others [1] |
| Alexandria id | `agm024132781` | |
| Space group | P2₁/c (no. 14), Z = 4 | not found for NdHfF₇; P2₁/c for SmZrF₇ [2] |
| Cell, P2₁/c | a = 9.311, b = 5.802, c = 12.489 Å, β = 118.23° | not found; for NdZrF₇ see [section 3](#3-structure) |
| The same cell, P2₁/n | a = 11.518, b = 5.802, c = 9.311 Å, β = 107.19° | not found |
| Volume, density | 148.6 Å³ per formula unit, 5.09 g cm⁻³ | not found |
| Structure type | SmZrF₇; database label ABC7_mP36_14_e_e_7e | |
| Formation energy | −3.921 eV/atom | not found |

P2₁/c and P2₁/n are two descriptions of one space group. The literature on this family
uses P2₁/n, so both cells are given. The CIF is [`NdHfF7.cif`](NdHfF7.cif); all numbers
are in [`structure.json`](structure.json). No Wikipedia page about this compound was found.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Nd-Hf-F phase diagram at 0 K">
</picture>

The computed Nd–Hf–F triangle at 0 K (PBE table) has nine hull phases. The two ternary
ones both lie on the line from NdF₃ to HfF₄. Data: [`phase_diagram.json`](phase_diagram.json).

| phase | NdF₃ : HfF₄ | space group | distance above the hull (meV/atom) | depth below competitors (meV/atom) |
|---|---|---|---|---|
| **NdHfF₇** | 1 : 1 | P2₁/c | 0 | 20.0 |
| NdHf₂F₁₁ | 1 : 2 | Ibam | 0 | 5.6 |
| NdHf₃F₁₅ | 1 : 3 | R3m | 15.8 | – |

- **Neighbours.** NdHfF₇ has tie lines to NdF₃, NdHf₂F₁₁, Hf and NdF₇. The last is a
  computed phase with neodymium far above its usual charge of +3. It is probably an
  artefact of the calculation, and it plays no part in the NdF₃–HfF₄ line.
- **A test of the line.** The measured phase diagrams [1] contain RHf₂F₁₁ for
  R = La–Nd and RHf₃F₁₅ for R = Sm–Lu and Y. The PBE hull holds the 1:2 compound from La
  to Tb, and the 1:3 compound for Dy, Er, Tm and Y. The trend is right, and so are both
  phases for neodymium. The computed changeover comes later in the series than the
  measured one, at Tb/Dy instead of Nd/Sm. The energies that decide it are small: for Sm
  the 1:2 phase is 0.9 meV/atom deep and the 1:3 phase 2.2 meV/atom above the hull.

## 3. Structure

![structure](structure.png)

| site | Wyckoff | x, y, z | coordination |
|---|---|---|---|
| Nd | 4e | 0.814, 0.742, 0.235 | 8 F at 2.26–2.45 Å |
| Hf | 4e | 0.276, 0.745, 0.045 | 6 F at 2.00–2.02 Å (a nearly regular octahedron) |
| F (six sites) | 4e | see [`structure.json`](structure.json) | 1 Hf + 1 Nd, Hf–F–Nd 142–173° |
| F (one site) | 4e | 0.970, 0.416, 0.268 | 2 Nd at 2.26 and 2.30 Å, Nd–F–Nd 149° |

- **Every fluorine is a bridge between two metals.** Six of the seven link hafnium to
  neodymium. The seventh links two neodymium atoms, forming Nd–F–Nd zigzag chains along
  b with Nd···Nd = 4.40 Å. No fluorine joins two hafnium atoms.
- **Only corners are shared.** Each HfF₆ octahedron shares its six corners with
  neodymium polyhedra. Left: the view down b; right: the view down a.
- **Slabs of the ReO₃ type.** The 1973 paper on SmZrF₇ [3] describes the structure as slabs
  of the ReO₃ network, two octahedra thick and with the composition M₂F₇. Neighbouring
  slabs are displaced, so that the free corners of one complete the shell of the large
  cation in the next. That cation sits in an octahedron with one corner replaced by a
  triangle of three fluorines. NdHfF₇ has the same linkage: two of the three are the
  Nd–F–Nd bridges and the third belongs to a HfF₆ octahedron of the next slab.
- **Bond lengths beside the measured ones.** SmZrF₇ has Zr–F = 1.996–2.018 Å and
  Sm–F = 2.221–2.411 Å [3]. The computed values here are Hf–F = 2.00–2.02 Å and
  Nd–F = 2.26–2.45 Å; neodymium is the larger ion, and PBE bonds are usually slightly long.

**One cell or two.** SmZrF₇ was first described in P2₁ with two formula units per
cell [3], from 2672 reflections of one crystal grown at 1000 °C (R = 0.028). The only
systematic absences noted were 0k0 with k odd [6]. The other LnZrF₇ compounds, NdZrF₇
included, were assigned to the same small cell from powder patterns alone [6]. Graudejus and co-workers grew the crystals again in 1994 and found P2₁/c with
four, and they corrected EuSnF₇ and YSnF₇ in the same way [2]. The database contains
both versions of NdHfF₇:

| | P2₁/c (this entry) | P2₁ (`agm005289980`) |
|---|---|---|
| Z | 4 | 2 |
| Volume per formula unit (Å³) | 148.6 | 151.2 |
| Energy, PBE table (meV/atom) | 0 | +2.6 |
| Energy, Materials-Project-settings table (meV/atom) | 0 | +2.6 |

The P2₁/c cell is the P2₁ cell doubled (a′ = a + c, c′ = −2a), with the metal atoms in
almost the same places and the fluorine atoms shifted. The database holds both versions
for 21 LnZrF₇ and LnHfF₇ compounds, and P2₁/c is lower in all 21, by 1.3–4.7 meV/atom.
One such difference would mean little. The same sign 21 times, together with the 1994
experiment, makes P2₁/c the reasonable choice for NdHfF₇. CeZrF₇ was also reported in
P2₁, in 1994 [4]; the calculation prefers P2₁/c there by 2.0 meV/atom, so it may deserve
a second look.

The two papers from 1972 and 1973 do not decide the question for NdHfF₇: powder patterns
hardly show the doubling (section 6). Their cells do give two indirect hints.

- **The 1973 and 1994 crystals look like the same phase.** Their volumes are 142.9 [3] and
  143.1 Å³ [2] per formula unit, and b is 5.739 and 5.746 Å. In PBE the P2₁ form of SmZrF₇
  is 2.0 % larger in volume and 1.4 % longer in b.
- **The measured cells fit P2₁/c better.** For the 11 LnZrF₇ compounds computed in both
  versions, the P2₁/c axes are too long by 1.3, 1.4 and 1.2 % on average (a, b, c of the
  small cell [6]). This is the even error expected of PBE. The P2₁ axes are off by 0.9, 3.1
  and 1.9 %, and the volume by 6.0 % instead of 3.9 %.

**How good is the cell?** NdHfF₇ has no measured cell to compare with. Its closest
relative with one is NdZrF₇, measured by powder diffraction in 1972 [6]:

| | a (Å) | b (Å) | c (Å) | β (°) | V per formula unit (Å³) |
|---|---|---|---|---|---|
| NdZrF₇, measured, small cell [6] | 6.202(4) | 5.772(2) | 8.365(3) | 103.08(6) | 145.9 |
| NdZrF₇, PBE, P2₁/c reduced to the small cell | 6.270 | 5.830 | 8.441 | 102.7 | 150.5 |
| deviation | +1.1 % | +1.0 % | +0.9 % | | +3.2 % |
| SmZrF₇, measured, P2₁/n [2] | 11.409(2) | 5.746(1) | 9.144(2) | 107.32(2) | 143.1 |
| SmZrF₇, PBE, P2₁/n | 11.491 | 5.835 | 9.258 | 107.5 | 148.0 |
| deviation | +0.7 % | +1.5 % | +1.2 % | | +3.4 % |

PBE makes NdHfF₇ 1.3 % smaller in volume than NdZrF₇. Applying the computed change of each
axis to the measured NdZrF₇ cell puts the real NdHfF₇ near a = 11.44, b = 5.74, c = 9.18 Å,
β = 107.3° (P2₁/n), or 144 Å³ per formula unit. That is an extrapolation, not a measurement.

## 4. Computed properties

NdHfF₇ is an insulator with three unpaired 4f electrons on each neodymium atom. The full
set is in [`properties.json`](properties.json).

### Electronic structure

| compound | PBE gap (eV) | comment |
|---|---|---|
| NdHfF₇ | 0.90 | artefact: 4f states placed inside the real gap |
| **LaHfF₇**, same structure | **6.52** | the f-free analogue; quote this one |
| YHfF₇, same structure | 7.01 | second f-free analogue |

The Materials-Project-settings table gives 6.94 eV for NdHfF₇ itself, in line with the
analogues. PBE underestimates gaps. SCAN gives 7.54 eV for LaHfF₇ in the P2₁ structure,
where PBE gives 6.46 eV. The host gap is therefore probably above 7.5 eV. No measured gap
was found.

### Dielectric response

| property | NdHfF₇ | LaHfF₇ |
|---|---|---|
| ε∞ (average; principal values) | 2.42 (2.38, 2.43, 2.45) | 2.28 (2.26, 2.28, 2.30) |
| Refractive index √ε∞ | 1.56 | 1.51 |
| Born charges (average): Ln, Hf, F | 4.26, 4.82, −1.30 | 4.23, 4.71, −1.28 |

ε∞ is the electronic part only. The lanthanum value is the safer one, because the false
4f gap of NdHfF₇ adds to its ε∞. A machine-learned force field gives a lattice
contribution of 5.6 on average, so the static constant would be near 8.

### Lattice dynamics and mechanical properties (machine-learned)

No first-principles phonons were found for this compound. These numbers come from the
EquFlashV2 force field.

| property | value |
|---|---|
| Lowest optical mode at Γ | 52 cm⁻¹, real |
| Highest mode | 628 cm⁻¹ |
| Bulk, shear, Young's modulus (EquFlashV2) | 43, 28, 70 GPa |
| Bulk, shear, Young's modulus (tuga-sp) | 68, 36, 61 GPa |

- **Stability of the lattice.** All modes are real at the wave vectors that the supercell
  samples directly. Between them, the interpolation gives modes down to 63i cm⁻¹ for
  1.2 % of the mesh. This can be an interpolation error of a small supercell or a real
  soft mode; the data do not settle it.
- **Moduli.** The two models disagree by a factor of 1.6 on the bulk modulus, and the
  three tuga-sp values are not consistent with one another. The only measured value found
  in the family is 55.4(7) GPa, for the cubic form of YbZrF₇ [5], a different structure.
- **The two polymorphs when heated.** The same force field gives P2₁ slightly more
  vibrational entropy. Added to the PBE energies, P2₁/c is lower by 0.9 meV/atom at 300 K
  and P2₁ is lower by 3.6 meV/atom at 1000 K, crossing between 400 and 500 K. Differences
  of this size are not resolved; they only say that a transition cannot be excluded.

### Magnetism

Each Nd³⁺ carries a computed spin moment of 3 μ_B. No magnetic ordering was calculated
or found in the literature.

### Not computed

Phonons from first principles, a hybrid-functional or MBJ gap, spin–orbit coupling and the
crystal-field levels of Nd³⁺. The transport table in [`properties.json`](properties.json)
is not quoted: with 4f states in the gap its masses have no meaning.

## 5. Is it stable?

| | value |
|---|---|
| Distance above the hull, PBE table | 0; 20.0 meV/atom below its competitors |
| Distance above the hull, Materials-Project-settings table | 0; 16.7 meV/atom below |
| SCAN and PBEsol tables | not in the tables |
| Competing assemblage | ½ NdF₃ + ½ NdHf₂F₁₁ |
| Margin at temperature | −23 (300 K), −30 (773 K), −33 (973 K), −36 (1200 K) meV/atom |
| Error of the class | halides: bias +1, scatter 27 meV/atom; f-block halides: bias +62, scatter 78 meV/atom |

The two tables agree, but the margin is smaller than either class error, so the
calculation alone does not resolve it. The competitors are fluorides of the same metals,
so part of the error should cancel; how much is not known. The stronger evidence is the
experiment [1], which found this phase and the 1:2 phase beside it. The computed margin
is consistent with that, and it grows on heating.

## 6. How to make it

**What is published.** The 2000 study [1] examined the RF₃–HfF₄ systems
by thermal analysis and X-ray diffraction. Only its abstract was read, so the
conditions for NdHfF₇ are not given here. The abstract says that the RHfF₇ phases melt
incongruently for large R³⁺ and congruently for small. Neodymium is among the large ones,
so NdHfF₇ may decompose before it melts.

**The zirconium twin, in full.** All the LnZrF₇ compounds, NdZrF₇ among them, were made
from equimolar LnF₃ + ZrF₄ in nickel or platinum tubes sealed under argon [6]:

| product | conditions | reference |
|---|---|---|
| LnZrF₇ powder, La to Er and Y | about 800 °C, about 48 h (given as the optimum) | [6] |
| the same for Tm, Yb, Lu | about 700 °C; hotter gives a cubic form | [6] |
| crystals of a few mm | 1000 °C for 3 days, slow cooling | [6] |
| monoclinic YbZrF₇ | 450 °C, 72 h, pellet in welded nickel inside evacuated silica | [5] |

The products are described as transparent, not hygroscopic crystals, and the tubes showed
no visible corrosion [6]. No such recipe was read for a hafnium compound.

| route | energy (meV per atom of mixture) | comment |
|---|---|---|
| NdF₃ + HfF₄ → NdHfF₇ | −48.7 | nothing to separate; the route to use |
| ½ NdF₃ + ½ NdHf₂F₁₁ → NdHfF₇ | −16.7 | first in the hull's ranking, but needs the 1:2 phase first |
| NdCl₃ + HfF₄ + 3 NaF → NdHfF₇ + 3 NaCl | −146.6 | metathesis, clean on paper |
| NdF₃ + HfCl₄ + 4 LiF → NdHfF₇ + 4 LiCl | −71.8 | metathesis; HfCl₄ is a gas above 590 K |
| 2 NdCl₃ + 2 HfF₄ + 3 MgF₂ | −46.3 | fails: gives MgHfF₆ + NdCl₃ |

**In practice.** Mix dry NdF₃ and HfF₄ 1:1 in a glove box, press a pellet, weld it into
nickel under argon, seal that in evacuated silica and heat to 800 °C for 48 h, the
published optimum for the zirconium series. Regrind and repeat if NdF₃ remains.

- **Hull against practice.** The hull ranks NdF₃ + NdHf₂F₁₁ first. The published route for
  the zirconium twin is the hull's second choice, the two binary fluorides, and it is
  simpler.

- **Firing window.** *Lower end:* no melting points are on file, and estimated ones give
  Tammann temperatures of 738 K (NdF₃) and 916 K (HfF₄). A diagram for Er–Lu in [3] marks
  no reaction below about 650 °C (923 K), but YbZrF₇ formed at 450 °C (723 K) in 72 h [5],
  so the lower end is a matter of time. *Upper end:* HfF₄ boils or sublimes at 1240 K and
  has a vapour pressure well before that, hence the welded tube. The melting point of
  NdHfF₇ is estimated at 1275 ± 215 K, so 800 °C (1073 K) is near the lower limit of that
  estimate. The 1000 °C used for zirconium crystals carries more risk here.
- **Competition.** At 873 K the first product of the pair is not decided: NdHfF₇
  (−167 meV/atom) and NdHf₂F₁₁ (−149) are close, so the 1:2 phase may appear on the way.
- **Container and atmosphere.** Inert at 0 K: Ni, Pt, Au, Ag, Cu, Mo, Ta, graphite, BN and
  SiO₂. Nickel and platinum are the metals used in practice [3, 6]. Attacked by, or
  attacking: CaO (−117 meV/atom), Y₂O₃ (−117), MgO (−69) and Al₂O₃
  (−18), which give HfO₂. The compound itself coexists with water at 0 K, but HfF₄ takes
  it up, and hot moist fluorides hydrolyse to oxyfluorides (general knowledge). Keep
  everything dry.
- **Metathesis.** The NaF route works on paper and NaCl does not attack the product. An
  excess of NaF does: it takes the hafnium as Na₂HfF₆ (−53 meV/atom). KF (−87) and LiF
  (−17) do the same, so the salt must not be in excess and fluoride fluxes are ruled out.
  With a two-component route that leaves no salt, there is no reason to prefer it.
- **No reservoir route** is needed: closed routes exist.

**Powder lines** (Cu Kα, PBE cell; indices in P2₁/c, then P2₁/n). A real pattern should lie
at slightly higher angles, since the PBE cell is probably 1 % too long. The pattern measured
for SmZrF₇ [6] has the same sequence: below 29° its strongest lines are at d = 4.144 Å (100), 4.043 (53),
3.476 (20) and 3.151 (32), the counterparts of the lines at 21.14, 21.67, 25.23 and 28.01° here.

| 2θ (°) | intensity | hkl, P2₁/c | hkl, P2₁/n |
|---|---|---|---|
| 21.14 | 100 | 1 1 −2 | 1 1 1 |
| 21.67 | 40 | 2 0 0 | 2 0 −2 |
| 22.27 | 16 | 0 1 2 | 2 1 0 |
| 25.23 | 16 | 2 1 −2 | 0 1 2 |
| 28.01 | 30 | 1 1 2 | 3 1 −1 |
| 30.82 | 15 | 0 2 0 | 0 2 0 |

- **Impurities.** Leftover NdF₃ means the charge was rich in it or lost HfF₄ to the vapour;
  NdHf₂F₁₁ means excess HfF₄; HfO₂ means moisture or an oxide crucible. A small excess of
  HfF₄ may leave no extra line at all: at 900 °C SmZrF₇ takes up ZrF₄ as a single phase from
  50 to about 66 % ZrF₄, but no excess of SmF₃ [6].
- **The powder pattern will not tell the two structures apart easily.** Below 36° every
  line stronger than 1 % has a partner in the P2₁ pattern within 0.4°. The lines that need
  the doubled cell stay below 1 %. This agrees with 1972, when all the patterns could be
  indexed in the small cell [6]. A single crystal is the proper test.

**Hazards.** Soluble fluorides are toxic, and HfF₄ and NdF₃ release HF with acids or with
moisture when hot. A welded tube can burst if the charge is wet. These are general
knowledge, not retrieved.

## 7. What it is good for

No use of NdHfF₇ was found. Its value here is as a test case: it shows that a modern
database reproduces a correction that crystallographers made by hand in 1994. The
zirconium relatives are studied for unusual thermal expansion: quenched cubic YbZrF₇
has zero expansion near 300 K [5]. Among the zirconium compounds the cubic form was found
only for Er–Lu, above 950 °C for Er and 750 °C for Lu [3]. The authors link it to
rare-earth ions small enough for six neighbours, so it should not be expected for NdHfF₇.

## 8. How this could be wrong

- **The structure is assigned by analogy.** No diffraction data for NdHfF₇ were read. The
  experiment [1] establishes the phase, not this atomic arrangement.
- **P2₁ against P2₁/c** rests on 2.6 meV/atom, on the family trend and on the 1994 work on
  other compounds. The published NdZrF₇ cell [6] comes from powder data and does not decide
  between them. A transition on heating is possible.
- **Variable composition.** The abstract [1] describes RHfF₇ as a phase of variable
  composition, and SmZrF₇ dissolves much ZrF₄ [6]. The calculation treats a perfect 1:1
  crystal, and the measured cell of a real sample may depend on its composition.
- **The recipe is borrowed** from the zirconium compounds. Whether 800 °C suits the hafnium
  compound was not found in anything read.
- **The margin** (17–20 meV/atom) is smaller than the error of its class.
- **The 4f electrons.** PBE misplaces them. The gap, the transport numbers and part of ε∞
  are affected; the lanthanum analogue is the better guide.
- **Soft modes.** The interpolated machine-learned phonons show small imaginary pockets
  that no first-principles calculation has checked.
- **Only abstracts** of [1] and [2] were read, and the melting behaviour of NdHfF₇ is
  inferred from a statement about the series.

## 9. Literature

**Queries** (OpenAlex; also Crossref where marked +): "NdHfF7 crystal structure neodymium hafnium
fluoride" (0); "lanthanide fluorozirconates fluorohafnates LnZrF7 LnHfF7 SmZrF7 type
crystal structure" (0); "NdF3-HfF4 system phase diagram" (10, none relevant); "HfF4 LnF3
phase equilibria…" + (10, none on NdHfF₇); "NdZrF7 crystal structure" (3, one computed data
set); "SmZrF7 crystal structure fluorozirconate" + (13, including [2] in abstract form, [3] and
[5]); "fluorures ternaires LnZrF7…" + (11, including [6]); "lanthanide hafnium
heptafluoride LnHfF7" +, arXiv (20, none); "LaZrF7 LaHfF7 crystal structure powder
diffraction" + (10, none); "Phase diagrams of RF3-HfF4 systems…" + (10, none); "Crystal
structure of CeZrF7…" + (10, not found); "RHfF7 … synthesis" + (10, none); "Nd3+
fluorohafnate crystal luminescence…" (0); "Zur Kristallstruktur von SmZrF7…" + (found [2]).
Web: "NdHfF7" (computed Materials Project data only); "LnF3-HfF4 systems phase
diagram…" (found [1]).

**Result.** The compound is known from the phase-diagram study [1]. No measured cell,
structure or property of NdHfF₇ was found; the full text of [1] may contain some of these.

1. Yu. M. Korenev, P. I. Antipov, A. V. Novoselova, P. P. Fedorov and B. P. Sobolev, "Phase
   diagrams for the RF₃–HfF₄ systems (R = rare earth elements)", *Zh. Neorg. Khim.* 45 (2),
   214–219 (2000), in Russian, https://www.osti.gov/etdeweb/biblio/20078187 (no DOI in the
   record). *Read: abstract. Systems, compounds and melting trend; no numbers for NdHfF₇.*
2. O. Graudejus, F. Schrötter, B. G. Müller and R. Hoppe, "Zur Kristallstruktur von SmZrF₇
   mit einem Anhang über EuSnF₇ und YSnF₇", *Z. Anorg. Allg. Chem.* 620, 827–832 (1994),
   https://doi.org/10.1002/zaac.19946200513. *Read: abstract. Space group and cells.*
3. M. Poulain, M. Poulain and J. Lucas, "Structure cristalline de SmZrF₇. Relations
   structurales avec le type ReO₃", *J. Solid State Chem.* 8, 132–141 (1973),
   https://doi.org/10.1016/0022-4596(73)90006-6. *Read: full text, in French. Crystal growth,
   cell, coordinates, bond lengths, slab description, cubic forms of Er–Lu.*
4. E. A. Genkina, B. A. Maksimov and P. P. Fedorov, "Crystal structure of CeZrF₇ – a
   representative of the family of Ln(Zr,Hf)F₇ compounds", *Kristallografiya* 39, 422
   (1994). No DOI; https://www.crystallography.net/cod/1534492.html. *Read: the database
   record only (COD 1534492).*
5. J. O. Ticknor, B. R. Hester, J. W. Adkins et al., "Zero thermal expansion and abrupt
   amorphization on compression in anion excess ReO₃-type cubic YbZrF₇", *Chem. Mater.*
   (2018), https://doi.org/10.1021/acs.chemmater.8b00845. *Read: main text of the open copy
   at OSTI, except parts of the results. Synthesis, monoclinic cell, bulk modulus.*
6. M. Poulain, M. Poulain and J. Lucas, "Les fluorozirconates de terres rares LnZrF₇",
   *Mater. Res. Bull.* 7, 319–326 (1972), https://doi.org/10.1016/0025-5408(72)90209-7.
   *Read: full text, in French. Synthesis, cells of 14 lanthanides and Y, SmZrF₇ powder
   lines, SmF₃–ZrF₄ at 900 °C. It contains no hafnium compound.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gaps; the reference),
  `energy_runs_pbe_mp`, `energy_runs_scan` (gap of LaHfF₇), `dielectric_pbe`, and the
  EquFlashV2 tables for phonons, elastic constants and ionic response. Reaction energies,
  routes, contact and margins at temperature come from the hull and reaction table built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph` repository).
  The group's first-principles phonon set has no run for this compound
  ([`phonons.json`](phonons.json)).
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for one set of moduli;
  pymatgen for the powder lines, the change of cell setting, the comparison of the two
  structures and the comparison with the measured LnZrF₇ cells.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
