# NaCaBi — a sodium calcium bismuthide reported once from a powder pattern, in a structure the calculations do not reproduce

*A Material a Day · entry 39 · 1 December 2026 · status: **known** (one powder-diffraction report, in a 2004 thesis; the structure is not settled)*

> **In one paragraph.** NaCaBi is an equiatomic Zintl compound, Na⁺Ca²⁺Bi³⁻, made of
> isolated bismuthide anions with the two cations in the gaps between them. In the
> Alexandria database it takes the orthorhombic TiNiSi structure and sits on the convex
> hull in all three tables (PBE, PBE with Materials Project settings, SCAN), 19 to
> 35 meV/atom below its competitors Na₃Bi plus calcium-rich calcium bismuthides. It has
> appeared in three computational papers on band topology. The only experimental report
> we found is a 2004 Siegen doctoral thesis [7]. It made NaCaBi from the elements at
> 870 K and indexed a powder pattern of poor crystallinity on a tetragonal cell,
> a = 5.430 Å and c = 7.670 Å, which it assigned to the anti-PbFCl type of KCaBi, with
> calcium in the tetrahedra and sodium in the square pyramids. No computed NaCaBi
> structure comes close to that cell. Its volume, 113.1 Å³ per formula unit, is 17 %
> larger than the PBE ground state, although PBE usually gives cells that are too large,
> not too small. The KCaBi arrangement, relaxed with a machine-learned potential, has
> about the right cell but lies 84 meV/atom above the orthorhombic form. Either the
> thesis indexed a phase that is not NaCaBi, or the calculations miss something large.
> For the potassium, rubidium and caesium members, the database predicts the measured
> structure type, with cells 0.8–1.8 % too long. Two hexagonal polymorphs also lie only
> 4 meV/atom above the orthorhombic form, and the computed margin against the
> competitors shrinks on heating and, within its error, changes sign near 700 K. The
> experiment that would settle it is a sample annealed well below that temperature,
> measured under inert gas and analysed for its composition. The PBE gap is 0.27 eV and
> the MBJ gap 1.05 eV; the compound is very sensitive to air.

Everything below is computed unless a reference is given. Read
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | |
|---|---|
| Formula | NaCaBi (Na⁺ Ca²⁺ Bi³⁻) |
| Alexandria id | `agm002165700` (`energy_runs_pbe`) |
| Space group | Pnma (no. 62), Z = 4 |
| Cell (PBE) | a = 8.099 Å, b = 4.801 Å, c = 9.693 Å |
| Volume, density | 94.22 Å³ per formula unit, 4.79 g cm⁻³ |
| Structure type | TiNiSi (Ca on Ti, Na on Ni, Bi on Si); prototype label `ABC_oP12_62_c_c_c` |
| Formation energy | −0.668 eV/atom (PBE) |
| Mineral name | none |

PBE cells usually run 0.5–2 % long. For the measured relatives KCaBi, RbCaBi and CsCaBi
the database cells are 0.8–1.5 % (a) and 1.5–1.8 % (c) longer than the 200 K
single-crystal cells [6] (section 3). The one measured NaCaBi cell [7] belongs to a
different, tetragonal structure and is compared with the computed forms in section 3.
The CIF is
[`NaCaBi.cif`](NaCaBi.cif); all structural numbers are in [`structure.json`](structure.json).
There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Na-Ca-Bi ternary phase diagram computed from the PBE table">
</picture>

The Na–Ca–Bi triangle from `energy_runs_pbe`, with the computed tie lines at 0 K. Twelve
phases are on the hull; NaCaBi is the star.

| phase | formation energy (meV/atom) | on the hull | tie line to NaCaBi |
|---|---|---|---|
| Na₃Bi | −379 | yes | yes |
| NaBi | −309 | yes | |
| Ca₂Bi | −763 | yes | |
| Ca₅Bi₃ | −847 | yes | yes |
| Ca₁₆Bi₁₁ | −870 | yes | yes |
| Ca₁₁Bi₁₀ | −810 | yes | yes |
| CaBi₂ | −540 | yes | |
| Na₂CaBi₃ | −465 | yes | |
| **NaCaBi** | **−668** | yes | |

- **Neighbours.** NaCaBi has tie lines to Na metal, Na₃Bi, Ca₅Bi₃, Ca₁₆Bi₁₁ and
  Ca₁₁Bi₁₀. Its competing assemblage in the Materials-Project-settings table is
  1 Na₃Bi + ¹⁄₂₁ Ca₅Bi₃ + ¹⁄₂₁ Ca₁₆Bi₁₁ per formula unit. These are the impurities to expect.
