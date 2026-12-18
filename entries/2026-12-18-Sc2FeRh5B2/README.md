# Sc₂FeRh₅B₂ — a rhodium boride with isolated iron chains that orders ferromagnetically near 450 K

*A Material a Day · entry 52 · 18 December 2026 · status: **known** (first reported 2001)*

> **In one paragraph.** Sc₂FeRh₅B₂ is a metal-rich boride of the Ti₃Co₅B₂ type: a
> framework of rhodium prisms, with boron in the trigonal prisms, scandium in the
> pentagonal ones and iron alone in the square ones. The square prisms stack along c, so
> the iron atoms form straight chains 3.06 Å apart along the chain and about 6.6 Å apart
> between chains. Nagelschmitz, Jung and co-workers made it in 2001 by arc-melting the
> elements, refined its structure from a single crystal and found it ferromagnetic below
> about 450 K, with 3.3 μB per formula unit at 1.7 K [1]. With 65 valence electrons it is
> the electron-richest, most strongly ferromagnetic end of a series in which replacing Rh
> by Ru turns the iron chains antiferromagnetic [2, 3]. The PBE calculation reproduces the
> measured cell to 0.1 % in a and 0.7 % in c and the atomic positions to within 0.01 Å,
> but its moment, 4.2 μB per formula unit, is 28 % larger than the measured one. On
> stability it says little: the compound sits 1.6 meV/atom below its competitors in one
> PBE table and 1.0 meV/atom above them in the other, against a boride error of about
> 100 meV/atom. The margin is far smaller than the error, so the calculation neither
> confirms nor questions that the compound exists; the experiment settles it.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured [1], powder (Guinier, Si standard) |
|---|---|---|
| Formula | Sc₂FeB₂Rh₅ (stored), Sc₂FeRh₅B₂ (as the literature writes it) | Sc₂FeRh₅B₂ |
| Alexandria id | `agm005245874` | COD 1510684 (the single-crystal refinement of [1]) |
| Space group | P4/mbm (no. 127), Z = 2 | P4/mbm, Z = 2 |
| a | 9.295 Å | 9.284 Å (PBE +0.12 %); single crystal 9.268 Å (+0.29 %) |
| c (= Fe–Fe distance in the chain) | 3.080 Å | 3.059 Å (PBE +0.70 %); single crystal 3.057 Å (+0.77 %) |
| Volume per formula unit | 133.07 Å³ | 131.83 Å³ (PBE +0.94 %); single crystal 131.29 Å³ (+1.35 %) |
| Density | 8.51 g cm⁻³ | 8.59 g cm⁻³ (from the powder cell; our arithmetic) |
| Fe–Rh (square prism) | 2.614 Å | 2.610 Å (PBE +0.15 %) |
| B–Rh (trigonal prism) | 2.194, 2.252 Å | 2.183, 2.238 Å (PBE +0.5, +0.6 %) |
| Structure type | ordered Ti₃Co₅B₂ variant (`AB2C2D5_tP20_127_a_g_g_cj`) | the same [1] |
| Valence electrons per formula unit | 65 | |
| Formation energy | −720 meV/atom (PBE) | |

The PBE cell is about 1 % too large in volume, the usual size of the GGA overestimate,
and the error sits mostly in c. The free coordinates agree to 0.0007 in fractional units
(under 0.01 Å): Rh1 at x, y = 0.2160, 0.0706 (PBE) against 0.21665, 0.07046 measured; Sc
at x = 0.3248 against 0.32482; B at x = 0.1249 against 0.1245 [1]. The single-crystal
refinement (643 independent reflections, R1 = 0.019) found Fe fully on the 2a site. The
same comparison for the parent Sc₃Rh₅B₂ (`agm003226675`) gives a = 9.499 Å and c = 3.112 Å
against 9.432 and 3.087 Å measured [1], +0.7 % and +0.8 %. The CIF is
[`Sc2FeB2Rh5.cif`](Sc2FeB2Rh5.cif); all numbers are in [`structure.json`](structure.json).

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Pseudo-ternary section Fe2B–ScRh3B–ScRh of the computed Sc–Fe–Rh–B hull (PBE table)">
</picture>

