# GdPtSn — a hexagonal gadolinium platinum stannide with a quenchable orthorhombic form

*A Material a Day · entry 44 · 8 December 2026 · status: **known***

> **In one paragraph.** GdPtSn is a known intermetallic. The heavy rare-earth platinum
> stannides RPtSn (R = Gd–Lu) were reported in 1973 in the hexagonal Fe₂P structure, in its
> ordered ZrNiAl form, and in 2007 GdPtSn was shown to have a second form: arc-melted and
> rapidly quenched, it crystallises in the orthorhombic TiNiSi type, and five days at 800 °C
> turn it back into the hexagonal one. The calculations reproduce this order. The hexagonal
> form is the computed ground state, 172–257 meV/atom below everything it could split into,
> and the orthorhombic form lies 16–26 meV/atom above it in all four functionals. Against the
> measured cells, PBE is 4.2 % too large in volume for the hexagonal form and 4.6 % for the
> orthorhombic one; PBEsol is 0.9 % and 0.3 % too small. The way to make it is the way it is
> made: arc-melt the three elements and anneal.
> The main caveat is that a polymorph gap of 25 meV/atom is no larger than the errors PBE
> makes elsewhere in this family: for LaPtSn and NdPtSn it prefers the hexagonal form by about
> the same margin, while experiment finds the orthorhombic one at ambient pressure.
> Hexagonal GdPtSn orders antiferromagnetically at 30 K, with an effective moment of
> 7.99 μB per Gd [8]; the calculation is ferromagnetic, so its magnetic state is not the
> measured one, although its 7 μB of 4f spin per gadolinium matches the Gd³⁺ ion.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured |
|---|---|---|
| Formula | GdSnPt (stored), GdPtSn (as written in the literature) | GdPtSn |
| Alexandria id | `agm002189281` | |
| Space group | P6̄2m (no. 189), Z = 3 | P6̄2m, ZrNiAl type [1, 2, 3] |
| Cell | a = 7.561 Å, c = 4.075 Å | a = 7.457(2) Å, c = 4.022(1) Å [1]; 7.462(5), 4.034(3) Å [3]; 7.462, 4.034 Å [8] |
| Magnetic order | ferromagnetic (only configuration computed) | antiferromagnetic, T_N = 30 K [8] |
| Volume per formula unit | 67.26 Å³ | 64.56 Å³ [1] |
| Density | 11.63 g cm⁻³ | 12.11 g cm⁻³ (from the cell of [1]) |
| Structure type | ZrNiAl (ordered Fe₂P) | ZrNiAl [1, 2] |
| Formation energy | −1.077 eV/atom | |
| Other form | TiNiSi type, Pnma (`agm002189282`): a = 7.296, b = 4.620, c = 8.050 Å | HT-GdPtSn, Pnma: a = 7.211(6), b = 4.556(4), c = 7.896(8) Å [1] |

**Calibration.** Both forms have measured cells: the hexagonal one from powder data in 1973
[3] and again in 2007 [1], the orthorhombic one from a single crystal [1].

| hexagonal (ZrNiAl type) | a (Å) | c (Å) | V per formula unit (Å³) | ΔV |
|---|---|---|---|---|
| measured, Guinier powder [1] | 7.457 | 4.022 | 64.56 | |
| measured, Debye–Scherrer powder [3] | 7.462 | 4.034 | 64.86 | |
| PBE (`energy_runs_pbe`) | 7.561 (+1.4 %) | 4.075 (+1.3 %) | 67.26 | **+4.2 %** |
| PBE, MP settings (`energy_runs_pbe_mp`) | 7.551 (+1.3 %) | 4.071 (+1.2 %) | 66.98 | +3.8 % |
| PBEsol (`energy_runs_ps`) | 7.440 (−0.2 %) | 4.005 (−0.4 %) | 63.98 | **−0.9 %** |

| orthorhombic (TiNiSi type, quenched) | a (Å) | b (Å) | c (Å) | V per formula unit (Å³) | ΔV |
|---|---|---|---|---|---|
| measured, single crystal [1] | 7.211 | 4.556 | 7.896 | 64.85 | |
| PBE (`energy_runs_pbe`) | 7.296 (+1.2 %) | 4.620 (+1.4 %) | 8.050 (+2.0 %) | 67.84 | **+4.6 %** |
| PBEsol (`energy_runs_ps`) | 7.164 (−0.7 %) | 4.540 (−0.4 %) | 7.948 (+0.7 %) | 64.63 | **−0.3 %** |