- **The other ternary.** Na₂CaBi₃ (Cmmm, metallic in PBE) is also on the PBE hull, and
  Na₅CaBi₆ is 0.7 meV/atom above it. We did not look for either in the literature.
- **The binaries are computed too.** We did not compare the Ca–Bi phases one by one
  with the measured Ca–Bi phase diagram.

## 3. Structure

![The NaCaBi cell, 2 × 2 × 2, viewed along c (left) and along b (right). Only the Na–Bi contacts are shown; Ca appears as isolated spheres.](structure.png)

*Left: viewed along c. Right: viewed along the short b axis. Only the Na–Bi contacts
(below 3.35 Å) are shown, so the picture shows the Na–Bi framework with calcium in its
channels. Na amber, Ca green, Bi violet.*

| site | Wyckoff | x, y, z | coordination |
|---|---|---|---|
| Na | 4c | 0.134, ¼, 0.556 | 4 Bi at 3.15, 3.18 (×2), 3.29 Å: a flattened tetrahedron |
| Ca | 4c | 0.045, ¼, 0.176 | 5 Bi at 3.35 (×2), 3.36, 3.52 (×2) Å: a square pyramid |
| Bi | 4c | 0.238, ¼, 0.870 | 4 Na + 5 Ca: a tricapped trigonal prism |

(Coordinates in the setting of the CIF.)

- **A Zintl salt.** The shortest Bi–Bi distance is 4.67 Å, far beyond a bond, so every
  bismuth is an isolated Bi³⁻ anion. The electron count closes as Na⁺Ca²⁺Bi³⁻ and the
  compound should be a semiconductor. The Born charges in section 4 agree.
- **TiNiSi or anti-cotunnite.** With all three atoms on 4c sites in Pnma, the same site
  set can be read two ways. As TiNiSi (Ca on Ti, Na on Ni, Bi on Si), the NaBi₄
  tetrahedra link into a three-dimensional four-connected net of puckered six-rings,
  with calcium in the channels along b (right-hand picture). As anti-cotunnite
  (anti-PbCl₂), bismuth is the nine-coordinated anion and Na and Ca fill the two
  different cation holes. The first reading is the usual one for intermetallics, the
  second for salts. Both describe the same atoms.
- **The same local picture as the hexagonal relatives.** In NaSrSb, NaBaSb and NaEuSb,
  which take the hexagonal ZrNiAl type, sodium is also tetrahedral and the
  alkaline-earth ion is square-pyramidal [4]. The orthorhombic and hexagonal forms
  differ in how the tetrahedra and pyramids connect, not in the coordination.

**Polymorphs.** The database holds eight NaCaBi structures. Three matter:

| form | id | space group | above the Pnma form (meV/atom), PBE / PBE-MP / SCAN | PBE gap (eV) | description |
|---|---|---|---|---|---|
| TiNiSi | `agm002165700` | Pnma | 0 / 0 / 0 | 0.27 | this entry |
| ZrNiAl | `agm002165699` | P6̄2m | 4.2 / 4.9 / 4.1 | 0.15 | the type of NaSrSb, NaSrBi; studied in [2] |
| ZrBeSi | `agm005621693` | P6₃/mmc | 4.2 / 4.8 / — | 0.47 | planar CaBi honeycomb layers with Na between them; studied in [1] |

The next one up (P4/nmm, the KCaBi type) is 11.8 meV/atom above. The vibrational
entropy of the hexagonal forms is discussed in section 5.

**The family.** In the PBE table the TiNiSi type is the lowest structure for LiCaSb,
LiCaBi, NaCaSb and NaCaBi. NaCaAs and NaCaP take other structures. With strontium or
barium in place of calcium, the ZrNiAl type is lowest (NaSrP, NaSrAs, NaSrSb, NaSrBi), and
for KCaBi the tetragonal P4/nmm (anti-PbFCl) type is lowest. Appendix A of [6] tabulates the
measured equiatomic alkali–alkaline-earth pnictides with their structure types. For eleven of them we compared the lowest
database structure with the type listed there:

| compound | measured type [6] | lowest in the database | measured type above it (meV/atom) |
|---|---|---|---|
| LiCaBi, LiCaSb | TiNiSi | TiNiSi | 0 |
| NaSrSb, NaBaBi | ZrNiAl | ZrNiAl | 0 |
| NaMgBi, KCaSb, KCaBi, RbCaBi, CsCaBi | anti-PbFCl | anti-PbFCl | 0 |
| KBaBi | ZrBeSi | ZrBeSi | 0 |
| BaLiBi | ZrBeSi | anti-PbFCl | 2.6 |

Ten of eleven are right, and the one miss is by less than the error of the method.

**The measured cells of the potassium, rubidium and caesium members.** [6] gives
single-crystal cells at 200 K:

