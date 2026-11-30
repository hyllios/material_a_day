# Ir₃Nb — a cubic iridium–niobium intermetallic that the calculations would rather stack hexagonally

*A Material a Day · entry 38 · 30 November 2026 · status: **known***

> **In one paragraph.** Ir₃Nb is a known intermetallic. It has been reported since 1959 in
> the cubic Cu₃Au (L1₂) structure, and since the late 1990s it has been studied as the
> hardening phase of iridium-based "refractory superalloys". It is made by arc-melting the
> elements under argon, then annealing at 2000 °C or growing single crystals in a
> floating-zone furnace. The calculations agree that it is very
> stable, 340–430 meV/atom below its neighbours in the Ir–Nb phase diagram. They do **not**
> agree with experiment about its structure. The lowest computed structure stacks the same
> close-packed Ir₃Nb layers in a nine-layer sequence (BaPb₃ type, R3̄m). The measured cubic
> stacking lies 7–9 meV/atom higher in PBE and PBEsol. Two published PBE studies found the
> same with other hexagonal stackings, and one of them showed by electron diffraction that
> the cubic form persists down to 8 K. A gap that small is beyond what these calculations can
> settle. Harmonic phonons favour the cubic stacking more and more as the temperature rises,
> enough to bring it down to the lowest free energy at about 900–1100 K, so the cubic form
> may be a high-temperature phase that is kept on cooling. That is a suggestion, not a
> result. The measured elastic constants are 3–8 % stiffer than the computed ones.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed lowest (PBE) | measured |
|---|---|---|
| Formula | NbIr₃ (stored), Ir₃Nb (as metallurgists write it) | Ir₃Nb |
| Alexandria id | `agm010138068` (PBE table) | L1₂ form: `agm001830384` |
| Space group | R3̄m (no. 166), Z = 9 (hexagonal cell) | Pm3̄m (no. 221), Z = 1 [1, 2] |
| Cell | a = 5.578 Å, c = 20.262 Å | a = 3.893 Å [1]; 3.89 Å [2] (3.886 Å as quoted from [2] in [7]) |
| Volume per formula unit | 60.67 Å³ | 59.0 Å³ [1] |
| Density | 18.33 g cm⁻³ | |
| Structure type | BaPb₃ type (nine-layer close-packed stacking) | Cu₃Au, L1₂ |
| Formation energy | −0.606 eV/atom (PBE) | |
| Melting point | | 2435 °C [6]; 2708 K [7] |

The measured cell is that of the L1₂ form; the same form in the PBE table has
a = 3.929 Å (**+0.9 %** against 3.893 Å, +1.1 % against 3.886 Å) and in the PBEsol table
a = 3.887 Å (**−0.15 %** and +0.02 %). PBE cells of
5d intermetallics usually come out about 1 % long, and PBEsol usually lands close to
experiment. This compound follows that pattern. The CIF is [`NbIr3.cif`](NbIr3.cif); all
numbers are in [`structure.json`](structure.json).

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Ir–Nb convex hull (PBE table)">
</picture>

| phase on the PBE hull | formation energy (meV/atom) | structure |
|---|---|---|
| Ir | 0 | fcc |
| **Ir₃Nb** | **−606** | BaPb₃ type (R3̄m) |
| Nb₂Ir | −463 | σ phase (P4₂/mnm, 30 sites) |
| Nb₃Ir | −414 | A15 (Cr₃Si type) |
| Nb₁₅Ir | −105 | ordered bcc superstructure |
| Nb | 0 | bcc |

- **Ir₃Nb is the deepest phase in the system**, and its tie lines run to Ir on one side and
  to Nb₂Ir (σ) on the other. In the PBE table nothing at 1 : 1 is on the hull: the lowest
  NbIr structure (P4/mmm, CuAu type) is 7 meV/atom above it.
- **The Materials-Project-settings table** puts NbIr on its hull, so there Ir₃Nb's
  neighbours are Ir and NbIr. Either way, Ir₃Nb is 340 (that table) to 432 meV/atom
  (PBE table) below the phases it would have to split into.
