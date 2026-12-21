# Rb₄CrPCl₁₂ — a rubidium salt of two octahedral anions, [CrCl₆]³⁻ and [PCl₆]⁻

*A Material a Day · entry 53 · 21 December 2026 · status: **predicted, no report found***

> **In one paragraph.** Rb₄CrPCl₁₂ is a computed compound: Rb₄[CrCl₆][PCl₆], rubidium
> cations packed around two different octahedral anions, the chromium(III) complex
> [CrCl₆]³⁻ and the phosphorus(V) complex [PCl₆]⁻. The stored structure is a tetragonal
> (P4/mmm) ordering of the K₂PtCl₆ arrangement in which layers of CrCl₆ and PCl₆ octahedra
> alternate along c. It sits on the computed hull in both Alexandria tables that hold it,
> 9.9 meV/atom below its competitors (RbCl, PCl₅ and Rb₃Cr₂Cl₉) in PBE and 11.3 in PBE-MP.
> That margin is smaller than the scatter of computed against measured formation
> enthalpies for halides (27 meV/atom), so the stability is not resolved. No report of the
> compound was found. The nearest measured chemistry is a useful check on the
> calculation. PBE puts the simple salts MPCl₆ above the hull in the order Na > K > Rb > Cs
> (RbPCl₆ by 30 meV/atom, CsPCl₆ by 5). Experimentally, CsPCl₆ is the only alkali
> hexachlorophosphate that has been made, and attempts to make KPCl₆ and RbPCl₆ the same
> way failed (Muir, 1991). The ordering agrees. The [PCl₆]⁻ ion therefore needs the
> chromium half of the structure to be stable with rubidium. The obvious route is
> 4 RbCl + CrCl₃ + PCl₅ in a sealed ampoule, kept cool, because CsPCl₆ already gives off
> PCl₅ at about 220 °C. The product is expected to hydrolyse in moist air. The main caveat
> is electronic: PBE gives a gap of only 0.22 eV, much smaller than the 1.7–1.9 eV it gives
> the other Cr(III) chlorides of the system, which puts filled chromium levels unusually
> close to empty [PCl₆]⁻ levels.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Rb₄CrPCl₁₂ = Rb₄[CrCl₆][PCl₆] |
| Alexandria id | `agm021965131` (the same id in `energy_runs_pbe` and `energy_runs_pbe_mp`; no PBEsol, SCAN or MBJ row) |
| Space group | P4/mmm, no. 123, Z = 1 |
| Cell (PBE) | a = 7.1993 Å, c = 10.2778 Å, V = 532.7 Å³ |
| Density | 2.651 g cm⁻³ (PBE) |
| Structure type | an ordered (layered) variant of the K₂PtCl₆ arrangement; prototype label `ABC4D12_tP18_123_a_d_i_ghjk` |
| Formation energy | −1.337 eV/atom (PBE) |
| Magnetic moment | 3.00 μB per formula unit (ferromagnetic setting); 2.86 μB on Cr (DDEC6) |
| Mineral | none |

No Wikipedia page about this compound was found.