| compound | measured a, c (Å) [6] | database a, c (Å) | database longer by |
|---|---|---|---|
| KCaBi | 5.3812(10), 8.410(3) | 5.422, 8.532 | 0.8 %, 1.5 % |
| RbCaBi | 5.4139(7), 8.6180(17) | 5.493, 8.756 | 1.5 %, 1.6 % |
| CsCaBi | 5.4709(11), 8.914(3) | 5.554, 9.072 | 1.5 %, 1.8 % |

These are the usual PBE overestimates. They suggest the NaCaBi cell above is also
1–2 % long.

**The measured NaCaBi: anti-PbFCl from a powder pattern.** The appendix of [6] lists
NaCaBi among the experimentally reported compounds, in the anti-PbFCl type, with a
reference that concerns Cd₃As₂. The source is the 2004 Siegen thesis of H. Hirt [7],
which [6] cites elsewhere: KCaSb, the thesis's other powder-only result, carries the
same misplaced reference in that appendix. The thesis made NaCaBi from the elements
(section 6). Its powder pattern was of poor crystallinity with a high background, and
the strongest reflections could not be indexed on their own. Reflections were then
chosen by their likeness to the computed KCaBi pattern, and gave a tetragonal cell. A
pattern computed with that cell and the KCaBi atom positions matches the strong lines;
one reflection near 12° and three weak ones stay unassigned. No single crystal, no
refinement of positions and no chemical analysis are reported. In the assigned
structure calcium sits in the CaBi₄ tetrahedra and sodium in the square pyramids, as
potassium does in KCaBi.

| NaCaBi | a (Å) | c (Å) | volume per formula unit (Å³) | energy above Pnma (meV/atom) | off the measured a, c, volume |
|---|---|---|---|---|---|
| measured [7], powder (temperature not stated) | 5.430(1) | 7.670* | 113.1 | — | — |
| KCaBi arrangement (Ca tetrahedral), TugaFF relaxation | 5.235 | 7.997 | 109.6 | 84 (TugaFF) | −3.6 %, +4.3 %, −3.1 % |
| database anti-PbFCl, `agm015412255` (Na tetrahedral) | 4.709 | 8.556 | 94.9 | 11.8 (PBE) | −13.3 %, +11.6 %, −16.1 % |
| database ground state, Pnma | — | — | 94.2 | 0 | volume −16.7 % |

\* The thesis gives the uncertainty of c as 0.1 pm in its table and 0.7 pm in its figure.

- **The cell is far from every computed form.** For KCaBi, RbCaBi and CsCaBi PBE gives
  cells 0.8–1.8 % *too long*. For NaCaBi, the measured volume is 17 % larger than the
  PBE ground state and 16 % larger than the database's anti-PbFCl form. The only model
  of about the right size is the KCaBi arrangement. It was relaxed with the TugaFF
  potential, not with DFT, and it comes out 3 % small and 84 meV/atom above Pnma, far
  outside the potential's error of about 9 meV/atom. The same potential puts the
  database's anti-PbFCl form 10.6 meV/atom above Pnma, close to the PBE value, so it is
  not erring in general on this system.
- **The measured pattern is not the computed ground state.** Read off the thesis figure,
  the strongest measured lines lie near 20.0°, 23.3°, 33° and 38.8° (Cu Kα). The Pnma
  form, with its cell shortened by 1.5 % to correct for PBE, has its strongest lines at
  21.7°, 23.8° and 30.8°, and nothing strong at 20°. Na₃Bi, the main competitor, has
  its strongest line at 21.0°. Positions read from a printed figure are good to a few
  tenths of a degree, which is enough for this comparison and not for more.
- **What the computation says about it.** In [6] the displacement parameter of the
  alkali ion in the five-fold site grows from Cs to K, which the authors read as the
  smaller ion fitting that site less well; sodium is smaller still. That and the 84
  meV/atom make the KCaBi arrangement an unlikely ground state for NaCaBi. Either the
  thesis indexed a phase that is not stoichiometric NaCaBi (it reports no analysis, so a
  phase of another composition cannot be excluded), or the calculations miss something
  large. A PBE relaxation of the KCaBi arrangement, and a second sample, are owed. We do not
  claim which it is.

## 4. Computed properties

The full set is in [`properties.json`](properties.json). NaCaBi is non-magnetic and has
no open shells, so no analogue is needed.

### Electronic structure

| method | gap (eV) | comment |
|---|---|---|
| PBE | 0.27, direct | PBE underestimates gaps |
| SCAN | 0.59, direct | |
| MBJ | 1.05, direct | usually the closest of the three to experiment |
| machine-learned (tuga-sp) PBE / MBJ | 0.32 / 1.10 | screening estimates from the structure alone; they agree with the calculations |

