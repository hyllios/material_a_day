# Cs₂I₈ — a caesium salt of a Z-shaped chain of eight iodine atoms

*A Material a Day · entry 62 · 1 January 2027 · status: **known***

> **In one paragraph.** Cs₂I₈, also written CsI₄, is a dark red polyiodide. Its anion,
> I₈²⁻, is a flat Z made of two triiodide ions joined by an iodine molecule. The compound was
> described in 1892 as CsI₅; the formula CsI₄ dates from 1930 and the crystal structure from
> 1954. It crystallises from a hot solution of CsI and iodine in water, or forms from CsI and
> iodine in an evacuated tube at 65 °C, and it decomposes at 140 °C. It holds its last half
> molecule of iodine weakly: the measured free energy of CsI₃ + ½ I₂ → CsI₄ is −2.6 kJ/mol,
> and crystals kept in air turn into CsI₃ at the surface. PBE places it on the convex hull by
> 1.5 meV/atom, far less than the error of the method, so the computed margin decides nothing,
> although the measured phase diagram has the same solid phases. The PBE cell is 13 % too
> large, because PBE lacks the dispersion forces between the I₈²⁻ units.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured [1], 293–296 K | measured 1954 [2] |
|---|---|---|---|
| Formula | Cs₂I₈ (database: CsI₄) | | |
| Alexandria id | `agm003226367` | | |
| Space group | P2₁/c (no. 14), four CsI₄ per cell | P2₁/c | P2₁/a, the same with a and c exchanged |
| a, b, c | 10.716, 9.193, 11.696 Å | 10.2847(9), 8.9809(1), 11.2100(4) Å | 10.23(5), 9.00(4), 11.19(5) Å |
| β | 112.39° | 114.598(7)° | 114.3(2)° |
| Cell volume | 1065.3 Å³ | 941.46(10) Å³ | 939 Å³ |
| Density | 3.99 g cm⁻³ | 4.52 g cm⁻³, from the cell | 4.62 g cm⁻³, measured directly |
| Structure type | its own; database label AB4_mP20_14_e_4e | | |
| Formation energy | −0.656 eV/atom | see below | |
| Colour | | dark red | violet plates |

Against [1], PBE is long by 4.2 % in a, 2.4 % in b and 4.3 % in c, and by 13.2 % in volume.
That is large even for PBE, and section 3 shows where it comes from. The two measured cells
agree within the errors of the older one.

The measured heat of formation is −356 kJ/mol (−0.738 eV/atom) in [10] and −366 kJ/mol
(−0.758 eV/atom) in the NBS tables [3]; PBE gives 11–14 % less.

The CIF is [`CsI4.cif`](CsI4.cif); all numbers are in [`structure.json`](structure.json).
No Wikipedia page about this compound was found.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Cs-I convex hull at 0 K">
</picture>

The computed Cs–I hull at 0 K (PBE table, [`phase_diagram.json`](phase_diagram.json)).

| phase | formation energy (eV/atom) | above the hull (meV/atom) |
|---|---|---|
| CsI | −1.546 | 0 |
| CsI₃ | −0.818 | 0 |
| **Cs₂I₈** | −0.656 | 0 |
| CsI₅, lowest entry | −0.535 | 11 |
| CsI₇, lowest entry | −0.387 | 23 |

- **Neighbours.** Cs₂I₈ lies between CsI₃ and iodine and is the most iodine-rich caesium
  iodide on this hull. If it loses iodine it becomes CsI₃.
- **The measured phase diagram agrees.** Between CsI and iodine it has two compounds, CsI₃
  and CsI₄ [8], the same as the PBE hull. The "CsI₅" of 1892 turned out to be CsI₄ [8].
- **Two known errors on the same line.** PBE gives CsI the rock-salt structure, with the
  CsCl structure 32 meV/atom higher; CsI has the CsCl structure at room conditions (general
  knowledge). PBE also places the Pnma structure, the one reported for CsI₃ [4], 2.0
  meV/atom above another arrangement. PBEsol and SCAN put both right.

## 3. Structure