The CIF is [`Rb4CrPCl12.cif`](Rb4CrPCl12.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed RbCl–CrCl3–PCl5 section of the Rb–Cr–P–Cl system (PBE)">
</picture>

The four-element system has 21 phases on the PBE hull. The figure is the section spanned by
the three binary chlorides that carry each cation in its usual oxidation state: RbCl,
CrCl₃ and PCl₅. In this section two ternary phases lie on the hull, Rb₃Cr₂Cl₉ and the
target. The target shares tie lines with RbCl, PCl₅ and Rb₃Cr₂Cl₉, and those three are its
competing assemblage:

  Rb₄CrPCl₁₂ → 2.5 RbCl + PCl₅ + 0.5 Rb₃Cr₂Cl₉

| phase | id | formation energy from the three corners (meV/atom, PBE) | PBE gap (eV) |
|---|---|---|---|
| RbCl | agm003157439 | 0 (corner) | 4.83 |
| CrCl₃ | agm003264339 | 0 (corner) | 1.69 |
| PCl₅ | agm003222667 | 0 (corner) | 1.93 |
| Rb₃Cr₂Cl₉ | agm005612019 | −57.2 | 1.71 |
| **Rb₄CrPCl₁₂** | agm021965131 | −32.2 | 0.22 |

Other phases of the system near the hull (PBE, meV/atom above it): Rb₃CrCl₆ (R-3c) 2.1,
Rb₂CrCl₆ 7.5, CrCl₄ 8.2, RbPCl₆ (C2/m) 29.7. CrPCl₉ lies on the hull, off this section.
Rb₃CrCl₆ and RbPCl₆, the two salts that would make the target by simple addition, are both
above the hull in PBE; RbPCl₆ by 30 meV/atom. RbPCl₆ is not known: the one attempt on
record to make it from RbCl and PCl₅ returned the starting materials [1] (section 5).

## 3. Structure

<img src="structure.png" width="640" alt="Crystal structure of Rb4CrPCl12: CrCl6 octahedra (blue) and PCl6 octahedra (orange) with Rb (violet) between them; left, looking down c; right, a side view">

*Left, looking down c: CrCl₆ (blue) and PCl₆ (orange) octahedra seen at different
heights, with Rb (violet) between them. Right, a side view: layers of CrCl₆ at z = 0
alternate with layers of PCl₆ at z = ½.*

| site | Wyckoff | position | coordination |
|---|---|---|---|
| Rb | 4i | (½, 0, 0.7832) | 12 Cl at 3.387 (×4), 3.603 (×2), 3.673 (×2), 3.884 (×4) Å |
| Cr | 1a | (0, 0, 0) | 6 Cl: 2.373 Å (×4, in plane), 2.383 Å (×2, axial) |
| P | 1d | (½, ½, ½) | 6 Cl: 2.174 Å (×4, in plane), 2.179 Å (×2, axial) |
| Cl1 | 2g | (0, 0, 0.7682) | axial on Cr |
| Cl2 | 2h | (½, ½, 0.2880) | axial on P |
| Cl3 | 4k | (0.7135, 0.7135, ½) | in plane on P |
| Cl4 | 4j | (0.2331, 0.2331, 0) | in plane on Cr |

The structure is a salt of isolated octahedra. No chlorine is shared: each Cl is bonded
to one Cr or one P, and the octahedra are held together only by the rubidium cations.
CrCl₆ is almost regular (2.373 and 2.383 Å) and so is PCl₆ (2.174 and 2.179 Å).

My reading of the arrangement: the cell has c/a = 1.428, close to √2 = 1.414. The B
sites at (0, 0, 0) and (½, ½, ½) of this cell are the face-centred cubic array of the
K₂PtCl₆ (antifluorite-of-octahedra) type, described in its body-centred tetragonal
setting, and the Rb ions sit in its tetrahedral holes with twelve Cl neighbours, as K
does in K₂PtCl₆. Averaging the two anions, Rb₂[(Cr,P)Cl₆], gives that formula, with
an average charge of +4 on the octahedral site. The stored cell orders Cr(III) and P(V)
in alternate layers perpendicular to c, which lowers the symmetry from cubic Fm-3m to
P4/mmm.

**The family.** The same label, `ABC4D12_tP18_123_a_d_i_ghjk`, holds 75 entries of
`energy_runs_pbe`, almost all chlorides A₄M(III)M′(V)Cl₁₂ with A = K, Rb, Cs or Tl. The
chromium members and their depth below (negative) or height above (positive) their
competitors, in meV/atom:

| compound | PBE (meV/atom) | PBE gap (eV) |
|---|---|---|
| Cs₄CrPCl₁₂ | −18.2 | 0.19 |
| **Rb₄CrPCl₁₂** | −9.9 | 0.22 |
| K₄CrPCl₁₂ | +6.1 | 0.35 |
| Cs₄CrSbCl₁₂ | −16.0 | 0.00 |
| Rb₄CrSbCl₁₂ | −11.8 | 0.00 |
| Rb₄CrAsCl₁₂ | 0.0 | 0.00 |
| K₄CrAsCl₁₂ | +1.6 | 0.00 |

The larger the alkali cation, the deeper the compound, as one expects for a salt of large
complex anions. Closed-shell members such as Rb₄InPCl₁₂ (gap 1.42 eV) and Cs₄TlPCl₁₂
(1.32 eV) have much larger gaps than the chromium ones. All of them are entries of the
database; I found no report of any member (section 9), and I did not check each one's
structure beyond its label.

## 4. Computed properties

**Electronic structure.** PBE (`energy_runs_pbe`) gives an indirect gap of 0.22 eV and a
direct gap of 0.30 eV, with 3.00 μB per formula unit: Cr(III), d³, S = 3/2. There is no
MBJ, SCAN or PBEsol row for this compound. The tuga-sp models give 0.13 eV (PBE) and
0.02 eV (MBJ, mean error 0.17 eV); they add nothing beyond confirming that the gap is
small in these models. The PBE gap is far below those of the other Cr(III) chlorides of
the system: CrCl₃ 1.69 eV, Rb₃Cr₂Cl₉ 1.71 eV, Rb₃CrCl₆ 1.92 eV. My reading, not computed
here (no densities of states were pulled): the filled Cr t₂g levels lie just below empty
states of the [PCl₆]⁻ anion, so the smallest excitation is a transfer of charge from
chromium to the phosphorus complex rather than a d–d excitation or a Cl→Cr transfer.
Semilocal functionals place localised d levels too high, so the true gap is likely larger;
how much larger is not known from these data. The same proximity is a chemical warning:
it says the Cr(III)/P(V) pair is close to a redox reaction, and section 6 shows that
reducing agents strip phosphorus from the compound easily.

**Dielectric response.** Not in the dielectric table; not computed.

**Charge transport** (PBE band structure, constant relaxation time). Density-of-states
masses 2.66 mₑ for electrons and 7.58 mₑ for holes; branch-point energy 0.54 eV below the
valence-band top. Seebeck coefficient at 300 K: −353 μV/K (electrons, 10¹⁹ cm⁻³), −174 μV/K
(10²⁰); +115 μV/K (holes, 10¹⁹), +282 μV/K (10²⁰). At 10¹⁹ cm⁻³ of holes the tensor has
components of both signs (−318, +332, +332 μV/K), the signature of carriers of both kinds
across a 0.22 eV gap. Given that the gap is probably underestimated and the compound is a
d³ Mott–Hubbard-type salt of isolated ions, these numbers say nothing reliable about
conduction; they are reported for completeness.

**Mechanical** (machine-learned). tuga-sp gives bulk modulus 10.6 GPa, shear 5.8 GPa and
Young's modulus 12.7 GPa. The EquFlashV2 elastic table in Alexandria gives a relaxed-ion
tensor with C₁₁ = 17.8, C₃₃ = 8.2, C₁₂ = 4.5, C₁₃ = 4.4 GPa and shear constants 3.4–4.4 GPa;
Voigt–Reuss–Hill bulk 7.3, shear 4.1, Young's 10.3 GPa. Both say a very soft salt, softest
along c, the stacking direction of the two kinds of layer.

**Lattice dynamics.** Not in the group's DFPT set (no exact or same-composition hit):
phonons with Quantum ESPRESSO not computed. The EquFlashV2 machine-learned harmonic
phonons in Alexandria find the stored structure dynamically stable, lowest frequency
11.5 cm⁻¹ at (0, ½, 0), highest 434.9 cm⁻¹, Debye temperature (θ_D2) 344 K. These come
from a machine-learned potential on the PBE cell, not from DFT. The highest computed mode
is close to the measured antisymmetric P–Cl stretch of the [PCl₆]⁻ ion, ν₃(T₁u), which is
at 440 cm⁻¹ in CsPCl₆ [1] and at 444 cm⁻¹ in salts with organic cations [1]. Reading the
434.9 cm⁻¹ mode as that stretch is my own assignment, and the two compounds differ, but
the computed value is about 1 % low.

**Magnetism.** Only the ferromagnetic setting was computed. The Cr ions sit 7.199 Å
apart in a layer and are separated by layers of PCl₆ along c; exchange between them can
only run through Cl···Cl contacts. No exchange constants or ordering temperature were
computed.

**Not computed:** phonons and electron–phonon coupling (DFPT), dielectric tensor, MBJ or
hybrid gap, exchange constants. No property of the compound itself has been measured;
the measured numbers quoted in this entry are for CsPCl₆ and other [PCl₆]⁻ salts.

## 5. Is it stable?

| table | above hull (meV/atom) | depth below competitors (meV/atom) |
|---|---|---|
| `energy_runs_pbe` (reference) | 0 | 9.9 |
| `energy_runs_pbe_mp` (hull of the route tools) | 0 | 11.3 |

The two tables agree (spread 0); the PBE-MP table applies no +U to chlorides, so this is
not an independent check of the d levels. Both say the same thing: on the hull by about
10 meV/atom against RbCl + PCl₅ + Rb₃Cr₂Cl₉.

**Against the error.** The calorimetric survey of this project gives halides a median
computed-minus-measured formation-enthalpy error of +1.3 meV/atom with a scatter (MAD) of
27 meV/atom (27 compounds). The margin of 10–11 meV/atom is smaller than that scatter,
so the stability is **not resolved**. Errors cancel in part within one chemistry (all
four phases are chlorides), which helps, but this margin is also set by a molecular solid,
PCl₅, which PBE without a dispersion correction describes worst of all the phases here
(section 8).

**At temperature** (phonons for every phase, 0 K DFT underneath): the margin stays
−11.3 meV/atom at 300 K, −11.0 at 450 K, −10.7 at 600 K and −10.4 at 800 K, against the
same assemblage, with a vibrational scatter of 3.75 meV/atom for magnetic 3d halides. The
tool treats PCl₅ as a solid at all these temperatures; in reality it sublimes at 433 K,
so these numbers describe a closed vessel.

**The family** (section 3) suggests the series is real in the calculation: Cs₄CrPCl₁₂ is
deeper (−18.2), K₄CrPCl₁₂ just above (+6.1), and the antimony and arsenic analogues sit on
or near the hull.

**A calibration from the simple salts.** The alkali hexachlorophosphates MPCl₆ are the
nearest compounds with measured chemistry. Each decomposes to MCl + PCl₅:

| salt | PBE above hull (meV/atom) | PBE-MP | lattice-energy estimate [1] | experiment [1] |
|---|---|---|---|---|
| NaPCl₆ | 77.0 | 75.8 | — | not reported |
| KPCl₆ | 53.5 | 51.9 | ≈ 49 above | not obtained |
| RbPCl₆ | 29.7 | 28.2 | — | not obtained |
| CsPCl₆ | 4.6 | 1.9 | ≈ 8 above | made; loses PCl₅ at about 220 °C |

The estimates are Muir's free energies of MPCl₆ → MCl + PCl₅, about −38 kJ/mol for K and
−6 kJ/mol for Cs from Kapustinskii–Yatsimirskii lattice energies. I divided them by the
8 atoms of the formula unit; they are not measured either. Muir made CsPCl₆ from CsCl and
PCl₅ in liquid HCl at about −95 °C. The same procedure with KCl or RbCl returned only the
starting materials, and Muir concluded that CsPCl₆ owes its existence to kinetics and is
probably the only metal hexachlorophosphate [1]. PBE gets the order right: Cs is the only
salt near the hull, and Rb sits 30 meV/atom above it. As far as these four salts can test
it, PBE does not misprice [PCl₆]⁻ salts. They also show the limit of the method: CsPCl₆ was made at 4.6 meV/atom
*above* the PBE hull, so a margin of this size does not decide which compound can be made.
For the target, the comparison means that the rubidium [PCl₆]⁻ salt alone is not stable.
The 10 meV/atom margin of Rb₄CrPCl₁₂ rests on the [CrCl₆]³⁻ half and on how the two
anions pack together.

## 6. How to make it

No preparation has been reported (section 9). What the hull proposes:

| reagents | ΔE (meV/atom of mixture) | remark |
|---|---|---|
| CrP + 4 RbCl₃ | −371.4 | R6 first (two reagents); RbCl₃ is a polychloride, not a stock reagent |
| 2.5 RbCl + PCl₅ + 0.5 Rb₃Cr₂Cl₉ | −11.3 | the decomposition read backwards |
| **4 RbCl + CrCl₃ + PCl₅** | **−33.7** | three common chlorides |
| 4 RbCl + 1/9 CrP + 8/9 CrPCl₉ | −64.7 | |
| Rb₃CrCl₆ + RbPCl₆ (tested) | −25.0 | both reagents above the PBE hull; RbPCl₆ could not be made [1] |

There are 27 closed routes, so no gas reservoir is needed.

**One route in practice.** 4 RbCl + CrCl₃ + PCl₅, ground together in a dry glovebox and
sealed in an evacuated ampoule.
- *Bottom of the window.* The highest Tammann temperature of the charge is RbCl's, 494 K;
  PCl₅'s is 217 K. CrCl₃ has no melting point on file (the estimator gives 752 ± 127 K,
  which I would not trust).