- **The Ir-rich side** matters for applications. Ir₃Nb shares a tie line with fcc iridium,
  so the two coexist. Alloys in that two-phase field are the "refractory superalloys" of
  section 7 [3, 4].
- Nb₁₅Ir is almost certainly a computed ordering of the bcc Nb solid solution, not a
  separate compound. It does not touch Ir₃Nb.

## 3. Structure

![structure](structure.png)

*Nine-layer cell of the computed structure seen along a: Nb gold, Ir blue. Every
horizontal row is one close-packed Ir₃Nb layer seen edge-on.*

**One layer, three stackings.** All the competing structures are built from the same
layer: a close-packed triangular net in which each Nb is surrounded by six Ir and each Ir by
two Nb and four Ir. The structures differ only in how successive layers are stacked:

| stacking | structure type | sequence | PBE (meV/atom above lowest) | PBE/MP | PBEsol | SCAN |
|---|---|---|---|---|---|---|
| nine-layer | BaPb₃ type, R3̄m (`agm010138068`) | hhc | **0** | **0** | not computed | not computed |
| two-layer | Ni₃Sn type, D0₁₉, P6₃/mmc (`agm002166822`) | h | 0.7 | 6.5 | **0** | **0** |
| four-layer | TiNi₃ type, D0₂₄ (`agm008332989`) | hc | not in table | 8.4 | not computed | not computed |
| three-layer | **Cu₃Au, L1₂** (measured) (`agm001830384`) | c | 7.3 | 8.4 | 8.7 | 0.7 |

(h: a layer whose two neighbours are the same, as in hcp; c: one whose neighbours differ,
as in fcc.) In every stacking, each Nb has twelve Ir neighbours and no Nb neighbour, so the
nearest-neighbour shell is the same. Only the second shell changes, which is why the
energies are so close.

**Sites of the computed structure.**

| site | Wyckoff | x, y, z | coordination |
|---|---|---|---|
| Nb1 | 3a | 0, 0, 0 | 12 Ir at 2.78–2.79 Å (cuboctahedron) |
| Nb2 | 6c | ⅓, ⅔, 0.886 | 12 Ir at 2.74–2.82 Å (anticuboctahedron) |
| Ir1 | 9e | ½, 0, 0 | 8 Ir + 4 Nb, 2.75–2.82 Å |
| Ir2 | 18h | 0.503, 0.497, 0.777 | 8 Ir + 4 Nb, 2.73–2.79 Å |

The L1₂ form has one Nb on a cuboctahedral site (12 Ir at 2.778 Å in PBE) and one Ir site
(8 Ir + 4 Nb).

**Family.** The same layer builds the L1₂ phases Ir₃Ti, Ir₃V, Ir₃Zr, Ir₃Hf and Ir₃Ta, and
the hexagonal D0₁₉ phases Ir₃Mo and Ir₃W. Hart et al. [5] list these as measured (L1₂ for Ti,
Zr, Hf, V, Nb, Ta; D0₁₉ for Mo, W). In their calculations Ir₃Nb and Ir₃Ta come out in another
hexagonal stacking, the six-layer Co₃V type, 9 and 2 meV/atom below the measured L1₂, and
Ir₃V in D0₁₉, 21 meV/atom below it. Okamoto et al. [7] compared only L1₂ and D0₁₉ (PBE,
VASP) and found D0₁₉ lower by 8 meV/atom; the Alexandria PBE table gives 6.6 meV/atom for
the same pair, and PBEsol 8.7. Ir₃Nb sits on the border between the cubic and
hexagonal halves of this family, and PBE puts it slightly on the hexagonal side.
The Co₃V-type stacking of Ir₃Nb is not in the Alexandria PBE table, so we cannot say
whether it is lower still than the nine-layer one.

## 4. Computed properties

Ir₃Nb is a non-magnetic metal in every structure computed.