Deviations are against the 2007 values [1]; against the 1973 cell [3] PBE is +3.7 % in volume
and PBEsol −1.3 %, and the two measurements differ from each other by 0.5 %. The 1985
Mössbauer paper lists the same a and c as 1973 to the last digit; it says its cells were
either taken from earlier reports or measured, and does not say which applies here [8], so
it is not counted as a third measurement. PBE is
1.2–2.0 % long on every axis of both forms, more than the 0.5–1 % usual for 5d
intermetallics, and PBEsol is within 0.7 %. The f-free analogue behaves the same way, so the
excess is not a 4f effect: for hexagonal YPtSn PBE gives a = 7.527, c = 4.031 Å against
7.426 and 3.981 Å measured [1] (+1.4 % and +1.3 %), and PBEsol 7.415 and 3.972 Å (−0.2 %
both). The neighbouring GdPt₂Sn agrees as well: PBE gives a = 4.586, c = 9.184 Å against 4.532
and 9.065 Å measured [5] (+1.2 % and +1.3 %). The measured volumes also give the order of
the two forms: the orthorhombic form is 0.4 % larger per formula unit than the hexagonal one
[1], against 0.9 % in PBE and 1.0 % in PBEsol. The CIF is [`GdSnPt.cif`](GdSnPt.cif); all numbers are in
[`structure.json`](structure.json).

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Gd–Pt–Sn phase diagram (PBE table)">
</picture>

*Computed Gd–Pt–Sn triangle (PBE table). The two unlabelled points on the Gd–Pt edge are
Gd₃Pt₅ (between GdPt and GdPt₂) and GdPt₃ (between GdPt₂ and GdPt₅).*

| neighbour on the PBE hull (shares a tie line with GdPtSn) | formation energy (meV/atom) |
|---|---|
| GdPt | −1223 |
| Gd₃Pt₅ | −1144 |
| GdPt₂ | −1096 |
| **GdPtSn** | **−1077** |
| GdPt₂Sn | −970 |
| GdSn | −744 |
| GdSn₂ | −607 |
| Gd₃Sn₇ | −561 |
| PtSn | −572 |
| Pt₂Sn₃ | −500 |
| GdSn₃ | −486 |
| PtSn₂ | −449 |
| PtSn₄ | −277 |

- **GdPtSn is the hub of the triangle.** Twelve of the twenty other phases on the hull share
  a tie line with it. Only two ternaries are on the hull at all, GdPtSn and GdPt₂Sn.
- **The phases it would split into** if it were removed are GdSn₂ + GdPt + GdPt₂Sn (in equal
  amounts), and it lies 172 meV/atom below them (section 5).
- **Nothing in the triangle is in doubt as a compound.** GdPt₂Sn is itself a measured phase
  (ZrPt₂Al type, [5]).

## 3. Structure

![structure](structure.png)

*Left: 2 × 2 cells seen along c. Right: the same block, oblique. Gd gold, Sn cyan, Pt
violet; only Pt–Sn contacts up to 3.0 Å are drawn, so the [PtSn] network and the Gd in its
channels stand out.*

**Sites** (PBE cell):

| site | Wyckoff | x, y, z | nearest neighbours |
|---|---|---|---|
| Gd | 3f | 0.593, 0, 0 | 4 Pt at 3.067 + 1 Pt at 3.081 Å, 2 Sn at 3.253 + 4 Sn at 3.382 Å (CN 11) |
| Sn | 3g | 0, 0.743, ½ | 2 Pt at 2.816 + 2 Pt at 2.853 Å; 6 Gd at 3.25–3.38 Å |
| Pt1 | 1a | 0, 0, 0 | 6 Sn at 2.816 Å (trigonal prism), capped by 3 Gd at 3.081 Å |
| Pt2 | 2d | ⅓, ⅔, ½ | 6 Gd at 3.067 Å (trigonal prism), capped by 3 Sn at 2.853 Å |