- **Spin–orbit coupling.** Bismuth has a large spin–orbit splitting, and we did not check
  whether these gaps include it. In the hexagonal forms the papers [1, 2] find that
  spin–orbit coupling reorders the bands at Γ. Treat every gap here as uncertain by a few
  tenths of an eV.
- **Topology.** The topological-insulator results of [1] and [2] belong to the hexagonal
  polymorphs (P6₃/mmc and P6̄2m), and [2] finds the P6̄2m form trivial with the HSE06
  hybrid functional unless it is strained. Nothing in this entry or in what we read
  addresses the band topology of the orthorhombic form.
- No measured gap exists for NaCaBi or, as far as [6] reports, for its K, Rb and Cs
  relatives: [6] expects a narrow gap from the electron count but measured no property
  beyond the structure. The thesis [7] measured no property of NaCaBi either. It
  describes its alkali–alkaline-earth pnictide products in general as brittle, dark
  blue-grey to anthracite, with a metallic lustre.

### Dielectric response

| | value |
|---|---|
| Electronic dielectric constant ε∞, principal values | 12.4, 13.2, 14.8 (mean 13.5) |
| Refractive index n = √ε∞ | 3.67 |
| Born effective charges, mean of trace | Na +0.94, Ca +2.25, Bi −3.19 |

- The Born charges are close to the nominal +1, +2 and −3, which supports the ionic
  Zintl picture.
- ε∞ is large because the PBE gap is small; a calculation with the correct gap would give
  a smaller value. This is ε∞ only; the static constant needs the lattice part, which
  was not computed.
- The structure is centrosymmetric, so there is no piezoelectric response.

### Charge transport (constant relaxation time, 300 K)

| | PBE bands | MBJ bands |
|---|---|---|
| Conductivity mass, electrons, 10¹⁹ cm⁻³ (mₑ) | 0.11 | 0.15 |
| Conductivity mass, holes, 10¹⁹ cm⁻³ (mₑ) | 0.93 | 0.99 |
| Density-of-states mass, holes (mₑ) | 2.0 | 1.98 |
| Seebeck, n-type, 10¹⁹ cm⁻³ (μV/K) | −30 | −89 |
| Seebeck, p-type, 10¹⁹ cm⁻³ (μV/K) | +309 | +304 |
| Seebeck, p-type, 10²⁰ cm⁻³ (μV/K) | +137 | +138 |
| Branch-point energy above the valence-band maximum (eV) | 0.39 | 0.66 |

- **Light electrons, heavier holes.** The electron mass is about 0.1 mₑ and the hole
  mass about 1 mₑ.
- **The n-type Seebeck depends on the gap.** It is small with PBE bands because the
  0.27 eV gap lets holes cancel it (bipolar conduction); with the MBJ gap it is −89 μV/K.
  The p-type values hardly change.
- The branch point lies near mid-gap with MBJ bands, so neither type of doping is
  favoured on that criterion.
- These numbers describe a semiconductor that might be doped. They do not make it a
  thermoelectric: the thermal conductivity and the relaxation time are unknown.

### Mechanical (machine-learned, tuga-sp)

| bulk modulus | shear modulus | Young's modulus |
|---|---|---|
| 25 GPa | 15 GPa | 47 GPa |

These are screening estimates. They are not consistent with each other: an isotropic
solid with B = 25 and G = 15 GPa has E = 36 GPa. The bulk modulus agrees with the 22 GPa
that [2] computed for the P6̄2m polymorph. Read them as "soft, like other alkali
pnictides", not as numbers.

### Lattice dynamics

The group's DFPT calculations (Quantum ESPRESSO, PBEsol) do not include NaCaBi, so there
is no first-principles phonon spectrum and no electron–phonon number. The database's
harmonic phonons from the EquFlashV2 machine-learned potential (on the structure
relaxed with that potential) find the structure **dynamically stable**:

| | value |
|---|---|
| lowest frequency at the supercell q-points | 41.7 cm⁻¹ (no imaginary modes) |
| highest frequency | 191 cm⁻¹ (5.7 THz) |
| zero-point energy | 20.8 meV/atom |
| vibrational entropy at 300 K | 5.27 k_B/atom |

These come from a machine-learned potential, not from DFT. The free energies used in
section 5 come from the same source.

### Not computed

DFPT phonons and electron–phonon coupling, the static dielectric constant, elastic
constants from DFT, gaps with spin–orbit coupling checked, defect energies, band
topology of the orthorhombic form.

## 5. Is it stable?