*The section Fe₂B–ScRh₃B–ScRh of the Sc–Fe–Rh–B hull, which contains Sc₂FeRh₅B₂. The
tie line from the compound to ScRh is not a tie line of the full hull: there the
equilibrium leaves the plane, towards Sc₃Rh₅B₂ and Sc₃Rh₉B₂.*

Sc₂FeRh₅B₂ is one of 32 phases on the PBE hull of the quaternary system. Its competitors
are four phases, all on the hull:

| competitor | amount per Sc₂FeRh₅B₂ | formation energy (PBE, meV/atom) | structure |
|---|---|---|---|
| ScRh₃B | ½ | −752 | perovskite-type (Pm-3m) |
| Fe₂B | ½ | −311 | CuAl₂ type (I4/mcm), ferromagnetic |
| Sc₃Rh₅B₂ | ¼ | −875 | Ti₃Co₅B₂ type, the parent |
| Sc₃Rh₉B₂ | ¼ | −757 | trigonal (P-3m1, no. 164) |
| **Sc₂FeRh₅B₂** | | **−720** | 1.6 meV/atom below this mixture |

- **The parent is a competitor.** Sc₃Rh₅B₂ has the same structure with scandium on the
  iron site. [1] found single-phase samples across Sc₃₋ₓFeₓRh₅B₂ with 0 ≤ x ≤ 1, so in
  the laboratory the two are the ends of one solid solution, which the hull, made of
  ordered cells, cannot show. Beyond x = 1 unknown phases appear, but more iron can also
  replace rhodium: Sc₂Fe₁₊ₓRh₅₋ₓB₂ was single-phase for 0 ≤ x ≤ 1 [1].
- **The iron goes to Fe₂B** if the compound falls apart, and the rhodium-rich remainder to
  ScRh₃B and Sc₃Rh₉B₂.
- **No other structure at this composition** is in the PBE table.

## 3. Structure

![structure](structure.png)

*Left, one cell seen down c; right, three cells stacked along c. Sc white, Fe orange, Rh
blue, B red. Only B–Rh (2.19–2.25 Å) and Fe–Rh (2.61 Å) contacts and the Fe–Fe contact
along c are drawn: the trigonal prisms around B and the square prisms around Fe; the
iron chains are the vertical orange rods on the right.*

| site | Wyckoff | x, y, z | coordination |
|---|---|---|---|
| Sc | 4g | 0.325, 0.825, 0 | 10 Rh at 2.77–2.94 Å and 3 B at 2.63–2.83 Å (pentagonal prism of Rh, capped) |
| Fe | 2a | 0, 0, 0 | 8 Rh at 2.614 Å (square prism); 2 Fe at 3.080 Å along c |
| B | 4g | 0.125, 0.625, 0 | 6 Rh at 2.19–2.25 Å (trigonal prism) and 3 Sc |
| Rh1 | 8j | 0.216, 0.071, ½ | 2 B, 2 Fe, 4 Sc |
| Rh2 | 2c | 0, ½, ½ | 4 B, 4 Sc |

- **Three kinds of prism.** The rhodium atoms lie in the planes z = ½ and form, seen
  down c, a tiling of triangles, squares and pentagons. Stacked along c these become
  trigonal prisms (filled by B), square prisms (by Fe) and pentagonal prisms (by Sc). The
  boron atoms are isolated: the closest B–B distance is c = 3.08 Å, along the prism axis, too long for a bond. This is the
  Ti₃Co₅B₂ type, adopted by more than seventy ternary and quaternary borides [4].
- **The iron chains.** Each Fe sits in a cube-like square prism of eight Rh at 2.61 Å.
  The prisms share faces along c, so the iron atoms form straight chains with Fe–Fe =
  c = 3.08 Å (PBE; 3.06 Å measured). Between chains the shortest Fe–Fe distance is
  a/√2 = 6.57 Å. Each iron atom has only Rh as first neighbours, and Rh1 is the site
  that bridges iron to boron.