**How it is built.** Every platinum atom sits in a trigonal prism capped on its three side
faces: Pt1 in a prism of six tin capped by gadolinium, Pt2 in a prism of six gadolinium
capped by tin. The Pt–Sn bonds (2.82–2.85 Å) connect into a three-dimensional [PtSn]
network, seen in the top view as a pattern of distorted hexagons, and the gadolinium atoms
fill the channels of that network along c. Each tin has four platinum neighbours. This is the
site assignment found from powder intensities in 1973 (Pt on the one- and two-fold sites, Sn
alone on a three-fold one), worked out on HoPtSn, whose free parameters, 0.605 for Ho and
0.265 for Sn (± 0.005, in a setting shifted by c/2), are close to the PBE values for GdPtSn,
0.593 and 0.257 [3]. No refined positions of hexagonal GdPtSn itself were found. The same
description, a [PtSn] network with rare-earth atoms in hexagonal channels, is given for the
quenched orthorhombic form, with Pt–Sn distances of 2.67–2.84 Å in HT-YPtSn [1].

**Orthorhombic positions.** The single-crystal refinement of HT-GdPtSn [1] (all three sites
4c and fully occupied) gives Gd (0.0102, ¼, 0.6975), Pt (0.2863, ¼, 0.4098), Sn (0.1798, ¼,
0.0841). The PBE structure, in the same setting, has Gd (0.0121, ¼, 0.6960), Pt (0.2828, ¼,
0.4097), Sn (0.1775, ¼, 0.0832): no coordinate is off by more than 0.0035, about 0.03 Å.
PBEsol is equally close.

**Two forms.** The TiNiSi form is built from the same capped trigonal prisms, packed
differently; the change between them is reconstructive [1]. Per formula unit the hexagonal
form is the denser of the two by 0.9 % (PBE: 67.26 against 67.84 Å³) and 1.0 % (PBEsol:
63.98 against 64.63 Å³). That fits the high-pressure work on the lighter members: CePtSn,
orthorhombic at ambient pressure, becomes hexagonal ZrNiAl type at 9.2 GPa and 1325 K [4],
and the same has been reported for LaPtSn, PrPtSn, SmPtSn and NdPtSn (as cited in [1, 2]).
The 2007 paper reads the two series together: the shrinking rare earth acts as an internal
pressure, so the large-R members turn hexagonal only under external pressure, while the
hexagonal members with the largest cells (Y, Gd, Tb) can be caught in the orthorhombic form
by quenching from high temperature [1].

**Family.** In the PBE table the ZrNiAl type is on the hull, or within 5 meV/atom of it,
for Y and for every lanthanide except Eu (13 meV/atom), and for most of them it lies below
the TiNiSi type. The measured split is different (section 8): La–Eu
orthorhombic, Gd–Lu hexagonal [2].

| RPtSn | PBE: E(TiNiSi) − E(ZrNiAl), meV/atom | measured at ambient pressure [2] |
|---|---|---|
| LaPtSn | +23.4 | TiNiSi |
| CePtSn | −3.0 | TiNiSi |
| PrPtSn | +6.6 | TiNiSi |
| NdPtSn | +21.8 | TiNiSi |
| SmPtSn | −3.6 | TiNiSi |
| **GdPtSn** | **+24.8** | **ZrNiAl** (TiNiSi when quenched [1]) |
| TbPtSn | +13.4 | ZrNiAl |
| DyPtSn | +1.5 | ZrNiAl |
| HoPtSn | +5.1 | ZrNiAl |
| ErPtSn | +0.8 | ZrNiAl |
| TmPtSn | −4.9 | ZrNiAl |
| LuPtSn | +52.5 | ZrNiAl |
| YPtSn | +23.8 | ZrNiAl (TiNiSi when quenched [1]) |

Positive means PBE prefers the hexagonal form. For the open-4f members (Ce–Tm except Gd) the
PBE numbers carry the usual 4f errors and should not be read closely. The f-free and
half-filled ones (La, Gd, Lu, Y) are the clean test; three of the four are right, and LaPtSn
is wrong by 23 meV/atom.

## 4. Computed properties

GdPtSn is a metal. The PBE calculation is spin-polarised with ferromagnetically aligned
gadolinium moments: 21.35 μB per cell, 7.1 μB per formula unit, of which 6.8 μB sit on the
Gd site (the 4f⁷ shell plus a little 5d). Because Gd's 4f shell is open, quantities that
depend on the states near the Fermi level are also given for **YPtSn** (`agm002192795`,
same structure, PBE a = 7.527, c = 4.031 Å), the f-free analogue.