| property | nine-layer (`agm010138068`) | L1₂ (`agm001830384`) | source |
|---|---|---|---|
| PBE gap | 0 (metal) | 0 | PBE table |
| Magnetic moment | 0 | 0 | PBE table |
| DOS at E_F (as stored, per cell) | 5.23 (12 atoms) | 1.71 (4 atoms) | PBE table |
| Bulk modulus B | 311 GPa | 313 GPa | machine-learned (tuga-sp) |
| Shear modulus G | 198 GPa | 211 GPa | machine-learned |
| Young's modulus E | 484 GPa | 510 GPa | machine-learned |
| B, G, E (Voigt–Reuss–Hill) | 312, 186, 466 GPa | 318, 197, 490 GPa | elastic tensor from the EquFlashV2 potential |
| L1₂ elastic constants C₁₁, C₁₂, C₄₄ | | 511, 222, 242 GPa | same |
| Highest phonon frequency | 239 cm⁻¹ | 246 cm⁻¹ | EquFlashV2 harmonic phonons |
| Dynamically stable | yes | yes | same |

- **Per atom the two densities of states at the Fermi level are the same** (0.44 and 0.43
  per atom as stored): the stacking hardly changes the electronic structure near E_F.
- **Elastic constants, computed against measured.** Okamoto et al. [7] measured the
  single-crystal elastic constants of stoichiometric Ir₃Nb at room temperature by
  rectangular-parallelepiped resonance. Against the L1₂ values (GPa; deviation of the
  computed value from the measured one):

  | | C₁₁ | C₁₂ | C₄₄ | B | G | E | G/B | Poisson's ratio |
  |---|---|---|---|---|---|---|---|---|
  | measured, 300 K [7] | 555 | 228 | 258 | 337 | 215 | 531 | 0.64 | 0.237 |
  | EquFlashV2 tensor, 0 K | 511 (−7.9 %) | 222 (−2.6 %) | 242 (−6.2 %) | 318 (−5.6 %) | 197 (−8.4 %) | 490 (−7.7 %) | 0.62 | 0.243 |
  | tuga-sp | | | | 313 (−7.1 %) | 211 (−1.9 %) | 510 (−4.0 %) | 0.67 | |

  Every computed modulus is low, by 2–8 %, inside the 10 % these models usually carry. The
  comparison is 0 K against 300 K; thermal softening would only widen the gap, so the
  computed values err on the soft side, as expected from a PBE-fitted model whose cell is
  about 1 % long. The shape of the tensor is right: the Zener anisotropy 2C₄₄/(C₁₁ − C₁₂)
  is 1.67 computed against 1.58 measured, and the Cauchy pressure C₁₂ − C₄₄ is −20 GPa
  against −30 GPa. G/B above 0.57 and the negative Cauchy pressure point to brittleness,
  as [7] note; yet their single crystals deformed plastically in compression at all
  temperatures from 77 to 1773 K.
- **Lattice dynamics and electron–phonon coupling.** No DFPT calculation exists for the
  nine-layer or the L1₂ structure. Two other stackings of the same composition were
  computed (Quantum ESPRESSO, **PBEsol** functional, PBEsol-relaxed cells, isotropic
  Allen–Dynes formula): the D0₁₉ form (a = 5.519, c = 4.430 Å) gives λ = 0.23,
  ω_log = 231 K, top of the spectrum 255 cm⁻¹, and Tc = 0.003 K for μ* = 0.10 (zero for
  μ* = 0.12–0.16). The four-layer form gives λ = 0.24, ω_log = 225 K, top 249 cm⁻¹,
  Tc = 0.008 K. Both are dynamically stable. The machine-learned prediction for the stored
  structures agrees (λ = 0.23–0.24, Tc ≈ 0.001 K). Superconductivity at measurable
  temperatures is not expected. We found no measured Tc.