| calculation | NaCaBi against its competitors (Na₃Bi + Ca₅Bi₃ + Ca₁₆Bi₁₁) |
|---|---|
| PBE (`energy_runs_pbe`) | on the hull, **18.6 meV/atom below** |
| PBE, Materials Project settings (`energy_runs_pbe_mp`) | on the hull, **18.7 meV/atom below** |
| SCAN (`energy_runs_scan`) | on the hull, **34.8 meV/atom below** |

The three tables agree in sign, and SCAN deepens the margin. The calorimetric scatter
on file for the class these compounds fall into ("heavy p-block") is large: a median
absolute deviation of 116 meV/atom and a bias of +332 meV/atom, from only nine
compounds. Most of those are not intermetallic bismuthides, and here every competitor
is itself a bismuthide, so much of that error should cancel in the difference. Even so,
the margin is smaller than the error its class carries, and the honest statement is
**not resolved by the calculation, but consistent in sign across three functionals.**

**At temperature.** With harmonic phonons for every phase and measured free energies
for the elements, the margin shrinks on heating:

| T (K) | margin (meV/atom, negative = below the competitors) | phonon scatter for the class | competitors |
|---|---|---|---|
| 300 | −10.6 | 0 | Na₃Bi + Ca₅Bi₃ + Ca₁₆Bi₁₁ |
| 600 | −2.3 | 4 | Na (liquid) + Na₃Bi + Ca₁₆Bi₁₁ |
| 800 | +4.0 | 4 | the same |
| 1000 | +10.4 | 11 | the same |

The sign changes near 700 K, but every number in the table is within its own error of
zero. Read it as "the compound is no more stable when hot, and probably less". Above
the melting point of sodium the competing assemblage contains liquid sodium, and a real
melt dissolves more than the pure metal does, so at high temperature the target's
disadvantage is, if anything, understated.

**Which polymorph.** The two hexagonal forms are 4.2 meV/atom above the orthorhombic one
in PBE. The machine-learned harmonic phonons give the P6₃/mmc form a lower vibrational
free energy than the Pnma form by 4.6 meV/atom at 300 K, 11.9 at 800 K and 14.9 at
1000 K. The P6̄2m form gains nothing (within 0.1 meV/atom). Taken together, P6₃/mmc and
Pnma cross at about room temperature. That is a meV-level statement, well inside the
error of both the static energies and the phonons, so we do not claim which form is
stable. We do say that the question is open and that a high-temperature synthesis
could give the hexagonal form. [1] finds that P6₃/mmc becomes the lower-enthalpy form
above about 1 GPa. The database volumes give the same result: the hexagonal form is
2.4 Å³ per formula unit smaller, which offsets 4.2 meV/atom at 0.8 GPa.

## 6. How to make it

Reaction energies are 0 K values on the `pbe_mp` scale, in meV per atom of the whole
charge. They say what is downhill, not what is fast.

| route | charge | ΔE | comment |
|---|---|---|---|
| **A. Binary plus metal** | NaBi + Ca | −463 | Two reagents, ranked first. The pairwise analysis finds the target as the first product |
| B. Elements | Na + Ca + Bi | −667 | Na + Bi gives Na₃Bi first and Ca + Bi gives the Ca-rich bismuthides first: exactly the competing assemblage |
| C. From the competitors | Na₃Bi + Ca₅Bi₃ + Ca₁₆Bi₁₁ | −19 | The decomposition read backwards; 47 closed routes exist, so no reservoir is needed |

**Route A in practice (a proposal, not a tested procedure).**

- **Step 1, NaBi.** Na and Bi 1 : 1 in a sealed niobium or tantalum tube. NaBi melts at
  703 K (Wikidata value, single source).
- **Step 2.** NaBi and calcium metal 1 : 1, in a welded Nb or Ta tube jacketed in an
  evacuated silica tube. Handle everything in an argon glovebox.
- **Temperature.**
  - *Bottom:* calcium is the most refractory reagent; its Tammann temperature is 558 K.
    Above 703 K, liquid NaBi wets the calcium, which should help.
  - *Top:* sodium boils at 1156 K and calcium melts at 1115 K. Keep the reaction below
    about 1000 K.
  - *What the thermodynamics adds:* the computed margin is best at low temperature
    (section 5). A reasonable plan is to react at 850–950 K for a day or two, then cool
    slowly and anneal for a week or more at 550–600 K. Quenching from the reaction
    temperature is the experiment that tests whether a hexagonal form exists.
  - For comparison, KCaBi, RbCaBi and CsCaBi were made from the elements in welded Nb
    tubes jacketed in evacuated silica, held at 873–1073 K for 24 h and cooled at
    10 K/h [6]. That is the same container as here and overlaps the proposed reaction
    temperature; it has no low-temperature anneal. NaSrSb, NaBaSb and NaEuSb were made
    from the elements at 1173 K, annealed at 1073 K and quenched [4]. For NaCaBi the
    computed margin argues for a cooler anneal than either. [6] did not make the sodium
    member.