| property | GdPtSn | YPtSn (f-free analogue) | source |
|---|---|---|---|
| PBE gap | 0 (metal) | 0 (metal) | PBE table; SCAN also 0 |
| DOS at E_F (as stored, states/eV per 9-atom cell) | 2.73 (0.91 per formula unit) | 2.22 (0.74) | PBE table |
| Magnetic moment | 21.35 μB/cell (ferromagnetic in the calculation) | 0 | PBE table |
| measured: order, T_N, μ_eff per Gd | antiferromagnetic, 30 K, 7.99 μB | | [8] |
| measured: ¹⁵⁵Gd hyperfine field at 4.2 K | 19.7(7) T | | [8] |
| Bulk modulus B | 105 GPa | | tuga-sp (machine-learned) |
| Shear modulus G | 47 GPa | | tuga-sp |
| Young's modulus E | 130 GPa | | tuga-sp |
| B, G, E (Voigt–Reuss–Hill) | 103, 47, 123 GPa; Poisson's ratio 0.30 | 107, 49, 127 GPa | EquFlashV2 elastic tensor |
| C₁₁, C₁₂, C₁₃, C₃₃, C₄₄ | 168, 66, 82, 138, 51 GPa | 176, 67, 86, 132, 54 GPa | same (relaxed-ion) |
| Highest phonon frequency | 170 cm⁻¹ | 186 cm⁻¹ | EquFlashV2 harmonic phonons |
| Debye temperature (θ_D from the second moment) | 198 K | 223 K | same |
| Dynamically stable | yes | yes | same |
| λ, ω_log, Tc (screening) | 0.50, 109 K, 1.7 K | | tuga-sp |

- **Elastic response.** The tensor is mildly anisotropic: stiffer in the basal plane
  (C₁₁ = 168 GPa) than along c (C₃₃ = 138 GPa). The two machine-learned estimates agree
  with each other to within 6 %. Replacing Gd by Y changes nothing beyond a few per cent.
  No measured elastic constants were found.
- **Superconductivity.** The machine-learned model gives Tc ≈ 1.7 K, but it knows nothing
  about the 4f moments of gadolinium, which order antiferromagnetically at 30 K (below) and
  would break Cooper pairs. The number is a screening estimate and should not be read as a
  prediction for GdPtSn. No DFPT phonon or electron–phonon calculation exists for GdPtSn or
  YPtSn in the group's data.
