# SbCl₃F₂ — antimony(V) trichloride difluoride, a molecular crystal of fluorine-bridged tetramers

*A Material a Day · entry 40 · 2 December 2026 · status: **known***

> **In one paragraph.** SbCl₃F₂ is a known compound. Two single-crystal studies have
> been published: one in 1976–77 from SbCl₄F and SbF₅ in liquid SO₂ at room temperature
> [1, 2], one in 1994 from HCl in HF/SbF₅ at −40 °C, measured at 169 K [3]. Both describe
> the solid in the same way: molecules (SbCl₃F₂)₄, in which four distorted SbCl₃F₃
> octahedra are joined by cis fluorine bridges into an eight-membered Sb₄F₄ ring. It is
> colourless and melts at 62–63 °C [2]. The two studies disagree on the space group
> (I4 against I‑4) and on the c axis by 4 %, and the colder cell has the longer c, so the
> difference is not thermal contraction. The stored PBE structure matches the 1994 one
> atom for atom. Its Sb–Cl and bridging Sb–F bonds are within 1–2 % of the measured
> ones (the terminal Sb–F bond, on which the two measurements disagree, 5 % short of the
> 1994 value), but the cell is 11 %
> too large in volume: PBE without a dispersion correction gets the molecule right and
> pushes the molecules apart. PBE puts SbCl₃F₂ on the convex hull of Sb–Cl–F, but only
> 7.6 meV/atom (`energy_runs_pbe`) or 2.1 meV/atom (`pbe_mp`) below its competitors,
> against a 27 meV/atom scatter of computed halide energies. The compound is a
> moisture-sensitive Sb(V) halide and is made in solution, not fired.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | SbCl₃F₂, in the solid (SbCl₃F₂)₄ |
| Name | antimony(V) trichloride difluoride (antimony trichloride difluoride) |
| Alexandria id | `agm003232050` (PBE table) |
| Space group (PBE) | I‑4, no. 82, Z = 8 (two tetramers per cell) |
| Cell (PBE) | a = 13.651 Å, c = 7.398 Å |
| Cell (measured, 1994, 169 K) | I‑4, a = 12.816(5) Å, c = 7.581(6) Å, Z = 8 [3] |
| Cell (measured, 1977, temperature not stated) | I4 (no. 79), a = 12.81(1) Å, c = 7.282(7) Å, Z = 8 [2] |
| Volume per formula unit | 172.3 Å³ (PBE); 155.6 Å³ (1994); 149.4 Å³ (1977) |
| Density | 2.56 g cm⁻³ (PBE); 2.839 g cm⁻³ reported in 1994 [3]; 2.96 g cm⁻³ reported in 1977 [2] |
| Appearance, melting point | colourless crystals, m.p. 62–63 °C [2] |
| Structure type | own type, database label `AB2C3_tI48_82_g_2g_3g`; isotypic with SbCl₄F (see §3) |
| Formation energy | −1.298 eV/atom (PBE) |
| Mineral | none |

**Calibration of the cell.** This is the point of the entry, and it is a lesson about
the functional more than about the compound:

| | a (Å) | c (Å) | V per formula unit (Å³) | ΔV against 1994 | ΔV against 1977 |
|---|---|---|---|---|---|
| measured, 1994, 169 K [3] | 12.816 | 7.581 | 155.6 | — | |
| measured, 1977 [2] | 12.81 | 7.282 | 149.4 | | — |
| PBE (`energy_runs_pbe`) | 13.651 | 7.398 | 172.3 | +10.7 % | +15.4 % |
| PBEsol (`energy_runs_ps`) | 13.077 | 7.143 | 152.7 | −1.9 % | +2.2 % |
| PBE, I4 arrangement (`agm003232051`) | 13.994 | 7.294 | 178.5 | +14.7 % | +19.5 % |

