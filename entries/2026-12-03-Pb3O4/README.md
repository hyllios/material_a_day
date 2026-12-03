# Pb₃O₄ (minium, red lead) — a mixed-valence lead oxide whose PBE cell is 8 % too large

*A Material a Day · entry 41 · 3 December 2026 · status: **known** (pigment since antiquity; structure solved in the 1940s)*

> **In one paragraph.** Pb₃O₄ is red lead, or minium: an orange-red oxide that contains
> lead in two oxidation states, Pb(II)₂Pb(IV)O₄. Chains of edge-sharing Pb(IV)O₆
> octahedra run along c and are tied together by Pb(II) atoms with three short bonds
> and one long one to oxygen, all on one side. It is made by heating PbO in air, and
> above 808 K in air it gives the oxygen back and turns into PbO [6]. It was a common
> pigment and rust-proofing paint; today it goes mainly into batteries and glass [7].
> Below 170 K, and at room temperature above 0.1–0.3 GPa, the tetragonal cell distorts
> to an orthorhombic one [4, 5]. The calculation puts it on the hull of the Pb–O
> system, but gets the details visibly wrong: the PBE cell is 8.8 % too large in volume
> against the 5 K neutron cell (PBEsol: 2.3 %), the PBE gap is 1.1 eV against a
> measured 2.05 eV, the computed bulk modulus (36–46 GPa) is about twice the 21 GPa
> measured for the compressed orthorhombic phase, and PBE puts Pb₃O₄ 51 meV/atom below
> PbO + PbO₂ where measured and assessed values give 5–21 meV/atom. Most of that energy
> error is in PbO₂. The thermochemical tables have their own problem: with the
> tabulated enthalpy of Pb₃O₄ they predict that it loses oxygen in air near 660 K,
> about 150 K below the measured 808 K. Lead compounds are toxic.

Computed numbers come from the Alexandria database. Measured numbers carry a reference.

## 1. Identity

| | computed (PBE) | measured |
|---|---|---|
| Formula | Pb₃O₄ = Pb(II)₂[Pb(IV)O₄], lead(II,IV) oxide | |
| Alexandria id | `agm003272264` (PBE table) | |
| Space group | P4₂/mbc (no. 135), Z = 4 | P4₂/mbc at room temperature [1, 2, 5]; Pbam below 170 K [4] |
| Cell | a = 9.024, c = 6.778 Å | a = 8.811, c = 6.563 Å (293 K) [1]; a = 9.131, b = 8.463, c = 6.568 Å (5 K) [4] |
| Volume per formula unit | 138.0 Å³ | 127.4 Å³ (293 K) [1]; 126.9 Å³ (5 K) [4] |
| Density | 8.25 g cm⁻³ | 8.94 g cm⁻³ (from the measured 293 K cell) |
| Structure type | minium (its own prototype, `A3B4_tP28_135_dh_gh`) | |
| Names | minium, red lead, lead tetroxide; also a mineral of oxidised lead ore bodies [5] | |
| Formation energy | −1.038 eV/atom (PBE) | −1.064 eV/atom (ΔH_f, JANAF) [10] |

