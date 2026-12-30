# Pd₂ScSn — a Heusler superconductor with a 2 K transition

*A Material a Day · entry 60 · 30 December 2026 · status: **known***

> **In one paragraph.** Pd₂ScSn (often written ScPd₂Sn) is a cubic Heusler compound of
> the L2₁ type. Palladium forms a simple cubic lattice and scandium and tin alternate
> in its cube centres. It has been known since at least 1984 and becomes
> superconducting at about 2.0–2.25 K. In every Alexandria table it sits on the convex
> hull, 59–78 meV/atom below its competitors. It is made by arc-melting the three
> metals under argon and annealing the button at 750–1000 °C. The point of this entry
> is the calibration. The PBE cell is 1.4 % too long and the PBEsol cell 0.2 % too short.
> The computed electron-phonon coupling gives an Allen–Dynes Tc of 1.6–3.0 K, which
> brackets the measured value, but the same calculation puts Pd₂ScSn above Pd₂LuSn,
> and experiment puts it below.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed | measured |
|---|---|---|
| Formula | Pd₂ScSn (database: ScSnPd2) | |
| Alexandria id | `agm002354582` (PBE table) | |
| Space group | Fm3̄m (no. 225), Z = 4 | Fm3̄m, L2₁ [1–3] |
| Cell a | 6.593 Å (PBE); 6.491 Å (PBEsol, phonon run) | 6.5021(8) Å [1]; 6.509 Å [2]; 6.503 Å [3] |
| Deviation from 6.5021 Å | PBE +1.40 %, PBEsol −0.17 % | |
| Volume, density | 71.66 Å³ per formula unit, 8.73 g cm⁻³ (PBE cell) | 9.10 g cm⁻³ from the cell of [1] |
| Structure type | Heusler, Cu₂MnAl (L2₁); database label ABC2_cF16_225_a_b_c | |
| Formation energy | −0.858 eV/atom (PBE) | not found |
| Valence electrons | 27 per formula unit (6.75 per atom) | as counted in [1] |

PBE is known to run 0.5–2 % long, and this compound is at the long end of that range;
PBEsol is within 0.2 %. The three measured cells agree to 0.1 %.
The CIF is [`ScSnPd2.cif`](ScSnPd2.cif); all numbers are in [`structure.json`](structure.json).
No Wikipedia page about this compound was found.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Pd-Sc-Sn phase diagram at 0 K">
</picture>

The computed Pd–Sc–Sn triangle at 0 K (PBE table). It holds 24 hull phases, four of
them ternary. To keep the crowded Pd–Sc edge readable, Pd₈Sc, Pd₅Sc, Sc₃Pd₇ and Sc₃Pd₄
are drawn as dots without labels; they are all in the table behind the figure
([`phase_diagram.json`](phase_diagram.json)).

| ternary phase | Pd : Sc : Sn | formation energy (meV/atom) |
|---|---|---|
| Pd₆ScSn | 6 : 1 : 1 | −675 |
| **Pd₂ScSn** | 2 : 1 : 1 | −858 |
| ScPdSn | 1 : 1 : 1 | −836 |
| Sc₂Pd₂Sn | 2 : 2 : 1 | −863 |

- **Neighbours.** Pd₂ScSn has tie lines to Pd₂Sn, PdSn, PdSn₂, ScPdSn, Sc₂Pd₂Sn and to
  three Pd–Sc phases: Pd₃Sc, Sc₃Pd₇ and Pd₂Sc. It sits near the middle of the Pd-rich
  half of the triangle.
- **What it decomposes into if it is pushed.** The competing assemblage on the hull used
  for reactions is 0.571 ScPdSn + 0.429 PdSn + 0.143 Sc₃Pd₇; these are the phases to
  look for if a sample is off-stoichiometric or under-annealed.
