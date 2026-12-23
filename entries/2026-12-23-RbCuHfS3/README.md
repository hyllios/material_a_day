# RbCuHfS₃ — a layered rubidium copper hafnium sulfide of the KCuZrS₃ type

*A Material a Day · entry 55 · 23 December 2026 · status: **known***

> **In one paragraph.** RbCuHfS₃ is a known compound. Its crystal structure and optical
> gap were published in 2026 [1]: orthorhombic Cmcm, a = 3.7261 Å, b = 14.5594 Å,
> c = 9.7569 Å at 173 K, with a direct optical gap of about 1.7 eV. It has the KCuZrS₃
> structure. Anionic layers [CuHfS₃]⁻ of HfS₆ octahedra and CuS₄ tetrahedra are stacked
> along b, with Rb⁺ ions between them. PBE puts it on the hull in every table checked,
> 20.5 meV/atom below its competitors, less than the scatter of computed sulfide
> formation energies (83 meV/atom). PBE makes the stacking axis 2.7 % too long and the
> in-plane axes within 0.7 %, and its 0.75 eV gap is less than half the measured one.
> The published route is the elements plus Rb₂S, sealed in silica and held at 1273 K [1].
> An RbCl flux grows the crystals. The reaction table computes that RbCl coexists with
> the product, consistent with using it as a flux. Rb₂S, one of the reagents, is air- and
> moisture-sensitive.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | RbCuHfS₃ (database spelling RbHfCuS₃) |
| Alexandria id | `agm002182268` (PBE table; the same id in the PBE-MP, PBEsol and SCAN tables) |
| Space group | Cmcm, no. 63, Z = 4 |
| Cell (PBE) | a = 3.7517 Å, b = 14.9528 Å, c = 9.7869 Å, V = 549.0 Å³ |
| Cell (PBEsol) | a = 3.6878 Å, b = 14.5618 Å, c = 9.6330 Å, V = 517.3 Å³ |
| Cell (measured, 173 K) | a = 3.7261(2) Å, b = 14.5594(8) Å, c = 9.7569(5) Å, V = 529.31(5) Å³ [1] |
| Volume per formula unit | 137.26 Å³ (PBE); 132.33 Å³ (measured) |
| Density | 5.126 g cm⁻³ (PBE); 5.317 g cm⁻³ (measured cell [1]) |
| Structure type | KCuZrS₃ [1, 3], prototype `ABCD3_oC24_63_a_c_c_cf` |
| Formation energy | −1.272 eV/atom (PBE) |

**Calibration of the cell.** Against the 173 K cell, PBE is 0.69 % long in a, 2.70 % long
in b and 0.31 % long in c, which puts the volume 3.7 % high. Almost all of the error is
along b, the stacking direction, where neighbouring layers are held together only
through the Rb⁺ ions. PBEsol shortens the in-plane axes by too much, a by 1.03 % and c by
1.27 %, and gets b to within 0.02 %. Its volume is 2.3 % low. That PBE without a
dispersion correction overestimates the spacing of layers held by weak forces is general
experience, not something tested here. The measured cell is at 173 K and both computed
cells are static, so a little of the PBE excess would be thermal expansion at room
temperature.

The structure of the zirconium analogue RbCuZrS₃ was published in 2022 (a = 3.760,
b = 14.621, c = 9.813 Å) [2]. Replacing Zr by Hf shrinks b by 0.4 % and a and c by
less than 1 %.

No Wikipedia page about this compound was found.

The CIF is [`RbHfCuS3.cif`](RbHfCuS3.cif); all structural numbers are in
[`structure.json`](structure.json).

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Cu–HfS2–RbCuS section of the computed Rb–Hf–Cu–S phase diagram">
</picture>