- **Ordering.** In the quaternary A₂MT₅B₂ compounds the small 3d atom M takes the 2a site
  of the square prism, the larger A atom the pentagonal prism [1, 2, 4]. [1] explain why:
  in Sc₃Rh₅B₂ the Sc–Rh distance in the square prism is only 2.69 Å, short for scandium,
  so that site takes smaller atoms. The PBE structure has this ordering; partial Sc/Fe
  mixing on 2a, which the homogeneity range of [1] allows, was not computed.
- **The family.** The PBE table holds about seventy compounds of this type with Sc or Mg and Rh, or
  Fe and Ru. [1] made fifteen Sc₂MRh₅B₂ members (M = Be, Al, Si, P, Ti, V, Cr, Mn, Fe, Cu,
  Zn, Ga, Ge, As, Sn) and failed with Co and Ni. Twelve of the fifteen are in the PBE
  table. Those with a main-group M are deep (M = Ga 94, Zn 89, Ge 84, Al 78, Sn 76, Si 73,
  Be 56, As 34 meV/atom below their competitors); those with a 3d metal are shallow: Cu
  20, Mn 12, Ti 10, Fe 1.6 meV/atom below, and Cr 59 meV/atom *above* the hull. With Mg
  in place of Sc the 3d members are deeper: Mg₂FeRh₅B₂ 52, Mg₂MnRh₅B₂ 33, Mg₂CoRh₅B₂ 19,
  Mg₂NiRh₅B₂ 18 meV/atom below. The table has no Sc₂CoRh₅B₂ or Sc₂NiRh₅B₂, which fits the
  failed syntheses, and no Sc₂PRh₅B₂ or Sc₂VRh₅B₂. **Sc₂CrRh₅B₂ is a miss of the
  calculation:** [1] made it and refined it from a single crystal (a = 9.352, c = 3.063 Å),
  yet PBE puts it 59 meV/atom above the hull, within the boride scatter of about
  100 meV/atom but on the wrong side. The iron–ruthenium members Sc₂FeRu₅B₂ (6.4), Zr₂FeRu₅B₂
  (27) and Hf₂FeRu₅B₂ (28 meV/atom below) are made, and in them the iron chains prefer
  antiferromagnetic order [4].

## 4. Computed properties

Sc₂FeRh₅B₂ is a ferromagnetic metal in the PBE calculation (8.47 μB per cell of two
formula units, i.e. 4.2 μB per formula unit).

| property | value | source |
|---|---|---|
| PBE gap | 0 (metal) | PBE table |
| Moment on Fe | 3.19 μB | PBE table, site moments |
| Moment on Rh1 (8j, next to Fe) / Rh2 (2c) | 0.26 / 0.09 μB | same |
| Moment on Sc, B | −0.04, 0.01 μB | same |
| DOS at E_F (as stored, per 20-atom cell) | 9.34 states/eV | PBE table |
| Bader charges | Sc +1.57, Fe +0.45, B −0.17, Rh −0.57 to −0.67 e | PBE table |
| Bulk, shear, Young's modulus | 191, 113, 251 GPa | machine-learned (tuga-sp) |
| B, G, E (Voigt–Reuss–Hill); Poisson's ratio | 193, 87, 226 GPa; 0.31 | elastic tensor from the EquFlashV2 potential |
| C₁₁, C₁₂, C₁₃, C₃₃; shear constants | 293, 136, 149, 288 GPa; 95–100 GPa | same |
| Harmonic phonons | dynamically stable; highest frequency 604 cm⁻¹, lowest optical 72 cm⁻¹ | EquFlashV2 harmonic phonons |
| λ, ω_log, Tc | 0.51, 118 K, 1.6 K | machine-learned screening estimate |