![structure](structure.png)

Left: view down b, with the I₈²⁻ units edge-on. Right: one layer of units seen along c,
with the Cs atoms next to it. Units that cross the edge of the block are cut. Contacts
up to 3.4 Å are drawn, in the PBE structure.

| contact | computed (PBE) | measured 2021 [1] | measured 1954 [2] |
|---|---|---|---|
| I–I in the central I₂ | 2.834 Å | 2.766(1) Å | 2.83(3) Å |
| I₂ to I₃⁻, inside the unit | 3.344 Å | 3.443 Å * | 3.42(2) Å |
| I–I in I₃⁻, inner bond | 3.010 Å | 3.029(1) Å | 3.00(2) Å |
| I–I in I₃⁻, outer bond | 2.898 Å | 2.850(1) Å | 2.84(2) Å |
| I–I–I angle in I₃⁻ | 176.1° | 176.08(3)° | 176(1)° |
| Angle at the corner of the Z | 84.8° | 81.4° * | 80(1)° |
| Shortest I···I between units | 4.12 Å | 3.90 Å * | 3.9 Å |
| Cs–I, ten nearest | 3.96–4.49 Å | 3.84–4.30 Å * | 3.85–4.38 Å |

\* Calculated here from the deposited coordinates of [1].

The two measurements agree except for the central I₂, where the 1954 value is 0.06 Å longer,
about twice its stated error. The more precise 2021 value is used below.

- **The unit.** Reading along the Z: I–I–I, then I–I, then I–I–I. All five atomic sites are
  general positions (4e), and an inversion centre sits in the middle of the I₂ molecule.
- **How the units connect.** The flat units lie in sheets, and Cs⁺ sits between the sheets
  with ten iodine neighbours.
- **What PBE gets wrong.** The error has two signs. Inside the unit PBE pulls I₂ and I₃⁻
  together by 0.10 Å and stretches the I₂ bond by 0.07 Å: too much charge transfer.
  Between units, where dispersion matters most, the contact measured at 3.90 Å opens to
  4.18 Å, and the Cs–I distances grow by 0.1–0.2 Å. The 13 % volume error comes from this
  second effect.
- **Charge.** The DDEC6 charges are −0.33 e on the central I₂ and −0.59 e on each I₃,
  against +0.76 e on each Cs. The I₂ molecule carries about a fifth of the negative charge,
  probably too much given the previous point.
- **Polymorphs.** The next structure of this composition is 8.8 meV/atom higher in the PBE
  table (8.0 with Materials Project settings).

**The family.** No RbI₄ or KI₄ entry reaches the PBE hull (4 and 11 meV/atom above). The
potassium result fits experiment: no stable unsolvated solid polyiodide of Li, Na or K was
known in 1968, and the free energy of MI + I₂ → MI₃ weakens from −14.5 kJ/mol for Cs to
−10 for Rb [10]. The prototype label is shared with molecular tetrahalides such as SnBr₄ and
SiCl₄, which are not the same structure type. Another salt of the ion is [Pd(NH₃)₄]I₈, whose abstract
describes the same planar Z shape [5].

## 4. Computed properties

The full set is in [`properties.json`](properties.json). All values belong to the PBE
cell, which is 13 % too large.

### Electronic structure

| property | value | comment |
|---|---|---|
| Band gap, PBE | 1.82 eV indirect, 1.84 eV direct | |
| Band gap, machine-learned mBJ | 1.90 eV | error of the model 0.17 eV |
| CsI₃ for comparison (Pnma) | 1.93 eV PBE, 2.28 eV mBJ | the mBJ value is a calculation |

No measured gap was found. A gap a little below 2 eV fits a dark red crystal.
The compound is non-magnetic in PBE. It is diamagnetic by experiment, which is why the formula
was doubled to Cs₂I₈: an I₄⁻ ion would have an unpaired electron [2].

### Dielectric response

| property | value |
|---|---|
| ε∞, principal values | 2.70, 5.02, 5.88 (average 4.53) |
| Refractive index along those axes | 1.64, 2.24, 2.42 |
| Born charges, average | Cs +1.40, I −0.35 |