- *Top of the window.* PCl₅ sublimes at 433 K, so in an open vessel it leaves before
  anything else moves. In a sealed ampoule it stays, and its vapour pressure sets the
  limit. The target's own melting or decomposition point is not known. The nearest
  measured point is CsPCl₆. Held at about 220 °C (493 K) for 1 h in a 6 cm sealed
  capillary, it left CsCl behind, and PCl₅ collected as a sublimate at the cool end [1].
  A [PCl₆]⁻ salt therefore gives off PCl₅ at temperatures near RbCl's Tammann
  temperature. Two consequences follow, both my judgement: the ampoule must be
  isothermal, because any cold spot pulls PCl₅ out of the charge, and the firing should
  stay low, at about 470–520 K (200–250 °C), for long times rather than at higher
  temperatures. The habit for such charges (974 ± 223 K) assumes involatile reagents and does
  not apply.
- *As published for the nearest compound.* The one alkali hexachlorophosphate on record
  was made without heat. Dry HCl was condensed onto equimolar CsCl and solid PCl₅ (as
  [PCl₄][PCl₆]), the liquid was held at about −95 °C and stirred for 15 min, and the HCl
  was then allowed to evaporate over 2.5 h, all under dry nitrogen [1]. The same procedure
  with RbCl gave no reaction [1], so it cannot make the target from RbCl and PCl₅ alone.
  Whether it works when a chromium(III) source is present is open. Anhydrous CrCl₃ is
  unlikely to react at −95 °C (general knowledge, not retrieved), so Rb₃CrCl₆ would be the
  reagent to try, if it can be made.