- **Measured plasticity: two studies that disagree.** Yamabe-Mitarai et al. [6] compressed
  polycrystals (Ir–25 at.% Nb, 50 µm grains) from −196 to 1200 °C. The 0.2 % flow stress
  fell from −196 °C to room temperature, rose to a peak of about 400 MPa at 800 °C (the
  "anomalous flow stress" familiar from Ni₃Al) and fell above. In TEM, a⟨110⟩ dislocations
  in samples deformed at 600 and 1200 °C split into a/3⟨211⟩ partials bounding a
  **superlattice intrinsic stacking fault** (SISF); at room temperature that splitting and
  a complex-fault splitting could not be told apart. Okamoto et al. [7] repeated the work
  on floating-zone single crystals from 77 to 1773 K and found otherwise. The critical
  resolved shear stress for (111)[1̄01] slip is about 40 MPa at room temperature, the same
  for two orientations, and depends only weakly on temperature, with no anomalous rise.
  Dislocations at 77 and 873 K split into a/2⟨110⟩ partials bounding an **antiphase
  boundary** (APB), not an SISF, and lie smoothly curved on (111), as in a plain fcc metal.
  [7] suggest that the polycrystals of [6], which broke along grain boundaries at 77 K and
  room temperature, account for the difference. The single-crystal study is the more
  controlled of the two; nothing we read reconciles them.
- **Fault energies, measured and computed** [6, 7]. The APB energy on (111) from the
  splitting width is 276 ± 35 mJ m⁻² at 77 K and 219 ± 25 mJ m⁻² at 873 K [7]. PBE
  supercells give 714 mJ m⁻² [7] (855 by Kontsevoi et al. [10], as quoted in [7]), 2.6 times
  the measured value. The fault energies [6] derived from their splitting widths, read as
  SISFs and using the modulus of pure Ir for lack of one for Ir₃Nb, are 425, 189 and
  87 mJ m⁻² at room temperature, 600 and 1200 °C. The SISF energy is compared with the
  polymorph energies in section 5.
- **Not computed:** dielectric response and transport (a metal),
  the PBEsol and SCAN energies of the nine-layer structure, and DFPT
  phonons of the nine-layer and L1₂ structures (so no dispersion is shown here). The
  thermal expansion measured from 100 to 520 K in [7] is in their supplement, which was not
  read.

## 5. Is it stable?

| quantity | value |
|---|---|
| Depth below competitors, PBE table (`energy_runs_pbe`) | **432 meV/atom** (against Ir + Nb₂Ir) |
| Distance to the hull, Materials-Project-settings table | on the hull, **340 meV/atom** below Ir + NbIr |
| Margin at temperature (Materials-Project-settings hull) | −330, −293, −266, −251 meV/atom at 300, 1273, 1773, 2000 K, against NbIr + 2 Ir; phonon scatter for this class ±15 meV/atom |
| Class error of the formation energy | intermetallics are not in the calorimetric survey; the largest scatter of any class in it is 116 meV/atom |

**As a compound, Ir₃Nb is stable beyond any reasonable doubt.** Both tables put it on
the hull. Its margin is three to four times the worst scatter of any chemical class in the
calorimetric survey, and heating to 2000 K changes that margin by less than a quarter.
The two tables disagree about the neighbour on the Nb-rich side, but not about Ir₃Nb.

**Which structure it takes is a different question, and it is not resolved.** The measured
L1₂ structure is 7.3 meV/atom (PBE), 8.4 (Materials-Project settings) and 8.7 (PBEsol)
above the lowest stacking in each table. The SCAN table holds only two of the stackings, and
there the L1₂ form is 0.7 meV/atom above D0₁₉. These differences are well inside the
25 meV/atom tolerance this project uses for comparing computed energies with each other.
No calculation here can say which stacking is lowest at 0 K. The independent PBE
calculation of [7] agrees with these tables (D0₁₉ 8 meV/atom below L1₂, against 6.6 here).

**The stacking fault as a check.** An SISF on (111) is one layer of hexagonal stacking
inside the cubic crystal, so its energy measures the same thing as the polymorph gap. In the
simplest axial nearest-neighbour model, γ_SISF ≈ 2 [E(D0₁₉) − E(L1₂)] / A, with A the
area per atom of a (111) layer. With the stored energies and cells this gives −32 mJ m⁻²
(PBE), −42 mJ m⁻² (PBEsol) and −3 mJ m⁻² (SCAN). Okamoto et al. [7] computed the fault
directly in PBE supercells and found about −30 mJ m⁻², so the estimate from the stored
structures reproduces the direct PBE result to a few mJ m⁻²; Kontsevoi et al. [10] found
+16 mJ m⁻² (as quoted in [7]). A negative fault energy means PBE would rather fault the
cubic crystal than keep it perfect. Experiment does not settle the sign: the single crystals
of [7] show no SISF splitting at all, and the 87–425 mJ m⁻² of [6] rest on an
interpretation that [7] did not reproduce.