- **Magnetism, against measurement.** [1] measured the magnetisation of a polycrystalline
  sample with a SQUID magnetometer from 1.7 to 800 K in fields up to 5 T: ferromagnetic
  below T_C ≈ 450 K, saturated easily below 300 K in 2 T and more, with 3.3 μB per
  formula unit at 1.7 K and 5 T. PBE gives 4.23 μB per formula unit, 28 % more. The
  measured value was not corrected for diamagnetic or conduction-electron contributions
  and was assigned wholly to Fe, so it compares with the PBE total, not with the 3.19 μB
  on the Fe site alone; that the Fe-site number happens to be close is not agreement.
  Fe on Rh sites or Sc on the Fe site, both allowed by the homogeneity ranges, would also
  change the measured value. [1] also found behaviour that a simple collinear ferromagnet
  does not show: above T_C the magnetisation passes through a maximum near 650 K, there
  is no Curie–Weiss range up to 800 K, and between 300 and 500 K the magnetisation does
  not saturate even at 5 T. Neutron powder patterns were taken at 300 and 1.9 K, but their
  evaluation was left pending; no magnetic structure was published in [1].
- **Against an earlier calculation.** Samolyuk et al. [2], with LMTO-ASA at the measured cell, found 3.4 μB on Fe (LSDA) or
  3.5 μB (GGA) and 0.25–0.27 μB on the Rh atoms next to it, close to the 3.19 and 0.26 μB
  here; ferromagnetic order was lower than their antiferromagnetic arrangement by 536 K per cell (LSDA) or 631 K (GGA). Their Heisenberg
  estimates of T_C were 270 K (LSDA) and 335 K (GGA) in mean field, and 440 K (mean field)
  or 350 K (cluster variation) once the induced Rh moments enhance the Fe–Fe coupling,
  against the measured 450 K. Their Fe moment, like ours, exceeds the 3.3 μB per formula
  unit measured for the whole cell. In their calculation the Rh–Fe coupling, not the direct
  Fe–Fe coupling, dominates and makes the magnons disperse between chains, so the
  compound is not a one-dimensional magnet despite its isolated chains [2]. The database
  calculation here assumes ferromagnetic order and was not compared with any other.
- **Why 65 electrons makes a ferromagnet.** The COHP picture of [2, 5]: at 65 valence
  electrons the Fermi level falls in Fe–Fe (metal–metal) antibonding states, which spin
  polarisation removes, giving ferromagnetism; at 62 or fewer it falls in nonbonding
  states, giving antiferromagnetism. Along Sc₂FeRu₅₋ₙRhₙB₂ the measured order changes from
  antiferromagnetic (n = 1, T_N ≈ 10 K) to ferromagnetic (n = 3, T_C ≈ 300 K; n = 4,
  T_C ≈ 350 K) [3], and Sc₂FeRh₅B₂ (n = 5) has the highest T_C of the series. [1] had
  already seen the trend in four Rh members: Mg₂MnRh₅B₂ antiferromagnetic, Sc₂MnRh₅B₂ and
  Mg₂FeRh₅B₂ metamagnets below T_N = 130 K (ferromagnetic chains coupled
  antiferromagnetically), and Sc₂FeRh₅B₂, with the most valence electrons, ferromagnetic.
- **Mechanical.** The two machine-learned estimates agree on the bulk modulus (191 and
  193 GPa) and differ by 30 % on the shear modulus (113 and 87 GPa). No measured elastic
  constant was found.
- **Superconductivity.** The 1.6 K screening estimate comes from a model that knows
  nothing of magnetism; in a ferromagnet ordered up to 450 K it means nothing.
- **Phonons not computed by DFPT**: the compound is not in the group's Quantum ESPRESSO
  calculations. The harmonic phonons above come from a machine-learned potential fitted
  to PBE, on the ferromagnetic structure.
- **Not computed:** antiferromagnetic or non-collinear arrangements, magnetic anisotropy
  and coercivity, the Curie temperature; dielectric response and the Seebeck table (a
  metal); SCAN and PBEsol energies (the compound is not in those tables).

## 5. Is it stable?