Wikipedia: [Lead(II,IV) oxide](https://en.wikipedia.org/wiki/Lead(II,IV)_oxide) ·
[Minium (pigment)](https://en.wikipedia.org/wiki/Minium_(pigment))

The CIF is [`Pb3O4.cif`](Pb3O4.cif); all numbers are in [`structure.json`](structure.json).

### How far off the structure is

| | PBE | PBEsol | measured, 293 K [1] | PBE − measured | PBEsol − measured |
|---|---|---|---|---|---|
| a (Å) | 9.024 | 8.819 | 8.811 | +2.4 % | +0.1 % |
| c (Å) | 6.778 | 6.674 | 6.563 | +3.3 % | +1.7 % |
| V (Å³) | 552.0 | 519.0 | 509.5 | **+8.3 %** | +1.9 % |

| | PBE | PBEsol | measured, 5 K, Pbam [4] | PBE − measured | PBEsol − measured |
|---|---|---|---|---|---|
| a, b (Å) | 9.024 | 8.819 | 9.131, 8.463 (mean 8.797) | +2.6 % on the mean | +0.3 % on the mean |
| c (Å) | 6.778 | 6.674 | 6.568 | +3.2 % | +1.6 % |
| V (Å³) | 552.0 | 519.0 | 507.5 | **+8.8 %** | +2.3 % |

The calculation is at 0 K, so the 5 K cell is the fairer reference; the volume changes
by only 0.4 % between 293 and 5 K [4], and the comparison barely moves. The expansion
is anisotropic, larger along the octahedral chains (c) than across them, and much larger
than the 1 % per axis PBE gave for andalusite (entry 30). The PBEsol cell
(`energy_runs_ps`, `agm003236819`) is within 2.3 %. The other cells on record agree
with [1]: a = 8.806, c = 6.564 Å [2] and a = 8.86, c = 6.66 Å in an older refinement in
P4̄b2 [3].

**Where the volume goes.** Against the 240 K neutron structure of [4], the PBE bonds are
1–3 % long: Pb(IV)–O 2.183 and 2.249 Å against 2.14 and 2.18–2.21 Å, Pb(II)–O 2.251,
2.369 and 2.81 Å against 2.20–2.23, 2.29–2.36 and 2.72–2.78 Å. The Pb(II)–Pb(II)
contacts across the empty channels, where the lone pairs sit, are 3.995 Å in PBE
against 3.77–3.84 Å, 4–6 % long. A good part of the volume error is in the channels,
not in the bonds.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Pb-O computed phase diagram (PBE table)">
</picture>

The PBE hull of the Pb–O system has three oxides: PbO (litharge), Pb₃O₄ and PbO₂.
Pb₃O₄ sits between the other two and has tie lines to both.

| phase (PBE table) | space group | height above the hull (meV/atom) | note |
|---|---|---|---|
| PbO, litharge | P4/nmm | 0 | `agm002176764` |
| **Pb₃O₄** | P4₂/mbc | 0 | 51.4 below 2 PbO + PbO₂; 31.5 below PbO + Pb₂O₃ |
| PbO₂, plattnerite (rutile type) | P4₂/mnm | 0 | `agm003272243`; PBE gap 0.07 eV |
| PbO₂, scrutinyite (α-PbO₂ type) | Pbcn | 5.8 | `agm003211308` |
| Pb₂O₃ | P2₁/c | 8.2 | `agm003227099`; on the PBEsol and SCAN hulls |
| PbO, massicot type | Pbcm | 44.1 | `agm002176763` |
| Pb₃O₄, Sr₂PbO₄ type | Pbam | 34.5 | `agm003215373`, the high-pressure phase III (section 3) |

- **Which competitor counts.** The database gives the depth against the stable
  phases, PbO + PbO₂ (51.4 meV/atom). Pb₂O₃ is only 8.2 meV/atom above the hull and
  sits 28 meV/atom below PbO + PbO₂ itself. If it is allowed as a competitor, the depth
  of Pb₃O₄ drops to 31.5 meV/atom (PbO + Pb₂O₃). In PBEsol and SCAN Pb₂O₃ is on the
  hull and is the competitor.
- **Missing phases.** The intermediate oxides Pb₁₂O₁₇ and Pb₁₂O₁₉, which form when PbO₂
  decomposes [6], are not in the database.
- The Materials-Project-settings table (`pbe_mp`) gives the same picture: Pb₃O₄ on the
  hull, 50.0 meV/atom below PbO + PbO₂.

## 3. Structure

![structure](structure.png)

*Left, down c: the Pb(IV)O₆ octahedra (shaded) seen end-on, each chain linked to its
neighbours by Pb(II) atoms with three short bonds. Right, down a: the octahedra share
edges and form straight chains along c. Pb grey-blue, O red; Pb(II) and Pb(IV) have the
same colour, and only Pb(IV) is drawn as a polyhedron.*

| site | Wyckoff | x, y, z (PBE) | coordination (PBE, Å) |
|---|---|---|---|
| Pb(IV) | 4d | ½, 0, ¼ | 6 O: 2 × 2.183, 4 × 2.249 (octahedron) |
| Pb(II) | 8h | 0.8333, 0.1457, 0 | 3 + 1 O: 2 × 2.251, 2.369, and 2.810 (one-sided pyramid) |
| O1 | 8g | 0.8290, 0.6710, ¼ | 1 Pb(IV) + 2 Pb(II) |
| O2 | 8h | 0.3657, 0.0939, 0 | 2 Pb(IV) + 1 Pb(II) |

- **Two kinds of lead.** Pb(IV) is octahedral. Pb(II) has three short bonds and a
  fourth long one (2.7–2.8 Å) to oxygen, all on one side, a one-sided pyramid; its
  lone pair points the other way, into the channels [4, 5]. The formula can be read as
  Pb(II)₂[Pb(IV)O₄], a lead(II) orthoplumbate.
- **Chains.** The PbO₆ octahedra share opposite edges and form straight chains along
  c, as in an expanded rutile-type PbO₂ [5]. Every oxygen is three-coordinated by the
  short bonds.
- **The open channels** visible down c (left panel) are lined by the Pb(II) atoms and
  hold their lone pairs. The structure is open: a hard-sphere packing fraction of 44 %
  at ambient conditions [5].
- **Low temperature.** The neutron study of [4] (powder, 240 to 5 K) finds the cell
  tetragonal above 200 K, apart from a small residual a − b of 0.009 Å at room
  temperature that broadens the hkl lines with h ≠ k, and clearly orthorhombic (Pbam)
  below 170 K. At 5 K, a − b is 0.67 Å. The Pb–O bonds do not change through the
  transition. [4] explains it by Pb(II)–Pb(II) contacts of about 3.8 Å across the
  channels: on cooling these stop shortening, and the square cross-section of the
  channels becomes a rectangle. The specific heat shows no peak at the transition; a
  pyroelectric current between 225 and 170 K and a change in Raman intensities at
  225 K, reported by others, are left unexplained [4]. (The introduction of [5] places
  the transition at 270 K and lists further transitions at 195 and 225 K, citing [4];
  [4] itself gives 170 K.) The COD deposit of [4] holds the 240 K cell.
- **The low-temperature form in the computation.** It is not in the database. We
  relaxed the 5 K structure of [4] and the PBE tetragonal cell with TugaFF, a
  machine-learned potential trained on PBE. The orthorhombic structure stays
  orthorhombic (a = 9.401, b = 8.717, c = 6.762 Å; a/b = 1.078 against 1.079 measured)
  and ends 0.2 meV/atom above the tetragonal one, far below the 9 meV/atom error of the
  potential. Both are minima of that energy surface and their order cannot be told.
- **Pressure.** At room temperature the same orthorhombic distortion appears between
  0.11 and 0.3 GPa (phase II), and a second transition between 5.54 and 6.6 GPa gives
  phase III, with c halved, which derives from the Sr₂PbO₄ type [5]. In phase III,
  Pb(II) is 6 + 1 coordinated, and [5] reads that as the lone pair losing its
  stereochemical activity. Phase III is in the database (`agm003215373`, Pbam,
  14 atoms): 34.5 meV/atom above the tetragonal phase in PBE, 16.2 in PBEsol and 24.7
  in SCAN (at the PBEsol geometry).

| per formula unit, zero pressure | PBE | measured, from equations of state [5] | PBE − measured |
|---|---|---|---|
| V, phase I (PBE) or II (measured) | 138.0 Å³ | 127.8 Å³ (V₀ = 511(1) Å³, Z = 4) | +8.0 % |
| V, phase III | 125.0 Å³ | 111 Å³ (V₀ = 222(2) Å³, Z = 2) | +12.6 % |
| volume change I or II → III | −9.4 % | −13.1 % | |

The measured V₀ of phase III is an extrapolation from 6.6–41 GPa with K′ fixed at 4,
so the 12.6 % carries that uncertainty. A linear estimate from the PBE zero-pressure
energies and volumes puts the PBE transition at about 3 GPa, against 5.54–6.6 GPa
measured [5]. With the larger measured volume change the same estimate would give an
even lower pressure; the estimate ignores compression and is crude. Measured cell of
phase III at 13.3 GPa: a = 9.381, b = 6.461, c = 3.317 Å [5].

- **The family.** The same prototype and space group hold Pb₂SnO₄ (on the PBE hull)
  and the antimonites and arsenites MSb₂O₄ and MAs₂O₄ (M = Mg, Zn, Mn, Fe, Co, Ni, Cu).
  For Pb₂SnO₄ and MgSb₂O₄ the coordination was checked: an octahedral M(IV) or M(II)
  on 4d and a three-coordinate lone-pair cation on 8h, as in Pb₃O₄. In Pb₂SnO₄,
  Sn(IV) takes the place of Pb(IV).

## 4. Computed properties

### Electronic

| property | value | comment |
|---|---|---|
| Band gap, PBE | 1.12 eV indirect, 1.18 direct | |
| Band gap, PBEsol / SCAN (PBEsol cell) | 1.15 / 1.36 eV | |
| Band gap, machine-learned PBE / MBJ estimate | 1.22 / 1.44 eV | screening estimates from the structure |
| **Measured** | **2.05 eV** (diffuse reflectance, commercial powder) [7]; 2.1–2.2 eV quoted in [8]; 2.1(1) eV quoted in [5] from reflectance and photovoltaic measurements | |

PBE underestimates the gap by 0.9 eV, SCAN by 0.7 eV; the machine-learned MBJ estimate
is still 0.6 eV short. No MBJ calculation is in the database. An ab initio calculation
of 1997 also gave 1.1 eV and attributed the top of the valence band to
Pb(II) 6s and the bottom of the conduction band to Pb(IV) 6s states [8]. The measured
gap is what gives red lead its colour: it absorbs below about 605 nm [7].

### Dielectric response (PBE, DFPT)

| ε∞ principal values | ε∞ average | n = √ε∞ |
|---|---|---|
| 5.66, 5.66, 5.79 | 5.70 | 2.39 |

Born effective charges (trace/3, averaged over both sites): Pb +3.18 (principal values
1.83 to 4.86), O −2.38. The structure is centrosymmetric, so there is no piezoelectric
response. With a PBE gap half the measured one, ε∞ is likely overestimated. ε∞ is not
the static dielectric constant, and no measured value was retrieved.

### Charge transport (PBE, rigid bands)

Electron density-of-states mass 1.16 mₑ, hole mass 3.9 mₑ. The branch-point energy lies
only 0.18 eV above the valence-band maximum, which usually goes with materials that are
easier to dope p-type than n-type. Minium is measured to be a p-type semiconductor [7].
At 10²⁰ holes cm⁻³ and 300 K the computed Seebeck coefficient is +271 µV/K; this is a
rigid-band number for a powder whose resistivity is about 10⁸ Ω cm [9], not a
thermoelectric claim. The full table is in [`properties.json`](properties.json).

### Mechanical

| | bulk modulus | shear modulus | Young's modulus |
|---|---|---|---|
| machine-learned (tuga-sp) | 46 GPa | 26 GPa | 47 GPa |
| MLIP elastic tensor (EquFlashV2, PBE structure) | 38 GPa (Reuss 36) | 11 GPa | 30 GPa |
| **measured**, phase II (orthorhombic, above 0.11–0.3 GPa) [5] | **20.8(4) GPa** | | |
| measured, phase III (above 6.6 GPa) [5] | 98(3) GPa (91(3) in the abstract) | | |

- The two estimates disagree by a factor of two in the shear modulus. The elastic
  tensor explains why: C₁₁ = 40.0, C₁₂ = 37.6, C₁₃ = 24.2, C₃₃ = 98.1 GPa. The shear
  (C₁₁ − C₁₂)/2 is only 1.2 GPa. This is the strain that makes a ≠ b, the
  distortion of the tetragonal-to-orthorhombic transitions at 170 K and at 0.1–0.3 GPa
  [4, 5]. The MLIP therefore finds the tetragonal cell close to that instability, which
  agrees with experiment. This reading is ours, not from a reference.
- **No modulus of the ambient phase was measured**: phase I lasts only to 0.11 GPa.
  The measured value nearest to it is that of phase II, a Vinet fit from 0.28 to
  5.54 GPa with K′ fixed at 4, whose V₀ = 511(1) Å³ is within 0.3 % of the ambient
  cell [5]. Against it, the computed moduli (Reuss 36, VRH 38, tuga-sp 46 GPa) are
  1.7–2.2 times too stiff, although a cell that is 8 % too large would usually come out
  too soft. A likely reason, ours and not from [5]: phase II compresses by opening the
  orthorhombic shear (up to about 3 GPa, a grows by about 0.4 Å/GPa and b shrinks by
  about as much [5]), a freedom that the tetragonal elastic tensor does not have. The only
  value [5] gives for phase I itself is a calculated 67(16) GPa from 1982.
- The c axis, along the octahedral chains, is the stiff one: the computed linear
  compressibility across the chains is 2.5 times that along them. [5] finds the same
  from the anisotropic strain broadening at 0.06 GPa (a much more compressible than c).
  In phase II, c even lengthens slightly with pressure (+0.03 Å/GPa) [5].
- The two moduli for phase III in [5] disagree (98(3) GPa in its table, 91(3) GPa in
  its abstract). The table value is quoted here because it comes with V₀ and the
  quality of the fit; phase II is consistent between the two (20.8(4) and 21(2) GPa).

### Lattice dynamics and heat capacity

The group's DFPT calculations do not include Pb₃O₄ (phonons not computed with DFT). The
machine-learned harmonic phonons in Alexandria (EquFlashV2, PBE structure) find no
imaginary mode at the commensurate wave vectors of a 1 × 1 × 2 supercell (lowest
23.8 cm⁻¹), but the interpolated mesh dips to −39 cm⁻¹ over 1.6 % of the zone. It is a
small imaginary pocket of the same kind as the soft shear above. The top of the
spectrum is at 526 cm⁻¹.

| at 298–300 K (J mol⁻¹ K⁻¹) | MLIP harmonic (PBE structure) | measured |
|---|---|---|
| entropy S | 219.3 | 211.3 (NBS), 212.0 (JANAF) [10] |
| heat capacity C_p (C_v computed) | 149.4 | 146.9 (NBS), 154.9 (JANAF) [10] |

The entropy is 3.5 % too high, as expected for a lattice that is too large and too
soft.

### Not computed

Phonons by DFPT, the static dielectric constant, optical spectra, defect energies, the
orthorhombic low-temperature structure in DFT (only with the machine-learned potential,
section 3).

## 5. Is it stable?

| calculation | Pb₃O₄ against its competitors (meV/atom) |
|---|---|
| PBE table (`energy_runs_pbe`) | on the hull; **51.4 below** 2 PbO + PbO₂; 31.5 below PbO + Pb₂O₃ |
| PBE, Materials-Project settings (`energy_runs_pbe_mp`) | on the hull; **50.0 below** 2 PbO + PbO₂; 31.8 below PbO + Pb₂O₃ |
| PBEsol (`energy_runs_ps`) | on the hull; 37.4 below 2 PbO + PbO₂; 15.8 below PbO + Pb₂O₃ |
| SCAN at the PBEsol geometry (`energy_runs_scan`) | on the hull; 38.8 below 2 PbO + PbO₂; 18.4 below PbO + Pb₂O₃ |
| the same at 300 / 773 / 1000 K (phonons, `pbe_mp`) | 53.8 / 61.3 / 65.2 below PbO + PbO₂; phonon scatter for the class 4–11 |

All tables agree that Pb₃O₄ is stable. Against the error of its class the margin means
little: formation energies of heavy p-block compounds (Pb, Bi, Ag) scatter by
116 meV/atom against calorimetry on the `pbe_mp` hull, around a bias of +332 meV/atom.
For PbO the PBE table without that table's oxide correction is within 10–20 meV/atom
of experiment, so most of that bias is the correction. Pb₃O₄ has measured enthalpies, so
the margin can be tested directly:

| meV/atom | ΔH (2 PbO + PbO₂ → Pb₃O₄) |
|---|---|
| measured, JANAF values [10] | −8.0 |
| measured, NBS values [10] | −4.5 (ΔG at 298 K: −8.9) |
| assessed (Risold et al., optimised to phase equilibria) [6] | −20.8 |
| PBE / `pbe_mp` | −51.4 / −50.0 |
| PBEsol / SCAN | −37.4 / −38.8 |

Every functional binds Pb₃O₄ too strongly against PbO + PbO₂, PBE by 30 to 47 meV/atom.
The compound-by-compound comparison on the PBE table shows where the error lies
(computed minus measured ΔH_f, positive = too weakly bound):

| | PBE | SCAN | measured ΔH_f [10] |
|---|---|---|---|
| PbO | +10 to +20 | −10 to −21 | −217.3 to −219.4 kJ/mol |
| PbO₂ | **+134 to +144** | +84 to +94 | −274.5 to −277.4 kJ/mol |
| Pb₃O₄ | +25 to +26 | 0 | −718.4 to −718.8 kJ/mol |

- **PbO₂ carries most of the error.** PBE leaves it 134–144 meV/atom too weakly bound, and PBE
  makes it almost a metal (gap 0.07 eV). A too-weak PbO₂ pushes every phase between
  PbO and PbO₂ down relative to the end members. The `pbe_mp` table hides this under
  its oxide correction, which overbinds all three oxides by 330–380 meV/atom.
- **The measurement has its own problem.** The only calorimetric enthalpy of Pb₃O₄,
  −718.7 ± 6.3 kJ/mol, was measured on a sample with about 10 % PbO and corrected for
  it [6]. Plattnerite (PbO₂) samples always contain some hydrogen [6]. With the
  tabulated values, Pb₃O₄ would decompose to PbO at 690 K in 1 bar O₂, which Risold et
  al. call definitively too low; their assessment, fitted to phase equilibria, makes
  Pb₃O₄ 15 kJ/mol more stable (−733.9 kJ/mol) [6]. On that number the reaction
  enthalpy is −20.8 meV/atom, still 17–31 meV/atom less deep than any functional here.
- **What this means for the entry.** "On the hull" is right, and confirmed by
  experiment. The depth is not: the computed 31–51 meV/atom is 10–47 meV/atom larger
  than any measured or assessed value.

## 6. How to make it

### How it is actually made

- **Oxidation of PbO in air.** PbO takes up oxygen and turns into Pb₃O₄ below
  808 ± 2 K. Risold et al. bracketed this temperature from both sides by annealing
  PbO and Pb₃O₄ pellets in air on alumina for up to 636 ks; Pb₃O₄ formed from PbO up
  to 806.8 K and decomposed to PbO above 809.4 K [6]. A thesis gives 450–500 °C for
  the preparation in air, from a textbook [9]. The high-pressure study made its sample
  by the recipe of Brauer's handbook of preparative chemistry, which [5] cites without
  details.
- **Annealing a commercial powder.** For the neutron study a commercial powder was kept
  for a month at 540 °C (813 K) in air; this sharpened the broadened hkl lines with
  h ≠ k, most of the change coming in the first ten days [4]. The breadth of these
  lines depends on the temperature at which the oxide was made [4]. 813 K is 4–6 K
  above the decomposition bracket of [6], yet the powder was used as minium; [4] does
  not report a check for PbO. Either the loss of oxygen just above the limit is slow,
  or the two temperature scales differ by a few kelvin.
- **Calcination of lead nitrate**, 753 K for 30 h in a limited flow of oxygen, gives
  minium with about 5 % litharge [7].
- **From PbO₂.** PbO₂ loses oxygen on heating and passes through Pb₁₂O₁₉ to Pb₃O₄;
  sputtered PbO₂ films turned into Pb₃O₄ after 5 h at 270 °C in air [9].

### What the hull proposes

| route | charge | ΔE (meV/atom, `pbe_mp`) | comment |
|---|---|---|---|
| A. Oxides | 2 PbO + PbO₂ | −50.0 | R6 rank 1 |
| B. Metal and dioxide | Pb + 2 PbO₂ | −333.9 | |

- **Route A is the oxidation route in disguise.** In air, PbO alone reaches the same
  product with oxygen from the gas; PbO₂ is a low-volume reagent (EU tier 3) and itself
  turns into Pb₃O₄ near 508 K on the measured scale.
- **Firing window, both ends.** The bottom is the Tammann temperature of PbO, 581 K
  (308 °C); laboratories would fire such a charge at about 1024 ± 223 K. The top is
  808 K in air, where Pb₃O₄ gives back its oxygen [6]. The practical window,
  580–808 K in air, holds every recipe above. A higher oxygen pressure raises the top
  [6]. T_typical lies above the top of the window: fired at a habitual temperature,
  this charge gives PbO.
- **The tables put the top too low.** On the measured thermochemistry in the
  reaction tools (NASA CEA data), Pb₃O₄ in air is 7.6 meV/atom below PbO at 600 K,
  1.3 below at 650 K and 4.9 above at 700 K. The crossover is near 660 K, about 150 K
  below the measured 808 K, the discrepancy that [6] describes. The measured value has
  been put on file for the group's tools.
- **The computed oxygen window** at 773 K (every phase at temperature, margin at least
  25 meV/atom) runs from 8 × 10⁻¹⁵ to 6 × 10⁻³ bar O₂, which leaves out air. The real
  compound is made in air at that temperature. At the oxygen-rich end the DFT errors of
  the lead oxides and of O₂ do not cancel, and the computed window cannot be trusted
  there.
- **Metathesis**, tested on three charges:

| charge | computed outcome | ΔE (meV/atom) |
|---|---|---|
| 2 PbCl₂ + Na₄PbO₄ | Pb₃O₄ + 4 NaCl | −206.6 |
| 2 PbF₂ + K₄PbO₄ | Pb₃O₄ + 4 KF | −217.1 |
| 2 PbCl₂ + Ca₂PbO₄ | CaPbO₃ + CaCl₂ + Pb₂OCl₂; no Pb₃O₄ | −7.5 |

  The alkali orthoplumbates give Pb₃O₄ on paper, with a salt that the calculation finds
  inert towards the product. Calcium fails because calcium plumbate and lead
  oxychloride win. The working charges need Pb(IV) orthoplumbates, which are not common
  reagents, to make a compound that forms from PbO and air. This route was not
  searched for in the literature.

### What it tolerates (`pbe_mp`, 0 K)

- **Inert:** Au, Ag; ZrO₂, MgO, Y₂O₃, BeO; H₂O; NaCl, KCl, NaF, KF, Na₂SO₄, K₂SO₄,
  Na₂CO₃, K₂CO₃, NaNO₃, KNO₃.
- **Reacts:** Pt (−39 meV/atom, to a lead platinum oxide and PbO); SiO₂ (−9.9) and
  TiO₂ (−9.4), to lead silicate and titanate; Al₂O₃ only marginally (−0.9, well inside
  the error); every base metal, carbon, SiC, BN and hydrogen, which reduce it. CO₂ gives
  PbCO₃ + PbO₂ at 0 K (−96), a number that carries the +154 meV/atom carbonate error.
- **Container:** alumina, as in [6], or gold. Not platinum.

### Powder pattern

Strongest computed lines, Cu Kα, with the positions calculated from the measured cell
[1] beside them (the PBE cell is 2–3 % long, so measured lines sit 0.3–1.5° higher):

| hkl | 110 | 211 | 220 | 112 | 310 | 202 | 213 | 402 | 332 |
|---|---|---|---|---|---|---|---|---|---|
| 2θ, PBE (°) | 13.88 | 25.69 | 27.96 | 29.85 | 31.35 | 33.06 | 46.04 | 48.47 | 50.67 |
| 2θ, measured cell (°) | 14.20 | 26.36 | 28.63 | 30.77 | 32.10 | 34.04 | 47.50 | 49.82 | 52.07 |
| I (PBE) | 13 | 100 | 15 | 37 | 49 | 32 | 22 | 24 | 32 |

- **Litharge (tetragonal PbO) lines:** the oxidation is incomplete; the usual impurity
  of commercial and home-made minium [7].
- **Massicot (orthorhombic PbO) lines:** fired above 808 K, or in too little oxygen.
- **PbO₂ or Pb₁₂O₁₉ lines:** the PbO₂ route was stopped too early or too cold.

### Hazards

Pb₃O₄ is a lead compound: toxic by ingestion and inhalation of dust, cumulative, and a
reproductive toxicant (general knowledge). Its toxicity is the reason for its decline as
a pigment and paint [7]. It gives off oxygen when heated above 808 K in air [6] and is an
oxidiser towards organic matter (general knowledge). Every reagent above contains lead.

## 7. What it is good for

- **Pigment.** Minium was one of the earliest pigments made artificially and was
  widely used on wall and panel paintings and in medieval manuscripts [7]. It
  discolours: as a p-type semiconductor with a 2 eV gap it is photoactive, and under
  light, in the presence of bicarbonate, it turns into PbO and hydrocerussite; PbS and
  PbO₂ darken it, carbonates and sulfate whiten it [7].
- **Anticorrosive paint on iron and steel,** now declining because of the toxicity [7].
- **Batteries and glass.** Its main present uses are as an electrode material in
  batteries and as an additive in glass manufacture [7]. [5], citing Ullmann's
  encyclopedia, names the lead oxide pastes of tubular lead-acid batteries and adds
  ballistic modifiers for propellants, ceramic glazes for porcelain, lubricants for the
  hot pressing of metals, radiation-shielding foam coatings for clinical X-ray work and
  rubber adhesives for road joints.
- **A marker of oxidation in ore bodies.** Natural minium forms under strongly
  oxidising conditions in lead ore bodies, often as a reddish coating, and indicates
  the degree of oxidation [5].
- **Thin films** of Pb₃O₄ made by annealing PbO₂ have been tested as light absorbers in
  photovoltaic junctions, with high resistivity and a high work function as the
  obstacles [9].

## 8. How this could be wrong

- **The depth below the competitors is overestimated** by every functional in the
  database, and the size of the error depends on which measured enthalpy is right.
  JANAF and NBS rest on one calorimetric measurement on an impure sample [6].
- **The database's depth ignores Pb₂O₃.** Against PbO + Pb₂O₃ it is 31.5 meV/atom in
  PBE, not 51.4. The ambient-pressure intermediates Pb₁₂O₁₇ and Pb₁₂O₁₉ are not in the
  database at all.
- **The computed structure is the room-temperature one.** Experiment says the 0 K
  ground state is orthorhombic (Pbam), with a − b = 0.67 Å at 5 K [4]. Its DFT energy
  is not in the database. With the machine-learned potential the two forms are within
  0.2 meV/atom of each other, far inside its error, and the soft MLIP shear points the
  same way.
- **The volume error is large** (8.8 % in PBE against the 5 K cell), so every PBE
  number that depends on the volume, the moduli and the dielectric constant among
  them, inherits it.
- **The modulus comparison is indirect.** The ambient phase has no measured bulk
  modulus; the computed one is compared with that of phase II, which has nearly the
  same volume but can relax by an orthorhombic shear [5].
- **The high-pressure comparison is crude.** The 3 GPa estimate uses zero-pressure
  energies and volumes and the wrong starting phase (I instead of II), and the
  measured V₀ of phase III is an extrapolation [5].

## 9. Literature

**Searched (OpenAlex, Crossref), 29 November 2026:** "Pb3O4 minium thermal decomposition
temperature PbO oxygen pressure dissociation" (2 hits); "red lead Pb3O4 preparation
oxidation of PbO in air" (10); "Gavarri Weigel minium Pb3O4 crystal structure low
temperature transition" (6); "Dinnebier bulk modulus high-pressure crystal structures of
minium Pb3O4" (3) and the same on Crossref (10); "red lead Pb3O4 lead-acid battery
positive plate paste formation" (5); "red lead primer corrosion protection steel
mechanism" (5, none on red lead); "minium pigment medieval manuscripts red lead
identification Raman" (5).

**Result:** a well-known compound with a large literature. An assessment of the Pb–O
system with its own decomposition experiment [6], a study of the pigment's
semiconductor behaviour [7], the neutron study of the low-temperature transition [4]
and the high-pressure study [5] were read in full or nearly so; the older
crystallographic papers [1–3] were read through their COD deposits only.

1. J. R. Gavarri, D. Weigel, "Oxydes de plomb. I. Structure cristalline du minium
   Pb₃O₄, à température ambiante (293 K)", *J. Solid State Chem.* 13, 252 (1975).
   doi:10.1016/0022-4596(75)90127-9. *Cell from the COD record only*,
   https://www.crystallography.net/cod/9012124.html.
2. A. Byström, "Lead oxide", *Ark. Kemi Mineral. Geol.* 25 (1947). *Cell from the COD
   record only*, https://www.crystallography.net/cod/1537983.html.
3. S. T. Gross, "The crystal structure of Pb₃O₄", *J. Am. Chem. Soc.* 65, 1107 (1943).
   doi:10.1021/ja01246a029. *COD record only*,
   https://www.crystallography.net/cod/9012287.html.
4. J. R. Gavarri, D. Weigel, A. W. Hewat, "Oxydes de plomb. IV. Évolution structurale
   de l'oxyde Pb₃O₄ entre 240 et 5 K et mécanisme de la transition", *J. Solid State
   Chem.* 23, 327 (1978). doi:10.1016/0022-4596(78)90081-6. *Full text read*: the
   sample and its anneal, the atomic positions and cells at 240, 200, 180, 140 and 5 K,
   the interatomic distances, the mechanism of the transition at 170 K. COD deposit
   (the 240 K cell): https://www.crystallography.net/cod/9013442.html.
5. R. E. Dinnebier, S. Carlson, M. Hanfland, M. Jansen, "Bulk moduli and high-pressure
   crystal structures of minium, Pb₃O₄, determined by X-ray powder diffraction",
   *Am. Mineral.* 88, 996 (2003). doi:10.2138/am-2003-0707. *Full text read*: the two
   transitions, the equations of state of phases II and III, the structure of phase
   III, the bond lengths of phase I, the uses and occurrence listed in the
   introduction.
6. D. Risold, J.-I. Nagata, R. O. Suzuki, "Thermodynamic description of the Pb-O
   system", *J. Phase Equilib.* 19, 213 (1998). doi:10.1361/105497198770342238.
   *Pages 1–12 of 21 read in full* (open copy, Hokkaido University repository):
   Table 1, the Pb₃O₄ section, the decomposition experiment at 808 ± 2 K, the
   tetragonal–orthorhombic transition at 170 K as reported by others, the
   intermediate oxides.
7. E. Ayalew, K. Janssens, K. De Wael, "Unraveling the reactivity of minium toward
   bicarbonate and the role of lead oxides therein", *Anal. Chem.* 88, 1564 (2016).
   doi:10.1021/acs.analchem.5b02503. *Author version read* (University of Antwerp
   repository): introduction, synthesis, band gaps, uses.
8. H. J. Terpstra, R. A. de Groot, C. Haas, "The electronic structure of the mixed
   valence compound Pb₃O₄", *J. Phys. Chem. Solids* 58, 561 (1997).
   doi:10.1016/s0022-3697(96)00165-5. *Abstract read.*
9. L. M. Droessler, "Lead oxides for photovoltaics", DPhil thesis, University of Oxford
   (2014). doi:10.5287/ora-o5noxzrrm. *Read in part* (the sections on Pb₃O₄: structure,
   preparation, gap, resistivity, PbO₂ films annealed to Pb₃O₄).
10. NIST-JANAF tables, NBS tables (1982) and the Kingsbury compilation of formation
    enthalpies, as compiled in the group's reaction tools: ΔH_f, ΔG_f, S, C_p of
    Pb₃O₄, PbO and PbO₂. *Compiled values only; the tables were not opened.*

## 10. Provenance

- **Data:** Alexandria database, tables `energy_runs_pbe` (structure, properties,
  hull), `energy_runs_pbe_mp` (reaction energies, competing phases), `energy_runs_ps`
  (PBEsol cells and energies) and `energy_runs_scan` (SCAN energies at the PBEsol
  geometry); dielectric and transport tables; the EquFlashV2 machine-learned phonon and
  elastic tables on the PBE structure. Measured thermochemistry from the JANAF, NBS and
  CEA compilations in the group's reaction tools.
- **Tools:** the reaction-route code of this group (hull, routes, contact, windows,
  phonon free energies), pymatgen, POV-Ray; machine-learned moduli and gaps from graph
  neural networks; the TugaFF machine-learned potential (trained on PBE) for the
  relaxation of the measured 5 K structure.
- **Authorship:** drafted by Claude (Anthropic) from those tools; reviewed by
  Miguel Marques. Corrections are welcome as issues on this repository.