The crystal is strongly anisotropic. The low value is for a field perpendicular to the flat
I₈²⁻ units, to within 1°, and the two high values are for fields in their plane.
ε∞ is the electronic part only, not the static dielectric constant.

### Charge transport

The density-of-states masses are 9.7 mₑ for electrons and 7.1 mₑ for holes: flat bands,
as expected for molecular units. At 300 K and 10²⁰ cm⁻³ the computed Seebeck coefficients
are −300 and +327 μV/K. They follow from the flat bands and do not make Cs₂I₈ a
thermoelectric; no doping was considered.

### Mechanical

| | bulk modulus (GPa) | shear | Young's |
|---|---|---|---|
| tuga-sp, machine-learned, PBE cell | 5.4 | 2.2 | 5.6 |
| EquFlashV2 potential, near the PBE cell | 4.3 | 1.9 | 5.0 |
| Measured to 5.9 GPa [1] | 12.9(4) | — | — |

- **The computed values are a factor of 2.4–3 too low**, mostly a volume effect. A soft
  crystal stretched by 13 % is much softer. Extrapolating the measured volumes, the
  PBE cell corresponds to a pressure of about −0.8 GPa.
- **The measured value depends on the fit.** Fitting the 14 deposited volumes here with
  the pressure derivative fixed at 4 returns 12.8(4) GPa, the published number. Leaving it
  free gives 9.2(8) GPa with a derivative of 6.0(5). The authors also report a small
  discontinuity near 3 GPa, which neither fit describes.

### Lattice dynamics

There is no first-principles phonon calculation. The EquFlashV2 potential gives no
imaginary modes, with the lowest frequency at 12.5 cm⁻¹ and the top of the spectrum at
160 cm⁻¹.

### Not computed

Phonons from first principles, a dispersion-corrected cell, spin–orbit coupling (iodine is
heavy enough for it to lower the gap) and the static dielectric constant. The SCAN and
PBEsol tables hold only a different, unstable CsI₄ structure.

## 5. Is it stable?

| | value |
|---|---|
| Distance above the hull, PBE table | 0; 1.5 meV/atom below its competitors |
| Distance above the hull, Materials-Project-settings table | 0; 7.6 meV/atom below, but see the warning |
| Scatter of computed formation energies for halides | 27 meV/atom (median) |

**The computed margin is not resolved.** It is almost twenty times smaller than the class
error. Experiment says more. The free energies were measured with solid-state
electrochemical cells between 40 and 120 °C (60 and 150 °C for CsI₃) and extrapolated to
25 °C [10]; the NBS tables [3] give similar values.

| reaction, kJ/mol | ΔH, cells [10] | ΔG, cells [10] | ΔH, NBS [3] | ΔG, NBS [3] | PBE, 0 K |
|---|---|---|---|---|---|
| CsI + I₂ → CsI₃ | −15.6 | −14.5(4) | −15.3 | −13.8 | −22.9 |
| CsI₃ + ½ I₂ → CsI₄ | −3.3 | −2.6(1) | −3.8 | −3.4 | −1.6 |
| CsI + 3⁄2 I₂ → CsI₄ | −18.9 | −17.1 | −19.1 | −17.1 | −24.5 |

The measured values are for 298 K. The PBE column uses the experimental structures, CsCl-type
CsI and Pnma CsI₃. PBE has the right sign and is within 8 kJ/mol. The second reaction, which
decides whether Cs₂I₈ exists, is worth 5 meV/atom by the cell measurement and 7 by the NBS
tables: small, but on the stable side. Older solubility data, recalculated in [10], give −2.3
kJ/mol for it.

- **Temperature.** The measured ΔG of the second reaction stays negative from 25 °C to the
  melting point of iodine, where it is −2.4 kJ/mol. The measured entropy cost is 2.4
  J mol⁻¹ K⁻¹ (1.4 in the NBS tables). Vibrational free energies from the EquFlashV2 potential
  give 18, or +3.9 kJ/mol at 300 K, which would make Cs₂I₈ unstable: the vibrational term is
  much too large.
