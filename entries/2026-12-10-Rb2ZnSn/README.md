# Rb₂ZnSn — a rubidium zinc stannide with zigzag Zn–Sn chains

*A Material a Day · entry 46 · 10 December 2026 · status: **predicted, no report found***

> **In one paragraph.** Rb₂ZnSn is a computed ternary of rubidium, zinc and tin. We
> found no report of it in the searches listed in section 9. Its relatives are better
> documented: a potassium cadmium analogue, K₂CdSn, was made from the elements in 1979
> [2], and sodium zinc stannides with linear Sn–Zn–Sn units were fused from the
> elements in tantalum at 773 K in 2009 [1]. PBE reproduces the cell of one of them,
> Na₆ZnSn₂, to within 2 % in volume.
> In the stored structure (orthorhombic, Cmcm), zinc and tin form zigzag chains:
> each zinc has two tin neighbours in a straight line, each tin bends the chain at 80°,
> and rubidium sits between the chains. With eight valence electrons per ZnSn unit it
> is a closed-shell Zintl phase, and PBE gives a gap of 0.48 eV. Whether it is stable
> depends on the functional. It is 47 meV/atom below Rb + RbSn + RbZn₁₃ in PBE, 22 in
> SCAN and 11 in PBE with Materials-Project settings, but 22 meV/atom *above* the hull
> in PBEsol. With vibrational and measured elemental free energies, the PBE-MP margin
> changes sign near 400 K. The route on paper is the three elements, 2 : 1 : 1, sealed
> in molybdenum or steel and annealed at low temperature. Rubidium is pyrophoric, and
> the product would react with air and water.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | Rb₂ZnSn (dirubidium zinc stannide; Rb₂[ZnSn]) |
| Alexandria id | `agm002324937` (PBE table) |
| Space group (PBE) | Cmcm, no. 63, Z = 4 |
| Cell (PBE, as stored) | a = 8.375 Å, b = 11.511 Å, c = 6.797 Å |
| Volume per formula unit | 163.8 Å³ |
| Density | 3.60 g cm⁻³ |
| Structure type | the A₂MX type of the Cmcm family below (prototype label `ABC2_oC16_63_a_c_g`); we did not find a literature name for this arrangement that we could check, so we do not give one |
| Formation energy | −0.164 eV/atom (PBE) |
| Measured cell | none found for Rb₂ZnSn; for the calibration on Na₆ZnSn₂ see section 3 |

No Wikipedia page about this compound was found.