- **Magnetism, computed against measured.** The calculation puts the Gd moments parallel
  and does not test any antiparallel arrangement, so it says nothing about whether GdPtSn
  orders ferro- or antiferromagnetically, nor at what temperature. The measurement does: on
  an arc-melted, vacuum-annealed, single-phase powder, the susceptibility follows a
  Curie–Weiss law at high temperature with μ_eff = 7.99 μB per Gd, and GdPtSn orders
  antiferromagnetically at T_N = 30 K [8]. The paramagnetic Curie temperature is not given
  for it. The effective moment is 0.6 % above the free-ion value of Gd³⁺, 7.94 μB, and the
  computed 6.8 μB on the Gd site (7.1 μB per formula unit) is the 7 μB of a 4f⁷ shell, so
  the size of the moment is right; its arrangement is not, since the calculation is
  ferromagnetic. ¹⁵⁵Gd Mössbauer spectra at 4.2 K, in the ordered state, give a hyperfine
  field of 19.7(7) T, a quadrupole splitting of −1.62(5) mm s⁻¹ and an isomer shift of
  0.47 mm s⁻¹ (0.39 mm s⁻¹ from the authors' Miedema-type model) [8]. The fit would not
  close with the field along or perpendicular to the main axis of the electric-field
  gradient and needed an angle of 47° between them [8], so the moments are tilted away from
  that axis; the paper does not determine the magnetic structure. No hyperfine field was
  computed here. At 30 K GdPtSn orders at more than twice the temperature of its hexagonal
  neighbours: TbPtSn at 12 K (as cited in [1]), HoPtSn
  at 9.2 K (8.6 K in the review's table), DyPtSn at 7.3 K and ErPtSn at 3.2–3.5 K [2]. The
  13.8 K that [2] gives for TbPtSn belongs to its quenched orthorhombic form, which orders
  at the higher temperature of the two (as cited in [1]). The 1973 ¹¹⁹Sn Mössbauer spectra
  cover HoPtSn and the RRhSn compounds, not GdPtSn [3]. A related compound,
  GdPt₂In, orders ferromagnetically at 27.7 K with 8.06 μB per Gd in the paramagnetic state
  [5]. Natural gadolinium absorbs neutrons strongly, so the magnetic structures of Gd
  intermetallics are usually worked out by ¹⁵⁵Gd Mössbauer spectroscopy instead [6].
- **Not computed:** dielectric response and transport tables (a metal, so the Seebeck table
  of the analogue is not quoted); DFPT phonons and electron–phonon coupling (phonons not
  computed); any antiferromagnetic configuration; the band structure with Gd 4f treated
  beyond plain PBE.

## 5. Is it stable?

| quantity | value |
|---|---|
| Depth below competitors, PBE table (`energy_runs_pbe`) | **172 meV/atom** (against ⅓ GdSn₂ + ⅓ GdPt + ⅓ GdPt₂Sn) |
| Distance to the hull, Materials-Project-settings table | on the hull, **174 meV/atom** below the same three phases |
| SCAN table | on the hull, 257 meV/atom below its competitors |
| Margin at temperature (Materials-Project-settings hull) | −168, −151, −139, −127 meV/atom at 300, 1000, 1300, 1600 K; phonon scatter for 4f compounds 18–26 meV/atom |
| Class error of the formation energy | intermetallics are not in the calorimetric survey; the largest scatter of any class in it is 116 meV/atom |
| Orthorhombic form above the hexagonal one | 24.8 (PBE), 22.0 (MP settings), 25.8 (PBEsol), 16.5 meV/atom (SCAN) |

**As a compound, GdPtSn is stable beyond reasonable doubt.** All three tables put it on the
hull, the three disagree by less than they would need to (the spread between PBE and MP
settings is 2 meV/atom), and the margin is larger than the worst scatter of any class in the
calorimetric survey. Heating to 1600 K reduces the margin by a quarter. The 4f question does
not arise as it does for Ce, Pr, Sm, Eu or Yb: the 4f pseudopotential correction that
moves PrB₂ and YbB₂ by tens of meV/atom leaves gadolinium compounds untouched, and the
three tables agree here.

**Which form it takes is a smaller question.** The four functionals agree that the
hexagonal form is lower, by 16–26 meV/atom, which is the right sign: the hexagonal form is
what annealing at 800 °C gives [1]. The size is at the 25 meV/atom tolerance this project
uses for comparing computed energies, and the family table of section 3 shows PBE making
errors of that size in the same structure pair.

**Why a high-temperature form?** Harmonic phonons from the EquFlashV2 potential give the
orthorhombic form a slightly lower vibrational free energy:

| T (K) | 0 | 300 | 1000 | 1500 | 2000 |
|---|---|---|---|---|---|
| F_vib(TiNiSi) − F_vib(ZrNiAl), meV/atom | +0.1 | −1.7 | −5.9 | −8.8 | −11.8 |
| G(TiNiSi) − G(ZrNiAl), with the PBE energies | +24.9 | +23.1 | +18.9 | +16.0 | +13.0 |
| the same with the SCAN energies | +16.6 | +14.8 | +10.6 | +7.7 | +4.7 |

The trend is right, the size is not: harmonic vibrations recover only a quarter to two
thirds of the 0 K gap by 2000 K, and the form never crosses before gadolinium itself melts
(1585 K). Something the calculation leaves out (anharmonicity, the 0 K gap being too large)
has to make up the rest, or the orthorhombic form is not a stable high-temperature phase at
all but a metastable one that crystallises first from the melt and survives the quench.
Pt/Sn antisite disorder does not seem to be the answer for the quenched crystal: its
refinement found every site fully occupied by one element [1]. The paper calls the form a
high-temperature modification but measures no transition temperature for GdPtSn. The only
temperature in it is for YPtSn, whose quenched orthorhombic form, heated in situ, turns
hexagonal at 850 °C [1]. If the orthorhombic form is stable anywhere, then, it is above
about 1120 K for YPtSn; that is consistent with the calculation, which has no crossing below
2000 K, but does not test it. The quench has to be fast: full-size buttons cooled by
switching off the arc came out almost entirely hexagonal for Y and Gd, and only re-melted
pieces of about 100 mg gave the orthorhombic form [1].

## 6. How to make it

**In practice.** In 1973 [3] the elements (rare-earth metal, platinum sponge, 99.99 % tin)
were arc-melted under argon on a water-cooled copper hearth and homogenised at 900 °C in
evacuated Vycor capsules; the product is brittle and was crushed for powder diffraction. In
2007 [1] gadolinium (better than 99.9 %) was first arc-melted into small buttons, then
melted with cold-pressed platinum powder and tin granules in the 1:1:1 ratio under about
800 mbar of purified argon, turned and remelted three times. Large buttons were almost
entirely hexagonal; pieces of about 100 mg re-melted and quenched by switching off the arc
were orthorhombic, and five days at 800 °C turned them completely hexagonal. The container
of the anneal is not stated. EDX found the ideal composition and no impurity elements. The
quenched samples are light grey and stable in air for months [1]. The 1985 magnetic study
used the same recipe in short: arc melting of 99.9 % pure elements, then an anneal in
vacuum, with X-ray diffraction showing a single phase; the annealing temperature and time
are not given [8].

**What the hull proposes** (Materials-Project-settings hull; meV per atom of the whole
mixture; 263 byproduct-free routes in all):

| route | ΔE | comment |
|---|---|---|
| ½ GdSn + ½ GdPt₂Sn | −177 | R6 rank 1 |
| ½ GdSn₂ + ½ GdPt₂ | −229 | |
| GdPt + Sn | −262 | liquid tin above 505 K |
| GdSn + Pt | −563 | |
| Gd + PtSn | −701 | |
| Gd + Pt + Sn | −1074 | **what is done** |

As for other intermetallics in this series, R6 ranks a route from prepared binaries first,
and practice uses the elements, which are the most exothermic choice. The selectivity
argument behind R6 is about solid-state reactions; arc melting mixes everything as a
liquid and the anneal only orders it, so the disagreement in ranking costs nothing. All
routes, including the published one, leave nothing to separate.

- **Window, low end.** The Tammann temperatures are 253 K (Sn), 793 K (Gd) and 1021 K
  (Pt); charges of these melting points are typically fired at 1213 ± 223 K. The
  published anneals, 800 °C (1073 K) [1] and 900 °C (1173 K) [3], are in that range. Tin is liquid from 505 K and can carry
  the reaction in a powder route well below platinum's Tammann temperature.
- **Window, high end.** Gadolinium melts at 1585 K and platinum at 2041 K; arc melting
  passes through the melt anyway. The margin against the competing phases is still
  −139 meV/atom at 1300 K.
- **Composition window** (0 K): gadolinium can vary over a 1.50 eV range of its chemical
  potential and platinum over 1.21 eV before a neighbour appears. Excess tin costs only
  7 meV/atom (GdSnPt + 5 Sn → GdSn₃ + PtSn₄), within the tolerance, so a tin-rich melt is a
  plausible flux.
- **Container and atmosphere.** Inert at 0 K towards Cu, Mo, W, Fe, Ag, MgO, CaO, Y₂O₃,
  BN, AlN, SiC and graphite. It reacts with SiO₂ (−133 meV/atom), ZrO₂ (−93) and Al₂O₃
  (−37), weakly with Ta (−11) and Nb (−31), and strongly with Pt (−186, towards GdPt₂Sn), so
  an anneal sealed in silica wants a liner of Mo or W foil, and a platinum crucible is out.
  The 1973 samples were annealed in evacuated silica-glass capsules [3], with no liner
  mentioned and no reaction reported; the computed reaction is thermodynamics, and how far
  it goes at a solid contact is not known. The in-situ heating of YPtSn did end in PtSn and
  Y₂O₃, which the authors put down to a reaction with the capillary [1].
  It is attacked by oxygen (−1692 meV/atom, to Gd₂O₃ + PtSn), nitrogen (−355, to GdN),
  CO₂ (−586), hydrogen (−125, to GdH₃) and water (−218). Argon or vacuum, hot and cold.
- **Metathesis, tested.** GdCl₃ + 3 Na + PtSn → GdPtSn + 3 NaCl, −426 meV/atom;
  GdF₃ + 3 Li + PtSn → GdPtSn + 3 LiF, −393; ½ Gd₂O₃ + 1½ Ca + PtSn → GdPtSn + 1½ CaO,
  −382. All three end in the target and a salt or oxide that coexists with it (NaCl, LiF and
  CaO are inert in the contact table). These are reductions as much as metatheses: an
  alkali or alkaline-earth metal does the work. The catch is the work-up. Washing the salt
  out with water is computed to attack GdPtSn (−218 meV/atom), and how fast that happens is
  not known. For a bulk sample, arc melting is simpler. We found no report of a salt route.
- **Reservoir routes** were not run: closed routes exist.
- **Reading the powder pattern** (Cu Kα, PBE cell, so every line sits about 0.4° too low;
  hkil indices): 32.3° (21̄1̄1, 79), 35.2° (202̄1, 100), 36.3° (31̄2̄0, 33), 41.4°
  (303̄0, 46), 42.7° (31̄2̄1, 39), 44.5° (0002, 28). Extra lines of the orthorhombic form
  mean the anneal was too short or the sample was quenched from too high a temperature.
  GdPt or GdPt₂Sn mean a Pt-rich or Sn-poor charge; GdSn₂ or GdSn₃ and PtSn₄ mean tin in
  excess; Gd₂O₃ means oxygen got in.
- **Hazards.** Gadolinium, platinum and tin are of low toxicity as metals. Fine
  gadolinium powder oxidises readily and can burn. Platinum is expensive. Nothing here is
  radioactive.

## 7. What it is good for

We found no application of GdPtSn in what we read. What has been done with it is
measurement: its antiferromagnetic order at 30 K and its ¹⁵⁵Gd hyperfine parameters, as one
of a set of ternary gadolinium compounds used to test a model of the Gd isomer shift [8].
It belongs to the RPtSn series, which
is studied for its low-temperature magnetism (antiferromagnetic order, metamagnetic
transitions and modulated magnetic structures in the Ce, Tb, Dy and Ho members [2]) and for
the pressure- and temperature-driven change between its two structure types [1, 4].
As the f-free-like end member of the hexagonal series (half-filled 4f shell, no orbital
moment), GdPtSn is the natural reference for separating exchange from crystal-field
effects in its neighbours. That is a use as a reference compound, not a demonstrated one.

## 8. How this could be wrong

1. **The polymorph gap is at the method's resolution.** PBE prefers the hexagonal form of
   GdPtSn by 25 meV/atom and gets the right answer. For LaPtSn (no 4f electrons) it prefers
   the hexagonal form by 23 meV/atom and gets the wrong one, and NdPtSn and PrPtSn go the
   same wrong way. The agreement for GdPtSn should not be read as a test passed.
2. **The PBE cell is 4–5 % too large in volume** for both forms and for YPtSn; every
   computed density, modulus and phonon frequency here inherits that. PBEsol is within 1 %.
3. **Magnetism.** The calculation is ferromagnetic only, and GdPtSn is measured to order
   antiferromagnetically at 30 K [8]. An ordering temperature of 30 K corresponds to an
   exchange energy of a few meV per gadolinium, about 1 meV/atom, too small to change any
   conclusion about stability, but the computed density of states and the magnetic
   moment of the cell belong to a ferromagnet that GdPtSn is not. The moment per Gd agrees
   with the measured effective moment.
4. **The high-temperature form is not explained.** Harmonic phonons give the right sign and
   too little size; anharmonicity and the magnetic entropy of the two forms (which should
   largely cancel) are not included, and no transition temperature of GdPtSn has been
   measured to test any of it.
5. **The atomic positions of the hexagonal form are untested.** The cell is checked; the
   positions are checked for the orthorhombic form, and for the hexagonal one only against a
   1973 powder fit on HoPtSn.
6. **The machine-learned numbers are screening estimates.** The moduli come from two
   models trained on PBE and agree with each other, but nothing was measured to compare them
   with; the Tc estimate ignores the gadolinium moments.
7. **No DFPT phonons** exist for this compound in the group's data; the phonon numbers are
   from a machine-learned potential.

## 9. Literature

**Queries** (OpenAlex unless stated): "GdPtSn" (7 hits: [1], its ChemInform abstract, a
Materials Project data record [7], and four on other compounds); "RPtSn ZrNiAl-type rare
earth platinum stannides crystal structure magnetic properties" (0); "GdPtSn antiferromagnet
magnetization specific heat" (0); "gadolinium platinum stannide" (10, none on GdPtSn; [4]
and [6] among them); "equiatomic RPtSn compounds magnetic ordering" (1, [2]); "Gd-Pt-Sn
ternary system phase equilibria" (10, none on this system); "ternary stannides RPtSn rare
earth platinum tin ZrNiAl TiNiSi lattice parameters" (OpenAlex and Crossref, 10, none
relevant); "GdPtSn 119Sn Mössbauer" (0); "Dwight Harper Kimball 1973 Journal of the Less
Common Metals Fe2P-type equiatomic" (Crossref, 8, found [3]); "De Vries Thiel Buschow 1985
Journal of the Less-Common Metals 155Gd Mössbauer ternary gadolinium compounds" (OpenAlex
and Crossref, 7, found [8]); "magnetic properties GdPtSn
hexagonal rare earth platinum stannide susceptibility" (Crossref, 10, none relevant);
"\"GdPtSn\"" (Crossref and arXiv, 2, both [1]); "GdPtSn magnetocaloric" (1, not relevant);
"ZrNiAl-type stannides REPtSn rare earth gadolinium terbium Néel temperature" (0); "platinum
tin gadolinium intermetallic compound" (OpenAlex and arXiv, 16, [5] and [6] among them).
Wikipedia: no page for GdPtSn or its systematic names.