- **The published synthesis [7].** Stoichiometric amounts of the elements (about 1.5 g
  in all) were sealed under argon in an arc-welded stainless-steel (V2A) ampoule inside
  an evacuated silica tube and held at 870 K for 24 h. Depending on how homogeneous the
  product and its powder pattern looked, the charge was either heated again 100 K
  higher or ground and annealed at 670 K for three weeks. The thesis does not say which
  was done for NaCaBi, and notes that 870 K was too low for many of the charges in the
  series, which still contained unreacted elements. Beside the proposal here, it differs
  in three ways: elements rather than NaBi plus calcium, a steel rather than a niobium
  container, and a reaction temperature at which the computed margin is about
  +6 meV/atom, within its error of zero. Its 670 K anneal is close to the 550–600 K
  proposed here. Since the structure it reported is not the computed one (section 3),
  the published route cannot yet be read as a test of the computed ranking.
- **Container.** The contact calculation finds Nb, Ta, Mo, W, Fe, Ni, BN and graphite
  inert towards NaCaBi. Avoid silica in direct contact (−111 meV/atom), alumina (−15),
  and Pt, Pd and Au, which all react. [4] warns that antimony and arsenic attack niobium;
  we found no such statement for bismuth.
- **Atmosphere.** Argon or vacuum only. Oxygen gives CaO + NaBi (−1304 meV/atom),
  water reacts (−228), and nitrogen, hydrogen and CO₂ all react in the calculation.

**Metathesis.** We tested it on three charges:

| charge | computed outcome |
|---|---|
| CaCl₂ + Na₃Bi | NaCaBi + 2 NaCl, −74 meV/atom |
| CaI₂ + Na₃Bi | NaCaBi + 2 NaI, −93 meV/atom |
| CaF₂ + Na₃Bi | no reaction: CaF₂ is too stable |

The chloride and iodide routes work on paper, and the contact calculation finds NaCl and
NaI inert towards the product. The problem is separation. The product reacts with water,
so the salt cannot be washed out, and it stays in the sample as a second phase. Use
metathesis only if a salt-diluted sample is acceptable, for example for a first
structure determination from single crystals. Excess CaCl₂ is harmful: it takes the
product to Ca₅Bi₃Cl + NaCl.

**Reading the powder pattern.** The strongest computed lines (Cu Kα) of the Pnma form:

| 2θ (°) | 20.65 | 21.37 | 21.95 | 23.41 | 30.31 | 35.27 | 38.16 | 43.53 |
|---|---|---|---|---|---|---|---|---|
| I | 46 | 100 | 40 | 80 | 85 | 56 | 39 | 33 |

- **Lines at 18.4° and 26.1°** (strong, with the strongest at 22.6° and 32.1°) mean the
  P6₃/mmc form. The Pnma form has no strong line below 20.6°.
- **Lines at 28.6° and 31.3°** beside a strong 21.7° doublet suggest the P6̄2m form.
- **Na₃Bi plus Ca₁₆Bi₁₁ or Ca₅Bi₃:** the competing assemblage. Either the reaction was
  incomplete, or the sample spent too long hot and the compound fell apart.
- **CaO:** oxygen got in.
- **A strong line at 20.0° with lines at 23.2°, 33.0° and 38.9°** is the tetragonal
  phase of the thesis [7]. These are the lines computed for its cell (a = 5.430,
  c = 7.670 Å) with the KCaBi atom positions; the strongest is 20.0° (101). Seeing both
  this pattern and the Pnma one in different samples would show which phase depends on
  the thermal history.
- **Lines at 26.8° and 34.1°** beside a strong 21.5° line would mean the database's
  anti-PbFCl form (a = 4.709, c = 8.556 Å): 21.54° (101, 100), 34.12° (112, 63),
  26.78° (110, 52) and 36.84° (103, 42).
- Expect sharp lines only from a sample measured under inert gas. [4] could not get
  powder patterns of its sodium antimonides at all, because of their air sensitivity.
  [6] measured its potassium, rubidium and caesium bismuthides in a nitrogen glovebox and
  still saw a high background and weak peaks, best with the powder under polyimide tape.
  The thesis [7] measured its powders in capillaries sealed in the glovebox, diluted
  with powdered glass against the strong absorption, and its NaCaBi pattern still had a
  high background.

**Hazards.** Sodium and calcium react violently with water. The product will hydrolyse
in moist air. [4] advises a silica jacket long enough to protrude from the furnace, so
that sodium vapour condenses safely if the inner tube leaks. Bismuth itself is of low
toxicity.