| quantity | value |
|---|---|
| Depth below competitors, PBE table (`energy_runs_pbe`) | **1.6 meV/atom** (against ½ ScRh₃B + ½ Fe₂B + ¼ Sc₃Rh₅B₂ + ¼ Sc₃Rh₉B₂) |
| Distance to the hull, Materials-Project-settings table (`energy_runs_pbe_mp`) | **1.0 meV/atom above** the same four phases |
| PBEsol and SCAN tables | compound not present |
| Margin at temperature (MP-settings hull) | −2.4, −5.5, −7.7, −9.1, −10.6 meV/atom at 300, 800, 1100, 1300, 1500 K (range at 1300 K −9.1 to −8.1); phonon scatter of the class 4, 11 and 22 meV/atom at 800, 1100 and 1300 K |
| Class error of the formation energy | borides, 9 compounds: median −73 meV/atom (overbound), scatter (MAD) 97 meV/atom |

**The two tables disagree in sign by 2.6 meV/atom, and both numbers are tiny.** The
boride class error is about 100 meV/atom, sixty times the margin. Read alone, the
computed hull cannot say whether Sc₂FeRh₅B₂ is stable. **The margin is not resolved.**
It is a known compound, made single-phase by arc melting and refined [1], so the
useful statement runs the other way: GGA puts it on the edge of the hull, and the
laboratory says it forms. Its Cr analogue, also made [1], lies 59 meV/atom above the PBE
hull, a reminder of how far this class can be off.

Three things make the 0 K number less decisive still. (i) Configurational entropy: [1]
report a continuous solid solution towards Sc₃Rh₅B₂, one of the competitors, which an
ordered-cell hull cannot represent and which lowers the free energy of the real phase.
(ii) Magnetism: only the ferromagnetic state is in the table, and the magnetic entropy of
the Fe chains above 450 K is not in any number here. (iii) Vibrations: with harmonic
phonons for every phase the compound drops further below its competitors on heating, to
about −9 meV/atom at 1300 K, but the phonon scatter of the class at that temperature
(22 meV/atom) is larger than that. Above about 1100 K the competing assemblage changes to
ScRh₃B, Fe₂B, Sc₃Rh₅B₂ and Fe metal.

## 6. How to make it

**As published.** [1] pressed the elements (Sc pieces, Rh powder, B pieces and the metal
M, all 99.9 % or better) into pellets and arc-melted them under argon on a water-cooled
copper plate with a tungsten electrode, turning and melting each pellet from both sides;
weight losses were negligible. An anneal of two days at 1150 °C (1423 K) under purified
argon, in alumina crucibles sealed in quartz, is listed for Sc₃Rh₅B₂ and the members with
M = Ti, Cu, Zn, Ga, Ge, not for Fe. The Sc₂FeRh₅B₂ sample was single-phase by Guinier
powder diffraction, and the crystal used for the structure came from it. The related
series Sc₂FeRu₅₋ₙRhₙB₂ [3] and Ti₂FeRu₅₋ₙRhₙB₂ [6] were made the same way.

**What the hull proposes** (Materials-Project-settings hull, meV per atom of mixture):

| route | ΔE | comment |
|---|---|---|
| ½ ScRh + 1½ ScRh₃B + ½ Fe₂B | −6 | R6 rank 1; ScRh₃B and Fe₂B are competitors (templating) |
| ½ ScRh + FeB + ½ Sc₃Rh₉B₂ | −12 | rank 2 |
| 2 Sc + Fe + 5 Rh + 2 B | −727 | the elements, as practised |

The binary and ternary precursor routes have driving forces of a few meV/atom: on a hull
where the target is itself within 1–2 meV/atom of its competitors they say nothing about
selectivity. The elements are what is used; the hull's first route, through ScRh, ScRh₃B
and Fe₂B, is not what was done.

- **Window, high end.** An arc melt passes through the liquid of everything; the melting
  points of the elements (Rh 2237 K, B 2349 K) are not a limit for it. For a
  solid-state anneal the top is unknown: no melting or decomposition point of the
  compound was found. The family tolerates 1423 K for two days [1].