- *First product.* For the pair RbCl + CrCl₃ the pathway tool predicts Rb₃Cr₂Cl₉ forms
  first, by 102 meV/atom at 573 K. That is one of the target's competitors. The residual
  driving force from it to the target was not priced, so whether Rb₃Cr₂Cl₉ becomes a dead
  end is open. Reacting RbCl with PCl₅ first will not help. No product could be priced for
  that pair, and none formed when it was tried in liquid HCl [1]. Adding PCl₅ in excess, so
  that the phosphorus side is saturated, remains an option.
- *Chlorine.* On the 0 K scale the target is within 25 meV/atom of the hull for μ_Cl
  between −1.28 and −0.61 eV. Pure Cl₂ at 1 bar reaches the upper end only above 825 K.
  Below that, a chlorine atmosphere is more oxidising than the target tolerates. A closed
  charge of the chlorides sets μ_Cl by itself and needs no added gas.

**Container.** The contact table says the compound coexists with carbon, nitrogen and the
alkali chlorides (NaCl, KCl, LiCl, RbCl) and with BaCl₂. It reacts on paper with silica
(−37.9 meV/atom, to RbCl, SiCl₄, phosphates and Rb₃Cr₂Cl₉), with BN (−13.2), with every
metal tested including Au (−17.3), Pt (−76.1) and Ta (−256.5), with water (−54.8) and with
oxygen (−348.2). A glassy-carbon liner inside the sealed ampoule is the choice these
numbers support. Silica ampoules are used routinely with PCl₅ in practice (general
knowledge, not retrieved); the computed reaction is a warning for long, hot firings.