The CIF is [`Rb2ZnSn.cif`](Rb2ZnSn.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Rb–Zn–Sn phase diagram (PBE) with Rb2ZnSn marked">
</picture>

The computed Rb–Zn–Sn triangle (PBE, `energy_runs_pbe`) has nine phases on the hull:
the three elements, RbSn, RbSn₂, RbSn₄ and RbZn₁₃ on the edges, and two ternaries,
Rb₂ZnSn and RbZnSn₃. Rb₂ZnSn is the only rubidium-rich ternary. It has tie lines to Rb,
RbSn, RbSn₂ and RbZn₁₃. Without it, its composition falls in the triangle Rb + RbSn +
RbZn₁₃, the assemblage the PBE-MP and PBEsol tables name as its competitors.

| table | position of Rb₂ZnSn | competing phases |
|---|---|---|
| PBE (`energy_runs_pbe`) | **47.1 meV/atom below** its competitors | Rb + RbSn + RbZn₁₃ |
| PBE, Materials-Project settings (`energy_runs_pbe_mp`) | **11.1 meV/atom below** | Rb + RbSn + RbZn₁₃ |
| SCAN at the PBEsol geometry (`energy_runs_scan`) | **22.2 meV/atom below** | — |
| PBEsol (`energy_runs_ps`) | **21.9 meV/atom above** the hull | RbSn + RbZn₁₃ + Rb |
| tuga-sp (machine-learned, from the structure) | 2 meV/atom above | — |

The rubidium references of the two PBE tables are consistent (the lowest Rb structure
of one table is 1.3 meV/atom above the lowest of the other in that table), so the 36 meV/atom between them is not the elemental-reference
artefact that affects caesium. Across the four functionals, the answer runs from 47
meV/atom below the competitors to 22 above.

**Other Rb–Zn–Sn ternaries in the PBE table.** RbZnSn₃ (I4mm, 5 atoms) is on the hull.
RbZnSn (C2/m) is 41.9 meV/atom above it and Rb(ZnSn)₂ (I4/mmm) 44.5. Two other Rb₂ZnSn
structures, hexagonal (P6/mmm) and cubic (Fm-3m), lie 174 and 369 meV/atom above the
orthorhombic one.

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" width="760" alt="Rb2ZnSn viewed down the chains and from the side: zigzag Zn–Sn chains and rubidium">
</picture>

*Zinc (blue), tin (cyan) and rubidium (purple); 2 × 2 × 2 cells. Only the Zn–Sn bonds
are drawn. Left: down the chains, so each chain appears as a short Sn–Zn–Sn segment.
Right: from the side, showing the zigzag.*

| site | Wyckoff | position | coordination (Å) |
|---|---|---|---|
| Zn | 4a | 0, 0, ½ | 2 Sn at 2.632, collinear (Zn on an inversion centre) |
| Sn | 4c | 0.260, ½, ¼ | 2 Zn at 2.632, Zn–Sn–Zn 80.4°; 8 Rb at 3.88–4.01 |
| Rb | 8g | 0.847, 0.331, ¼ | 2 Zn at 3.884, 4 Sn at 3.884–4.014 |

Zinc and tin form infinite chains along c. They alternate, and each atom has two
neighbours of the other kind. The chain is straight at zinc (180°) and bent at tin
(80.4°), so it zigzags with a period of c = 6.80 Å and two ZnSn units per period.
Zinc atoms of one chain are 3.40 Å apart, and tin atoms of neighbouring chains are
5.27 Å apart, so the chains are isolated from each other. Each is wrapped in rubidium.

**Electron count.** Rubidium gives two electrons per formula unit to the chain,
[ZnSn]²⁻, which then has eight valence electrons per ZnSn. Our reading (not taken from
a reference) is that tin carries two bonds and two lone pairs, like a chalcogen, and
zinc is two-coordinate and linear, as in d¹⁰ ZnX₂ units. For the discrete linear
{Sn–Zn–Sn}⁶⁻ unit of Na₆ZnSn₂, Kim, Kraus and Fässler reach the same picture of zinc
from their NBO and AIM analysis: a central zinc with two Zn–Sn single bonds, its 3d
states core-like at −7 to −9 eV [1]. The reading of tin in our chain remains ours.
The computed Born charges
point the same way: Sn −2.56, Zn +0.35 and Rb +1.10 on average (section 4). The
family table below backs this count. Among the alkali-metal A₂MX members of the type,
those with a gap all have eight valence electrons per MX pair, whether the pair is a
group-12 metal with a tetrel (ZnSn, CdSn), a coinage metal with a pnictogen (AgAs, AuSb,
CuP) or Mg with Sn.

**Calibration on the nearest measured relative.** Na₆ZnSn₂ (C2/m) is in the PBE table
(`agm003268230`), on the hull, 4.1 meV/atom below its competitors in PBE and 3.4 in
PBE-MP. Its single-crystal cell at 293 K [1] beside the stored PBE cell:

| Na₆ZnSn₂ | measured [1] | PBE | off by |
|---|---|---|---|
| a | 10.077(3) Å | 10.152 Å | +0.7 % |
| b | 5.473(1) Å | 5.506 Å | +0.6 % |
| c | 9.316(2) Å | 9.363 Å | +0.5 % |
| β | 98.07(2)° | 98.3° | +0.2° |
| volume per formula unit | 254.4 Å³ | 258.9 Å³ | +1.8 % |
| Zn–Sn | 2.561(1) Å | 2.609 Å | +1.9 % |
| conduction | metallic in LMTO; weak temperature-independent diamagnetism measured | gap 0 | agree |

PBE runs about 2 % long on the Zn–Sn bond and the volume of this compound, the usual
PBE overestimate. The 2.632 Å bond of Rb₂ZnSn is 2–3 % longer than the 2.55–2.58 Å
measured in the linear units of the three 2009 compounds [1]. Removing the 1.9 % from
Na₆ZnSn₂ would put it near 2.58 Å; that is our arithmetic, and the chain is a different,
less reduced anion than the discrete {Sn–Zn–Sn}⁶⁻, so it is a comparison of scale. For
zinc that is not linear, the same paper lists longer Zn–Sn distances: 2.68 Å in GdZnSn,
2.71 Å in BaZnSn and 2.72 Å in Na₂₉Zn₂₄Sn₃₂, against a Pauling covalent-radius sum of
2.65 Å [1].

**The family.** The same prototype and space group in `energy_runs_pbe` hold 200 or
more entries. Among those on the hull are the A₂MX compounds of alkali metals with a
d¹⁰ metal and a tetrel or pnictogen. Depth below competitors in meV/atom (PBE / PBE-MP),
and PBE gap:

| | Ge | Sn | Pb |
|---|---|---|---|
| K₂Zn– | 22.3 / 20.0, 0.35 eV | 21.6 / 23.8, 0.33 eV | 26.4 / 5.0 above, 0.10 eV |
| Rb₂Zn– | 2.9 / 0.7 above, 0.24 eV | **47.1 / 11.1, 0.48 eV** | 24.8 / 13.5 above, 0.04 eV |
| Cs₂Zn– | 2.0 above / 87.3 above, 0.41 eV | 55.5 / 63.8 above, 0.62 eV | 6.0 above / 80.6 above, 0.23 eV |
| K₂Cd– | 8.2 (PBE), 0.15 eV | 40.4 / 37.9, 0.10 eV | 65.1 / 24.7, 0.04 eV |
| Rb₂Cd– | 0.6 (PBE), 0.18 eV | 74.3 / 33.3, 0.23 eV | 66.2 (PBE), 0.01 eV |

The caesium entries are far above the hull in PBE-MP because of that table's known
caesium-reference error, so for Cs only the PBE column means anything. Na₂ZnSn in this
type lies 7.7 meV/atom above the PBE hull. That fits the 1980 finding that the sodium
analogues Na₂CdSn, Na₂HgSn, Na₂CdPb and Na₂HgPb take hexagonal and cubic structures
related to Na₃As and Li₃Bi instead [3]. Of the potassium cadmium pair, K₂CdSn and
K₂CdPb were made and found isotypic with each other [2]. The abstract we read does not
give their structure, so whether they belong to this type is open.

**What the 2009 paper says about the heavier alkali metals.** Its introduction names
no A₂ZnSn phase. It calls the ternary sodium zinc stannides little explored, and on the
sodium-poor side cites gallium-like cluster compounds such as Na₂₉Zn₂₄Sn₃₂ [1].
Potassium could replace sodium in Na₆ZnSn₂ only in part: Na₄.₂₄K₁.₇₆ZnSn₂ was the
potassium-richest phase, and attempts at the pure potassium analogue gave amorphous
products with K₆Sn₂₅ and KSn as the only crystalline phases [1]. That is a different
composition from K₂ZnSn or Rb₂ZnSn, but it is the only test of a heavier alkali metal in
the papers we read, and it ended in binary stannides.

**Polymorphs.** Of the four Rb₂ZnSn structures in the PBE table, the orthorhombic one is
lowest by 174 meV/atom.

## 4. Computed properties

### Electronic structure

| | gap |
|---|---|
| PBE (database) | 0.478 eV indirect, 0.600 eV direct |
| PBE, MP settings | 0.484 eV indirect |
| PBEsol | 0.439 eV |
| SCAN (at the PBEsol geometry) | 0.585 eV indirect, 0.690 eV direct |
| PBE, machine-learned (tuga-sp) | 0.42 eV |
| MBJ, machine-learned estimate (MAE 0.17 eV) | 0.89 eV |
| MBJ (database) | not computed for this structure |

All four functionals give a small-gap semiconductor. PBE underestimates gaps, so the
real one is probably larger than 0.5 eV. The machine-learned MBJ value suggests about
0.9 eV, but it is an estimate, and nothing has been measured. No magnetic moment was
found.

### Dielectric response (PBE, DFPT)

| | value |
|---|---|
| ε∞ (principal) | 8.95, 10.31, 13.05; average 10.77 |
| refractive index n = √ε∞ | 3.28 |
| Born charges (trace/3) | Rb +1.10 (0.97 to 1.34), Zn +0.35 (−1.30 to +3.16), Sn −2.56 (−3.60 to −1.53) |
| piezoelectric tensor | zero (centrosymmetric) |

ε∞ is the electronic response only, not the static dielectric constant. A large ε∞ is
usual for a small-gap polar intermetallic. The zinc Born charge changes sign between
directions, from −1.30 to +3.16. The tensor of a two-coordinate zinc in a covalent
chain is expected to be strongly anisotropic, and its average is far from any formal
charge.

### Charge transport (PBE band structure, constant relaxation time)

| | electrons | holes |
|---|---|---|
| density-of-states mass | 1.72 | 2.44 |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 0.71 | 1.28 |
| Seebeck, 10¹⁹ cm⁻³, 300 K | −299 μV/K | +384 μV/K |
| Seebeck, 10²⁰ cm⁻³, 300 K | −127 μV/K | +195 μV/K (182 to 214 by direction) |

The branch-point energy is 0.73 eV above the valence-band maximum, which puts it above
the conduction-band minimum of this PBE band structure (gap from the band edges 0.47 eV).
That pattern usually means n-type doping comes more easily than p-type. These are constant-relaxation-time numbers from a PBE band
structure whose gap is too small. They say the bands are of moderate mass. They do not
make Rb₂ZnSn a thermoelectric.

### Mechanical (machine-learned, from the PBE structure)

| | tuga-sp | EquFlashV2 elastic tensor (database) |
|---|---|---|
| bulk modulus | 13.4 GPa | 11.6 GPa |
| shear modulus | 7.2 GPa | 5.9 GPa |
| Young's modulus | 15.8 GPa | 15.2 GPa |
| Poisson ratio | — | 0.28 |

A very soft solid. The relaxed-ion tensor is positive definite, but its smallest
eigenvalue is only 3.3 GPa (a shear constant), and the universal anisotropy index is
1.39. Nothing measured to compare.

### Lattice dynamics (EquFlashV2 machine-learned potential, database)

The structure is dynamically stable in the harmonic approximation at the q-points
commensurate with the supercell. The lowest frequency there is 24.9 cm⁻¹ and the lowest
optic mode at Γ is 37.7 cm⁻¹. The interpolated mesh has a −4.4 cm⁻¹ pocket, inside the
range the table marks as interpolation noise. The spectrum ends at 219 cm⁻¹. The
zero-point energy is 13.5 meV/atom, the vibrational entropy at 300 K is 6.65 k_B/atom,
and θ_D(2) is 160 K. These numbers come from a machine-learned potential, not from DFT.

### Not computed

- **Phonons and electron-phonon coupling (DFT):** not computed. The compound is not in
  the group's PBEsol DFPT set.
- MBJ band structure; any measured property (none found).

## 5. Is it stable?

**Not settled by the calculation.** Rb₂ZnSn is on the PBE hull, 47.1 meV/atom below Rb
+ RbSn + RbZn₁₃. It is also on the PBE-MP hull (11.1 meV/atom deep) and the SCAN hull
(22.2), but 21.9 meV/atom above the PBEsol hull. The four functionals span 69
meV/atom, and three of the four margins are smaller than half of that.

**Against the error.** The calorimetric error tables of the reaction tools have no class
for intermetallics or Zintl phases, and none of the phases involved has a measured
formation enthalpy on file. We therefore have no measured error to set beside the
margin. The best available indicator is how much the functionals disagree with each
other, and that is larger than every margin except the PBE one. We read the margin as
**not resolved**.

**At temperature** (PBE-MP hull with harmonic phonons and the measured free energies of
the elements; scatter 2.9 meV/atom for the class):

| T | margin (dG_best) | phonons only | note |
|---|---|---|---|
| 300 K | 3.6 below | 3.6 below | |
| 500 K | **7.0 above** | 1.3 above | Rb molten |
| 673 K | 17.1 above | 5.8 above | Rb molten |
| 800 K | 29.6 above | 10.6 above | Rb and Zn molten; competitors become RbSn + Rb + Zn |

On this table the margin changes sign between 300 and 500 K. That is mostly the
entropy of molten rubidium and of tin, which the measured elemental data include and
the compound does not. RbSn is priced with an estimated (Neumann–Kopp) heat capacity.
A molten competitor is priced as the pure melt; a real melt dissolves the other
elements, so the compound's disadvantage is understated here. The shift from 0 K to
673 K is 28 meV/atom. Applied to the PBE margin instead, it would leave Rb₂ZnSn about
19 meV/atom below its competitors at 673 K. That is our arithmetic on two different
tables, not a computed number. On either table, a high firing temperature works
against the compound.

**Chemical potentials (0 K, PBE-MP).** Rb₂ZnSn is the stable phase for μ_Zn between
−0.18 and −0.02 eV and for μ_Sn between −0.72 and −0.42 eV, relative to the metals, and
for any μ_Rb above −0.16 eV. Zinc metal in excess turns it into RbZn₁₃; excess tin turns
it into RbSn. It wants a rubidium-rich, slightly zinc-poor charge.

## 6. How to make it

No preparation was found (section 9). What follows is from the calculation, with the
1979 preparation of K₂CdSn [2] and the 2009 preparation of the sodium zinc stannides
[1] as the nearest precedents we read.

**The published practice for the closest system** [1]. Na₆ZnSn₂, Na₄.₂₄K₁.₇₆ZnSn₂ and
Na₂₀Zn₈Sn₁₁ were made by fusing the elements (distilled zinc) in sealed tantalum
ampoules inside evacuated silica tubes: heating at 2 K/min to 773 K, 10 h there, then
cooling at 0.1 K/min to room temperature. Na₆ZnSn₂ was loaded zinc-poor (Na : Zn : Sn =
6 : 0.9 : 2). Yields were above 80 % by powder diffraction, the side phases were the
binaries (Na₁₅Sn₄ and NaZn₁₃ beside Na₆ZnSn₂), and the products were black and highly
air-sensitive. Set beside our route, three things differ. The container was tantalum,
which our contact table has reacting with Rb₂ZnSn (−14 meV/atom, 0 K, a small number of
the size of the errors here); the paper does not mention any attack on the ampoules.
The temperature, 773 K, is above the anneal we propose. And the product formed on
slow cooling through the whole range rather than in a long isothermal anneal.

**Routes on the hull** (closed system, no byproduct, PBE-MP; 8 routes, ranked by fewest
reagents and then least driving force):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | RbZn₁₃ + 13 RbSn + 12 Rb (per 13 Rb₂ZnSn) | −11.1 | the decomposition read backwards |
| 2 | RbSn + Rb + Zn | −19.5 | RbSn is the first product of Rb + Sn (below) |
| 8 | **2 Rb + Zn + Sn** | −163.6 | the elements |

**The path.** For the elements at 673 K, the pathway model finds that Rb + Sn form RbSn
first (−305 meV/atom on the measured scale, 72 ahead of RbSn₂). Rb + Zn barely react
(RbZn₁₃, −1.9). What is left after RbSn has formed is route 2: RbSn + Rb + Zn, only
19.5 meV/atom downhill on the PBE-MP hull. Most of the driving force is spent on the
binary stannide. The zinc then has to enter it, and at the firing temperature the
margin may already be gone (section 5). This is the step most likely to fail.

**One route in practice.** Weigh 2 Rb : 1 Zn : 1 Sn in an argon glove box. A slight
excess of rubidium is consistent with the μ_Rb window and makes up for rubidium lost to
the walls. Use fine zinc powder or foil. Seal the charge in a welded molybdenum or
stainless-steel tube. On the contact table Rb₂ZnSn coexists with Mo, W, Fe and Cr. It
reacts with Nb (−36 meV/atom) and Ta (−14), which are the usual containers for
alkali-metal intermetallics, and with Cu, Ni, Ag, Au, Pd and Pt. Of the ceramics, MgO,
BeO, CaO, Y₂O₃, BN, AlN, SiC and Si₃N₄ are inert, while Al₂O₃ (−25) and SiO₂ (−90) are
attacked. A silica ampoule therefore serves only as an evacuated outer jacket.
Rubidium melts at 312 K, tin at 505 K and zinc at 693 K, and rubidium boils at 961 K.
The Tammann rule sets no useful floor once rubidium and tin are liquid.

The top of the window is set by the stability of the product, not by the reagents. A
short fusion at about 700–750 K, just above the melting point of zinc, mixes the
charge. A long anneal (days) at 500–600 K follows, then slow cooling. That anneal
temperature is our choice, not a computed optimum. It keeps the PBE-based margin
negative and the PBE-MP one as small as possible. K₂CdSn was made from the elements
in 20 h at 633 K under argon [2], within this range. The sodium zinc stannides were
homogenised at 773 K and cooled at 0.1 K/min [1]; that schedule, with a hold in the
500–600 K range on the way down, is the alternative closest to published practice.
Tantalum, the container used there, is a reasonable second choice if molybdenum or
steel is not at hand, given how small the computed reaction with it is. The usual laboratory temperature
for a charge with these melting points is 893 ± 223 K, too hot here.

**Metathesis (tested).**

| charge | products | ΔE (meV/atom) |
|---|---|---|
| K₂ZnSn + 2 RbCl | no reaction | 0 |
| Li₂ZnSn + 2 RbCl | Li–Zn–Sn phases + 2 RbCl; no Rb₂ZnSn | −6.1 |
| ZnCl₂ + 4 Rb + Sn | Rb₂ZnSn + 2 RbCl | −622 |

The alkali exchange runs the wrong way: Rb₂ZnSn + 2 KCl → K₂ZnSn + 2 RbCl is downhill
(−5.2 meV/atom), so a potassium precursor cannot be converted with RbCl. The lithium
precursor falls apart into Li–Zn–Sn phases. Reduction of ZnCl₂ by rubidium in the
presence of tin works on paper, and RbCl coexists with the product. Washing out the
RbCl with water is ruled out, however, because Rb₂ZnSn reacts with water (−122
meV/atom), so the salt would stay in the product unless a non-aqueous solvent removes
it. The same applies to fluxes. Of the halides tested, only RbCl is inert. KCl, KBr and
KI exchange potassium in, and the sodium, lithium, caesium and alkaline-earth halides
attack the compound.

**What the X-ray pattern would show** (Cu Kα, computed from the PBE structure, stored
setting): 2θ = 28.77° (131, 100), 24.98° (201, 33), 25.53° (130, 31), 33.97° (202, 30),
47.87° (133, 25), 26.22° (002, 23), 48.41° (332, 23), 15.39° (020, 16). How to read
impurities, using the tie lines of section 2:
- RbSn: zinc did not enter, the dead end described above.
- RbZn₁₃ with RbSn₂: rubidium was lost to the container or by evaporation.
- RbZn₁₃ with RbSn (and rubidium metal): the product decomposed, so the anneal was
  too hot.
- Rubidium metal alone: the charge was too rubidium-rich.

**Hazards.** Rubidium metal ignites in air and reacts violently with water; handle it
only under argon. The product is computed to react with oxygen (−1263 meV/atom), water
(−122), CO₂ (−483) and hydrogen (−177). Treat it as air- and moisture-sensitive and
open ampoules in a glove box. Zinc and tin are of low toxicity. The hazard statements
are general chemical knowledge, apart from the computed reactions.

## 7. What it is good for

Nothing is known, because the compound has not been reported. On the computed numbers
it is a small-gap semiconductor (0.5–0.9 eV), built from isolated covalent chains, in a
family whose semiconducting alkali members share one electron count. Its use would be as a
data point for that family: a test of whether the A₂MX chains with eight electrons
form for zinc and tin as they are computed to. Its softness, its air sensitivity and
the cost of rubidium make a practical use unlikely.

## 8. How this could be wrong

- **Stability.** The four functionals disagree by 69 meV/atom: PBE puts the compound 47
  below its competitors, PBEsol 22 above. No measured error exists for this class of
  compound. Rb₂ZnSn may simply not form, and the competing Rb + RbSn + RbZn₁₃ may be
  what appears.
- **Temperature.** On the PBE-MP table the margin turns positive near 400 K once the
  entropy of molten rubidium is counted. The route then relies on a low-temperature
  anneal that may be too slow to bring zinc into RbSn.
- **The structure.** No measured structure exists. The database compared four
  structures of this formula, so a different, unlisted arrangement could be lower.
- **The family analogy.** K₂CdSn is known [2], but we read only its abstract, which
  does not give its structure. In the Na–Zn–Sn work, potassium entered only in part,
  and the pure potassium attempt gave binary stannides [1].
- **The electron count does not guarantee a gap.** Na₆ZnSn₂ has a closed-shell Zintl
  count, yet it is metallic both in the LMTO calculation of [1], where alkali-metal
  states cross the Fermi level, and in the PBE table. The 0.48 eV PBE gap of Rb₂ZnSn
  rests on the calculation alone.
- **The gap** is a PBE number of a small-gap compound; the MBJ value is a machine-learned
  estimate.
- **Phonons and moduli** come from machine-learned potentials, not DFT.
- **Containers and fluxes** were judged on 0 K energies, which say nothing about rates.
  All reaction energies are 0 K thermodynamics: favourable is not fast.

## 9. Literature

**Searches** (OpenAlex unless stated; number of hits in brackets):

| query | hits | relevant |
|---|---|---|
| "Rb2ZnSn" | 0 | — |
| "K2ZnSn Rb2ZnSn Cs2ZnSn zinc stannide chains Zintl" | 0 | — |
| "alkali metal zinc stannide crystal structure" | 10 | reference 4 |
| "K2ZnSn" (OpenAlex, Crossref) | 5 | none (a molecular cluster, a thiostannate) |
| "Stegmaier Fässler zinc tin alkali metal polyanion" | 6 | reference 4 again |
| "ternary rubidium zinc tin compound" (OpenAlex, Crossref) | 20 | none |
| "Cs2ZnSn Cs2CdSn one-dimensional chains linear zinc" (OpenAlex, Crossref, arXiv) | 20 | none |
| "Rb2CdSn K2CdSn zintl phase chains cadmium tin" (OpenAlex, Crossref) | 10 | reference 2 |
| "Na2ZnSn crystal structure sodium zinc stannide" (OpenAlex, Crossref) | 10 | none |
| "high-throughput A2BX Zintl compounds Cmcm alkali zinc tin semiconductor" (OpenAlex, arXiv) | 10 | none |
| "Matthes Schuster ternary phases alkali metal zinc tin lead" (OpenAlex, Crossref) | 13 | reference 3 |
| "Darstellung und Struktur K2CdSn K2CdPb" (Crossref) | 10 | reference 2 again |
| "Rb2ZnSn Cs2ZnSn K2ZnPb Rb2ZnPb Zintl ternäre Phasen" (Crossref, OpenAlex) | 10 | none |
| "Na6ZnSn2 Na20Zn8Sn11 linear Sn-Zn-Sn unit" (OpenAlex, Crossref) | 10 | reference 1 |
| "K2CdSn K2CdPb Zeitschrift für Naturforschung 1979" (Crossref) | 10 | none beyond reference 2 |
| web search: "Rb2ZnSn" crystal structure; K2ZnSn Rb2ZnSn Cs2ZnSn Cmcm; Matthes Schuster "K2CdSn"; "K2ZnSn" OR "Cs2ZnSn" OR "K2ZnPb" | — | reference 1 only |

**Result:** no report of Rb₂ZnSn found. A failed search is not evidence that the
compound is unknown. A structural-database check by a person is still owed. The most
likely place for a report is reference 4, a 2012 thesis on exactly these systems (A–Zn–Sn
with A up to Cs), which we could not open. Wikipedia was searched under Rb2ZnSn,
rubidium zinc stannide, dirubidium zinc tin and rubidium zinc tin; no page on this
compound exists.

1. S.-J. Kim, F. Kraus, T. F. Fässler, *Na₆ZnSn₂, Na₄.₂₄K₁.₇₆(1)ZnSn₂, and Na₂₀Zn₈Sn₁₁:
   Three Intermetallic Structures Containing the Linear {Sn−Zn−Sn}⁶⁻ Unit*, J. Am. Chem.
   Soc. (2009). [doi:10.1021/ja806737k](https://doi.org/10.1021/ja806737k).
   **Full text read** (not the supporting information). Fusion of the elements in Ta
   ampoules, 773 K for 10 h, cooled at 0.1 K/min; yields above 80 %; single-crystal
   structures at 293 K (Na₆ZnSn₂ C2/m, a = 10.077, b = 5.473, c = 9.316 Å, β = 98.07°);
   linear {Sn–Zn–Sn}⁶⁻ units with Zn–Sn 2.546–2.582 Å; NBO, AIM, ELF and LMTO analysis
   (Na₆ZnSn₂ metallic in LMTO, weakly diamagnetic). Its introduction names no A₂ZnSn
   phase; the pure potassium analogue of Na₆ZnSn₂ could not be made.
2. R. Matthes, H.-U. Schuster, *Synthesis and structure of the phases K₂CdSn and K₂CdPb*,
   ChemInform abstract of a 1979 paper in Z. Naturforsch. B (1979).
   [doi:10.1002/chin.197926032](https://doi.org/10.1002/chin.197926032).
   **Abstract read** (German). Made from the stoichiometric elements, 20 h at 360 °C under
   argon; the two phases are isotypic by powder patterns. Space group, cell and container
   not given in the abstract; the original paper was not read.
3. R. Matthes, H.-U. Schuster, *Ternäre Natriumphasen mit Cadmium bzw. Quecksilber und
   Zinn bzw. Blei*, Z. Naturforsch. B (1980).
   [doi:10.1515/znb-1980-0632](https://doi.org/10.1515/znb-1980-0632). **Abstract read.**
   Na₂HgSn, Na₂CdPb and Na₂HgPb cubic (F-43m, related to Li₃Bi); Na₂CdSn hexagonal
   (P6₃/mmc, related to Na₃As).
4. S. Stegmaier, *Clusters and Networks of Tetrel Elements and Late d Block Metals in
   Ternary Intermetallic Phases with Alkali and Alkaline Earth Metals*, doctoral thesis,
   Technical University of Munich (2012).
   [mediatum.ub.tum.de/doc/1099289](https://mediatum.ub.tum.de/doc/1099289/document.pdf).
   **Metadata and abstract read**; the full text could not be downloaded. It covers the
   A–T–Tt systems (A = Li–Cs, T = Ni, Cu, Zn, Tt = Ge, Sn).

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, hull, family,
  properties; Na₆ZnSn₂ for the calibration), `energy_runs_pbe_mp` (second hull;
  routes, contact, window and temperature tools), `energy_runs_scan`, `energy_runs_ps`, `dielectric_pbe`,
  `el_transport_pbe`, `elastic_pbe_equflashv2`, `phonons_pbe_equflashv2`. Literature as
  listed in section 9.
- **Tools.** The group's reaction-graph tools (routes, pathway, firing window, contact,
  metathesis, hull at temperature, kinetic floor, calorimetric error), tuga-sp property
  models, pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