With four elements the diagram is a section. The plane chosen runs through Cu, HfS₂ and
RbCuS. RbCuHfS₃ lies on the RbCuS–HfS₂ edge, since RbCuHfS₃ = RbCuS + HfS₂. On that edge it
has one neighbour, Rb₂Cu₂Hf₃S₈, on the HfS₂-rich side. Both have tie lines to copper
metal. The Rb–Hf–Cu–S system has 34 phases on the PBE hull.

| table | RbCuHfS₃ | depth below competitors | competing assemblage |
|---|---|---|---|
| PBE (`energy_runs_pbe`, the reference) | on the hull | 20.5 meV/atom | ⅐ RbCu₃S₂ + ⅐ Rb₂HfS₃ + ²⁄₇ Rb₂Cu₂Hf₃S₈ |
| PBE-MP (`energy_runs_pbe_mp`, used for reactions) | on the hull | 21.4 meV/atom | the same |
| SCAN (at PBEsol cells) | on the hull | 96.2 meV/atom | Rb₂Cu₂Hf₃S₈ is not in this table |
| PBEsol | on the hull | | |
| tuga-sp (machine-learned estimate) | −0.9 meV/atom | | |

The two PBE tables agree to within 1 meV/atom. SCAN gives a much larger depth because
its table has no entry for Rb₂Cu₂Hf₃S₈, the phase that sets the competition in PBE. It
does not mean SCAN binds the compound more strongly. Rb₂Cu₂Hf₃S₈ (C2/m) did not turn up in
any source read, so whether it exists is open (section 8).

## 3. Structure

<img src="structure.png" width="760" alt="RbCuHfS3: layers of HfS6 octahedra (cyan) and CuS4 tetrahedra (orange) seen edge-on along a, Rb (purple) between them; right, one layer seen face-on">

*Left: four by two by two cells seen along a, the layers edge-on and stacked along b.
Right: the layers seen face-on. Cyan: HfS₆ octahedra; orange: CuS₄ tetrahedra;
purple: Rb; yellow: S.*

| site | Wyckoff | x, y, z | coordination (PBE) |
|---|---|---|---|
| Rb | 4c | 0, 0.256, ¼ | 8 S: 2 × 3.347, 4 × 3.443, 2 × 3.522 Å |
| Hf | 4a | 0, 0, ½ | 6 S: 4 × 2.582, 2 × 2.599 Å |
| Cu | 4c | ½, 0.0343, ¼ | 4 S: 2 × 2.290, 2 × 2.334 Å |
| S1 | 8f | 0, 0.386, 0.9498 | 1 Cu, 2 Hf, 3 Rb |
| S2 | 4c | 0, 0.0586, ¾ | 2 Cu, 2 Hf, 2 Rb |

Each layer is built from two kinds of columns that run along the short a axis. HfS₆
octahedra share edges with each other to form one column. CuS₄ tetrahedra share
corners to form the other. The columns alternate along c, octahedron–tetrahedron–
octahedron–tetrahedron, and neighbouring columns share edges, so every octahedron
touches four tetrahedra and every tetrahedron four octahedra. The published description
of the Zr analogue [2] and of the Hf series [1] is the same; [1] calls this sequence OTOT.
Rb sits in the gap between layers, eight-coordinate. The octahedron is nearly
regular (Hf–S 2.582–2.599 Å) and so is the tetrahedron (Cu–S 2.290–2.334 Å). In RbCuZrS₃
the measured ranges are Zr–S 2.591–2.599 Å and Cu–S 2.294–2.341 Å [2]. The bond
lengths of RbCuHfS₃ itself were not in the parts of [1] that were read.

Formally the compound is Rb⁺ Cu⁺ Hf⁴⁺ (S²⁻)₃: a closed-shell d⁰/d¹⁰ insulator, non-magnetic
(computed moment 0).

**The family.** The database holds 79 entries of this prototype and space group that
contain Cu together with Ti, Zr or Hf. The ones with a monovalent A cation sit on the
hull or just above it. The ones with Ca, Sr or Ba on the A site are 77–200 meV/atom above,
as expected when the charges no longer balance. Among the sulfides with a monovalent A:

| compound | PBE (meV/atom) | published |
|---|---|---|
| KCuHfS₃ | 24.8 below competitors | yes, 1998 [4]; Cmcm [1] |
| RbCuHfS₃ | 20.5 below | yes [1] |
| CsCuHfS₃ | 13.9 below | yes [1] |
| NaCuHfS₃ | 4.5 above (another polymorph is lower) | yes, as a different layer type [1] |
| KCuZrS₃ | 31.3 below | yes, the type compound [3] |
| RbCuZrS₃ | on the hull | yes [2] |
| CsCuZrS₃ | 21.9 below | yes [2] |
| TlCuHfS₃ | 14.9 below | yes [5] (metadata only) |

**Polymorphs, measured against computed.** Ref. [1] reports that the layers come in two
arrangements: OTOT, as here, and OOTT, where octahedral columns pair up next to paired
tetrahedral columns. Which one forms depends on the size of the alkali and the
chalcogen. In the PBE table each composition has one Cmcm entry (OTOT) and one P2₁/m
entry. I take the P2₁/m entry to be the OOTT form, from its space group and its
twelve-atom cell; this was not checked site by site. For RbCuHfS₃ the P2₁/m entry lies
4.7 meV/atom above the Cmcm one. Across the eleven compounds of [1] plus KCuHfS₃:

| | S | Se | Te |
|---|---|---|---|
| Na | OOTT measured (Pnma); PBE lowest P2₁/m ✓ (different stacking) | | OOTT measured; PBE P2₁/m ✓ |
| K | OTOT measured; PBE Cmcm by 2.2 ✓ | OOTT measured; PBE P2₁/m by 7.0 ✓ | OOTT measured; PBE P2₁/m by 12.3 ✓ |
| Rb | OTOT measured; PBE Cmcm by 4.7 ✓ | OTOT measured; **PBE P2₁/m by 4.7 ✗** | OOTT measured; PBE P2₁/m ✓ |
| Cs | OTOT measured; PBE Cmcm by 6.5 ✓ | OTOT measured; **PBE P2₁/m by 2.5 ✗** | OOTT measured; PBE P2₁/m by 8.3 ✓ |

PBE picks the measured layer type for nine of the eleven. The two misses are the Rb and
Cs selenides, where it prefers the other type by 2.5–4.7 meV/atom. That is a few meV/atom
either way, the size of the RbCuHfS₃ polymorph gap itself, so the correct choice for the
sulfide is not a sharp test.

## 4. Computed properties

All from PBE unless stated. The compound is closed-shell and non-magnetic, so no f-free
analogue is needed.

**Electronic structure.**

| quantity | value | trust |
|---|---|---|
| PBE gap | 0.747 eV, direct | PBE underestimates gaps, here by more than half |
| PBEsol gap | 0.625 eV | the same failure, on a smaller cell |
| SCAN gap | 0.892 eV | still about half the measured |
| tuga-sp, PBE gap | 0.78 eV | machine-learned |
| tuga-sp, MBJ gap estimate | 1.21 eV | machine-learned, mean error 0.17 eV; no MBJ calculation for this id |
| **measured optical gap** | **≈ 1.7 eV, direct** (diffuse reflectance) [1] | read from a figure; no uncertainty given |

PBE is right that the gap is direct; Ref. [1] reaches the same conclusion from its own
PBE band structures and from the sharp absorption onset. The size is off by 0.95 eV in
PBE and 0.5 eV in the MBJ estimate. The zirconium analogue shows the same pattern:
RbCuZrS₃ has a measured gap of 1.44(5) eV [2], and the database's MBJ calculation for it
(`agm002182270`) gives 0.90 eV. So MBJ underestimates both compounds by about half an eV.
That Hf gives the larger gap of the two is consistent with the computed conduction band
being mostly Hf d (stated in [1]).

**Dielectric response** (PBE density-functional perturbation theory).