**Metathesis** (tested). Three charges:
- Na₃CrCl₆ + 4 RbCl + PCl₅ → Rb₄CrPCl₁₂ + 3 NaCl, −20.8 meV/atom;
- CrCl₃ + NaPCl₆ + 4 RbCl → Rb₄CrPCl₁₂ + NaCl, −60.6 meV/atom;
- 2 Rb₂SO₄ + CrCl₃ + PCl₅ + 2 BaCl₂ fails: oxygen goes to phosphorus and sulfur
  (CrP₃O₉, SO₂Cl₂, Rb₂S₂O₇) and the target does not form.

The two sodium charges work on paper, and NaCl coexists with the target, so it does not
attack it. The second charge is not practical, however. NaPCl₆ lies 77 meV/atom above the
PBE hull and has never been made; CsPCl₆ is the only alkali hexachlorophosphate on
record [1]. Its −60.6 meV/atom is mostly the instability of that reagent. In either case
the NaCl cannot be washed out: water destroys the product. Metathesis gives a mixture,
not a cleaner route, unless a dry solvent that dissolves NaCl and not the target is found.

**Powder pattern** (Cu Kα, PBE cell; PBE cells usually run 0.5–2 % long, so measured
lines would appear at slightly higher angles): 001 8.60° (8), 101 15.02° (38), 112 24.62°
(31), 200 24.73° (19), 202 30.32° (100), 113 31.48° (13), 004 34.92° (21), 220 35.26°
(55), 224 50.47° (24), 400 50.72° (16), 422 60.24° (20). The reflections with h + k + l odd
(001, 101, 113) exist only because Cr and P are ordered; in a cell with the two
octahedra disordered they vanish and the pattern becomes that of a cubic K₂PtCl₆-type
cell (my reading of the extinction rule). The 101 line at 15° is the test of order.