**Temperature.** Harmonic phonons from the EquFlashV2 machine-learned potential (fitted to
PBE) give the L1₂ form the lower vibrational free energy:

| T (K) | 0 | 300 | 600 | 1000 | 1500 | 2000 |
|---|---|---|---|---|---|---|
| F_vib(L1₂) − F_vib(nine-layer), meV/atom | −0.9 | −2.5 | −4.8 | −7.9 | −11.8 | −15.7 |
| F_vib(L1₂) − F_vib(D0₁₉), meV/atom | −1.9 | −5.1 | −9.9 | −16.3 | −24.4 | −32.5 |
| G(L1₂) − G(nine-layer), with the PBE energies | +6.4 | +4.8 | +2.5 | −0.6 | −4.5 | −8.4 |

On the PBE energies the L1₂ form passes D0₁₉ at about 400 K and the nine-layer form at
about 925 K. On the Materials-Project-settings energies the second crossing is at about
1060 K. The first crossing can be checked: Okamoto et al. [7], with quasi-harmonic DFPT
phonons in PBE, found L1₂ below D0₁₉ above about 430 K, against about 400 K here. They did
not consider the nine-layer stacking. Single-phase Ir₃Nb is annealed at 2000 °C [3, 6] or
grown from the melt [7], so the cubic form could simply be the high-temperature phase, kept
because nothing restacks a refractory crystal on cooling. [7] read their result the same
way: electron diffraction in a cryo-TEM showed L1₂ down to 8 K, and the thermal expansion
showed no transformation down to 100 K, which they attribute to atomic diffusion being too
slow at the computed transformation temperature. [7] state that L1₂ is the only form
of stoichiometric Ir₃Nb observed. That reading remains a hypothesis. The vibrational differences are a few meV/atom from a
machine-learned potential, with no anharmonicity, thermal expansion or antisite disorder,
and they are the same size as the 0 K uncertainty.

## 6. How to make it

**In practice.** Ir₃Nb is made from the elements by arc melting. Yamabe-Mitarai et al. [3]
arc-melted 70 g ingots of Ir–Nb alloys under argon. They homogenised the single-phase L1₂
alloy, Ir–25 at.% Nb, at 2000 °C for 72 h in vacuum, in a furnace with a tungsten-mesh
heater. They heat-treated the two-phase fcc + L1₂ alloys at 1200–1800 °C, sealing them in
silica under argon at 1200 °C and quenching in water. Yamabe-Mitarai et al. [6] give the
same route for a 70 g Ir–25 at.% Nb button (2000 °C, 72 h, 50 µm grains) and note that a
1000 °C treatment leaves the as-cast structure in place. Okamoto et al. [7] grew single
crystals: arc-melted Ir–25 at.% Nb was directionally solidified in an optical floating-zone
furnace at 10 mm/h. The Nb-rich Ir–28 at.% Nb grew instead as columnar L1₂ grains of about
200 µm, elongated near [001]. The first reports of the L1₂
structure [1, 2] are metallurgical surveys of the Nb–Ir system, read here only as their
crystallographic records.

**What the hull proposes.** Six byproduct-free routes, all binary (Materials-Project-settings
hull, meV per atom of mixture):

| route | ΔE | comment |
|---|---|---|
| NbIr + 2 Ir | −340 | R6 rank 1; NbIr is not a bottle |
| ½ Nb₂Ir + 2½ Ir | −426 | |
| ⅓ Nb₃Ir + 2⅔ Ir | −462 | |
| Nb + 3 Ir | −601 | **what is done** |

The rank-1 route starts from a prepared intermediate. The route that practice uses, the
elements, is the most exothermic one. For an intermetallic made from the melt, the
selectivity argument behind R6 does not apply: arc melting mixes everything as a liquid, and
the anneal only orders it. The proposal and practice therefore agree on what matters, which
is that no byproduct is involved, and differ only in ranking.