- **Decomposition.** Cs₂I₈ does not melt as such. At 140.0(5) °C it splits into CsI₃ and an
  iodine-rich liquid; CsI₃ does the same, into CsI and liquid, at 211 °C [8]. The 1954 crystals
  "melted" at 139–140 °C [2].
- **Iodine pressure.** From the equations of [10], the iodine pressure over Cs₂I₈ in contact
  with CsI₃ is 0.04 torr (5 Pa) at 25 °C, 12 % of that over solid iodine. Over CsI₃ in contact
  with CsI it is 0.3 %. Cs₂I₈ therefore loses iodine in open air and CsI₃ is much more durable,
  in line with the Raman study [6].
- **A disagreement in the literature.** A 2015 structure search [4] calls the P2₁/a form
  metastable, because it is off its computed hull. The measured free energies, the measured
  phase diagram and the PBE table used here all put it on the stable side. The experiments
  settle the question at and above room temperature; calculations with margins this small
  cannot.

**Warning about the Materials-Project-settings table.** Its iodide correction, −0.379 eV
per atom, is applied to every iodine in a polyiodide, although only one in four carries the
charge of an iodide. Elemental iodine gets none. As a result CsI + 3⁄2 I₂ → CsI₄ comes out
at −134 kJ/mol instead of the measured −19. Without the correction the same table gives
−24. The table also places CsI₅ and CsI₈ on its hull. Neither appears in the
measured phase diagram [8].

## 6. How to make it

### As it is made

- **From water [2].** 5.00 g of CsI and 2.015 g of I₂ in 73.69 g of water were heated in a
  closed vessel at 90 °C until homogeneous and cooled slowly to 25 °C. Violet plates grew within
  1–2 days and were dried over sulphuric acid. The solution holds 2.4 CsI per I₂, far more CsI
  than the 1 : 1.5 of the product. The measured diagram [8] explains this: at 25 °C, CsI₄
  coexists with solutions between about 2.4 and 7.7 wt% CsI at 1.2 wt% iodine, with iodine below
  that range and CsI₃ above it. From those data the recipe should give about 1.8 g of CsI₄
  (an estimate made here; no yield is reported).
- **Without water [10].** CsI and the stoichiometric amount of iodine, one week at 65 °C in an
  evacuated, sealed vessel.
- **As a layer.** Cs₂I₈ forms, with CsI₃, when CsI crystals are exposed to iodine vapour [6].

### What the hull proposes

| route | energy (meV per atom of the mixture) |
|---|---|
| CsI + 3⁄2 I₂ → CsI₄ | −38 |
| CsI₃ + ½ I₂ → CsI₄ | −3 |
| CsCl + NaI + 3⁄2 I₂ → CsI₄ + NaCl | −65 |
| CsCl + KI + 3⁄2 I₂ → CsI₄ + KCl | −44 |
| CsNO₃ + NaI + 3⁄2 I₂ → CsI₄ + NaNO₃ | −43 |

These start from the reaction table (Materials Project settings), with the iodide
correction on the extra iodine atoms (three per CsI₄, one in the second row) removed by
hand. The uncorrected outputs, −266, −79, −227, −207 and −156, are artefacts.

- **The route.** Weigh CsI and I₂ in the molar ratio 1 : 1.5 (2.60 g and 3.81 g for
  10 mmol), grind, seal in evacuated glass with little free volume and hold at 65 °C for a week.
  The first row of the table is therefore the published dry route [10]. The automatic list of
  six by-product-free routes does not contain it, because it does not accept elemental iodine as
  a reagent; its routes start from CsI₅ or CsI₈. The hull says nothing about the route from
  water.
- **Temperature window.** Top: 140 °C, where Cs₂I₈ decomposes [8]. Iodine and Cs₂I₈ already
  melt together at 71.5 °C [8], so between 71.5 and 140 °C the unreacted iodine is part of a
  liquid, which should speed the reaction (not tested in these papers). Bottom: the usual rule
  for solid diffusion, half the melting point, gives 451 K for CsI, above the whole window. At
  65 °C the reaction must therefore run through iodine vapour, which fits the week it was given.
  Do not cool a melt from above 140 °C: CsI₃ then forms first and has to react back.