**Spectroscopic fingerprints of [PCl₆]⁻** (measured on other salts). In CsPCl₆ [1]: Raman
ν₁ 359 cm⁻¹ (strong), ν₂ 268 and 277, ν₅ 250 and 240; IR ν₃ 440 (very strong) and ν₄ 286;
³¹P MAS NMR a single line at −294.7 ppm from 85 % H₃PO₄. In salts with organic cations
[2]: ³¹P between 295 and 305 ppm to high field (written +295 to +305 in the older sign
convention), and ³⁵Cl NQR lines between 28.4 and 30.7 MHz at 77 K. If the target forms,
³¹P near −295 ppm and a strong IR band near 440 cm⁻¹ confirm the anion. My reading of the
stored cell: the PCl₆ group has two chlorine sites, 2 axial and 4 in-plane, so ³⁵Cl NQR
should show two [PCl₆]⁻ lines with intensities 1 : 2. Et₄NPCl₆ shows that pattern, with
lines at 29.37 and 30.025 MHz [2]. Paramagnetic Cr(III) may broaden these lines.

**What an impurity means.** Rb₃Cr₂Cl₉ with RbCl: phosphorus lost (PCl₅ escaped or was
short). A sublimate in a cool part of the ampoule with Raman bands at 178, 242, 253, 279,
359, 457 and 656 cm⁻¹ is [PCl₄][PCl₆], the form PCl₅ takes when it condenses from the
vapour [1]. PCl₃ or POCl₃ in the ampoule, or chromium phosphate in the solid: moisture
or oxygen got in, or the charge reacted with the silica. POCl₃ also shows in the IR, at
588 and 336 cm⁻¹, as it did in CsPCl₆ [1].