- **Window, low end.** The Tammann temperatures of Nb and Ir are both about 1370 K. Charges
  with these melting points are typically fired at 1715 ± 223 K. Powder reaction of the
  elements would need at least the low end of that range. Arc melting avoids the question.
- **Window, high end.** Ir₃Nb melts at 2435 °C [6] (2708 K in [7], from a phase-diagram
  compilation), almost as high as iridium (2447 °C [3]). The 2000 °C anneal is 0.84 of the
  melting point in kelvin; floating-zone growth [7] passes through the melt.
- **Composition window** (0 K, Materials-Project-settings table): iridium may be in excess
  without limit, giving fcc Ir + Ir₃Nb, which is the superalloy microstructure. Niobium is
  bounded within a 2.17 eV wide window of its chemical potential; past it, NbIr (or Nb₂Ir
  on the PBE table) appears.
- **Container and atmosphere.** Inert at 0 K towards Al₂O₃, ZrO₂, Y₂O₃, MgO, CaO, BN, W,
  Ir and graphite. It reacts with oxygen (−1241 meV/atom, to a niobium oxide and Ir), with
  CO₂ (−210), with nitrogen (−49, to niobium nitride and IrN₂ on paper), and with Ta, Nb,
  Pt, Zr, Ti and Si, which all alloy with it. The tungsten-mesh vacuum furnace of [3] fits
  the computed inertness of W. Argon or vacuum are needed hot.
- **Metathesis, tested.**
  NbCl₅ + 3 Ir + 2½ Mg → Ir₃Nb + 2½ MgCl₂, −776 meV/atom;
  NbCl₅ + 3 IrCl₃ + 14 Na → Ir₃Nb + 14 NaCl, −1239 meV/atom;
  ½ Nb₂O₅ + 3 Ir + 2½ Ca → Ir₃Nb + 2½ CaO, −921 meV/atom.
  All three end in the target and a salt or oxide that coexists with it (MgCl₂, NaCl and CaO
  are inert in the contact table). With IrO₂ in place of Ir, the Mg charge fails: the oxygen
  stays with niobium as Mg₄Nb₂O₉. Metathesis would give a fine powder rather than an ingot,
  which might be useful for a catalyst support or for sintering. For bulk metal it offers
  nothing over arc melting. We found no report of it.