- **Window, low end.** The Tammann temperatures of the elements run from 906 K (Fe) to
  1175 K (B); laboratories fire such charges near 1460 K (±220 K), which brackets the
  1423 K anneal of [1]. Solid-state reaction of B and Rh powders would need roughly
  1200 K or more; the melt avoids the question.
- **Composition.** The real phase tolerates Sc on the Fe site (Sc₃₋ₓFeₓRh₅B₂, 0 ≤ x ≤ 1)
  and Fe on Rh sites (Sc₂Fe₁₊ₓRh₅₋ₓB₂, 0 ≤ x ≤ 1) [1], so an off-stoichiometric charge
  gives a shifted solid solution, not a second phase, and the stoichiometry has to be
  weighed in. The 0 K chemical-potential windows at the default 25 meV/atom level (Sc 1.0 eV,
  B 0.67 eV, Rh 0.39 eV wide, Fe open on the iron-rich side) are wider than they would be
  at the true margin of 1–2 meV/atom and say little.
- **Container and atmosphere.** Because the compound sits 1 meV/atom above the
  Materials-Project-settings hull, the contact table lists it as reacting with
  everything, including molten halides, where the "reaction" (−0.9 meV/atom) is only its
  own decomposition. The real reactions are with oxygen (−463 meV/atom, to Sc₂O₃ and
  rhodium borides), water and CO₂, with nitrogen (to ScN and BN), and with Al, Si, Ti, Zn,
  Sn (which take the iron site, releasing Fe: −90 to −200 meV/atom), Zr, Ta, Nb and Pt.
  Al₂O₃, ZrO₂ and SiO₂ are reduced by its scandium (−108 to −160 meV/atom); even so, [1]
  annealed other Sc members in alumina at 1423 K for two days and report no reaction with
  the crucible, a reminder that these are driving forces, not rates. Melt under purified
  argon on a water-cooled copper hearth, as [1] did; copper itself would react slowly
  (−8 meV/atom), but the cold hearth keeps it solid.
- **Metathesis, tested.**
  2 ScCl₃ + Fe + 5 Rh + 2 B + 3 Mg → −371 meV/atom;
  2 ScCl₃ + FeCl₂ + 5 Rh + 2 B + 8 Na → −652 meV/atom;
  Sc₂O₃ + Fe + 5 Rh + 2 B + 3 Ca → −454 meV/atom.
  All three end, on the Materials-Project-settings hull, in MgCl₂, NaCl or CaO plus the
  four competitors, which lie 1 meV/atom below Sc₂FeRh₅B₂ there: thermodynamically the
  salt route is as open as any, and the salt byproducts coexist with the target. What a
  reduction of ScCl₃ or Sc₂O₃ could add is scandium delivered at low temperature, in a
  matrix that might be washed away. Whether an ordered quaternary boride crystallises
  under those conditions, rather than Fe₂B and ScRh₃B, the calculation cannot say. We
  found no report of such a route.
- **Reservoir routes** were not run: closed routes exist.
- **Reading the powder pattern** (Cu Kα, PBE cell; the measured cell is 0.1 % smaller in a
  and 0.7 % in c, so measured lines sit slightly higher in angle, (00l) most): (311) at
  42.5° (strongest), (410) at 40.0°, (211) at 36.3°, (001) at 29.0°, (321) at 45.9°,
  (420) at 43.5°. Sc₃Rh₅B₂ has the same pattern with a larger cell (a = 9.432,
  c = 3.087 Å [1]), so scandium on the iron site shows as a shift of all lines to lower
  angle, not as extra lines ([1] plot the cell against x). Lines of Fe₂B or the cubic
  perovskite ScRh₃B mean the melt segregated or the charge was far off.
- **Hazards.** Scandium and boron powders are flammable; arc melting gives intense UV
  light. Rhodium is very expensive and its salts are sensitisers. Nothing here is
  radioactive or acutely toxic.

## 7. What it is good for

No application was found. Its interest is scientific.