**Hazards.** PCl₅ reacts violently with water and releases HCl; it is corrosive. The
target is expected to hydrolyse the same way (contact table: reacts with water). CsPCl₆
was handled only under dry nitrogen, and even so its IR spectrum showed POCl₃ from
decomposition of the sample [1]. Handle
everything under dry inert gas. Chromium here is Cr(III), not the carcinogenic Cr(VI);
rubidium salts are of low toxicity. (General knowledge, not retrieved.)

## 7. What it is good for

Nothing has been reported. It is a candidate, not a use: a well-separated array of S = 3/2
Cr(III) ions, which makes it a possible weakly coupled magnet, and a member of a large
computed family of A₄M(III)M′(V)Cl₁₂ salts whose order can be read from one powder line.
Its moisture sensitivity limits any application outside a sealed environment.

## 8. How this could be wrong

- **The margin is below the error.** 10–11 meV/atom against a halide scatter of
  27 meV/atom. The compound could be above the hull in reality.
- **PCl₅ sets the margin.** PCl₅ is a molecular-ionic solid, and PBE without dispersion
  underbinds such solids. The database's lowest PCl₅ (R-3m, 54 atoms) is 9.7 meV/atom
  below its tetragonal P4/n entry. Solid PCl₅ is the ionic salt [PCl₄][PCl₆] [1, 2]; that
  its measured structure is the tetragonal one is general knowledge, not retrieved. PCl₅ supplies 6 of the 18 atoms of the
  competing assemblage, so if PCl₅ were bound more strongly by δ per atom, the target's
  margin would shrink by δ/3: a 20 meV/atom error in PCl₅ is about 7 meV/atom here.
- **The [PCl₆]⁻ salts are borderline in reality too.** PBE puts RbPCl₆ 30 meV/atom above
  the hull, and RbPCl₆ could not be made; CsPCl₆, 4.6 above, could, but only by a
  low-temperature route, and it loses PCl₅ at about 220 °C [1] (section 5). The
  calculation and the experiments agree on the order. The same comparison shows that
  CsPCl₆ exists a few meV/atom above the PBE hull, which is the size of this compound's
  margin. If the target can be made, it may be made only by a low-temperature route, like
  CsPCl₆, and a sealed-ampoule firing could decompose it instead.
- **The d levels.** The 0.22 eV gap means filled Cr levels sit close to empty [PCl₆]⁻
  levels in PBE. A functional that places localised d states correctly (PBE + U, a
  hybrid) would move them apart and could change the formation energy of this compound
  relative to Rb₃Cr₂Cl₉, where no such levels are close. Neither was computed.
- **The ordering.** The cell orders Cr and P in layers. A different ordering of the two
  octahedra, or disorder, was not compared; the family label in the database is the
  only structure considered.
- **Magnetism.** Only the ferromagnetic setting was computed; the ground state is likely
  antiferromagnetic or paramagnetic, with an energy difference far below the margin.
- **Kinetics.** All reaction energies are 0 K thermodynamics. Favourable is not fast,
  and PCl₅'s volatility makes the composition hard to hold. RbCl and PCl₅ did not react in
  liquid HCl [1], although the hull says nothing about whether they should.

## 9. Literature

**Searches** (OpenAlex unless noted; hits in brackets):
- "Rb4CrPCl12" (OpenAlex, Crossref, arXiv) [0]
- "hexachlorophosphate hexachlorochromate(III) rubidium double salt" [0]
- "RbPCl6 rubidium hexachlorophosphate crystal structure" [0]
- "Rb3CrCl6 crystal structure chromium chloride rubidium" [0]
- "PCl6- anion salts with transition metal chloride complex anions PCl4+ chlorochromate" [0]
- "alkali metal hexachlorophosphates MPCl6 preparation" [0]
- "chromium(III) chloride phosphorus pentachloride adduct PCl4 CrCl4" [0]
- "hexachloroantimonate(V) hexachlorometallate(III) mixed-valence caesium double perovskite Cs4 Cl12" [0]
- "hexachlorophosphate" [5; refs 1, 2, both read in full, neither on this compound]
- "rubidium chloride phosphorus pentachloride" [8; none relevant]
- "rubidium hexachlorochromate(III)" [1; a thesis on Cr(II), not relevant]
- "A3CrCl6 chlorochromates(III) alkali metal crystal structures Cs3CrCl6 Rb3CrCl6" (OpenAlex, Crossref) [8; none relevant]
- "Rb3Cr2Cl9 magnetic" (Crossref) [5; none relevant]
- "tetrachlorophosphonium hexachlorochromate" (OpenAlex, Crossref) [6; ref 3]
- Wikipedia: Rb4CrPCl12, rubidium hexachlorophosphate, rubidium hexachlorochromate,
  hexachlorophosphate: no page about this compound.