- **Container and atmosphere.** Glass, alumina, boron nitride and carbon are inert on the
  hull. Nearly every metal tested is attacked and forms an iodide, including Fe, Ni, Cu,
  Ag, Pt and Ta: no metal ampoules. No inert gas is needed on this evidence, but the vessel must be
  closed so that iodine stays in.
- **Metathesis (tested).** It is favourable in all three cases, and the by-product salts
  coexist with the product. There is no reason to use it: CsI is available, and the salt
  could not be washed out. No liquid was found that leaves CsI₄ undecomposed [2], and in
  water it keeps its composition only between 51.5 and about 89 °C [8].
- **No gas reservoir** is needed: iodine can be weighed as a solid.

**Powder lines** (Cu Kα, calculated from the measured structure [1]):

| hkl | 2θ (°) | intensity |
|---|---|---|
| 012 | 20.03 | 33 |
| 102 | 23.09 | 100 |
| 112 | 25.16 | 84 |
| 11-3 | 25.86 | 65 |
| 22-1 | 26.36 | 97 |
| 31-1, 22-2 | 28.05 | 63, 61 |

The PBE cell puts the strongest line at 21.5°, so do not index with the computed cell.
CsI₃ lines mean too little iodine or iodine lost in handling; lines of I₂ mean an excess;
CsI lines mean the reaction is incomplete.

**Hazards.** Iodine vapour is irritating and corrosive, and the compound releases it.
Work in a fume hood, in glass. This is general knowledge, not retrieved.

## 7. What it is good for

No practical use was found. The compound serves as a model for how iodine molecules and
triiodide ions join into longer chains: [1] uses it to follow this under pressure, where the
I₂···I₃⁻ contacts shorten to lengths typical of covalently bonded polyiodides. The three
older papers read in full [2, 8, 10] mention no use. The strong
optical anisotropy in section 4 is a calculated property that could be checked on a crystal.

## 8. How this could be wrong

- **No dispersion.** PBE misses the forces between the I₈²⁻ units. Every property here is
  for a cell 13 % too large; the moduli are clearly affected, the others probably.
- **Charge transfer.** PBE binds I₂ to I₃⁻ too strongly. This affects the charges, the gap
  and the energy of Cs₂I₈ relative to CsI₃ + I₂, and may partly cancel the missing
  dispersion.
- **The hull position rests on experiment.** The PBE margin is 1.5 meV/atom with an error
  of tens.
- **The measured free energy is itself small.** The value −2.6 kJ/mol has a stated error of
  0.1, but below 40 °C it is an extrapolation. The three sources span −2.3 to −3.4 kJ/mol, all
  of them negative. The original source of the NBS value was not checked.
- **Hand-corrected reaction energies.** Removing the correction from three iodine atoms in
  four is a simple count, not a refitted scheme.
- **The dry route is described in one sentence** [10], as the preparation of all the
  polyiodides of that study, without an X-ray check of the product.

## 9. Literature

**Queries** (OpenAlex, with Crossref where noted): "Cs2I8 polyiodide crystal structure"
(with Crossref, 14 hits, including [2], [5], [6]); "CsI4 caesium tetraiodide crystal
structure Havinga" (with Crossref, 11, including [2] and [9]); "phase diagram caesium iodide
iodine CsI-I2 system CsI3 CsI4 melting" (0); "caesium triiodide CsI3 dissociation pressure
iodine vapour polyiodide thermodynamics" (0); "Cs2I8 octaiodide Raman conductivity band gap"
(1, not on this compound); "cesium polyiodides high pressure CsI3 superconductivity convex
hull Cs-I" (with arXiv, 11, including [4]); "caesium polyiodides equilibrium system cesium
iodide iodine water" (with Crossref, 20, including [7] and [8]); "Briggs polyiodides of
cesium II freezing point cesium iodide iodine" (Crossref, 10, including [7], [8] and
[10]); two web searches on the synthesis and on the melting point (no further source on
either).