- **Reservoir routes** were not run: closed routes exist.
- **Reading the powder pattern.** L1₂ Ir₃Nb with a = 3.893 Å shows fcc-like lines at
  2θ = 40.1° (111) and 46.6° (200) (Cu Kα, Bragg's law from the measured cell). It also shows
  weak superlattice lines at 22.8° (100) and 32.5° (110), which mark Nb/Ir order. A
  hexagonal stacking would add lines between and around these. For the nine-layer form, the
  computed pattern (PBE cell, so shifted to lower angle by about 1 %) has its strongest
  lines at 37.5°, 40.1°, 41.4° and 43.6°. Fcc Ir lines next to the L1₂ ones mean the charge is
  Ir-rich (or a two-phase alloy by design); NbIr or σ-phase lines mean it is Nb-rich.
- **Hazards.** Niobium and iridium are of low toxicity as metals. Fine powders of both,
  and especially of Nb, burn in air. Iridium is among the most expensive metals.
  Nothing here is radioactive.

## 7. What it is good for

- **The hardening phase of iridium-based "refractory superalloys"** [3, 4]. Ir–Nb alloys
  with 15–17 at.% Nb form a coherent two-phase structure of fcc Ir and cuboidal L1₂ Ir₃Nb
  precipitates, by analogy with the γ/γ′ structure of nickel superalloys. They were tested
  in compression up to 1800 °C. The lattice misfit between the two phases is about 0.3 %,
  which gives cuboidal precipitates [3]. In Ir–Nb alloys the precipitates kept their cuboidal
  shape through 300 h of creep at 1500 °C [3, 4]. At 1200 °C the strength of these alloys,
  500–1200 MPa, is far above that of nickel superalloys, which lose theirs at that
  temperature [3]. The computed misfit between the pure end members (Ir and stoichiometric
  L1₂ Ir₃Nb) is 1.4 % in both PBE and PBEsol. That is not the measured quantity: the
  coexisting phases are solid solutions whose compositions differ from the end members.
- **A test case for L1₂ dislocation physics** [6, 7]. Its very low computed SISF energy
  made it one of the few L1₂ compounds expected to split dislocations into SISFs. Single
  crystals instead show APB splitting and a nearly temperature-independent yield stress, and
  [7] propose a fourth category of L1₂ behaviour, alongside the Ni₃Al, Pt₃Al and Co₃Ti
  types, that deforms like a pure fcc metal.
- Boron doping, directional solidification and Ir–Nb–Si and Ir–Nb–Zr variants have been
  studied (titles and abstracts in the reference list).

## 8. How this could be wrong

1. **The structure question is below the resolution of the method.** The 7–9 meV/atom by
   which PBE prefers a hexagonal stacking is smaller than the 25 meV/atom tolerance for
   comparing computed energies, and SCAN nearly removes it (0.7 meV/atom). An independent
   PBE calculation [7] agrees with PBE here, which shows the result is reproducible, not that
   it is right. The measured structure is L1₂, down to 8 K [7], and that should be believed
   over any of these numbers.
2. **The stored lowest structure may not be the computed lowest.** Hart et al. [5] found
   the six-layer Co₃V-type stacking lowest for Ir₃Nb, and it is not in the Alexandria PBE
   table. The nine-layer form was not computed with PBEsol or SCAN.
3. **The temperature argument is thin.** It rests on harmonic machine-learned phonons.
   For the L1₂–D0₁₉ pair they agree with quasi-harmonic DFPT [7] (crossing at about 400 K
   against 430 K), but the terms are a few meV/atom, the same size as the 0 K uncertainty.
   A real crystal at 2000 °C also has antisite disorder and anharmonicity, which are not
   included.
4. **The compound has a range of composition.** Ir–28 at.% Nb grows as L1₂ [7], so the
   phase extends at least 3 at.% to the Nb-rich side; [7] take the excess Nb to sit on Ir
   sites. Every calculation here is of the exact 3 : 1 composition.
5. **The elastic comparison mixes temperatures.** The measured constants are at 300 K,
   the computed ones at 0 K, and both computed sets come from machine-learned models, not
   from DFT directly.
6. **No DFPT phonons for the stored or the measured structure** in our data. The
   electron–phonon numbers belong to two other stackings (PBEsol), and the machine-learned
   prediction for the stored ones is a screening estimate.
7. **The measured cell is read from crystallographic records** and from [7]'s quotation of
   [2], not from the 1959 and 1964 papers themselves; the composition and temperature of
   those samples were not checked.
8. **The stacking-fault estimate is a model.** The axial nearest-neighbour formula of
   section 5 ignores longer-range interlayer terms and relaxation at the fault; its
   agreement with the supercell value of [7] may be partly luck.

## 9. Literature

**Queries** (OpenAlex): "Ir3Nb L12 intermetallic" (10 hits, all on the compound);
"niobium iridium phase diagram" (10, two relevant ternary studies, no binary
assessment); "Ir-Nb refractory superalloy two-phase fcc L12 microstructure" (10, several
relevant); "NbIr3 first-principles elastic constants stacking fault energy" (0);
"Ir3Nb melting point lattice parameter Ir-Nb alloys" (5, computational); "Ir3Nb
superconductivity" (1, computational, about Nb₃Ir and related compounds). Wikipedia: no page for
Ir₃Nb, NbIr₃ or the systematic names.

**Result.** Known since 1959 in the L1₂ structure, studied since about 1999 as an
alloy phase. Its first-principles structure problem is already in the literature [5, 7],
together with the observation that the cubic form survives to 8 K [7].

1. A. E. Dwight, P. A. Beck, "Close-packed ordered structures in binary AB₃ alloys of
   transition elements", *Trans. Metall. Soc. AIME* 215, 976 (1959). No DOI; **COD record
   1523509 read** (cell, space group), paper not read.
   http://www.crystallography.net/cod/1523509.html
2. B. C. Giessen, R. Koch, N. J. Grant, "The niobium(columbium)–iridium constitution
   diagram", *Trans. Metall. Soc. AIME* 230, 1268 (1964). No DOI; **COD record 1538111
   read**, paper not read. http://www.crystallography.net/cod/1538111.html
3. Y. Yamabe-Mitarai, Y. Ro, S. Nakazawa, H. Harada, "High temperature strength of
   Ir-based refractory superalloys", *J. Japan Inst. Metals* 64, 1068 (2000).
   https://doi.org/10.2320/jinstmet1952.64.11_1068. **Full text read** (in Japanese):
   preparation, heat treatments, strength, misfit, creep. Does not give the Ir₃Nb cell or
   melting point.
4. Y. Yamabe-Mitarai, S. Nakazawa, H. Harada, "Creep behavior of Ir-Nb and Ir-Zr
   refractory superalloys", *JSME Int. J. A* 45, 2 (2002).
   https://doi.org/10.1299/jsmea.45.2. **Abstract read** (the PDF is a scan without text).
5. G. L. W. Hart, S. Curtarolo, T. B. Massalski et al., "Comprehensive search for new
   phases and compounds in binary alloy systems based on platinum-group metals, using a
   computational first-principles approach", *Phys. Rev. X* 3, 041035 (2013).
   https://doi.org/10.1103/PhysRevX.3.041035. **Full text read** (arXiv:1308.4357):
   method, the Ir table (Table III) and its legend. Computational: it reports which
   structures are measured but measures nothing itself.
6. Y. Yamabe-Mitarai, M.-H. Hong, Y. Ro, H. Harada, "Temperature dependence of the flow
   stress in Ir₃Nb with the L1₂ structure", *Philos. Mag. Lett.* 79, 673 (1999).
   https://doi.org/10.1080/095008399176715. **Full text read**: preparation, compression
   tests, TEM dissociation analysis, fault-energy estimates, melting point.
7. N. L. Okamoto, S. Takemoto, Z. M. T. Chen, M. Yamaguchi, H. Inui, "FCC metal-like
   deformation behaviour of Ir₃Nb with the L1₂ structure", *Int. J. Plasticity* 97, 145
   (2017). https://doi.org/10.1016/j.ijplas.2017.05.013. **Full text read** (supplement
   not read): single-crystal growth, measured elastic constants, yield stress, TEM, PBE
   fault energies and L1₂/D0₁₉ energies and phonon free energies.