| quantity | value |
|---|---|
| ε∞, principal values | 4.31, 8.09, 8.24; average 6.88 |
| refractive index n = √ε∞ | 2.62 (from the average) |
| Born effective charges (trace/3) | Rb +1.43 (1.06–2.04), Hf +5.60 (1.91–7.46), Cu −0.06 (−0.36 to +0.13), S −2.33 (−4.67 to −0.91) |
| piezoelectric tensor | zero (centrosymmetric) |

ε∞ is the electronic part only, not the static dielectric constant. One principal value
is half the other two. The table does not say which axis that is. The stacking axis b,
across the Rb layers, would be the natural guess, but it was not checked. The Hf charge
far above +4 and the Cu charge near zero are both computed. Reading them as strong Hf d –
S p covalency and a Cu–S bond that barely polarises is general chemical knowledge, not a
retrieved result.

**Charge transport** (PBE band structure, constant relaxation time).

| quantity | electrons | holes |
|---|---|---|
| density-of-states mass | 2.35 mₑ | 1.22 mₑ |
| conductivity mass (10¹⁹ cm⁻³, 300 K) | 0.86 mₑ | 0.62 mₑ |
| Seebeck at 10¹⁹ cm⁻³, 300 K | −364 µV/K | +287 µV/K |
| Seebeck at 10²⁰ cm⁻³, 300 K | −163 µV/K | +96 µV/K |

The branch-point energy is 0.27 eV above the valence-band maximum, a third of the way
up the 0.75 eV PBE gap. A branch point near the valence band usually means holes are
easier to introduce than electrons; that is general knowledge, not computed here. These
numbers describe ideal doping of the PBE band structure. No doped sample has been
reported in what was read.

**Mechanical.**

| | bulk modulus | shear modulus | Young's modulus | Poisson ratio |
|---|---|---|---|---|
| tuga-sp (machine-learned) | 49.4 GPa | 22.0 GPa | 48.3 GPa | |
| EquFlashV2 elastic tensor (MLIP) | 40.5 GPa | 25.6 GPa | 63.5 GPa | 0.24 |

The relaxed-ion elastic constants (EquFlashV2) are C₁₁ = 113.5, C₂₂ = 51.0, C₃₃ = 136.4,
C₁₂ = 16.3, C₁₃ = 14.2, C₂₃ = 16.2, C₄₄ = 17.4, C₅₅ = 13.0 and C₆₆ = 30.5 GPa. The
crystal is less than half as stiff along b, the stacking axis, as within the layers
(C₂₂ against C₁₁ and C₃₃). It is a soft, anisotropic solid (universal anisotropy index
1.75). The two machine-learned estimates differ by 20–30 %. No measured elastic
constants were found.

**Lattice dynamics.** The group's DFPT calculations (Quantum ESPRESSO, PBEsol) do not
include this compound: phonons not computed there. The EquFlashV2 harmonic phonons in
Alexandria (a machine-learned potential trained on PBE) find the structure dynamically
stable, with no imaginary modes. The highest frequency is 336 cm⁻¹, the lowest optical
mode at Γ 44 cm⁻¹, and the second-moment Debye temperature 360 K. The low top of the
spectrum and the low Debye temperature fit the low thermal conductivity reported for the
tellurides of this family [2]. No thermal conductivity has been reported for the Hf
sulfide in what was read.

**Not computed:** DFPT phonons and electron–phonon coupling (an insulator; no entry),
the static dielectric constant, defects, the exciton.

## 5. Is it stable?

| | value |
|---|---|
| depth below competitors, `energy_runs_pbe` | 20.5 meV/atom |
| depth below competitors, `energy_runs_pbe_mp` | 21.4 meV/atom |
| depth below competitors, SCAN | 96.2 meV/atom (against a sparser set of phases) |
| competing assemblage | ⅐ RbCu₃S₂ + ⅐ Rb₂HfS₃ + ²⁄₇ Rb₂Cu₂Hf₃S₈ |
| nearest polymorph | P2₁/m, 4.7 meV/atom above |
| calorimetric scatter of the class (sulfides) | median bias −10, mean absolute deviation 83 meV/atom, 90th percentile 304 (11 compounds) |
| margin resolved? | **no** — 20.5 is less than 83 |

