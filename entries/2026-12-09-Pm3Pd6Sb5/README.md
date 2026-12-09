# Pm₃Pd₆Sb₅ — the promethium member of the Ce₃Pd₆Sb₅ family of antimonides

*A Material a Day · entry 45 · 9 December 2026 · status: **predicted, no report found***

> **In one paragraph.** Pm₃Pd₆Sb₅ is the promethium member of a family of orthorhombic
> rare-earth palladium antimonides, R₃Pd₆Sb₅, whose structure was solved for cerium in 1995
> [1] and which has since been made with Pr, Nd, Sm, Gd and Tb [2, 3]. Promethium sits
> between neodymium and samarium, both of which form the compound, and no report of the
> promethium member was found. In the PBE table that the series quotes, it lies on the convex
> hull, 40.8 meV/atom below the phases it could split into, deeper than its Ce, Pr and Nd
> neighbours. The table computed with Materials-Project settings puts it 25.6 meV/atom
> *above* its hull. The two tables disagree by 66 meV/atom, and most of the gap comes from
> how they treat the competitors, not the compound itself (section 5). The family is the
> calibration: the same Materials-Project table also puts the known Sm member 36.5 meV/atom
> above its hull, so its verdict on this structure type is not reliable. If anyone made it,
> The measured positions of the Ce member map onto the computed Pm structure to within
> 0.09 Å once the volumes are matched, though PBE makes the Ce member a ferromagnet where it
> orders antiferromagnetically at 6 K. If anyone made it,
> the route would be the family's: arc-melt the elements and anneal. The main caveats are
> that promethium has no stable isotope, so any sample is radioactive, and that the
> computed 4f shell of Pm in PBE is not the one a real Pm³⁺ ion has (section 4).

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | family, measured |
|---|---|---|
| Formula | Pm3Sb5Pd6 (stored), Pm₃Pd₆Sb₅ (as the family is written in the literature) | R₃Pd₆Sb₅, R = Ce, Pr, Nd, Sm, Gd, Tb [1–3] |
| Alexandria id | `agm005714207` | |
| Space group | Pmmn (no. 59), Z = 2 | Pmmn, Z = 2 [1, 2] |
| Cell (literature setting) | a = 13.643 Å, b = 4.500 Å, c = 10.093 Å | Nd: 13.412, 4.431, 9.962 Å [2]; Sm: 13.370, 4.415, 9.886 Å [3] |
| Volume per formula unit | 309.8 Å³ | Nd 296.0 Å³, Sm 291.8 Å³ (from the cells) |
| Density | 9.02 g cm⁻³ | 9.50 g cm⁻³ at the Nd–Sm mean cell (an interpolation, not a measurement); Ce member 9.167 g cm⁻³ from its X-ray cell [1] |
| Structure type | Ce₃Pd₆Sb₅ type; database label A3B5C6_oP28_59_ae_a2e_2b2e | Ce₃Pd₆Sb₅ type [1] |
| Formation energy | −0.857 eV/atom | |
| Magnetic state | ferromagnetic, 27.5 μB per cell (about 4.3 μB on each Pm) | |

The database stores the cell with the short axis first (a = 4.500, b = 10.093, c = 13.643 Å);
the table uses the setting of the papers, in which the long axis is a. Density assumes the
mass of ¹⁴⁵Pm.

**Calibration.** Pm₃Pd₆Sb₅ has no measured cell, but four of its neighbours have, and three
of them are in the same database table:

| | a (Å) | b (Å) | c (Å) | V per cell (Å³) | ΔV, PBE | ΔV, PBEsol |
|---|---|---|---|---|---|---|
| Ce₃Pd₆Sb₅, measured [1] | 13.481 | 4.459 | 10.050 | 604.1 | +1.8 % | |
| Pr₃Pd₆Sb₅, measured [2] | 13.442 | 4.442 | 9.994 | 596.7 | +4.0 % | −0.5 % |
| Nd₃Pd₆Sb₅, measured [2] | 13.412 | 4.431 | 9.962 | 592.0 | +4.8 % | −0.7 % |
| Sm₃Pd₆Sb₅, measured [3] | 13.370 | 4.415 | 9.886 | 583.6 | (not in the PBE table) | |
| Pm₃Pd₆Sb₅, mean of Nd and Sm | 13.391 | 4.423 | 9.924 | 587.8 | | |
| Pm₃Pd₆Sb₅, PBE | 13.643 (+1.9 %) | 4.500 (+1.7 %) | 10.093 (+1.7 %) | 619.6 | **+5.4 %** | (not computed) |

The measured volumes fall from Ce to Sm by 3.4 %, the lanthanide contraction. The PBE
volumes do not: Pr, Nd and Pm all come out at 620–621 Å³, so the error grows along the
series, from +1.8 % for Ce to +5.4 % for Pm against the interpolated value. The
Materials-Project table, in which the Pm compound is computed without a 4f moment, does follow the
contraction (Pr 624.4, Nd 618.1, Pm 612.2, Sm 608.2 Å³), which points to the open 4f shell
in PBE as the cause. PBEsol is 0.5–0.7 % small for Pr and Nd. The best estimate of a real cell
is therefore the interpolation, about 13.39 × 4.42 × 9.92 Å, not the PBE one. The CIF is
[`Pm3Sb5Pd6.cif`](Pm3Sb5Pd6.cif); all computed structure numbers are in
[`structure.json`](structure.json).

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" alt="Pd–Pm–Sb phase triangle from energy_runs_pbe" width="560">
</picture>

The Pd–Pm–Sb triangle from `energy_runs_pbe` has 25 phases on its hull. Pm₃Pd₆Sb₅ (star)
sits in the Pd–Sb-rich middle and has tie lines to eight of them:

| neighbour | formation energy (meV/atom, PBE) | id |
|---|---|---|
| PmPdSb | −1027.8 | `agm001271956` |
| PmSb₂ | −832.8 | `agm003295691` |
| PmPdSb₂ | −820.0 | `agm003631816` |
| Pm₂Pd₉Sb₃ | −694.4 | `agm029580833` |
| Pd₂Sb | −438.3 | `agm003209091` |
| Pd₈Sb₃ | −435.5 | `agm003277921` |
| PdSb | −432.8 | `agm003277904` |
| PdSb₂ | −336.5 | `agm003211377` |
| **Pm₃Pd₆Sb₅** | **−857.3** | `agm005714207` |

Pm₂Pd₉Sb₃ is the promethium member of a second measured family: La, Pr, Nd and Sm₂Pd₉Sb₃
have been made in the Ce₂Pd₉Sb₃ type [4]. The phase data are in
[`phase_diagram.json`](phase_diagram.json).

## 3. Structure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="structure.png">
  <img src="structure.png" alt="Pm3Pd6Sb5 viewed along the short axis and along the long axis, Pd–Sb bonds drawn" width="720">
</picture>

*Left: two cells viewed along the short 4.5 Å axis. Right: viewed along the 10.1 Å axis.
Pm gold, Sb violet, Pd cyan; only Pd–Sb bonds up to 2.9 Å and Pd–Pd up to 2.85 Å are drawn.*