**Result.** No report of Rb₄CrPCl₁₂ found. This is a statement about the searches, not
evidence that the compound is unknown; much of the older halide literature is poorly
indexed, and a structural-database check by a person is still owed. The project's
ledger of leads and its screens hold no entry for it, and no measured fact is on file.
The two hexachlorophosphate papers below do not mention it. The nearer one [1] says that
no metal hexachlorophosphate other than CsPCl₆ was known in 1991; it does not discuss
mixed salts with transition-metal anions.

**References**
1. A. S. Muir, "Preparation and spectroscopic characterization of caesium
   hexachlorophosphate", *Polyhedron* **10**, 2217–2219 (1991),
   https://doi.org/10.1016/s0277-5387(00)86142-2. *Read: full text.* Reports the first
   alkali hexachlorophosphate, CsPCl₆, made from CsCl and PCl₅ in liquid HCl at about
   −95 °C. It gives the IR, Raman and ³¹P MAS NMR data and its decomposition to
   CsCl + PCl₅ at about 220 °C. The same route failed for KPCl₆ and RbPCl₆. It also quotes
   lattice-energy estimates of the decomposition free energies (−38 kJ/mol for K, −6 for
   Cs).
2. K. B. Dillon, R. J. Lynch, R. N. Reeve, T. C. Waddington, "A ³¹P NMR and ³⁵Cl NQR
   investigation of some hexachlorophosphates", *J. Inorg. Nucl. Chem.* **36**, 815–817
   (1974), https://doi.org/10.1016/0022-1902(74)80818-3. *Read: full text.* Reports ³¹P
   shifts and ³⁵Cl NQR frequencies of [PCl₆]⁻ in salts with organic cations (Et₄N⁺,
   Ph₃PCl⁺, tropylium, collidinium). There is no alkali salt, and the crystal structures
   were not known.
3. K. R. Seddon, V. H. Thomas, "Tetrachlorophosphonium oxotetrachlorochromate(V)",
   *Inorg. Chem.* (1978), https://doi.org/10.1021/ic50181a050; abstract read through
   *Chem. Inf.* https://doi.org/10.1002/chin.197824034. *Read: abstract and title.* Chromyl
   chloride, CrO₂Cl₂, and PCl₅ react to a salt of the [PCl₄]⁺ cation and a chromium(V)
   oxochloride anion: phosphorus(V) chloride and a chromium halide combine into a salt,
   here with phosphorus as the cation, not as [PCl₆]⁻.
4. J. Schmidt et al., the Alexandria database, *Sci. Data* (2022),
   https://doi.org/10.1038/s41597-022-01177-w. The source of the computed structures and
   energies; cited as the data source.

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, magnetic moments,
  the reference; also the rows of NaPCl₆, KPCl₆, RbPCl₆ and CsPCl₆ for the calibration in
  section 5), `energy_runs_pbe_mp`, the transport tables, and the EquFlashV2 elastic
  and phonon tables. Reaction energies, routes, contact, firing window, pathway and
  margins at temperature come from the hull and reaction table built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph`
  repository). The group's DFPT phonon set (Quantum ESPRESSO, PBEsol) was searched and
  does not hold this compound.
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/wikipedia.py`, `tools/card.py`;
  tuga-sp for the machine-learned moduli and gaps.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge or on my own reading of the structure,
  the text says so.