All tables put RbCuHfS₃ on the hull. The depth is smaller than the sulfide scatter, so
the calculation by itself cannot say whether the compound is stable. The sample can:
it was made at 1273 K and grown from a flux [1], which is a stronger statement than any
margin here. The competitor that matters, Rb₂Cu₂Hf₃S₈, has not been reported in what was
read. Without it the competition is with phases that are better established, and the
margin would be larger.

**At temperature.** With harmonic phonons for every phase (`hull_at_T`), the margin
against the same competitors is −19.5 meV/atom at 300 K, −16.0 at 800 K, −14.6 at 1000 K
and −13.2 at 1200 K, with a phonon scatter for the class of 0–7 meV/atom. The compound
stays below its competitors at the published firing temperature; the margin shrinks by
6 meV/atom from 300 to 1200 K and does not change sign.

**The firing window.** In sulfur, the target is within 25 meV/atom of the best
assemblage from μ_S = −2.01 eV to −0.42 eV, 1.6 eV wide, closed at both ends. There is
no furnace gas that sets the sulfur potential in a sealed tube. The width means the
exact S content of the charge is not critical, at 0 K.

## 6. How to make it

**As published** [1]. Rb₂S was made from Rb and S in liquid ammonia. Stoichiometric
Rb₂S, Cu, Hf and S were sealed under vacuum (10⁻³ Torr) in carbon-coated silica tubes,
held at 450 °C for 5 h, then at 1000 °C for 72 h,
and cooled at 10 °C/h to 500 °C. That gave the bulk powder. Crystals for diffraction
were grown the same way under RbCl (1 g of reagents under 2 g of flux), at 1000 °C for
24 h, cooled at 10 °C/h to 600 °C. The product is black needles.

**Routes from the hull** (no byproduct, ranked by R6: fewest reagents, then least driving
force; 78 routes found):

| rank | charge | ΔE (meV/atom of mixture) | note |
|---|---|---|---|
| 1 | ⅓ RbCuS + ⅓ Rb₂Cu₂Hf₃S₈ | −25.0 | Rb₂Cu₂Hf₃S₈ not reported |
| 2 | ½ HfCu₂S₃ + ½ Rb₂HfS₃ | −89.1 | neither is a bottle |
| 3 | HfS₂ + RbCuS | −107.0 | HfS₂ is a catalogue chemical; RbCuS would have to be made |
| — | ½ Rb₂S + ½ Cu₂S + HfS₂ | −200.4 | three binaries |
| — | ½ Rb₂S₃ + Cu + Hf + 1½ S | −1064 | the composition of the published charge |

The hull's first routes are made of ternary phases nobody sells. The published charge is
the elements and one binary, with by far the largest driving force. R6 would not have
proposed it first. The 450 °C hold presumably turns the metals and sulfur into binary
sulfides before the main firing, so in practice the charge reaches 1000 °C much like the
three-binary row; the paper does not say why it holds there. Which ternaries form on the way
was asked of `reaction_pathway` for Rb₂S + Cu₂S + HfS₂ at 1273 K. Rb₂S with HfS₂ is
under kinetic control, with the Rb-intercalated disulfides Rb(HfS₂)₂ and Rb(HfS₂)₄
within 50 meV/atom of each other as likely first products. Rb₂S with Cu₂S gives nothing
downhill on the measured scale. The answer for the Cu₂S–HfS₂ pair (a Hf–Cu intermetallic)
cannot be right for two sulfides and was set aside. The direct driving force to the
target at 1273 K on that scale is −38 meV/atom.