- **A test case for designing itinerant magnets by electron count.** The A₂MT₅B₂
  family lets the valence electron count be changed one electron at a time by swapping
  Ru, Rh and Ir, and the magnetic order follows the count as the COHP picture predicts
  [2, 3, 5]. Sc₂FeRh₅B₂, at 65 electrons, is the ferromagnetic reference point of that
  argument.
- **Rare-earth-free magnets.** The same structure type has given semi-hard and hard
  ferromagnets with 5d metals, e.g. Hf₂MnIr₅B₂ (T ≈ 590 K, coercivity 62 kA/m) [4]. The
  rhodium and iridium content makes any of them a laboratory material.

## 8. How this could be wrong

1. **The stability margin means nothing at this resolution.** +1.0 and −1.6 meV/atom in
   two PBE tables, against a boride scatter of about 100 meV/atom and no PBEsol or SCAN
   value to compare. The compound is known; the hull neither supports nor contradicts
   that.
2. **Only one magnetic state was computed.** The database relaxes the ferromagnetic
   state. [2] found it lower than the interchain antiferromagnet by several hundred kelvin
   per cell, but nothing here tests canted, non-collinear or longitudinally fluctuating
   moments, and the competitor Fe₂B is also magnetic. The measured magnetisation is 28 %
   below the PBE moment and behaves oddly between 300 and 650 K [1], which may point to a
   less simple arrangement than the one computed.
3. **Ordering on the iron site.** The real phase sits inside two solid solutions,
   Sc₃₋ₓFeₓRh₅B₂ and Sc₂Fe₁₊ₓRh₅₋ₓB₂ [1]; the refined crystal had Fe fully on 2a, but
   Sc/Fe or Fe/Rh mixing in a given sample changes the moment and T_C.
4. **One measurement.** T_C, the moment and the magnetisation curves come from a single
   polycrystalline sample in one study [1], without corrections and without the neutron
   analysis that was to settle the spin arrangement. The full text of [2] quotes the same
   T_C of about 450 K, but that is the same measurement, not a second one.
5. **Machine-learned properties.** The moduli and harmonic phonons come from
   machine-learned models fitted to PBE; the two estimates of the shear modulus differ by
   30 %.
6. **The family statements rest on one table.** Which Sc₂MRh₅B₂ members exist on the PBE
   hull is a 0 K statement on ordered cells. For Sc₂CrRh₅B₂, made and refined [1] but
   59 meV/atom above the PBE hull, the calculation is wrong, by less than the class
   scatter; whether through magnetism, disorder or the functional was not examined.

## 9. Literature

**Queries** (OpenAlex unless noted): "Sc2FeRh5B2" (2 hits: [4] and a 2003 annual review of
solid-state chemistry, not read); "Ternary rhodium borides A3Rh5B2 Mg Sc quaternary
derivates A2MRh5B2 magnetism" (0); "Nagelschmitz Jung ternary rhodium borides Sc3Rh5B2
Mg3Rh5B2" (Crossref and OpenAlex, 8; the abstract record of [1] and older rhodium boride
papers by Jung); "Ti3Co5B2-type boride iron chains magnetism rhodium scandium" (1, a
thesis on boride magnets, not read); "Sc2FeRh5B2 ferromagnet Mössbauer magnetic properties
scandium rhodium boride" (0); "Mg2FeRh5B2 Sc2MnRh5B2 Ti3Co5B2 type magnetic chains" (0);
"Sc2FeRu5B2 Ti3Co5B2 magnetic boride iron chains" (1, [4]); "first-principles magnetism
A2MRh5B2 rhodium borides iron chains ferromagnetic" (0); "scandium iron rhodium boride
ferromagnetic 450 K" (6, none relevant); "Fokwa Dronskowski Ti2FeRu5-nRhnB2 itinerant
magnetism boride" (Crossref and OpenAlex, 13; [3], [6] and related Fokwa borides);
"Sc2FeRu5-xRhxB2 magnetic iron chains boride" (Crossref and OpenAlex, 10, none relevant);
"Chemically tuning between ferromagnetism and antiferromagnetism iron manganese rhodium
borides" (Crossref and OpenAlex, 9; [5]). Wikipedia: no page for Sc₂FeRh₅B₂, Sc₂FeB₂Rh₅,
scandium iron rhodium boride or Ti₃Co₅B₂.