The molecules are held together only by weak contacts between halogen atoms, and PBE
has no van der Waals attraction: the a axis comes out 6.5 % too long. PBEsol, which
binds more strongly although it has no dispersion term either, happens to land within
2 % of both measurements. The 1994 cell was measured at 169 K; the 1977 paper does not
state a temperature, and the 1994 authors refer to that structure as the room-temperature
modification. The colder cell has the same a and a c longer by 0.30 Å, so the difference
between them cannot be thermal contraction; the 1994 authors describe it as a different
modification (see §3). Against the 169 K cell, which is the cleaner comparison for a 0 K
calculation, PBE is 10.7 % too large in volume, and cooling further would only widen
that. The isotypic SbCl₄F shows the same effect more strongly: PBE gives
a = 13.749 Å, c = 8.469 Å against a measured a = 12.784 Å, c = 7.741 Å [4], 27 % too
large in volume.

**Calibration of the molecule.** The error is in the packing, not in the molecule. With
the published atomic positions [3] the stored PBE structure and the 1994 structure are
the same arrangement (pymatgen structure matcher, normalised rms displacement 0.07),
and the bonds compare as follows (1994 and 1977 from the papers' bond tables; Sb–F–Sb,
Sb···Sb and Cl···Cl for 1994 computed here from the published coordinates):

| | PBE | 1994, 169 K [3] | 1977 [2] | PBE against 1994 |
|---|---|---|---|---|
| Sb–F terminal (Å) | 1.907 | 2.002(8) | 1.92(3) | −4.7 % |
| Sb–F bridging (Å) | 2.116, 2.119 | 2.069(9), 2.079(9) | 2.07(2), 2.07(2) | +2.1 % |
| Sb–Cl (Å) | 2.317, 2.320, 2.325 | 2.268(5), 2.269(6), 2.357(6) | 2.23(1), 2.28(2), 2.29(2) | +1.0 % (mean) |
| F–Sb–F in the ring (°) | 79.4 | 79.6(4) | 80.2(9), 77(1) | −0.2° |
| Sb–F–Sb (°) | 169.5 | 169.5 | 164(2) | 0 |
| Sb···Sb across a bridge (Å) | 4.22 | 4.13 | — | +2.1 % |
| shortest Cl···Cl between molecules (Å) | 3.51 | 3.42 | — | +2.7 % |

The ring angles are reproduced to within a fraction of a degree, the bridging and Sb–Cl
bonds come out 1–2 % long, which is usual for PBE. The terminal Sb–F bond is the
exception: PBE makes it 4.7 % shorter than the 1994 value but agrees with the 1977 value
to 0.7 %; the two measurements themselves differ by 0.08 Å, and the 1994 refinement
treated fluorine isotropically. PBE also makes the three Sb–Cl bonds nearly equal, where
the 1994 structure has one 0.09 Å longer than the other two. The molecule is about 2 %
too large across (Sb···Sb), while the a axis is 6.5 % too long: most of the excess volume
is the space between the molecules.

No Wikipedia page about this compound was found.