- **Window, bottom.** Of these reagents only Cu₂S has a melting point on file
  (1402 K, Tammann temperature 701 K). Estimated melting points of Rb₂S (912 K) and HfS₂
  (1121 K) put their Tammann temperatures at 456 and 561 K. Laboratories fire charges of
  these melting points at about 1128 ± 223 K. The published 1273 K is inside that band.
- **Window, top.** Sulfur boils at 718 K, so any charge with free sulfur needs a sealed
  tube, as published. Copper melts at 1358 K and Cu₂S at 1402 K; the published 1273 K stays
  below both. The melting point of RbCuHfS₃ itself was not found; the caesium zirconium
  analogue melts at 900 °C (1173 K) [2], which is below the 1000 °C used here. So
  RbCuHfS₃ may melt at the published firing temperature. If it does, the slow cooling
  is a crystallisation from the melt; this was not checked.
- **Container.** Silica and carbon are computed inert to RbCuHfS₃ (tie lines), as are
  Al₂O₃, BN, Cu, Ni, Fe and W. The published carbon-coated silica tube agrees. Platinum
  reacts (−85 meV/atom), and so does zirconium metal (−237, to Hf and Zr sulfides and copper).
- **Atmosphere.** Evacuated and sealed. Oxygen destroys it (−864 meV/atom, to HfO₂ and
  rubidium polysulfides). Water reacts too, more weakly (−9 meV/atom, to HfO₂,
  RbCu₃S₂, RbHS and H₂S); the samples in [1] were stored in a nitrogen glove box.
- **Flux.** RbCl, CsCl, KCl, NaCl and LiCl are inert to it (tie lines), consistent with
  the RbCl flux of [1]. KBr, KI and NaI exchange the alkali (−2 to −12 meV/atom, to the
  K or Na analogue), so a flux of another alkali risks a mixed or different product.

**Metathesis, tested.**

| charge | outcome | ΔE (meV/atom) |
|---|---|---|
| Rb₂HfS₃ + CuCl | **RbCuHfS₃ + RbCl** | −207.2 |
| Rb₂S + HfS₂ + CuCl | **RbCuHfS₃ + RbCl** | −364.2 |
| RbCl + HfS₂ + ½ Cu₂S + ½ Na₂S | **RbCuHfS₃ + NaCl** | −103.6 |
| RbCl + HfS₂ + ½ CuS + ½ Cu | fails: Rb₂HfCl₆ + Cu₃S₂ + Rb₂Cu₂Hf₃S₈ + Cu + RbCl | −22.8 |

Three of the four go to the target on paper. CuCl as the copper source gives RbCl as the
only byproduct, and RbCl coexists with the target. Without a sulfide to take the
chlorine (last row), RbCl does not deliver rubidium. The RbCl byproduct dissolves in
water, but the target is computed to react with water (weakly, −9 meV/atom), so a
non-aqueous wash would be the safer choice. None of these routes was found in the literature. The published route
already uses RbCl, only as an inert flux.

**Powder lines** (Cu Kα, from the PBE cell). The measured b is 2.7 % shorter, so the 0k0
lines move up: 020 from 11.84° to about 12.15° with the measured cell.

| 2θ | hkl | I |
|---|---|---|
| 11.84° | 020 | 100 |
| 21.71° | 022 | 47 |
| 23.80° | 040 | 34 |
| 30.62° | 112 | 37 |
| 31.21° | 131 | 36 |
| 35.11° | 132 | 47 |
| 36.73° | 004 | 28 |
| 42.86° | 152 | 38 |
| 44.24° | 044 | 19 |
| 48.53° | 200 | 15 |

The layers give a strong low-angle 020 line, and platelets or needles will exaggerate it
through preferred orientation. What each impurity would mean (reasoning from the phase diagram, not from a source): Rb(HfS₂)ₓ, an early
intermediate (path above); Cu₂S or Cu₃S₂ with HfS₂, rubidium lost or never reacted; HfO₂,
oxygen or water got in; a water-soluble red or blue polysulfide, excess sulfur and alkali
(seen in the Zr preparations [2]).