| site (database setting) | Wyckoff | x, y, z | nearest neighbours (PBE) |
|---|---|---|---|
| Pm1 | 4e | 0, 0.247, 0.675 | 4 Sb 3.30–3.31, 6 Pd 3.31–3.59, 2 Sb 3.36 Å (CN 14) |
| Pm2 | 2a | 0, 0.243, 0 | 6 Sb 3.31–3.39, 10 Pd 3.30–3.72 Å (CN 16) |
| Sb1 | 4e | 0, 0.524, 0.875 | 5 Pd 2.71–2.82, 3 Pm 3.30–3.31 Å |
| Sb2 | 4e | 0, 0.865, 0.668 | 5 Pd 2.66–2.74, 4 Pm 3.31–3.39 Å |
| Sb3 | 2a | 0, 0.826, 0 | 4 Pd 2.70–2.77, 4 Pm 3.36 Å |
| Pd1 | 4e | 0, 0.992, 0.845 | 4 Sb 2.68–2.74, 4 Pm |
| Pd2 | 4e | ½, 0.397, 0.815 | 4 Sb 2.66–2.72, 1 Pd 2.79 Å |
| Pd3 | 2b | ½, 0.517, 0 | 4 Sb 2.82, 2 Pd 2.79 Å |
| Pd4 | 2b | ½, 0.986, 0 | 4 Sb 2.74–2.77, 4 Pd 3.09 Å |

Palladium and antimony form one three-dimensional network: every Pd has four Sb neighbours
at 2.66–2.82 Å, and every Sb four or five Pd. The promethium atoms sit in the channels of
this network that run along the short axis, on two sites with 14 and 16 neighbours, none
of them closer than 3.30 Å (counted out to 3.4 Å for Sb and 3.7 Å for Pd; the cerium paper
counts the Ce–Ce contacts as well and gives both sites CN 20 [1]). This is the description
of the type given for the cerium compound: a three-dimensional [Pd₆Sb₅] network with the
rare-earth atoms in three pseudo-body-centred subcells, best read as a CaBe₂Ge₂ cell
tripled along the long axis with two Sb atoms per cell removed, with one short Pd–Pd
contact and no Sb–Sb bond [1]; a later paper describes it the same way [3].

**Calibration against the measured cerium structure.** The single-crystal refinement of
Ce₃Pd₆Sb₅ [1] was rebuilt from its published positions and compared with the PBE Ce and Pm
structures (distances in Å; the rebuilt measured structure reproduces the paper's own
distance table):

| | Pd–Sb (range, mean) | Pd–Pd pair | shortest Sb–Sb | shortest R–Pd/Sb | R–R |
|---|---|---|---|---|---|
| Ce₃Pd₆Sb₅, measured [1] | 2.628–2.805, 2.701 | 2.762 | 3.405 | 3.269 | 4.38–4.72 |
| Ce₃Pd₆Sb₅, PBE (`agm003237276`) | 2.617–2.828, 2.725 (+0.9 %) | 2.791 (+1.0 %) | 3.477 (+2.1 %) | 3.284 | 4.43–4.68 |
| Pm₃Pd₆Sb₅, PBE | 2.660–2.822, 2.729 | 2.792 | 3.404 | 3.298 | 4.43–4.78 |

With the measured cell scaled to the computed volume, every atom of the measured structure
lies within 0.084 Å of its computed position in Ce₃Pd₆Sb₅ (rms 0.043 Å) and within 0.085 Å
in Pm₃Pd₆Sb₅ (rms 0.048 Å). PBE thus gets the arrangement right and makes the Pd–Sb network
about 1 % too long, in line with its +1.8 % volume error for the Ce member. No measured
positions of a Pr–Sm member were read, so how much the Pd–Sb bonds shorten along the
series is not known here.

**Family.** Joined on `prototype_id` and `spg` in `energy_runs_pbe`, the type holds 31
entries. The Pd–Sb members are Ce, Pr, Nd, Pm, Pu and Ca₃Pd₆Sb₅, all on the PBE hull, at
depths of 12.6, 21.9, 26.8, 40.8, 10.7 and 7.2 meV/atom; the measured Sm, Gd and Tb members
are not in this table. The label also groups As, Sn, Au, Al–Pt and Ga–Pt compounds whose
element roles differ (Y₃Al₆Pt₅ has Pt on the antimony sites), so the label is
not proof that they share an arrangement. No other Pm₃Pd₆Sb₅ polymorph is in any of the
tables.

## 4. Computed properties