## 7. What it might be good for

Nothing here is an existing application. [6] names thermoelectrics and topological
insulators as the motivation for the whole family but reports no measured property.

- **A test of structure prediction.** Three structure types within 5 meV/atom, an
  entropy that favours one of them and a pressure that favours it too, and a measured
  powder cell [7] that matches none of them: whether a furnace gives TiNiSi, ZrBeSi or
  the tetragonal phase of the thesis is a clean experimental question with a computed
  answer to check.
- **Band topology.** The hexagonal polymorph was proposed as a topological insulator
  [1]. If it can be made, by quenching or under modest pressure, it would be the sample
  to test that on.
- **A doped Zintl semiconductor.** Light electrons, a gap near 1 eV (MBJ) and soft,
  heavy-atom bonding are the ingredients people look for in Zintl thermoelectrics. No
  thermal conductivity was computed, so this is only a direction.
- **What counts against it:** extreme air sensitivity and a stability margin that does
  not improve with temperature.

## 8. How this could be wrong

- **The margin is below the error of its class** (section 5). Three functionals agree
  in sign, but none of them is calibrated against measured enthalpies of ternary
  bismuthides.
- **The polymorph may be wrong.** Three forms lie within 5 meV/atom, and the phonon free
  energy, from a machine-learned potential, reverses the order near room temperature.
  The stored structure need not be the one that forms.
- **The one measurement disagrees with every computed form.** The powder cell of [7] is
  17 % larger in volume than the Pnma form. If that phase is NaCaBi, the calculations
  have the ground state wrong by a wide margin. The comparison rests on one powder
  pattern of poor crystallinity, indexed by analogy and without chemical analysis, and
  on a machine-learned relaxation of the KCaBi arrangement that has not been repeated
  with DFT.
- **It may decompose when hot.** The computed margin crosses zero near 700 K, within its
  error. If that is real, a melt route gives Na₃Bi and calcium bismuthides, and only a
  low-temperature anneal gives NaCaBi.
- **Spin–orbit coupling** was not checked in the gaps. For bismuth it can change them
  by tenths of an eV, and in the hexagonal forms it reorders the bands [1, 2].
- **The phonons are machine-learned.** No DFPT calculation exists for this compound.
- **The search can miss things.** See below. A synthesis paper on Na–Ca–Bi could exist
  in a journal or language our searches do not reach.

## 9. Literature

**Searched (OpenAlex, Crossref, arXiv), 22 November 2026:** `NaCaBi`; `"NaCaBi" synthesis
single crystal`; "sodium calcium bismuthide crystal structure"; "Na-Ca-Bi ternary
system phase equilibria"; "NaCaSb Zintl phase synthesis crystal structure"; "NaCaSb
NaSrSb NaCaBi ternary alkali alkaline-earth pnictides TiNiSi" (no hits); "ABX Zintl
phases alkali metal alkaline earth bismuth Pnma thermoelectric" (no hits); "NaBaBi
crystal structure ZrNiAl type Zintl"; "LiCaBi LiSrBi TiNiSi type bismuthides Zintl
crystal structure"; "NaCaBi anti-PbFCl crystal structure sodium calcium bismuthide"
(OpenAlex, Crossref; found [5], [6] and the title of [7]). The thesis [7] was then
read in full text. Wikipedia: NaCaBi, sodium calcium bismuthide, calcium sodium
bismuthide, TiNiSi; no page about the compound.

**Result:** NaCaBi appears in three computational papers [1–3] and in one
experimental work, the 2004 thesis of H. Hirt [7], which reports it from a powder
pattern only. We found no journal publication of that result. The
2023 introduction to the alkali–alkaline-earth pnictides in [4] does not mention it.
The 2026 synthesis paper on the K, Rb and Cs members [6] lists NaCaBi in its appendix as
experimentally reported, anti-PbFCl type, with a reference that concerns Cd₃As₂; the
thesis, which [6] cites elsewhere, is the source that fits. No single-crystal study of
NaCaBi was found. A check against ICSD or Pearson's could still turn one up.

1. D. Shao, Z. Guo, X. Wu, S. Nie, J. Sun, H. Weng, Z. Wang, "Topological insulators in
   the NaCaBi family with large spin-orbit coupling gaps", *Phys. Rev. Research* **3**,
   013278 (2021). doi:10.1103/physrevresearch.3.013278. *Full text read in part
   (structure search, polymorphs, methods).* PBE (VASP) and USPEX: Pnma is the only
   ternary on their 0 GPa hull, with a = 8.088, b = 4.784, c = 9.681 Å (database:
   8.099, 4.801, 9.693 Å). P6₃/mmc becomes the lower-enthalpy form above about 1 GPa.
   Their stated Pnma–P6₃/mmc difference, 0.17 eV per formula unit, is hard to reconcile
   with a 1 GPa crossover. The database difference is 0.013 eV per formula unit; we did
   not resolve the discrepancy. Computed only.