**Result.** Known: synthesised and structurally refined in 2001 [1], measured
ferromagnetic below about 450 K with 3.3 μB per formula unit [1], and the reference compound of a series of
theoretical and experimental studies of electron-count-controlled magnetism [2–5]. No
later measurement on Sc₂FeRh₅B₂ itself (moment, anisotropy, transport, neutron
diffraction) was found.

1. E. A. Nagelschmitz, W. Jung, R. Feiten, P. Müller, H. Lueken, "Ternary rhodium borides
   A₃Rh₅B₂ (A = Mg, Sc) and quaternary derivatives A₂MRh₅B₂. Preparation, crystal structure
   (M = main group and 3d elements), and magnetism (M = Mn, Fe)", *Z. Anorg. Allg. Chem.*
   627, 523–532 (2001).
   https://doi.org/10.1002/1521-3749(200103)627:3%3C523::AID-ZAAC523%3E3.0.CO;2-E.
   **Full text read.** Its single-crystal structure is in the Crystallography Open
   Database, entry 1510684 (http://www.crystallography.net/cod/1510684.html).
2. G. D. Samolyuk, B. P. T. Fokwa, R. Dronskowski, G. J. Miller, "Electronic structure,
   chemical bonding, and magnetic properties in the intermetallic series
   Sc₂Fe(Ru₁₋ₓRhₓ)₅B₂ from first principles", *Phys. Rev. B* 76, 094404 (2007).
   https://doi.org/10.1103/PhysRevB.76.094404. **Full text read.**
3. B. P. T. Fokwa, H. Lueken, R. Dronskowski, "Rational synthetic tuning between itinerant
   antiferromagnetism and ferromagnetism in the complex boride series
   Sc₂FeRu₅₋ₙRhₙB₂ (0 ≤ n ≤ 5)", *Chem. Eur. J.* 13, 6040–6046 (2007).
   https://doi.org/10.1002/chem.200700128. **Abstract read.**
4. P. Shankhari, "Combined theory and experiment toward designing and preparing itinerant
   magnetic transition metal-rich borides of Ti₃Co₅B₂-type", PhD thesis, University of
   California, Riverside (2019). https://escholarship.org/uc/item/5rc1q41b. **Partly
   read**: abstract, chapter 1 introduction (pp. 1–4), chapter 4 introduction (pp. 55–59)
   and its reference list.
5. R. Dronskowski, K. Korczak, H. Lueken, W. Jung, "Chemically tuning between
   ferromagnetism and antiferromagnetism by combining theory and synthesis in
   iron/manganese rhodium borides", *Angew. Chem. Int. Ed.* 41, 2528–2532 (2002).
   https://doi.org/10.1002/1521-3773(20020715)41:14%3C2528::AID-ANIE2528%3E3.0.CO;2-6.
   **Abstract read.**
6. B. P. T. Fokwa, H. Lueken, R. Dronskowski, "Rational design of complex borides –
   one-electron-step evolution from soft to semi-hard itinerant ferromagnets in the new
   boride series Ti₂FeRu₅₋ₙRhₙB₂ (1 ≤ n ≤ 5)", *Eur. J. Inorg. Chem.* 2011, 3926–3930.
   https://doi.org/10.1002/ejic.201100315. **Abstract read.**

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, quoted structure, moments,
  charges), `energy_runs_pbe_mp`, `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2`
  (machine-learned elastic tensor and harmonic phonons). The compound is not in the
  PBEsol or SCAN tables, nor in the group's DFPT calculations.
- **Tools.** The group's reaction-graph tools (hull, routes, firing window, contact,
  margin at temperature, calorimetric error), tuga-sp property models, pymatgen,
  POV-Ray. The phase-diagram section and the family use the PBE table; routes, contact,
  the composition window and the margin at temperature use the hull built on the
  Materials-Project-settings table.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