**Hazards.** Rubidium metal and Rb₂S react violently with water and air (general
knowledge); Rb₂S and the product release H₂S with water (the contact table gives H₂S for
the product). In the Zr series, mixtures of alkali sulfide, sulfur and activated copper reacted
exothermically while the tubes were being sealed, and larger charges broke their tubes on
heating [2]. That paper
recommends small charges, long tubes and pre-formed polysulfides. Hafnium and copper
compounds carry no special hazard beyond that of the sulfide.

## 7. What it is good for

No present use was found. What the sources show:

- It is a direct-gap semiconductor with a gap near 1.7 eV and a sharp absorption onset
  [1]. Ref. [1] presents the direct/indirect difference between OTOT and OOTT layers as a
  design rule for optoelectronic materials. That is a motivation, not a device.
- Its tellurium relatives in the Zr series have thermal conductivity below
  0.5 W m⁻¹ K⁻¹ at room temperature [2]. Nothing comparable was measured for the
  Hf sulfide, and its 1.7 eV gap would make it a poor conductor of charge unless doped.

## 8. How this could be wrong

- **The margin is not resolved.** 20.5 meV/atom is a quarter of the sulfide scatter. The
  compound exists [1], so this is a statement about the calculation, not about the
  compound.
- **Rb₂Cu₂Hf₃S₈ may not exist.** It sets the competing assemblage, the phase diagram's
  neighbour and the first route, and it was not met in the literature read. It is also
  absent from the SCAN table, which is why SCAN gives 96 meV/atom.
- **The polymorph gap is a few meV/atom.** PBE picks the right layer type for this
  compound but the wrong one for the Rb and Cs selenides, by similar margins.
- **The P2₁/m entries were taken to be the OOTT form** from their space group and cell,
  not checked site by site.
- **Gaps.** PBE, PBEsol and SCAN all give less than half the measured 1.7 eV. The
  dielectric and transport numbers rest on the PBE bands and inherit that error.
- **Machine-learned numbers.** Moduli and phonons come from machine-learned potentials,
  and the two elastic estimates differ by up to 30 %. No measured values check them.
- **The melting point is unknown.** The Cs–Zr analogue melts at 1173 K [2], below the
  published firing temperature of the Hf compound, so the top of the window may be the
  compound's own melting point.
- **Favourable is not fast.** Every reaction energy here is 0 K thermodynamics. The
  metathesis routes are favourable on paper and untested.

## 9. Literature

**Queries** (OpenAlex unless noted; hits are the number returned):

| query | hits | relevant |
|---|---|---|
| `RbHfCuS3` | 0 | |
| `quaternary copper hafnium sulfide rubidium KZrCuS3 structure type` | 0 | |
| `ACuMQ3 A = K Rb Cs M = Zr Hf Q = S Se Te synthesis crystal structure` | 0 | |
| `RbCuHfS3 alkali metal copper hafnium chalcogenide` | 0 | |
| `KCuZrS3 crystal structure` | 10 | [3], [5] |
| `copper hafnium sulfide alkali` (OpenAlex, Crossref) | 20 | none |
| `CsCuHfS3 synthesis structure` | 0 | |
| `Mansuetto Ibers quaternary chalcogenides ACuMQ3 Rb Cs Zr Hf` | 0 | |
| `rubidium copper hafnium sulfide` (OpenAlex, Crossref) | 20 | none |
| `RbCuZrS3 OR RbCuHfSe3 OR CsCuZrS3 layered chalcogenide` | 1 | [2] |
| `ACuHfQ3 hafnium copper chalcogenides crystal structure` | 1 | [1] |
| `KCuHfS3 OR CsCuHfS3 OR RbCuHfS3` | 3 | [3], [4], [6] |