8. Y. F. Gu, Y. Yamabe-Mitarai, H. Harada, "Ultra-high-temperature deformation of
   polycrystalline and directionally solidified L1₂ intermetallic compound Ir₃Nb",
   *Intermetallics* (2002). https://doi.org/10.1016/s0966-9795(02)00165-6.
   **Metadata only.**
9. Y. F. Gu, Y. Yamabe-Mitarai, S. Nakazawa et al., "Microstructures and fracture
   behaviors of B-free and B-doped Ir₃Nb (L1₂) intermetallic compounds", *Mater. Sci.
   Eng. A* (2002). https://doi.org/10.1016/s0921-5093(01)01589-1. **Metadata only.**
10. O. Y. Kontsevoi, A. J. Freeman, Yu. N. Gornostyrev et al., "Dislocation structure,
    phase stability, and yield stress behavior of L1₂ intermetallics: Ir₃X (X = Ti, Zr,
    Hf, V, Nb, Ta)", *Metall. Mater. Trans. A* (2005).
    https://doi.org/10.1007/s11661-005-0170-8. **Metadata only** (computational); its
    fault energies are quoted here as given in [7].

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection and quoted structure),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`,
  `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2` (machine-learned elastic tensors
  and harmonic phonons). DFPT electron–phonon calculations of the group (Quantum ESPRESSO,
  PBEsol). Measured cells from the Crystallography Open Database records cited above.
- **Tools.** The group's reaction-graph tools (hull, routes, firing window, contact,
  margin at temperature), tuga-sp property models, pymatgen, POV-Ray. The phase-diagram
  table uses the PBE table; routes, the composition window and the margin at temperature
  use the hull built on the Materials-Project-settings table.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