**Result.** Known: reported in the hexagonal Fe₂P/ZrNiAl type in 1973 [3], with its cell
listed again in 1985 [8] and measured again in 2007 [1], and in a quenchable orthorhombic
form in 2007 [1]. Its magnetic order (antiferromagnetic, T_N = 30 K), effective moment and
¹⁵⁵Gd hyperfine parameters were measured in 1985 [8]. No application was found in what we
read.

1. J. F. Riecken, G. Heymann, H. Huppertz et al., "The high-temperature phases HT-YPtSn,
   HT-GdPtSn, and HT-TbPtSn", *Z. Anorg. Allg. Chem.* (2007).
   https://doi.org/10.1002/zaac.200700010. **Full text read**: cells of both forms of YPtSn,
   GdPtSn and TbPtSn, single-crystal positions of the orthorhombic forms, synthesis and
   quench, five days at 800 °C, in-situ heating of YPtSn.
2. S. Gupta, K. G. Suresh, "Review on magnetic and related properties of RTX compounds",
   *J. Alloys Compd.* (2014). https://doi.org/10.1016/j.jallcom.2014.08.079.
   **Full text read** (arXiv:1408.3238 preprint), for the RPtSn passages: structure types
   across the series, ordering temperatures of the Ce, Tb, Dy, Ho, Er members, the
   high-pressure modifications.