- **The edges.** The Pd–Sn edge shows Pd₆Sn, Pd₃Sn, Pd₂Sn, PdSn, PdSn₂ and PdSn₄; the
  Sc–Sn edge Sc₅Sn₃, Sc₆Sn₅ and ScSn₂; the Pd–Sc edge eight phases from Pd₈Sc to Sc₂Pd.
  No measured isothermal section of Sc–Pd–Sn was retrieved, so whether the other
  ternary phases exist was not checked here.

## 3. Structure

![structure](structure.png)

| site | Wyckoff | x, y, z | coordination (PBE) |
|---|---|---|---|
| Sn | 4a | 0, 0, 0 | 8 Pd at 2.855 Å (cube), then 6 Sc at 3.297 Å |
| Sc | 4b | ½, 0, 0 | 8 Pd at 2.855 Å (cube), then 6 Sn at 3.297 Å |
| Pd | 8c | ¼, ¾, ¾ | 4 Sc + 4 Sn at 2.855 Å (tetrahedra of each) |

- **A palladium cube lattice.** The eight Pd atoms of the cell form a simple cubic
  lattice of edge a/2 = 3.30 Å. Every cube is centred, alternately by Sc and by Sn,
  so Sc and Sn together form a rock-salt arrangement. Left: an oblique view of one
  cell; right: the view down a.
- **Bonding.** Only Pd–Sc and Pd–Sn contacts are short (both 2.855 Å by symmetry).
  Pd–Pd, Sc–Sn and Sc–Sc distances are 3.30 Å or longer.
- **Order.** The two cube-centre sites are distinguished only by which atom sits there.
  If Sc and Sn mixed on them, the compound would become B2-like and the (111) line would
  vanish. According to the abstract of a 1984 Iowa State thesis on the same compounds [6], the
  cell and Tc of these compounds depend on disorder and rise to a maximum after two
  days of annealing, which suggests that as-cast samples are partly disordered.
- **Polymorphs.** The next structure of this composition in the PBE table is a hexagonal
  P6₃/mmc cell 57 meV/atom higher (62 in the Materials-Project-settings table, 38 in
  SCAN). The cubic Heusler structure is the lowest in all three.

**The family.** The same structure appears for Pd₂RSn with R = Sc, Y and the heavy
lanthanides Tb–Lu [2, 3]. In the PBE table it is on the hull for Pd₂LuSn (37 meV/atom
deep) and on the hull for the Sc-for-Sn relatives Pd₂ScIn (81) and Pd₂ScAl (36), but
not for two other measured superconductors of the family: Pd₂YSn (Tc 4.7 K [1]) is
19 meV/atom above the hull, below a hexagonal P6₃/mmc polymorph of the same
composition, and Pd₂ScPb (Tc 2.4 K, listed in [1]) is 35 meV/atom above. Both are made
as Heusler phases, so the PBE ordering is off by about 20–35 meV/atom in this family;
that is a useful scale for reading the margins in section 5.

## 4. Computed properties

Pd₂ScSn is a non-magnetic metal in every table (moment below 0.001 μ_B). The full
property set is in [`properties.json`](properties.json) and the phonon lookup in
[`phonons.json`](phonons.json).

### Electronic structure

| property | computed | measured | comment |
|---|---|---|---|
| Density of states at E_F (states eV⁻¹ per formula unit, both spins) | 2.07 (PBE), 1.76 (PBEsol), 1.63 (SCAN) | 1.79 [1] | The measured value is not direct: [1] obtained it from γ and the McMillan λ |
| Sommerfeld coefficient γ (mJ mol⁻¹ K⁻²) | 4.9 bare (PBE N(E_F)); 8.1 with the computed λ = 0.67 | 6.6(2) [1] | γ = (π²/3)k_B² N(E_F)(1 + λ); computed 23 % high with PBE |
| Band gap | 0 | metal | |

The calculations here do not include spin–orbit coupling. A conference paper on the
Fermi surface of this compound [7] (abstract only) reports that spin–orbit coupling
matters for the bands that cross E_F.

### Lattice dynamics and electron-phonon coupling (PBEsol, DFPT)