**Electronic structure.** A metal in PBE (indirect gap 0, direct 0.006 eV, meaning bands
cross the Fermi level). The density of states at the Fermi level is 29.9 states/eV per cell
in PBE, but this number is dominated by the partly filled Pm 4f shell, which PBE pins at the
Fermi level; it is not a band property to quote. The f-free numbers are smaller:
Ca₃Pd₆Sb₅, same structure, 9.6 states/eV per cell (PBE); La₃Pd₆Sb₅, 16.8 and Pm₃Pd₆Sb₅
without a moment, 14.3 (both from the Materials-Project table). No La₃Pd₆Sb₅ entry exists
in the PBE table, so Ca₃Pd₆Sb₅ (`agm005714110`) was used as the f-free analogue for the
property tables. It is divalent where Pm is trivalent, so it is a guide to the Pd–Sb bands
only. A transport table is not given for a metal. No dielectric data exist.

**Magnetism.** PBE gives a ferromagnet with 27.5 μB per cell, about 4.3 μB on each Pm, close
to the four unpaired 4f electrons of Pm³⁺. Only a ferromagnetic arrangement was computed. The
cerium member shows what this is worth: PBE makes Ce₃Pd₆Sb₅ a ferromagnet with 0.65 μB per Ce,
while the measured compound is a paramagnet of trivalent Ce (effective moment 2.67(6) μB
from 125–300 K, Weiss constant 6 ± 4 K on warming, about −19 K from the cooling data, at
least 14 % magnetic anisotropy) that orders antiferromagnetically at 6.0(1) K [1]. Its
resistance falls on cooling to a broad minimum near 17 K and changes slope at 6 K; cracks
limited the absolute value to an upper bound of 3.3 mΩ cm at 295 K [1]. The measured Pr, Nd
and Gd compounds are Curie–Weiss paramagnets of trivalent ions that order at low
temperature [3]. A promethium member would be expected to order at low temperature as
well, but that is an analogy, not a calculation, and the computed ferromagnetic ground
state should not be read as a prediction of the order.