3. A. E. Dwight, W. C. Harper, C. W. Kimball, "HoPtSn and other intermetallic compounds
   with the Fe₂P-type structure", *J. Less-Common Met.* 30, 1 (1973).
   https://doi.org/10.1016/0022-5088(73)90002-7. **Full text read**: cells of 32 Fe₂P-type compounds
   including GdPtSn, preparation, site assignment and positions for HoPtSn, ¹¹⁹Sn Mössbauer
   spectra (not of GdPtSn).
4. J. F. Riecken, G. Heymann, T. Soltner et al., "The high-pressure modification of
   CePtSn – synthesis, structure, and magnetic properties", *Z. Naturforsch. B* 60, 821
   (2005). https://doi.org/10.1515/znb-2005-0802. **Abstract read**: TiNiSi type at
   ambient pressure, ZrNiAl type after 9.2 GPa and 1325 K, both cells.
5. B. Heying, U. Ch. Rodewald, W. Hermes et al., "Structure and magnetic properties of
   GdPt₂In and GdPt₂Sn", *Z. Naturforsch. B* (2009).
   https://doi.org/10.1515/znb-2009-0205. **Abstract read**: cells of both compounds,
   ferromagnetic order of GdPt₂In at 27.7 K.
6. R. Pöttgen, K. Łątka, "¹⁵⁵Gd Mössbauer spectroscopy on intermetallics – an overview",
   *Z. Anorg. Allg. Chem.* (2010). https://doi.org/10.1002/zaac.201000171.
   **Abstract read.**
7. Materials Project, "Materials data on GdSnPt" (2020). https://doi.org/10.17188/1653242.
   **Abstract read**: an independent computed record of the same P6̄2m structure, with
   Gd–Pt 3.06/3.10 Å and Pt–Sn 2.81/2.86 Å. Computed, not measured.
8. J. W. C. de Vries, R. C. Thiel, K. H. J. Buschow, "¹⁵⁵Gd Mössbauer effect and magnetic
   properties of some ternary gadolinium intermetallic compounds", *J. Less-Common Met.*
   111, 313 (1985). https://doi.org/10.1016/0022-5088(85)90203-6. **Full text read**:
   preparation, cell, Curie–Weiss moment and Néel temperature of GdPtSn, ¹⁵⁵Gd Mössbauer
   hyperfine parameters at 4.2 K.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection and quoted structure),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`,
  `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2` (machine-learned elastic tensors
  and harmonic phonons). The group's DFPT calculations hold no entry for this compound.
- **Tools.** The group's reaction-graph tools (hull, routes, firing window, contact,
  margin at temperature), tuga-sp property models, pymatgen, POV-Ray. The phase-diagram
  table uses the PBE table; routes, the composition window and the margin at temperature
  use the hull built on the Materials-Project-settings table.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