These numbers come from the group's Quantum ESPRESSO calculation with the PBEsol
functional on a PBEsol-relaxed cell (a = 6.491 Å). The rest of the entry is PBE.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phonons_dark.png">
  <img src="phonons_light.png" width="640" alt="Phonon dispersion, projected phonon DOS and Eliashberg function of Pd2ScSn (PBEsol)">
</picture>

| property | computed (PBEsol) | measured |
|---|---|---|
| Dynamical stability | stable: no imaginary modes | — |
| Top of the phonon spectrum | 232 cm⁻¹ (Sc modes) | not found |
| Debye temperature | 264 K (θ_D from the second moment of the phonon DOS) | 277(1) K, specific heat [1] |
| λ | 0.67 | 0.52 (McMillan inversion, μ* = 0.13 [1]) |
| ω_log | 92.6 K | — |
| Allen–Dynes Tc, μ* = 0.10 → 0.16 | 3.0 → 1.6 K | 2.0 K [1]; 2.25 K midpoint [2] |
| dTc/dP | not computed | −1.45 × 10⁻⁵ K bar⁻¹ [2] |
| Upper critical field μ₀H_c2(0) | not computed | 0.26 T [1] |

- **Three groups of modes.** The projected DOS separates by mass: Pd dominates
  everything below 110 cm⁻¹, Sn the band at 120–165 cm⁻¹, and the light Sc atom the
  top band at 205–233 cm⁻¹. One transverse acoustic branch is soft, dipping to about
  30 cm⁻¹ between Γ and K.
- **Where the coupling is.** The running λ(ω) in the right panel reaches about 0.6 by
  110 cm⁻¹: nearly all of the coupling comes from the Pd-dominated low-frequency modes.
  This is in line with the reading of [2], where the pressure dependence of Tc was
  explained by stiffening of the palladium sublattice.
- **Calibration.** The measured Tc lies inside the computed range 1.6–3.0 K, closest
  to μ* ≈ 0.13–0.14 (2.0–2.5 K). The λ from experiment (0.52) is not a measurement but
  an inversion of McMillan's formula with an assumed μ*, so the 0.15 difference from the
  computed 0.67 is not by itself an error of the calculation. λ also depends on the
  smearing used for the Fermi-surface average: 0.89 at 0.005 Ry, 0.67 at the value
  adopted, 0.64 at 0.05 Ry.
- **The family test.** The same set has Pd₂YSn and Pd₂LuSn. Computed (μ* = 0.10 →
  0.16): Pd₂YSn λ = 1.37, Tc 6.0 → 4.7 K (measured 4.7 K [1]); Pd₂LuSn λ = 0.60, Tc 2.2
  → 1.0 K (measured 2.8 K [1], 3.0 K [2]); Pd₂ScSn 3.0 → 1.6 K (measured 2.0–2.25 K).
  The calculation gets the leader right but swaps Sc and Lu. With differences of 1 K
  between the compounds, that is within what an isotropic Allen–Dynes estimate can be
  trusted for, and no more.

The calculation is isotropic: it averages the coupling over the Fermi surface and would
miss a multi-gap superconductor (it gives 17 K for MgB₂, measured 39 K). It contains
no spin fluctuations, which in a Pd-rich compound could lower Tc; that is general
knowledge about palladium, not a result here.

### Mechanical (machine-learned, tuga-sp, PBE cell)

| | bulk modulus | shear modulus | Young's modulus |
|---|---|---|---|
| GPa | 123 | 34 | 94 |

These are screening estimates; no measured modulus was found. [2] used an assumed bulk
modulus of 125 GPa, which the estimate happens to match, but that number was not a
measurement either. A shear-to-bulk ratio of 0.28 is low, the signature of a ductile
metal in the usual Pugh reading. tuga-sp also returns λ = 0.68 and Tc = 3.1 K, but it
was trained on the same kind of DFPT data and is not an independent check.

### Not computed

Seebeck and transport tables are not meaningful for a metal and are not quoted. No
hybrid-functional or spin–orbit band structure, no anharmonic phonons, no
calculation of site disorder.

## 5. Is it stable?