**Mechanical.** From the machine-learned elastic tensor in `elastic_pbe_equflashv2`: bulk
modulus 90.0 GPa, shear modulus 29.1 GPa, Young's modulus 78.9 GPa, Poisson ratio 0.35
(Voigt–Reuss–Hill); C₁₁, C₂₂, C₃₃ = 149.0, 127.0, 108.5 GPa and C₄₄, C₅₅, C₆₆ = 30.8, 32.5,
31.5 GPa in the database setting. The tuga-sp models give bulk 93.3, shear 15.8 and Young's
85.6 GPa. Those three are not consistent with each other (a bulk of 93 and a shear of 16 GPa
imply a Young's modulus of about 45 GPa), so the tuga-sp shear modulus is the least
reliable number here. Read all of them as screening estimates, ±20 %.

**Lattice dynamics.** The group's DFPT calculations hold no entry for this compound
(phonons not computed by DFT). The machine-learned harmonic phonons in
`phonons_pbe_equflashv2` have no imaginary modes; the spectrum tops out at 200.6 cm⁻¹ (6.0 THz),
the lowest optical mode at Γ is at 33.4 cm⁻¹, and the zero-point energy is 19.9 meV/atom.
These are MLIP phonons on the PBE cell, not DFT.

**Superconductivity.** tuga-sp gives λ = 0.45, ω_log = 115 K and T_c = 1.5 K. That is a
screening estimate for a non-magnetic metal; this compound carries a local 4f moment on every
Pm, which breaks Cooper pairs, so the number should not be read as a prediction.

**Not computed.** DFT phonons and electron–phonon coupling; any antiferromagnetic
arrangement; a calculation with Pm 4f treated beyond PBE (DFT+U, or the 4f in the core
consistently for the compound and all its competitors).

## 5. Is it stable?

| table | distance to hull | competing assemblage | note |
|---|---|---|---|
| `energy_runs_pbe` (PBE, MatPES settings) | **on the hull, 40.8 meV/atom below** its competitors | (vertex) | Pm 4f in valence, magnetic |
| `energy_runs_pbe_mp` (PBE, MP settings) | **25.6 meV/atom above** | 2.91 PmPdSb + 0.244 Pd₁₁Sb₈ + 0.044 Pm₂Pd₉Sb₃ | Pm non-magnetic; Sb correction on some competitors |

The two tables disagree by 66 meV/atom, more than the margin either reports. The
compound itself changes little between them (formation energy −0.857 against −0.877
eV/atom). The disagreement comes from the competitors, for two reasons visible in the data:

1. **A correction applied to some phases and not others.** In the Materials-Project table
   the Pd–Sb binary PdSb carries an energy correction of −0.096 eV/atom (−0.192 eV per Sb
   atom, the size of the MP2020 antimonide correction), so every PdSb structure is
   97 meV/atom more stable there than in the PBE table. Pm₃Pd₆Sb₅ and the cubic PmPdSb carry none, and
   in the La–Pd–Sb system some ternaries carry it (La₂PdSb₂, La₂PdSb₄) while others do not
   (La₂Pd₉Sb₃, La₁₀Pd₂₈Sb₁₉). A correction that is applied to one side of a reaction and not
   to the other moves a hull distance by tens of meV/atom.
2. **Different treatment of the Pm 4f shell.** The Pm-containing entries are non-magnetic in
   the Materials-Project table and magnetic (4.3 μB per Pm) in the PBE table; elemental Pm
   differs by 2.8 eV/atom in total energy between them. The cubic PmPdSb, the main
   competitor in the Materials-Project hull, is 109 meV/atom more stable there than in the PBE
   table; the trigonal PmPdSb, the PBE ground state, agrees between the tables to 1 meV/atom.

**The family settles which table to trust for this type.** The Materials-Project table
puts La₃Pd₆Sb₅ 41.0, Sm₃Pd₆Sb₅ 36.5, Nd₃Pd₆Sb₅ 14.2, Ce₃Pd₆Sb₅ 5.5 and Pr₃Pd₆Sb₅
1.8 meV/atom above its hull, although the Ce, Pr, Nd and Sm compounds have all been made and
annealed, at 750–1100 °C where the temperature was given [1–3]. The PBE table puts every member it holds on the hull. On this
evidence the PBE value is the better guide, and the Materials-Project distance reflects the
problems above rather than the compound.

**Class error.** Intermetallics are not in the calorimetry survey, so no measured error bar
exists for this class. The disagreement between the two tables (66 meV/atom) is the honest
error bar here, and it is larger than the 40.8 meV/atom margin. The margin is not resolved by
the calculation alone; the family's existence is the stronger argument.

**At temperature.** On the Materials-Project hull, with harmonic phonons for every phase, the
margin falls from +24.1 meV/atom at 0 K to +16.1 at 300 K, −6.0 at 1000 K and −13.4 at
1273 K; the scatter of the phonon free energies for 4f compounds is 17.5–26 meV/atom at those
temperatures. On that table, then, the compound would be stabilised by heating and should be
annealed hot and cooled quickly. Every number in this section is 0 K or harmonic
thermodynamics; none says how fast anything forms.

## 6. How to make it

**How the family is made.** Ce₃Pd₆Sb₅ [1]: the elements (99.9 % or better; the Ce first
melted under vacuum) were arc-melted under titanium-gettered flowing argon on a
tantalum-coated water-cooled copper hearth, with about 3 % excess Sb against evaporation,
turned and remelted at least three times; mass losses stayed within 0.5 %. The buttons were
annealed for two weeks at 750 °C in tantalum tubing sealed in evacuated silica. The crystals
for the structure came from a sample of nominal composition "CePd₃Sb₂", which partly melted
during that anneal; microprobe analysis gave 21(2) at.% Ce, 45(2) Pd and 34(2) Sb against
21.4, 42.9 and 35.7 for Ce₃Pd₆Sb₅, and stoichiometric samples were then made for the
measurements. The annealed buttons are light grey, brittle, cracked and stable in air. Pr,
Nd and Gd₃Pd₆Sb₅ were made by heating the elements at 600 °C and annealing at 900–1100 °C, a
range the paper gives for the series [2]. Sm and Tb₃Pd₆Sb₅ were made by arc melting and
annealing in sealed silica ampoules in a high-frequency furnace [3]. The Ce details are from
the full text; the Pr–Tb details are from abstracts.

**What the hull proposes.** The reaction tools run on the Materials-Project hull, where the
target is 25.6 meV/atom above, so every charge goes to the competitors there:

| charge | dE, MP hull (meV/atom) | products, MP hull | dE, PBE table (meV/atom, by hand) |
|---|---|---|---|
| 3 Pm + 6 Pd + 5 Sb | −902 | PmPdSb + Pd₁₁Sb₈ + Pm₂Pd₉Sb₃ | −857 (to the target) |
| 3 PmSb + 2 PdSb + 4 Pd | −201 | same | −297 |
| 5 PdSb + Pm₃Pd (R6 rank 1) | −379 | same | −411 |

On the PBE table, where the target is a vertex, these charges give the target; those numbers
were computed by hand from the stored formation energies. Of 581 byproduct-free routes on the
Materials-Project hull, all but the first are its decomposition read backwards
(PmPdSb plus Pd–Sb binaries, with dE within a few meV/atom of zero), which is what a
target above its hull looks like.

**One route in practice.** Arc-melt Pm, Pd and Sb in the ratio 3 : 6 : 5 under argon on a
water-cooled copper hearth, with about 3 % excess Sb to make up for evaporation as for the
Ce member [1], turn and remelt; then anneal the button at 900–1000 °C in a sealed container
and quench. The window:
- *Bottom.* The highest Tammann temperature in the charge is Pd's, 914 K; laboratories fire
  such a charge at about 1210 ± 223 K. The family was annealed at 1023–1373 K [1, 2].
- *Top.* Antimony melts at 904 K and is volatile, which is why the charge is arc-melted or
  sealed. No melting point of any R₃Pd₆Sb₅ compound was found, but a Pd-richer Ce–Pd–Sb
  charge ("CePd₃Sb₂") partly melted at 750 °C [1], so a liquid exists in the Pd-rich part
  of that system at or below 1023 K. A charge that drifts Pd-rich may partly melt during
  the anneal.
- *Composition window.* On the Materials-Project hull there is no Sb potential at which the
  target comes within 25 meV/atom of its competitors at 0 K; at 1273 K the margin is
  −13.4 meV/atom.

**Container and atmosphere.** On the Materials-Project hull the compound reacts with oxygen
(−352 meV/atom), CO₂ (−287), water (−111), nitrogen (−92) and hydrogen (−37), so it is
handled under argon. Beyond its own decomposition (about 24 meV/atom against every
material on that hull), it reacts with silica (−72), Al₂O₃ (−37), Nb (−44), Ta (−38), Pd and
Pt; Mo, W, Fe, Cu, Ir, carbon, BN, AlN, BeO, Y₂O₃, MgO, CaO and Si₃N₄ show only the
decomposition. A W or Mo liner inside the silica ampoule, or a BN or Y₂O₃ crucible, is the
choice the numbers support. In practice the family was annealed in silica [3] and the Ce
member for two weeks at 750 °C in tantalum tubing [1], both of which the calculation says it
reacts with, so for a compact button these contact reactions are slow enough.

**Metathesis (tested).** 3 PmCl₃ + 3 Li₃Sb + 6 Pd + 2 Sb → Pm₃Pd₆Sb₅ + 9 LiCl and
3 PmCl₃ + 9 Li + 6 Pd + 5 Sb → Pm₃Pd₆Sb₅ + 9 LiCl are −346 and −586 meV/atom on the PBE table
by hand; on the Materials-Project hull both go to PmPdSb, the Pd–Sb binaries and LiCl (−314
and −568 meV/atom). The PBE numbers check only the balance, not the full Li–Cl–Pm–Pd–Sb
system, so whether a Li–Pd–Sb phase would intervene is not established. Reductive metathesis
of PmCl₃ is not ruled out, but it gives a fine powder of an air-sensitive, radioactive
intermetallic mixed with LiCl, which is worse in every practical respect than arc melting a
few hundred milligrams.

A reservoir route is not needed: closed routes exist.

**Powder pattern (Cu Kα, PBE cell, database setting).** Strongest lines at 2θ = 33.16° (123,
100), 40.08° (200, 38), 33.25° (130, 31), 39.64° (006, 25) and 33.12° (033, 22). The PBE cell
is about 1.8 % too large on each axis (section 1), so measured lines should sit about 0.6°
higher at 2θ ≈ 33°. The measured pattern of Ce₃Pd₆Sb₅ [1] has the same three leading
reflections (in the paper's setting 312 at d = 2.678 Å, 020 and 600; 123, 200 and 006 here),
its strongest line at 2θ = 33.43° for Cu Kα₁. The impurities to expect are the competitors: PmPdSb (too much Pm or
too little Sb), PdSb and Pd₂Sb (Pm lost or Sb in excess), Pm₂Pd₉Sb₃ (Pd-rich).

**Hazards.** Promethium has no stable isotope; every sample is radioactive and needs a
licensed radiochemistry laboratory. Antimony and its compounds are toxic. Fine
rare-earth metal powder oxidises in air and can burn.

## 7. What it is good for

Nothing is proposed. No member of the family has a reported application in the sources read;
the cerium compound was made in a search of the Pd-rich Ce–Pd–Sb system for unusual
4f-electron behaviour (Kondo and intermediate-valence effects) [1], and what has been
measured on the family is low-temperature magnetism (antiferromagnetic order at 6.0 K and a
resistance minimum near 17 K in Ce₃Pd₆Sb₅ [1], magnetic order at low temperature in the Pr,
Nd and Gd members [3]). The interest of the promethium member is to close the series:
it is the one trivalent light lanthanide for which the compound has not been reported, and the
reason is very likely the cost and radioactivity of promethium rather than chemistry.

## 8. How this could be wrong

1. **The stability rests on the PBE table.** The Materials-Project table says 25.6 meV/atom
   above the hull. The argument for PBE is the family, not this compound: the same table
   puts the known Sm member 36.5 meV/atom above its hull. If the PBE table is wrong in the
   other direction for Pm (its depth, 40.8, is larger than for any neighbour in the type),
   the margin is smaller than quoted.
2. **4f physics.** In PBE the Pm 4f shell sits at the Fermi level and carries 4.3 μB; this
   inflates the cell (section 1), the density of states and possibly the energy. No
   calculation with a corrected 4f treatment was done.
3. **Magnetic order.** Only a ferromagnetic arrangement was computed, and for the Ce member
   the same table gives a ferromagnet where the measurement finds antiferromagnetic order at
   6 K [1]. The neighbours order at a few kelvin, so the energy of a different arrangement
   is likely small compared with the margin, but it was not computed.
4. **The structure type** is checked against one measured refinement only, that of
   Ce₃Pd₆Sb₅ [1]: its positions map onto the computed Pm structure to within 0.085 Å at equal
   volume (section 3). Measured positions of the Pr–Sm members were not read.
5. **Phonons** are machine-learned and harmonic; no DFT phonons exist for this compound.
6. **Routes and contacts** are computed on the Materials-Project hull, where the target is
   unstable, so their energies include its 24 meV/atom decomposition.
7. **Literature.** A failed search is not evidence that nobody made it. Promethium compounds
   are reported in the radiochemistry literature, much of it in old laboratory reports that
   are poorly indexed. A database check by a person is owed.

## 9. Literature

**Queries** (OpenAlex): "Pm3Pd6Sb5" (0 hits); "promethium palladium antimonide" (10 hits,
none relevant); "promethium intermetallic compounds crystal structure lattice parameters"
(10 hits, none on a Pm–Pd–Sb compound); "La3Pd6Sb5" (0 hits); "Ce3Pd6Sb5 crystal structure"
(10 hits: [1–3] and related structures); "Ce3Pd6Sb5 magnetic phase diagram single crystal"
(7 hits since 2015: two neutron-beam proposals on Ce₃Pd₆Sb₅, and [4]); "R3Pd6Sb5 rare earth
palladium antimonide orthorhombic Pmmn" (0 hits). Wikipedia: no page for Pm₃Pd₆Sb₅,
Ce₃Pd₆Sb₅ or "promethium palladium antimonide".

**Result.** No report of Pm₃Pd₆Sb₅ found. The family R₃Pd₆Sb₅ is known for R = Ce, Pr, Nd,
Sm, Gd and Tb; no report of a La member was found in these searches.

1. R. A. Gordon, F. J. DiSalvo, R. Pöttgen, "Crystal structure and physical properties of
   Ce₃Pd₆Sb₅", *J. Alloys Compd.* 228 (1995) 16–22. https://doi.org/10.1016/0925-8388(95)01689-9.
   **Full text read**: synthesis (arc melting, two-week anneal at 750 °C in Ta in silica),
   microprobe composition, single-crystal cell, atomic positions and distances, powder
   pattern, magnetic susceptibility (2.67 μB per Ce, antiferromagnetic order at 6.0 K) and
   resistance (minimum near 17 K).
2. A. Imre, A. Mewis, "Synthese und Kristallstrukturen von Seltenerdmetall-Antimoniden des
   Palladiums", *Z. Naturforsch. B* (2006). https://doi.org/10.1515/znb-2006-0104.
   **Abstract read**: single-crystal cells of Pr, Nd and Gd₃Pd₆Sb₅; preparation from the
   elements at 600 °C and annealing at 900–1100 °C.
3. I. Schellenberg, R.-D. Hoffmann, S. Seidel et al., "Magnetic properties of RE₃Pd₆Sb₅
   (RE = Pr, Nd, Gd) and a group–subgroup scheme for Ce₃Pd₆Sb₅ and Yb₅Cu₁₁Sn₈",
   *Z. Naturforsch. B* (2011). https://doi.org/10.1515/znb-2011-1002. **Abstract read**:
   arc melting and annealing in silica ampoules; powder cells of Sm and Tb₃Pd₆Sb₅;
   Curie–Weiss paramagnetism of trivalent Pr, Nd, Gd and low-temperature ordering.
4. O. Zhak, T. Zdorov, V. Levytskyy et al., "Ternary antimonides Ln₂Pd₉Sb₃ (Ln = La, Ce,
   Nd, Pr, and Sm): crystal, electronic structure, and magnetic properties", *J. Alloys
   Compd.* (2019). https://doi.org/10.1016/j.jallcom.2019.152428. **Abstract read**: the
   Ce₂Pd₉Sb₃-type neighbours and their cells.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection and quoted structure),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol, for the Pr and Nd members),
  `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2` (machine-learned elastic tensor and
  harmonic phonons). The group's DFPT calculations hold no entry for this compound.
- **Tools.** The group's reaction-graph tools (hull, routes, contact, margin at temperature,
  kinetic floor), tuga-sp property models, pymatgen, POV-Ray. The phase triangle uses the PBE
  table; routes, contacts and the margin at temperature use the hull built on the
  Materials-Project-settings table. The PBE reaction energies in section 6 were computed by
  hand from stored formation energies.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