Wikipedia was searched for RbHfCuS3, RbCuHfS3, rubidium copper hafnium sulfide and
KCuZrS3. No page about this compound or its structure type exists.

**Result.** RbCuHfS₃ is known. The earliest report found is the 2026 paper [1], which
gives its structure, synthesis and optical gap and does not cite an earlier one; the
searches above are what that rests on. The Hf paper [1] was read in its open-access full text: the synthesis, the structure table, the optical and the discussion sections (the supporting information was not read). The Zr paper
[2] was read in its experimental, synthesis and structure sections. The type compound
[3] and the KCuHfS₃ and TlCuHfS₃ structures [4, 5] were seen only as metadata.

**References.**

1. A. Tassanov, H. Lee, D. W. Spainhour, Y. Xia, J. M. Hodges, "Structure–Optical
   Property Relationships in AMM′Q₃ Chalcogenides", *Chem. Mater.* **38**, 5938–5946
   (2026), https://doi.org/10.1021/acs.chemmater.6c00212. *Read: full text (open
   access, CC-BY), main article; supporting information not read.* Source of the measured cell, the synthesis, the optical gap and the
   layer types of the series.
2. C. C. Laing, B. E. Weiss, K. Pal et al., "ACuZrQ₃ (A = Rb, Cs; Q = S, Se, Te): Direct
   Bandgap Semiconductors and Metals with Ultralow Thermal Conductivity", *Chem. Mater.*
   (2022), https://doi.org/10.1021/acs.chemmater.2c02104. *Read: the accepted manuscript
   at OSTI (https://www.osti.gov/servlets/purl/1969131), experimental and structure
   sections and abstract.*
3. M. F. Mansuetto, P. M. Keane, J. A. Ibers, synthesis, structure and conductivity of
   KCuZrQ₃ (Q = S, Se, Te), *J. Solid State Chem.*
   **101**, 257–264 (1992), https://doi.org/10.1016/0022-4596(92)90182-u. *Read:
   metadata only.*
4. K. O. Klepp, D. Sturmayr, "Crystal structure of kalium copper trithiohafnate(IV),
   KCuHfS₃", *Z. Kristallogr. NCS* **213** (1998),
   https://doi.org/10.1524/ncrs.1998.213.14.733. *Read: metadata only.*
5. K. O. Klepp, D. Gurtner, "Quaternary chalcogenides of the IVa metals with layered
   structures: preparation and crystal structures of TlCuTIVQ₃ (T = Zr, Hf; Q = S, Se)",
   *J. Alloys Compd.* (1996), https://doi.org/10.1016/s0925-8388(96)02361-4. *Read:
   metadata only.*
6. A. Tassanov, H. Lee, K. K. Zambre et al., "Charge-Encoded Anion Sublattices Drive
   Ordering and Phase Selection in Layered Chalcogenides", ChemRxiv (2026),
   https://doi.org/10.26434/chemrxiv.15009583/v1. *Read: abstract.* Mixed-chalcogen
   members of the same family.

## 10. Provenance

- **Data.** Alexandria: `energy_runs_pbe` (structure, energies, gap, the reference),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`, `energy_runs_mbj`
  (for the Zr analogue), the dielectric and transport tables, and the EquFlashV2 elastic
  and phonon tables. Reaction energies, routes, contact, firing window, pathway and
  margins at temperature come from the hull and reaction table built on
  `energy_runs_pbe_mp` (the `reactions` tools of the group's `reaction_graph`
  repository). Measured cell, gap and synthesis from [1]; Zr analogue from [2].
- **Tools.** `tools/structure.py`, `tools/picture.py` (POV-Ray), `tools/phase_diagram.py`,
  `tools/properties.py`, `tools/phonons.py`, `tools/card.py`; tuga-sp for the
  machine-learned moduli and gaps.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Every number above comes from a tool output or a cited reference. Where a
  statement rests on general chemical knowledge rather than a retrieved source, the text
  says so.