| | value |
|---|---|
| Distance above the hull, PBE table | 0 (on the hull); 73.6 meV/atom below its competitors |
| Distance above the hull, Materials-Project-settings table | 0; 78.0 meV/atom below |
| SCAN table | 0; 58.8 meV/atom below |
| Margin at temperature (hull used for reactions, phonons) | −95 (300 K), −138 (1073 K), −150 (1273 K), −162 (1500 K) meV/atom; phonon scatter for the class up to 15 meV/atom |
| Error of the formation energy for this class | intermetallics are not in the calorimetric survey; the largest scatter of any class in it is 116 meV/atom |

The three tables agree that Pd₂ScSn is on the hull, by 59–78 meV/atom. Measured
against the largest class scatter in the survey (116 meV/atom) the margin is not
resolved, and within the family PBE misplaces two known Heusler superconductors by
20–35 meV/atom (section 3). The margin grows when heated, because the competitors lose
more free energy than the compound gains. The compound has been made by three groups
[1–3]; that is the stronger evidence, and the computed margin is consistent with it.

## 6. How to make it

### As it is made

| ref | charge | melting | anneal | result |
|---|---|---|---|---|
| [1] | Sc, Pd, Sn metals | arc, ultra-pure Ar, Zr getter | evacuated silica, 750 °C, two weeks, brine quench | single phase, a = 6.5021 Å, Tc 2.0 K |
| [2] | Sc, Pd, Sn (Pd and Sn pre-melted into spheres) | arc, Zr-gettered Ar | silica under partial Ar, 900–1000 °C, several days | no impurity lines, a = 6.509 Å, Tc 2.25 K |
| [3] | elements (the paper's recipe is for the Tb–Yb members) | arc, purified Ar, remelted | Ta foil in vacuum, 800 °C, 7 days | single phase |

### What the hull proposes

- **Routes.** 653 by-product-free routes from phases of the Pd–Sc–Sn system. Ranked by
  fewest reagents then least driving force, the first are 0.8 ScPdSn + 0.2 Pd₆ScSn
  (−89 meV/atom), 0.5 Sc₂Pd₂Sn + 0.5 Pd₂Sn (−122) and ScPd + PdSn (−161). The direct
  reaction of the elements releases −871 meV/atom; Pd₂Sc + Sn releases −188.
- **Comparison with practice.** Nobody makes an intermetallic like this from
  pre-made ternary phases; the published route is the elements, melted. The hull's
  ranking is designed for powder reactions and does not apply to a melt. What carries
  over is the list of impurities: a Sc-rich charge (Sc 1.05) gives Sc₂Pd₂Sn, a Sn-poor
  charge (Sn 0.9) gives Pd₂Sc, extra Sn gives ScPdSn + PdSn₂, and extra Pd gives
  Pd₆ScSn. Each element has a window of 0.57–1.17 eV in chemical potential within
  25 meV/atom, so the compound tolerates small weighing errors but will show the
  neighbouring phase.
- **Firing window.** The lower end for a solid-state reaction is the Tammann temperature
  of palladium, 914 K; the published anneals at 1023–1273 K sit above it. No measured
  melting point of Pd₂ScSn was found. A machine-learned estimate gives 1252 ± 220 K,
  which the 900–1000 °C anneals of [2] put at or below the real value; the estimate is
  probably low. For a powder route, tin melts at 505 K and is the first reagent to
  go liquid.
- **Container and atmosphere.** Inert at 0 K: Ta, W, Mo, Cu (the arc hearth), Fe, Ag,
  BN, BeO and graphite. Reactive on paper: silica (−137 meV/atom, to Pd₂Si + PdSn₂ +
  Sc₂Si₂O₇), alumina (−103), MgO and CaO (weakly), Pt (−315) and Au (−79). The published
  anneals in silica worked, which says the reaction with silica is slow at
  750–1000 °C; the Ta wrapping of [3] avoids the question. Oxygen, water, CO₂, nitrogen
  (to ScN) and hydrogen (to ScH₃) all attack it: argon or vacuum only.
- **Metathesis (tested).** On paper it works: ScCl₃ + 2 Pd + Sn + 3 Li → Pd₂ScSn +
  3 LiCl (−598 meV/atom), the same with Na → NaCl (−584), and 2 ScF₃ + 4 Pd + 2 Sn +
  3 Ca → 2 Pd₂ScSn + 3 CaF₂ (−624). LiCl, NaCl and CaF₂ each coexist with the product.
  The by-product is a salt that could be washed out, but these are reductions with an
  alkali or alkaline-earth metal that also alloys with Pd and Sn; for a compound that
  can simply be melted from the elements there is no reason to prefer them.
- **No reservoir route** is needed: closed routes exist.

**Powder lines** (Cu Kα, measured cell 6.5021 Å; PBE cell in brackets):

| hkl | 2θ (°) | intensity |
|---|---|---|
| 111 | 23.70 (23.37) | 9 |
| 200 | 27.43 (27.05) | 2 |
| 220 | 39.19 (38.62) | 100 |
| 400 | 56.62 (55.77) | 17 |
| 422 | 71.02 (69.89) | 34 |

The weak (111) line measures Sc/Sn order on the cube centres; if it is missing or weak
compared with (220), the sample is disordered. Extra lines near the strong
reflections of PdSn, ScPdSn or Pd₂Sc mean the composition is off in the directions
listed above.

**Hazards.** None beyond those of arc-melting (ultraviolet, hot metal). Scandium metal
oxidises in air and is handled under argon; palladium and tin are of low toxicity.
These are general knowledge, not retrieved.

## 7. What it is good for

Pd₂ScSn is a reference material in the study of superconducting Heusler compounds:
[1] uses it as one of seven compounds in which ln Tc follows −1/λ, and [2] for the
pressure dependence of Tc. A 2018 preprint [5] (abstract read) proposes, from
calculations, that the LnPd₂Sn compounds (Ln = Sc, Y, Lu) have topologically non-trivial
bands with surface states crossing E_F and could host surface topological
superconductivity by proximity; that is a proposal, not a measurement. No practical use
was found.

## 8. How this could be wrong

- **Tc is an isotropic estimate on a PBEsol cell.** It agrees with experiment here, but
  for Pd₂LuSn the same method is 0.6–1.8 K low and the Sc/Lu order comes out reversed.
  Agreement for one compound is not validation.
- **λ depends on the smearing**, from 0.64 to 0.89 over the range in the calculation;
  the adopted 0.67 is one choice.
- **The measured λ and N(E_F) are not direct.** Both come from McMillan's formula with
  an assumed μ* [1]; the comparison in section 4 is between two models, anchored by
  the measured Tc, γ and Debye temperature.
- **No spin–orbit coupling** in any of the calculations, although [7] reports that it
  matters for the Fermi surface.
- **Site disorder.** The calculations assume perfect L2₁ order. Measured cells and Tc
  depend on annealing [6], and some Sc/Sn or Pd anti-site disorder is likely in real
  samples.
- **The stability margin** (59–78 meV/atom) is smaller than the largest class error
  in the survey, and PBE gets the hull wrong by 20–35 meV/atom for two members of this
  family. The compound's existence rests on the experiments, not the margin.
- **Melting point unknown.** The 1252 K estimate is probably low (section 6).

## 9. Literature

**Queries** (OpenAlex unless noted): "Pd2ScSn Heusler superconductivity" (0 hits);
"superconductivity ternary palladium Heusler alloys Pd2RSn Sc Y Lu" (0); "Pd2ScSn"
(OpenAlex, Crossref, arXiv: 0); "ScPd2Sn" (OpenAlex, Crossref, arXiv: 5, references 5
and 7 among them); "Heusler superconductors palladium tin rare earth scandium" (13,
none on this compound); "superconductivity ternary Heusler compounds Pd2YSn Pd2ScSn"
(Crossref: 10, including [2] and [4]); titles of [1], [2] and [3] (found each); "Sc-Pd-Sn
ternary system phase equilibria" (10, none on this system). Spelling matters: the
compound is indexed as ScPd₂Sn, and searches on Pd₂ScSn found nothing.

**Result.** Known since at least 1984 [2], with structure, Tc and pressure dependence measured
by several groups.

1. T. Klimczuk, C. H. Wang, K. Gofryk, F. Ronning, J. Winterlik, G. H. Fecher et al.,
   "Superconductivity in the Heusler family of intermetallics", *Phys. Rev. B* 85,
   174505 (2012), https://doi.org/10.1103/physrevb.85.174505. *Read: full text
   (accepted manuscript). Synthesis, a, Tc, γ, Debye temperature, λ, N(E_F), H_c2.*
2. M. J. Johnson and R. N. Shelton, "Pressure effects on the superconductivity of
   ternary rare earth palladium Heusler alloys", *Solid State Commun.* 52, 839 (1984),
   https://doi.org/10.1016/0038-1098(84)90252-7. *Read: full text. Synthesis, a, Tc,
   dTc/dP; the Debye temperature in its table is an estimate.*
3. S. K. Malik, A. M. Umarji and G. K. Shenoy, "Magnetic and Mössbauer studies on
   rare-earth-containing Heusler alloys Pd₂RSn (R = Tb–Yb)", *Phys. Rev. B* 31, 6971
   (1985), https://doi.org/10.1103/physrevb.31.6971. *Read: full text except its Table I,
   which did not come through; the cell 6.503 Å is from the Crystallography Open
   Database record of this paper (COD 1522424). The paper states that the Sc compound
   is superconducting.*
4. J. H. Wernick, G. W. Hull, T. H. Geballe et al., "Superconductivity in ternary
   Heusler intermetallic compounds", *Mater. Lett.* 2, 90 (1983),
   https://doi.org/10.1016/0167-577x(83)90043-5. *Read: searched in full text for this
   compound; it does not mention it. Cited for the family only.*
5. P.-J. Guo, J. Zhang, H.-C. Yang et al., "LnPd₂Sn (Ln = Sc, Y, Lu) class of Heusler
   alloys for topological superconductivity", arXiv:1811.06401 (2018),
   https://doi.org/10.48550/arxiv.1811.06401. *Read: abstract.*
6. M. Johnson, "Superconductivity in ternary rare earth palladium Heusler compounds",
   thesis, Iowa State University (1984),
   https://dr.lib.iastate.edu/bitstreams/aceb05a3-332f-476a-acaf-5dadbd6c29d6/download.
   *Read: abstract (cell and Tc rise to a maximum after two days of annealing).*
7. P. V. Sreenivasa Reddy, G. Vaitheeswaran and V. Kanchana, "Fermi surface study of
   ScAu₂(Al, In) and ScPd₂(Sn, Pb) compounds", *AIP Conf. Proc.* (2015),
   https://doi.org/10.1063/1.4918015. *Read: abstract.*
8. A. M. Umarji, S. K. Malik and G. K. Shenoy, "Structural transformation studies on the
   rare earth containing Heusler alloys Pd₂RESn", *Solid State Commun.* (1985),
   https://doi.org/10.1016/0038-1098(85)90484-3. *Read: metadata only (title); not used
   for any statement.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, density of states, the
  reference), `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol) and `energy_runs_scan`.
  Reaction energies, routes, contact, firing window and margins at temperature come from
  the hull and reaction table built on `energy_runs_pbe_mp` (the `reactions` tools of
  the group's `reaction_graph` repository). Phonons and electron-phonon coupling: the
  group's Quantum ESPRESSO DFPT set (PBEsol), run `ScPd2Sn_agm002354582`, and the runs of
  Pd₂YSn (`agm002359424`) and Pd₂LuSn (`agm002350840`) for the family comparison.
  Measured cells from [1–3]; powder lines computed with pymatgen.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/plot.py`, `tools/card.py`; tuga-sp
  for the machine-learned moduli; the melting-point estimate from the `reactions` tools.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