The full site list and coordination shells are in [`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Sb–Cl–F phase diagram with SbCl3F2 marked">
</picture>

The Sb–Cl–F triangle from `energy_runs_pbe` has 18 phases on its hull. Almost all of
them sit in a narrow band at Sb : halogen between 1 : 3 and 1 : 5, because antimony
takes either three halogens (Sb(III)) or five (Sb(V)). SbCl₃F₂ lies on the Sb(V) line
between SbCl₅ and SbF₅, two fifths of the way from SbCl₅, with SbCl₄F and Sb₂Cl₇F₃ on
the same line on its chlorine side.

| neighbour (shares a facet with SbCl₃F₂) | what it is | PBE depth below its own competitors (meV/atom) |
|---|---|---|
| Sb₂Cl₇F₃ (C2) | an Sb(V) chloride fluoride, chlorine-richer | 1.0 |
| SbF₄ (P2₁) | a mixed-valence Sb(III)/Sb(V) fluoride | 6.3 |
| Sb₂F₇ (P2₁/m) | a mixed-valence Sb(III)/Sb(V) fluoride | 14.2 |
| Cl₂ | element | — |

The `pbe_mp` table holds two phases on this line that the `pbe` table lacks: SbCl₂F₃
(P2₁/c) and Sb₃Cl₁₁F₄ (P2₁/c). In `pbe_mp` they are what SbCl₃F₂ competes against
(§5). Their compositions match two phases described in the literature: "SbCl₂F₃", which
is the salt [SbCl₄]⁺[Sb₂Cl₂F₉]⁻, and a trimer Sb₃Cl₁₀.₇₅F₄.₂₅ [5]. We have not compared
their structures with the database's.

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" width="760" alt="SbCl3F2 viewed along c and from the side: Sb4F4 rings of SbCl3F3 octahedra">
</picture>

*Left, along c: one (SbCl₃F₂)₄ molecule in the centre of the cell. Right, from the side.
Antimony purple, chlorine green, fluorine yellow; only Sb–F and Sb–Cl bonds are drawn.*

| site | Wyckoff | neighbours (PBE) |
|---|---|---|
| Sb | 8g | F 1.907 Å (terminal); F 2.116, 2.119 Å (bridging); Cl 2.317, 2.320, 2.325 Å |
| Cl1, Cl2, Cl3 | 8g each | one Sb, 2.317–2.325 Å |
| F1 (bridging) | 8g | two Sb, 2.116 and 2.119 Å |
| F2 (terminal) | 8g | one Sb, 1.907 Å |

Each antimony is six-coordinate: three chlorines on one face of the octahedron (fac),
one terminal fluorine, and two bridging fluorines cis to each other
(F–Sb–F 79.4°). Each bridging fluorine joins two antimony atoms at Sb–F–Sb 169.5°,
Sb···Sb 4.22 Å. Four octahedra close into a puckered Sb₄F₄ ring, giving an isolated
molecule (SbCl₃F₂)₄ around the 4̄ axis. Apart from its own six neighbours, no atom
comes within 3.8 Å of an antimony; the molecules touch through their halogens only. This is the description both experimental papers give: cis-fluorine-bridged
tetramers with a distorted octahedral arrangement of three chlorines and three fluorines
around each antimony [1–3].

**I4 or I‑4.** The systematic absences allow I4, I‑4 and I4/m. The 1977 study chose I4
because only that group let it interpret the Patterson map; it refined 265 independent
reflections to R′ = 0.073, with only antimony anisotropic [2]. The 1994 study solved the
structure by direct methods in I‑4 from 1049 independent reflections (942 used,
R = 0.075), with the tetramers on the 4̄ axes [3]. The 1994 crystals grew from HF at
−40 °C, the 1977 ones by vacuum sublimation at 50 °C; the 1994 authors call theirs a
modification differing from the room-temperature one by a c axis 0.30 Å longer, and do
not discuss the change of space group. One of the 1977 atomic positions, Cl(2), is
misprinted (as printed it lies 0.6 Å from antimony), so we could not rebuild the 1977
structure and compare it with the stored I4 one; its bond lengths above come from the
paper's own table. In the database both arrangements are present: the I‑4 structure
(`agm003232050`) is the lowest, and the I4 structure (`agm003232051`) lies 0.9 meV/atom
above it in PBE, 1.2 in `pbe_mp` and 4.2 in SCAN. Energies of 1–4 meV/atom are below
what any of these functionals can resolve for a molecular crystal, so the calculation
does not decide whether the two reports are two polymorphs or one structure refined in
two groups.

**The family.** The same tetramer is known for SbCl₄F, which crystallises in I‑4 with
a = 12.784, c = 7.741 Å and eight-membered Sb₄F₄ rings [4], and the database has
SbCl₄F (`agm003232204`) in the same arrangement, on the hull with a depth of 5.4 meV/atom.
TaCl₄F (`agm003232364`) is also stored in this type, on the PBE hull with a depth of
20.5 meV/atom; we did not search its literature. A 1979 study found a third member,
(Sb₂Cl₆.₅F₃.₅)₂, made of the same tetramers with chlorine partly replaced by fluorine on
two of the four antimony sites [6]. Its composition, Sb₄Cl₁₃F₇, is stored in the
database as an ordered triclinic cell (`agm003233248`), 0.7 meV/atom above the hull. The
series SbCl₅₋ₓFₓ is therefore a family of molecular tetramers and trimers whose halogen
sites are partly interchangeable [5, 6], and any single stored ordering is a
representative of it rather than the whole story.

## 4. Computed properties

### Electronic structure

| | gap (eV) |
|---|---|
| PBE (`energy_runs_pbe`) | 1.84 indirect, 1.86 direct |
| PBEsol | 1.87 |
| SCAN (on the PBEsol cell) | 2.34 indirect, 2.37 direct |
| machine-learned MBJ estimate (tuga-sp, from the PBE structure) | 3.98 (model error 0.17 eV on its test set) |
| measured | none found |

The compound is closed shell (Sb⁵⁺, 4d¹⁰) and nonmagnetic. PBE underestimates band
gaps, and SCAN and the machine-learned MBJ estimate both give larger values, but we
found no optical measurement to fix the true gap.

### Dielectric response (PBE, DFPT)

ε∞ = 2.35, 2.42, 2.42 along the principal axes (mean 2.40), refractive index 1.55. Born
effective charges: Sb 3.85 (2.98–4.36 along the principal directions), Cl −0.56, F −1.09
(trace averages). These are the clamped-ion electronic response; the static dielectric
constant, which includes the lattice, is not computed. The PBE cell is 11 % too large,
which lowers ε∞ somewhat.

### Charge transport

The transport table gives an electron density-of-states mass of 1.4 mₑ and a hole mass
of 15 mₑ, the flat valence band of a molecular crystal of halogen lone pairs. A
moisture-sensitive molecular solid is not a semiconductor anyone would dope, so the
Seebeck values in [`properties.json`](properties.json) are listed there and not
discussed.

### Mechanical (machine-learned)

| | bulk (GPa) | shear (GPa) | Young's (GPa) |
|---|---|---|---|
| tuga-sp (from the PBE structure) | 5.8 | 1.8 | 3.6 |
| EquFlashV2 elastic tensor (database, relaxed ions) | 1.9 | 1.1 | 2.8 |

Both models describe a very soft solid, as expected for a molecular crystal, and they
disagree by a factor of three on the bulk modulus. Both work on the PBE cell, in which
the molecules are too far apart, so both are likely to be too low. Take them as
"a few GPa".

### Lattice dynamics (EquFlashV2 machine-learned potential, database)

The harmonic phonons from the database's machine-learned potential (2 × 2 × 1 supercell,
PBE cell) are flagged as stable, with a lowest frequency of 5 cm⁻¹ at the commensurate
points, but 4.4 % of the interpolated mesh has small imaginary frequencies down to
−45 cm⁻¹. In a
molecular crystal those are the rotations and translations of whole molecules, the
softest and least accurate part of a machine-learned spectrum on a cell 11 % too large;
we read them as noise in the intermolecular modes, not as an instability of the tetramer.
The top of the spectrum is 623 cm⁻¹, presumably the stretch of the short terminal Sb–F bond.

### Measured, beside the computed

| | computed | measured |
|---|---|---|
| highest vibrational frequency (cm⁻¹) | 623 (EquFlashV2, PBE cell) | Raman ν(Sb–F) 649 and 621 [2]; 660 and 610 [3] |
| Raman, other bands (cm⁻¹) | not computed | 488 (Sb–F–Sb bridge), 406, 380 (Sb–Cl equatorial), 349 (Sb–Cl axial), 240–125 (ring deformations), 93 (lattice) [2]; 445, 402, 385, 355, 170, 150, 135, 110 [3] |
| ¹²¹Sb Mössbauer, 4 K | not computed | isomer shift +6.84 mm s⁻¹ against InSb, e²qQ +9.75 mm s⁻¹, η = 0.88 [2] |
| melting point | 380 ± 90 K (machine-learned estimate from shear modulus and phonons) | 335–336 K (62–63 °C) [2] |

The top of the machine-learned spectrum lies 26 cm⁻¹ (4 %) below the highest Raman band
of 1977 and 37 cm⁻¹ (6 %) below that of 1994; we have not matched the computed modes to
the measured bands one by one, so this compares only the ends of the two spectra. The
assignments in both papers are by analogy with SbCl₄F and are called tentative. The two
Raman lists agree in pattern but differ by up to 43 cm⁻¹ in the bridge band (488
against 445 cm⁻¹); the 1994 authors nevertheless call the agreement good. The melting
estimate is 13 % above the measured value, inside its stated error of 24 %. The large
quadrupole coupling and asymmetry parameter are, in the 1977 authors' reading, the
signature of the distorted octahedron.

### Not computed

Phonons and electron-phonon coupling with DFPT: SbCl₃F₂ is not among the group's
Quantum ESPRESSO calculations. Static dielectric constant, optical absorption, Γ-point
Raman frequencies and intensities to assign the measured bands, the ¹²¹Sb Mössbauer
parameters.

## 5. Is it stable?

| table | distance above the hull | depth below the competitors | competitors |
|---|---|---|---|
| `energy_runs_pbe` | 0 | 7.6 meV/atom | Sb₂Cl₇F₃, SbF₄, Sb₂F₇, Cl₂ (facets) |
| `energy_runs_pbe_mp` | 0 | 2.1 meV/atom | 0.2 Sb₃Cl₁₁F₄ + 0.4 SbCl₂F₃ |
| SCAN (single points on PBEsol cells) | 0 | 9.8 meV/atom | |

All three tables put SbCl₃F₂ on the hull. The `pbe` depth is measured against a
smaller set of competitors: the two phases that set the `pbe_mp` margin are not in the
`pbe` table, so the 7.6 meV/atom overstates the margin, and 2.1 meV/atom is the better
figure. The calorimetric scatter of computed halide formation energies is 27 meV/atom
(mean deviation over 27 halides, bias +1 meV/atom), **ten times the margin**. The
calculation says SbCl₃F₂ is one of several Sb(V) chloride fluorides of almost the same
energy; it does not say which of them is the stable one. The two crystal structures
settle that it exists.

At temperature (`pbe_mp` hull, harmonic phonons, competitors' vibrations partly
estimated) the margin moves from −0.7 meV/atom at 0 K to +2.3 at 233 K and +3.6 at
298 K: slightly above its competitors at room temperature, within the error. The tool
flags the lattice as soft, which doubles its own vibrational uncertainty. What decides
the matter in practice is that these compounds exchange halogens in the melt and in
solution, and the reported solids are partly disordered [5, 6].

## 6. How to make it

**As published.** Neither preparation is a solid-state reaction:

- **1977** [2]. SbCl₄F (0.719 g, 2.54 mmol) and SbF₅ (0.206 g, 0.95 mmol), a molar ratio
  of 2.7 : 1, in the two halves of a dry Pyrex double ampoule; 25 cm³ of SO₂ condensed
  onto the SbF₅ at −196 °C and the ampoule sealed. The SO₂–SbF₅ solution was warmed to room
  temperature, poured onto the SbCl₄F and stirred for 8 h, then filtered and the SO₂
  evaporated, leaving a colourless crystalline solid (m.p. 62–63 °C). Single crystals
  were grown by vacuum sublimation at 50 °C in a thin-walled quartz capillary.
- **1994** [3]. SbF₅ (216 mg, 1 mmol) in 2 g of anhydrous HF in a 30 ml Kel-F reactor,
  110 mg (3 mmol) of HCl condensed on at −196 °C, warmed to −40 °C and stirred for 48 h;
  SbCl₃F₂, insoluble in HF, slowly separates as colourless cuboid crystals, and the HF
  is pumped off at −60 °C. The net reaction given is H₂F⁺SbF₆⁻ + 3 HCl → SbCl₃F₂ + 5 HF.
  Elemental analysis (found against calculated): Sb 45.6 (45.75), Cl 39.8 (39.97),
  F 14.6 (14.28) %. With one equivalent of HCl at −78 °C the product is instead the salt
  H₂F⁺SbClF₅⁻, which decomposes above −50 °C to SbF₅, HCl and HF.

**What the hull proposes** (`pbe_mp` route table; energies per atom of the whole charge):

| rank (R6) | charge | ΔE (meV/atom) | comment |
|---|---|---|---|
| 1 | 0.2 Sb₃Cl₁₁F₄ + 0.4 SbCl₂F₃ | −2.1 | the competing assemblage read backwards |
| 2 | ½ SbCl₄F + ½ SbCl₂F₃ | −6.4 | |
| 4 | ⅓ SbCl₅ + ⅔ SbCl₂F₃ | −14.1 | |
| 5 | ¾ SbCl₄F + ¼ SbF₅ | −16.9 | **the 1977 route** [2] |
| 6 | 0.6 SbCl₅ + 0.4 SbF₅ | −37.2 | the two commercial pentahalides |

All of these are halogen redistributions among Sb(V) halides, with margins of 2 to 37
meV/atom, at or below the error. The hull finds the published 1977 charge, ranked fifth,
in its exact 3 : 1 stoichiometry (3 SbCl₄F + SbF₅ → 4 SbCl₃F₂); the 1977 authors weighed
out 2.7 : 1, a slight excess of SbF₅. It adds the simplest one: mixing SbCl₅ and SbF₅ in a 3 : 2 ratio. That this gives
SbCl₃F₂ rather than a disordered mixture is not something a 0 K energy can promise.
The tool's reagent check marks both pentahalides as molecular (fewer than one lattice
per four halogens) and does not count them as weighable solids. SbCl₅ melts at 276 K
(the tool's tables), and SbF₅ is also a liquid at room temperature (general knowledge),
so the natural medium is a
solution or the liquid mixture at or below room temperature. **Mixing SbF₃ with SbCl₅**
instead goes to SbCl₃ + Sb₃Cl₁₁F₄ + SbF₃ (−8.4 meV/atom): the Sb(III) fluoride takes
chlorine and is reduced, and no SbCl₃F₂ forms.

**The 1994 charge on the hull.** SbF₅ + 3 HCl, the net of the 1994 reaction without the
solvent, goes on the `pbe_mp` hull to Sb₃Cl₁₁F₄, HF and an HF–SbF₅ adduct (stored as
SbH₇F₁₂), −83 meV/atom, and not to SbCl₃F₂ + 3 HF. At 0 K and without solvent the hull
prefers to put the fluoride into HF–SbF₅ and leave a chlorine-richer chloride fluoride.
In the experiment SbCl₃F₂ is insoluble in HF and drops out of solution at −40 °C, which
a solid-state hull cannot represent; this route is not one the hull would have proposed.

**Metathesis, tested.** A fluoride donor exchanging with SbCl₅:

| charge | result | ΔE (meV/atom) |
|---|---|---|
| SbCl₅ + 2 NaF | NaCl + ⅔ NaSbCl₆ + ⅓ NaSbF₆ | −80 |
| SbCl₅ + 2 KF | KCl + ⅔ KSbCl₆ + ⅓ KSbF₆ | −164 |
| SbCl₅ + 2 AgF | AgSbCl₆ + Ag₃SbCl₂F₆ + Ag₄Cl₅ + SbF₃ | −207 |
| SbCl₅ + CaF₂ | no reaction | 0 |

Metathesis fails in all four. Alkali and silver fluorides are too basic: they give the
fluoride or chloride ion to Sb(V) and make hexahaloantimonate(V) salts instead of a
neutral molecule. CaF₂ holds its fluoride too tightly to give any. The literature agrees
for the alkali halides: in liquid SO₂ they give M[SbCl₆], Na[SbCl₄F₂] and Na[SbCl₂F₄]
with antimony(V) halides [5]. The contact table says the same about the product: NaF,
KF, LiF, NaCl and KCl all convert SbCl₃F₂ into MSbF₆ + SbCl₄F (−28 to −59 meV/atom). No
closed-route problem arises, so the reservoir routes were not needed.

**Window.** At 0 K SbCl₃F₂ stays the stable phase over 0.42 eV of chlorine potential
(−0.88 to −0.46 eV relative to Cl₂) and 0.65 eV of fluorine potential. The tool's translation of these limits into furnace
temperatures does not apply to a compound made in solution below room temperature, and
we do not quote it.

**Container and atmosphere.** The contact table finds SbCl₃F₂ inert only towards N₂,
CO₂ and B₂O₃. It reacts with water (hydrolysis), with oxygen, with every metal in the
list including gold and platinum (−23 and −101 meV/atom), and
with every oxide ceramic, silica only marginally (−8.5 meV/atom, below the error). The
container must therefore be chosen on kinetic grounds, and the papers did so: the 1977
work used a Pyrex ampoule and sublimed the crystals at 50 °C in a quartz capillary [2],
so silica survives in practice what the hull marks as a marginal reaction; the 1994 work
used a Kel-F (polychlorotrifluoroethylene) reactor on a stainless-steel vacuum line, with
solids handled under nitrogen [3]. Neither material is in the contact list. Dry nitrogen
or argon.

**Powder lines** (Cu Kα, computed from the PBE structure; positions shifted to the
measured 1994 cell in brackets): 110 at 9.16° (9.75°), 101 at 13.61° (13.56°, the
strongest line), 220 at 18.38° (19.58°), 211 at 18.85° (19.40°), 002 at 24.06°
(23.45°). Reading an impurity off a powder pattern is hard here: SbCl₄F has the same
structure and a cell within 1 % in a [4], and the partly substituted tetramers of the
family give the same pattern [6]. The original work used Raman and ¹²¹Sb Mössbauer
spectroscopy to tell the members apart [2, 5]. SbCl₃ (a different pattern) means
chlorine was lost and Sb(V) was reduced; oxide chlorides mean moisture.

**Hazards.** Antimony(V) halides are corrosive, fume in moist air and hydrolyse to
hydrogen chloride and hydrogen fluoride; the 1994 preparation uses anhydrous HF.
Antimony compounds are toxic. (General chemical knowledge, not retrieved.)

**Known compound: practice against the hull.** The 1977 preparation is the hull's
fifth route, a redistribution between SbCl₄F and SbF₅, run near its stoichiometric ratio
at room temperature. The hull's first routes start from SbCl₂F₃ and Sb₃Cl₁₁F₄, phases
that are themselves mixed-halide salts or disordered and are not reagents anyone stocks.
The 1994 preparation, halogen exchange with HCl in HF, is not on the hull's list and its
net charge goes elsewhere at 0 K. The route the hull adds, SbCl₅ + SbF₅, is not used in
either paper.

## 7. What it is good for

SbCl₃F₂ has no use of its own that we found; neither crystallographic paper names one.
The 1977 paper introduces it among the antimony pentahalides, which it describes as
Lewis-acid catalysts with industrial applications [2]; the 1994 work met it as the end
product of halogen exchange while studying protonation in the superacid HF/SbF₅ [3].
SbCl₅ is used as the catalyst for the
liquid-phase exchange of chlorine for fluorine in chlorocarbons with HF, and in the
fluorination of tetrachloroethene under these conditions the active catalyst is
reported to be the mixed halide SbCl₃F₂ [7] (abstract read). Mixed chloride–fluorides of antimony have also been
intercalated into graphite [8] (title only).

## 8. How this could be wrong

- **The margin is not a result.** 2.1–7.6 meV/atom against 27 meV/atom of halide
  scatter. The two PBE tables do not even agree on the competitors.
- **The cell.** PBE without dispersion gives 11–15 % too much volume for this crystal,
  and every property computed on that cell (ε∞, the moduli, the phonons, the gap)
  inherits it.
- **Ordering.** The real solids of this family are partly disordered on the halogen
  sites [6]; the stored structure is one ordered choice.
- **I4 or I‑4.** The database has both within 1 meV/atom; we cannot say which the
  calculation prefers. The two papers chose differently, from crystals grown in
  different ways, and the 1977 coordinates contain a misprint, so we could not compare
  the 1977 structure atom by atom.
- **The terminal Sb–F bond.** The two measurements differ by 0.08 Å, so whether PBE gets
  this bond right (1977) or 5 % short (1994) depends on which one is taken.
- **Reading of the papers.** The two main papers were read in full; the 1976
  communication, the SbCl₄F structure, the 1979 structure and the thesis only as
  abstracts, so the family statements in §3 rest on abstracts.
- **Gas phase and melt.** The routes are 0 K solid-state energies; the published
  chemistry happens in solution, where solvation and halide exchange, which the hull does
  not see, decide what crystallises.

## 9. Literature

**Queries** (OpenAlex, Crossref, arXiv): "SbCl3F2" (10 hits, 6 relevant);
"antimony(V) trichloride difluoride SbCl3F2 crystal structure" (11, 3 relevant);
"Reaktion von HCl im System HF/SbF3 Kristallstruktur SbCl3F2" (10, 2 relevant);
"antimony(V) chloride fluoride SbCl4F preparation structure" (11, 5 relevant);
"antimony chloride fluorides SbCl4F SbCl2F3 tetramer fluorine bridged" (0);
"antimony chlorofluoride Raman Mössbauer mixed halide antimony(V)" (1, not relevant);
"Swarts reagent antimony trifluoride chlorine SbF3Cl2 fluorination" (1, not relevant).
Wikipedia, on five names: no page about this compound.

**Result.** Known: two single-crystal structures and spectroscopy [1–3], within a family
of antimony(V) chloride fluorides studied in the 1970s [5, 6] and 1990s [3, 4].

1. J. G. Ballard, T. Birchall, D. R. Slim, *X-ray crystal structure of antimony
   trichloride difluoride*, J. Chem. Soc., Chem. Commun. (1976) 653.
   https://doi.org/10.1039/c39760000653 — abstract read.
2. J. G. Ballard, T. Birchall, D. R. Slim, *Preparation of antimony(V) trichloride
   difluoride and its characterization by means of X-ray crystallography, antimony-121
   Mössbauer, and Raman spectroscopy*, J. Chem. Soc., Dalton Trans. (1977) 1469.
   https://doi.org/10.1039/dt9770001469 — full text read (preparation, crystal data,
   coordinates, bond table, ¹²¹Sb Mössbauer, Raman).
3. R. Minkwitz, A. Kornath, H. Preut, *Über die Reaktion von HCl im System HF/SbF₅ und
   die Kristallstruktur von SbCl₃F₂*, Z. Anorg. Allg. Chem. 620 (1994) 638.
   https://doi.org/10.1002/zaac.19946200409 — full text read (preparation, analysis,
   Raman, crystal data at 169 K, coordinates, bond table).
4. R. Minkwitz, D. Konikowski, H. Preut, *Kristallstruktur von SbCl₄F*, Z. Naturforsch.
   B (1994). https://doi.org/10.1515/znb-1994-0102 — abstract read.
5. G. J. Ballard, *Spectroscopic Studies of Antimony III and V Halide Complexes*, PhD
   thesis, McMaster University (1977). https://doi.org/10.71548/8262 — abstract read.
6. J. G. Ballard, T. Birchall, D. R. Slim, *X-ray crystal structure of tetra-antimony(V)
   tridecachloride heptafluoride, (Sb₂Cl₆.₅F₃.₅)₂*, J. Chem. Soc., Dalton Trans. (1979) 62.
   https://doi.org/10.1039/dt9790000062 — abstract read.
7. S. Brunet, *Examples of catalytic and selective routes for fluorinated building
   blocks* (HAL record). https://doi.org/10.1021/op5130182w — abstract read.
8. W. R. Datars, H. Zaleski, P. K. Ummat, *Intercalation of mixed chloride–fluorides of
   antimony in graphite*, J. Mater. Res. (1988).
   https://doi.org/10.1557/jmr.1988.0705 — title and bibliographic record only.

The measured cells were also checked against the Crystallography Open Database entries
4031372 (1977) and 1535381 (1994).

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (structure, properties, hull,
  family), `energy_runs_pbe_mp` (second hull; routes, contact, window and temperature
  tools), `energy_runs_ps` (PBEsol cell), `energy_runs_scan` (third hull),
  `dielectric_pbe`, `el_transport_pbe`, `elastic_pbe_equflashv2`,
  `phonons_pbe_equflashv2`. Measured cells from references 2–4; the volumes, densities
  and shifted powder lines were computed here from those cells. The 1994 Sb–F–Sb angle,
  Sb···Sb and Cl···Cl distances and the match with the PBE structure were computed here
  from the published coordinates [3]; the molar ratio of the 1977 charge from its
  weighed masses [2].
- **Tools.** The group's reaction-graph tools (routes, the 1994 charge, window, contact,
  metathesis, hull at temperature, melting estimate, calorimetric error), tuga-sp
  property models, pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