2. C. Mondal, C. K. Barman, S. Kumar, A. Alam, B. Pathak, "Emergence of topological
   insulator and nodal line semi-metal states in XX′Bi (X = Na, K, Rb, Cs; X′ = Ca,
   Sr)", *Sci. Rep.* **9**, 527 (2019). doi:10.1038/s41598-018-36869-0. *Full text read
   in part (pp. 1–6).* NaCaBi assumed in P6̄2m. Its band order is trivial with HSE06
   and becomes inverted under about 1.4 % biaxial strain; PBE bulk modulus 22 GPa.
   Computed only.
3. Sanjeev, M. Singh, R. Kumar, "Structural, electronic and topological properties of
   NaCaBi and KBaBi compounds", *J. Phys. Chem. Solids* (2022).
   doi:10.1016/j.jpcs.2021.110416. *Metadata only.*
4. Y. Wang, S. Bobev, "Synthesis and crystal structure of the Zintl phases NaSrSb,
   NaBaSb and NaEuSb", *Materials* **16**, 1428 (2023). doi:10.3390/ma16041428. *Full
   text read (introduction, distances, methods).* ZrNiAl type with tetrahedral Na and
   square-pyramidal Sr/Ba/Eu. Synthesis from the elements in welded Nb tubes at
   1173 K, annealed at 1073 K. The samples were too air-sensitive for powder
   diffraction.
5. H. Hirt, H. J. Deiseroth, "Crystal structure of potassium calcium bismuthide,
   KCaBi", *Z. Kristallogr. NCS* **218** (2003). doi:10.1524/ncrs.2003.218.1.5.
   *Abstract read:* P4/nmm, a = 5.384(1), c = 8.380(2) Å at 293 K. The database cell
   (`agm003201927`, 5.422 and 8.532 Å) is 0.7 % and 1.8 % longer.
6. A. Selverian, S. Bobev, "Synthesis and structural characterization of potentially
   topologically non-trivial Zintl phases ACaBi (A = K, Rb, Cs)", *Inorganics* **14**,
   74 (2026). doi:10.3390/inorganics14030074. *Full text read.* KCaBi, RbCaBi and CsCaBi
   by single-crystal diffraction at 200 K, all anti-PbFCl (P4/nmm), Ca tetrahedral and
   the alkali ion square-pyramidal; cells in section 3. Synthesis from the elements in
   welded Nb tubes jacketed in silica, 873–1073 K for 24 h, cooled at 10 K/h. All three
   extremely air-sensitive. Appendix A tabulates the measured
   equiatomic alkali–alkaline-earth pnictides and includes NaCaBi as anti-PbFCl, citing a reference
   that does not concern it. No measured property other than the structure.
7. H. Hirt, *Umsetzung von Kaliumamalgamen mit Oxiden sowie Beiträge zur
   Festkörperchemie binärer und ternärer Pniktide aus Metallen der ersten und zweiten
   Gruppe*, doctoral thesis, Universität Siegen (2004). No DOI;
   urn:nbn:de:hbz:467-767, https://dspace.ub.uni-siegen.de/handle/ubsi/76. *Full text
   read: the experimental methods (chapter 2) and the chapter on alkali–alkaline-earth
   pnictides (chapter 5) in full; the rest, on potassium amalgams and trialkali
   pnictides, checked for NaCaBi, which appears nowhere else.* NaCaBi from the elements in
   welded steel ampoules at 870 K for 24 h, with either a second firing 100 K higher or
   a three-week anneal at 670 K. Powder pattern (Cu Kα) of poor crystallinity indexed by
   analogy with KCaBi: tetragonal, a = 543.0(1) pm, c = 767.0 pm, assigned to the
   anti-PbFCl ("modified Cu₂Sb") type with Ca tetrahedral and Na square-pyramidal. One
   reflection near 12° and three weak ones unassigned. No single crystal, no refinement
   of positions, no chemical analysis, no measured property.

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection, structure, properties,
  hull, family), `energy_runs_pbe_mp` (second hull; routes, contact, window and
  temperature tools), `energy_runs_scan` (third hull), `energy_runs_mbj` (gap),
  `dielectric_pbe`, `el_transport_pbe` and `_mbj`, and `phonons_pbe_equflashv2`
  (machine-learned harmonic phonons).
- **Tools.** The group's reaction-graph tools (routes, pathway, window, contact,
  metathesis, hull at temperature, calorimetric error), tuga-sp property models,
  pymatgen, POV-Ray.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