**Result.** Known since 1892, then taken for CsI₅; identified as CsI₄ in 1930 [8, citing the
earlier work]; structure known since 1954 and followed under pressure in 2021.

1. T. Poreba, G. Garbarino, D. Comboni and M. Mezouar, "Deformation of polyiodides in
   Cs₂I₈ crystals at high pressure", *Acta Cryst. B* 77, 934–939 (2021),
   https://doi.org/10.1107/S2052520621010192. *Read: abstract, and the deposited structure
   (Crystallography Open Database 2022874; volumes under pressure from 2022875–2022887).*
2. E. E. Havinga, K. H. Boswijk and E. H. Wiebenga, "The crystal structure of Cs₂I₈(CsI₄)",
   *Acta Cryst.* 7, 487–490 (1954), https://doi.org/10.1107/s0365110x54001545. *Read: full
   text.*
3. NBS Tables of Chemical Thermodynamic Properties (1982). *Read: the entries for CsI, CsI₃
   and CsI₄ as held in the group's thermochemistry tables (the `reactions` tools), not the
   printed tables.*
4. S. Wei, J. Wang, S. Deng et al., "Hypervalent Iodine with Linear Chain at High
   Pressure", *Sci. Rep.* 5, 14393 (2015), https://doi.org/10.1038/srep14393. *Read: the
   passages on CsI₃ and CsI₄ in the full text (PubMed Central, PMC4585876).*
5. K.-F. Tebbe and B. Freckmann, "Untersuchungen an Polyhalogeniden, V", *Z. Naturforsch. B*
   (1982), https://doi.org/10.1515/znb-1982-0504. *Read: abstract.*
6. K. Odagi, H. Nakayama and K. Ishii, "Behavior of I₂ and I₃⁻ Molecular Units Near the
   Crystal Surface of CsI and Related Polyiodides", *Bull. Chem. Soc. Jpn.* 63, 3277 (1990),
   https://doi.org/10.1246/bcsj.63.3277. *Read: abstract.*
7. T. R. Briggs, J. A. Greenawald and J. W. Leonard, "The Polyiodides of Cesium — Cesium
   Iodide, Iodine, and Water at 25°", *J. Phys. Chem.* 34, 1951 (1930),
   https://doi.org/10.1021/j150315a008. *Read: metadata only.*
8. T. R. Briggs and S. S. Hubard, "Polyiodides of Cesium. III. The Freezing-point, Solubility,
   and Boiling-point Relationships in the System Cesium Iodide–Iodine–Water at Approximately
   Standard Pressure", *J. Phys. Chem.* 45, 806–826 (1941),
   https://doi.org/10.1021/j150410a011. *Read: full text.*
9. N. Rae, "Caesium Tetraiodide", *J. Phys. Chem.* 35, 1800 (1931),
   https://doi.org/10.1021/j150324a025. *Read: metadata only.*
10. L. E. Topol, "Thermodynamic Studies in the Polyiodide Systems RbI–RbI₃, NH₄I–NH₄I₃,
    CsI–CsI₃, and CsI₃–CsI₄", *Inorg. Chem.* 7, 451–454 (1968),
    https://doi.org/10.1021/ic50061a013. *Read: full text. Its values are in kcal; the
    conversion to kJ and the iodine pressures were worked out here from its equations.*

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, charges; the
  reference), `energy_runs_pbe_mp`, `energy_runs_ps`, `energy_runs_scan`, `energy_runs_mbj`,
  the PBE dielectric and transport tables, and the EquFlashV2 elastic and phonon tables.
  The metathesis energies and contact results come from the hull built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph` repository),
  with the correction described in section 6.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned gap and moduli. The pictures use a shifted origin, and the right panel
  shows one layer. The Birch–Murnaghan fits, distances and powder lines of the measured
  structure were computed with scipy and pymatgen.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output, a cited reference or simple
  arithmetic on them. Where a statement rests on general chemical knowledge rather than a
  retrieved source, the text says so.
