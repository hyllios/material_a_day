# Ni₄Re — an ordered nickel–rhenium phase that the calculations keep finding and no diffraction pattern has shown

*A Material a Day · entry 48 · 14 December 2026 · status: **predicted (first proposed in 2014); no direct observation found***

> **In one paragraph.** Ni₄Re is the D1a (Ni₄Mo-type) ordering of rhenium in face-centred
> cubic nickel: every fifth atom is Re, arranged so that no two Re atoms touch. Ni and Re
> are the base and the most expensive addition of single-crystal superalloys, yet the
> assessed Ni–Re phase diagram has no intermetallic compound in it. Every density-functional
> calculation we found, including those behind this entry, puts Ni₄Re on the convex hull.
> Here it lies 29 meV/atom below fcc Ni plus the hcp phase Re₃Ni (PBE). Maisel et al. [1]
> proposed it in 2014 and estimated that it orders below about 930 K; He et al. [2] found
> about 940 K by a different method, and a Calphad model built on PBE free energies [4]
> keeps it stable up to about 1040 K. Every one of these temperatures lies below 990 °C
> (1263 K), the lowest temperature of the phase-boundary measurements that the current
> assessed diagram rests on [3, 4]. The one experiment that looked for it, Re-edge EXAFS on
> a dilute alloy [1], fits equally well with Re dissolved at random. We found no
> diffraction, microscopy or calorimetry of an alloy at 20 at.% Re that shows the order.
> The margin is not resolved: SCAN puts the phase 6 meV/atom above the hull, and the
> computed ordering temperatures lie where rhenium barely diffuses in nickel. A
> low-temperature anneal of a supersaturated Ni–20 at.% Re film or powder is the experiment
> that would settle it.

Everything below is computed unless a reference is given. Read the section
[How this could be wrong](#8-how-this-could-be-wrong) before using any of it.

## 1. Identity

| | computed (PBE) | measured |
|---|---|---|
| Formula | ReNi₄ (stored), Ni₄Re (as metallurgists write it) | none found |
| Alexandria id | `agm003193285` | |
| Space group | I4/m (no. 87), Z = 2 | |
| Cell | a = 5.686 Å, c = 3.575 Å (PBE); a = 5.608 Å, c = 3.526 Å (PBEsol) | |
| Volume per formula unit | 57.79 Å³ | |
| Density | 12.10 g cm⁻³ | |
| Structure type | Ni₄Mo type, Strukturbericht D1a (`AB4_tI10_87_a_h`) | |
| Formation energy | −57.4 meV/atom (PBE) | |

The D1a cell is a superstructure of fcc: c is one fcc edge and a = (√10/2) a_fcc. The
PBE cell corresponds to a pseudo-cubic edge of 3.575 Å along c and 3.596 Å in the plane,
so the ordering makes the lattice 0.6 % tetragonal. The PBEsol cell is 1.4 % shorter in
both directions, as PBEsol cells usually are. No measured cell exists to compare with. The
CIF is [`ReNi4.cif`](ReNi4.cif); all numbers are in [`structure.json`](structure.json).

There is no Wikipedia page for this compound.

## 2. Where it sits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="phase_diagram_dark.png">
  <img src="phase_diagram_light.png" width="560" alt="Computed Ni–Re convex hull (PBE table)">
</picture>

| phase on the PBE hull | formation energy (meV/atom) | structure |
|---|---|---|
| Ni | 0 | fcc, ferromagnetic |
| **Ni₄Re** | **−57.4** | D1a (I4/m) |
| Re₃Ni | −105.0 | D0₁₉ (Ni₃Sn type, P6₃/mmc) |
| Re | 0 | hcp |

- **Ni₄Re is the Ni-rich end of the computed hull.** Its tie lines run to fcc Ni and to
  Re₃Ni. Nothing between pure Ni and 20 at.% Re is on the PBE hull; the nearest structures
  at other compositions are ReNi₆ (C2/m, 29.5 meV/atom above), ReNi₅ (41) and ReNi₇ (35).
- **Re₃Ni is the hcp counterpart**: an ordering of Ni in hcp Re, 105 meV/atom below the
  elements. It is the other phase the published calculations predict [2, 4].
- **The experimental diagram has neither.** The assessed Ni–Re diagram [3] has an fcc Ni
  solid solution and an hcp Re solid solution separated by a wide two-phase field, and no
  intermetallic compound. The peritectic L + (Re) → (Ni) is at 1620 °C (1893 K), with the
  liquid at 11.7, (Ni) at 17.4 and (Re) at 83 at.% Re. The (Ni) solvus measured on
  equilibrated alloys and diffusion couples runs, as read from the figure of [3], from
  about 20 at.% Re near 1500 °C to about 10 at.% near 1000 °C, close to the calculated
  line; the (Re) solvus runs from about 66 to 77 at.% Re over the same range, so hcp Re
  dissolves far more Ni than the calculation predicts. No measured boundary in [3] goes
  below about 1000 °C. (He et al. [2] quote 12.2 at.% Re at 1073 K and 14.3 at.% Ni in Re
  from another source, not read here; the second number disagrees with the measured
  (Re) solvus in [3].) Ni₄Re's composition, 20 at.% Re, therefore lies beyond the fcc
  solubility limit at every temperature where that limit has been measured, except near
  the peritectic.
- **Other structures at the same composition** are far above: C2/m (53 meV/atom) and Immm
  (55 meV/atom).

## 3. Structure

![structure](structure.png)

*Left, the D1a cell seen down c (2 × 2 × 2 cells); right, the same block seen along a.
Re blue, Ni green; only Re–Ni contacts are drawn.*

| site | Wyckoff | x, y, z | coordination |
|---|---|---|---|
| Re | 2a | 0, 0, 0 | 12 Ni: 8 at 2.529 Å, 4 at 2.538 Å (cuboctahedron) |
| Ni | 8h | 0.602, 0.202, 0 | 9 Ni at 2.514–2.577 Å and 3 Re at 2.529–2.538 Å |

- **Every atom sits on an fcc site with twelve neighbours.** The order is purely
  chemical: Re takes one site in five so that its whole first shell is nickel. The Re
  atoms form a body-centred tetragonal sublattice; seen down c they sit on a square net
  rotated by about 18° against the fcc axes (the left panel), and along c they form chains
  one fcc edge apart, so Re atoms are second neighbours at closest. The superlattice reflections of D1a order sit at the
  ⅕⟨420⟩ positions of the fcc reciprocal lattice [1].
- **Each Ni has three Re neighbours and nine Ni.** The Re–Ni distances (2.53 Å) are almost
  the same as the Ni–Ni ones (2.51–2.58 Å): the ordering hardly distorts the fcc lattice.
- **The family.** In the PBE table the same structure type holds Ni₄Mo (on the hull, 6
  meV/atom below its competitors) and Ni₄W (3 meV/atom below); Ni₄Tc and Ni₄Cr lie 2 and
  3 meV/atom above the hull. Ni₄Mo and Ni₄W are the D1a phases of the Ni–Mo and Ni–W
  systems. Ni₄Re is the deepest member of this Ni₄X series in the table, by a factor of
  five, even though its formation energy (−57 meV/atom) is smaller than those of Ni₄Mo (−87)
  and Ni₄W (−106). Depth below the competitors depends on the neighbours as much as on the
  compound, so this does not make Ni₄Re the more strongly bound phase. The same type is
  common among Au₄X and Pt₄X phases.

## 4. Computed properties

Ni₄Re is a non-magnetic metal in the PBE calculation (total moment 0). Rhenium is known to
suppress the moment of nickel; [2] cite measurements and compute that random Ni–Re
alloys become non-magnetic at 0 K above about 12 at.% Re.

| property | value | source |
|---|---|---|
| PBE and SCAN gap | 0 (metal) | PBE, SCAN tables |
| Magnetic moment | 0 | PBE table |
| DOS at E_F (as stored, per 5-atom cell) | 4.94 states/eV | PBE table |
| Bulk modulus B | 233 GPa | machine-learned (tuga-sp) |
| Shear modulus G | 96 GPa | machine-learned |
| Young's modulus E | 226 GPa | machine-learned |
| B, G, E (Voigt–Reuss–Hill) | 240, 112, 290 GPa; Poisson's ratio 0.30 | elastic tensor from the EquFlashV2 potential |
| Elastic constants C₁₁, C₁₂, C₁₃, C₃₃, C₄₄, C₆₆, C₁₆ | 353, 171, 196, 330, 160, 128, −40 GPa | same |
| Harmonic phonons | dynamically stable; highest frequency 288 cm⁻¹ | EquFlashV2 harmonic phonons |
| λ, ω_log, Tc | 0.28, 242 K, 0.001 K | machine-learned screening estimate |

- **Mechanical.** The two machine-learned estimates of the shear modulus disagree by 15 %
  (96 and 112 GPa) and of Young's modulus by 25 %; they agree on B to 3 %. Neither has been
  checked against a measurement for this phase, because none exists. The tensor has the
  C₁₆ term that the I4/m point group allows.
- **Superconductivity** at measurable temperatures is not expected; the screening estimate
  is a millikelvin.
- **Phonons not computed by DFPT**: the compound is not in the group's Quantum ESPRESSO
  calculations, so no PBEsol dispersion or electron–phonon coupling is given. The harmonic
  phonons above come from a machine-learned potential fitted to PBE.
- **Not computed:** dielectric response and charge transport (a metal); magnetism at
  finite temperature, which matters here (section 8).

## 5. Is it stable?

| quantity | value |
|---|---|
| Depth below competitors, PBE table (`energy_runs_pbe`) | **29.4 meV/atom** (against Ni + Re₃Ni) |
| Distance to the hull, Materials-Project-settings table | on the hull, **26.3 meV/atom** below Ni + Re₃Ni |
| PBEsol table | on the hull (formation energy −78 meV/atom) |
| SCAN table (single points on PBEsol cells) | **6 meV/atom above** the hull (formation energy −22 meV/atom) |
| Published GGA formation energies | −57.6 meV/atom (PW91 [1]), −61.6 (PBE, ferromagnetic Ni reference [2]), −56.8 (PBE, from the end-member energies tabulated in [4]; our arithmetic), −64 (Levy et al. 2011, as quoted in [2]) |
| Margin at temperature (MP-settings hull) | −24, −21, −19, −18, −16 meV/atom at 300, 800, 1100, 1300, 1500 K; range up to +6 at 1300 K and +15 at 1500 K |
| Class error of the formation energy | intermetallics are not in the calorimetric survey |

**At 0 K, in GGA, the result is reproducible.** Four independent sets of PBE or PW91
calculations [1, 2, 4] and this database agree on the formation energy to within 7 meV/atom,
and PBE and PBEsol both put the phase on the hull. The tables of [4] give, by our
arithmetic against their own fcc Ni and hcp Re, −56.8 meV/atom for Ni₄Re and
−108.1 for Re₃Ni, so a depth of 28.0 meV/atom below Ni + Re₃Ni; the PBE table here gives
−57.4, −105.0 and 29.4, within 3 meV/atom of each. Reproducible is not the same as right.
SCAN loses the phase by 6 meV/atom, and the spread between functionals, about
35 meV/atom in depth, is larger than the margin. Part of that spread is the nickel
reference: the SCAN calculation gives fcc Ni a larger moment (0.77 μB per atom, against
0.67 in the MP-settings PBE table), which favours the ferromagnetic metal over a non-magnetic alloy. Intermetallics
are not in the calorimetric survey, so the error of these formation energies against
experiment is not known here. **The margin is not resolved.**

**Magnetism decides more than the functional does.** He et al. [2] computed the same
phase against non-magnetic Ni and found −106 meV/atom (−7.80 mRy), against −62 with
ferromagnetic Ni, and argued that above nickel's Curie temperature (630 K) the
non-magnetic picture is closer to the truth, while longitudinal spin fluctuations give
Ni a local moment again at high temperature. With a non-magnetic reference, they find
further Ni-richer ordered phases (Ni₈Re, then Ni₁₅Re) that the ferromagnetic hull does not
show. The ground state on the Ni-rich side is therefore not settled even within DFT.

**Temperature.** The margin above uses the hull's own treatment: harmonic phonons and,
for the elements, their measured free energies. Read with phonons for every phase, Ni₄Re
stays 16–24 meV/atom below Ni + Re₃Ni up to 1500 K. Read with nickel's measured free
energy (its magnetic and other excess entropy, which the compound is given none of), the
margin crosses zero between 800 and 1100 K and is +37 meV/atom at 1300 K. The Calphad
model of [4] makes the second choice (SGTE free energies for fcc Ni and hcp Re, PBE for
everything else) and adds configurational entropy; its D1a field closes at about 1040 K,
inside that bracket. The tool takes
the first reading because 3d-metal compounds usually keep the metal's magnetic entropy;
for a phase that is non-magnetic in DFT that choice is open, and the truth lies somewhere
in the range.

**Order against disorder.** Neither reading includes the configurational entropy of the
competing fcc solid solution. With the TugaFF potential, two 80-atom random fcc
Ni₀.₈Re₀.₂ cells relaxed to 56.0 and 57.8 meV/atom above the D1a cell. The ideal mixing
entropy at this composition is 0.50 k_B per atom, worth 43 meV/atom at 1000 K. Dividing
one by the other gives about 1300 K, an upper bound, because a real disordered alloy
lowers its energy by short-range order. The two Monte Carlo studies that include this
put the ordering transition at about 930 K [1] and 940 K [2], and [2] state that their
model overestimates the ordering tendency compared with the one diffuse-scattering
measurement it cites.

**The Calphad assessment.** Zhu and van de Walle [4] fitted a compound-energy model to
PBE energies of special quasirandom structures on the fcc/D1a and hcp/D0₁₉ sublattices,
with harmonic vibrational entropy for the end members, ideal mixing on each sublattice and
a liquid from ab initio molecular dynamics. Read from their phase diagram, the D1a field is
narrow (about 20–22 at.% Re) and closes at about 770 °C (about 1040 K); D0₁₉ Re₃Ni
survives to about 970 °C (about 1240 K). The authors state that both lie below 990 °C,
the lowest temperature of the phase-boundary measurements, which is why the assessed
diagram could have missed them. They also point to old measurements down to 600 °C on the
Ni-rich side (Pogodin and Skryabina, 1954, as cited in [4], not read) that show much less
Re dissolved in Ni than extrapolation from higher temperatures suggests, and propose that
those alloys were in equilibrium with D1a rather than with hcp Re. The model is
approximate by the authors' account: it puts the peritectic at 2044 °C against 1620 °C
measured, over-predicts the mutual solubility of Ni and Re at high temperature (they
estimate that about 2 kJ/mol, 21 meV/atom, would reconcile it), produces an fcc–hcp
transition of pure Re that is not observed, and treats short-range order only
approximately. The three ordering temperatures in the literature, 930, 940 and about
1040 K, come from different free-energy models and agree to about 100 K. Agreement is not
accuracy: a free-energy error of 21 meV/atom, the size the authors allow, is as large as
the 0 K depth of the phase itself.

## 6. How to make it

**In practice.** Nobody has reported making it, as far as we found. The closest
experiment is the alloy of [1]: a 400 g ingot of Ni–3.38 at.% Re, homogenised for seven
days at 1523 K in flowing argon and furnace-cooled. Its Re L₃-edge EXAFS fits with D1a
Ni₄Re, with Re dissolved at random in Ni, or with a mixture of the two (amplitudes about
0.55 and 0.45, strongly correlated). Hcp Re does not fit. That sample is far from the
composition and was cooled through the predicted ordering temperature without an anneal
below it. The only alloys equilibrated in the ordering window that we know of are the
Ni-rich alloys of Pogodin and Skryabina (1954), annealed down to 600 °C; [4] read their low
Re solubility as a possible sign of equilibrium with D1a. That paper was not read here,
and no phase identification at 20 at.% Re from it is known to us.

**What the hull proposes.** Two byproduct-free routes (Materials-Project-settings hull,
meV per atom of mixture):

| route | ΔE | comment |
|---|---|---|
| ⅓ Re₃Ni + 3⅔ Ni | −26 | R6 rank 1; Re₃Ni is itself unreported |
| Re + 4 Ni | −54 | the elements |

For an alloy the route is the elements; what matters is the thermal history.

- **Window, high end.** Ordering is predicted only below about 930–1040 K [1, 2, 4]; above
  that the equilibrium state at 20 at.% Re is fcc solid solution plus an hcp phase (D0₁₉
  Re₃Ni up to about 1240 K in [4], disordered hcp Re above). Melting needs much
  more: Re melts at 3459 K and Ni at 1728 K.
- **Window, low end.** The Tammann temperature of Ni is 864 K, of Re 1730 K. The ordering
  window (below 930–1040 K) therefore begins only just above the temperature where the
  nickel lattice starts to move, and rhenium diffuses slowly in nickel [1]; [4] give slow
  kinetics and small precipitates as the likely reasons the phase has not been seen.
  Months-long anneals, cold work or a finely mixed starting state would be needed.
- **A starting state that might work.** (i) Rapidly solidified or splat-quenched
  Ni–20 at.% Re, to keep all the Re in fcc solution, annealed at 700–900 K.
  (ii) Electrodeposited Ni–Re: Niedbała et al. [5] deposited Ni–Re coatings with up to 37 %
  Re from ammonium perrhenate baths (abstract read; the phase content was not checked
  here). A film near 20 at.% Re annealed below 900 K would be the most direct test.
  (iii) Low-temperature chemical co-reduction (below).
- **Composition window** (0 K): nickel may be in excess without limit (Ni + Ni₄Re); the
  rhenium chemical potential has a window 280 meV wide, past which Re₃Ni appears.
- **Container and atmosphere.** Inert at 0 K towards Al₂O₃, ZrO₂, Y₂O₃, MgO, CaO, BN,
  graphite and Cu, Ag, Au, Pd, and towards molten NaCl, KCl, LiCl, CaCl₂ and MgCl₂. It
  reacts with oxygen (−1186 meV/atom, to a nickel perrhenate and Ni), with CO₂ (−25), and
  with Al, Ti, Si, Zr, Nb, Ta, W, Mo, Fe and Pt, which alloy with it. It must be annealed
  in vacuum or argon. The contact table also lists nitrogen and hydrogen as reacting
  (−83 and −87 meV/atom); those are 0 K numbers against condensed N and H references, not
  statements about a furnace gas.
- **Metathesis, tested.**
  ReCl₃ + 5½ Ni → Ni₄Re + 1½ NiCl₂, −25 meV/atom;
  4 NiCl₂ + ReCl₃ + 11 Na → Ni₄Re + 11 NaCl, −1118 meV/atom;
  4 NiO + ReO₂ + 6 Mg → Ni₄Re + 6 MgO, −1339 meV/atom.
  All three end in Ni₄Re and a byproduct it coexists with (NaCl and MgO are inert in the
  contact table; NiCl₂ is the other end product of the first). The first is a genuine
  exchange but small, and ReCl₃ is a volatile cluster chloride. The sodium co-reduction is
  strongly downhill and runs at low temperature, which is the point: it could deliver Ni and
  Re mixed on the atomic scale at temperatures where D1a order is the equilibrium state,
  instead of asking a melt-grown alloy to order by slow diffusion. Whether the product is
  ordered Ni₄Re or a disordered, Re-supersaturated fcc powder is exactly what a diffraction
  pattern would show. We found no report of either route.
- **Reservoir routes** were not run: closed routes exist.
- **Reading the powder pattern** (Cu Kα, from the PBE cell; PBE cells usually run long, so
  measured lines would sit slightly higher in angle).
  The fcc-derived lines are (211) at 43.7° (the fcc 111, strongest) and (310)/(002) at
  50.8/51.1° (the fcc 200, split by the 0.6 % tetragonality). The order shows as
  superlattice lines at 22.1° (110, 20 % of the strongest), 29.5° (101, 19 %) and 31.5°
  (200, 7 %). **Those three lines are the test.** Fcc lines alone mean a disordered solid
  solution; hcp lines beside them mean rhenium came out of solution, as the assessed diagram
  predicts.
- **Hazards.** Nickel metal, and especially nickel powder, is a skin sensitiser and is
  classed as a possible carcinogen; handle powders in a hood. Rhenium is of low toxicity
  and very expensive. Sodium in the co-reduction route reacts violently with water.
  Nothing here is radioactive.

## 7. What it is good for

Nothing yet: it has not been made. The candidates come from the superalloy context.

- **The "rhenium effect".** A few weight per cent of Re make nickel superalloys much more
  resistant to creep, and Re sits mostly in the fcc γ matrix [1, 2]. Whether it clusters,
  stays dispersed or orders locally has been argued for decades [1, 2]. If D1a short-range
  order is real in the γ phase, it could slow the diffusion that dislocation climb needs;
  [1] propose this, [2] find a strong ordering tendency in their model but state that it
  overestimates what was measured. Ni₄Re as a bulk phase is the limit case of that
  question.
- **How much rhenium nickel holds below 1000 °C.** If D1a is the equilibrium neighbour of
  fcc Ni at low temperature, the Re solubility there is set by Ni₄Re, not by hcp Re, and
  drops more steeply than the measured high-temperature solvus suggests [4]. No
  boundary of the current assessed diagram has been measured below about 1000 °C [3, 4].
- **A stringent test of DFT for magnetic alloys.** The answer depends on whether nickel is
  treated as ferromagnetic, non-magnetic or fluctuating [2], and on the functional. A
  diffraction result at 20 at.% Re would calibrate all three.

## 8. How this could be wrong

1. **The margin is below the resolution of the method.** PBE and PBEsol say stable by
   26–29 meV/atom; SCAN says unstable by 6. GGA calculations agreeing with each other
   is reproducibility, not accuracy. There is no class error for intermetallics in our
   calorimetric survey.
2. **Magnetism is treated crudely everywhere.** All the 0 K numbers use ferromagnetic Ni
   as the reference. Against non-magnetic Ni the phase is much deeper [2], and other
   Ni-richer orderings appear. At the temperatures where ordering could happen, Ni is
   paramagnetic with fluctuating local moments, which no calculation here describes. The
   two readings of the margin at temperature differ in sign above about 1000 K for this
   reason.
3. **Order–disorder is estimated, not computed.** The 1300 K figure is a mean-field bound
   from a machine-learned potential (typical error 9 meV/atom against PBE) on two random
   cells. The 930–940 K Monte Carlo values come from the literature [1, 2], from cluster
   expansions fitted to ferromagnetic [1] or partly magnetic [2] calculations; the
   1040 K Calphad value [4] from ideal mixing on each sublattice, which its authors call
   an approximate treatment of short-range order.
4. **The experimental diagram may be right.** The ordering, if real, lies below 930–1040 K,
   within about 70–180 K of nickel's Tammann temperature (864 K). A phase that never forms in laboratory time is absent
   from the assessed diagram for a good reason, and it would still not be wrong to call it
   absent in practice.
5. **The one experiment is ambiguous by its authors' own account** [1]. EXAFS at
   3.38 at.% Re cannot tell D1a order from a random solution.
6. **The Calphad support is weaker than its abstract.** [4] reports the phase stable at
   accessible synthesis temperatures, but the field it finds closes near 1040 K, its own
   peritectic is 424 K too high, and the authors advise against using their model as an
   assessment. It agrees with the Monte Carlo temperatures; it does not test them.
7. **The solvus values are read from figures** ([3], [4]) to a few at.% and some tens of
   kelvin. The hint from the 1954 low-temperature alloys is second-hand, through [4].
8. **No DFPT phonons.** The harmonic phonons and elastic constants are from a machine-learned
   potential, and the moduli disagree between the two models by up to 25 %.

## 9. Literature

**Queries** (OpenAlex): "Ni-Re phase diagram nickel rhenium system" (10 hits; [1], [3] and
[5] relevant); "Ni4Re ordered phase first-principles" (3; [1] and two that cite it);
"ordering short-range order Ni-Re alloys D1a" (10; [1]); "ReNi4 compound" (3, none
relevant: they are about rare-earth (RE) nickel compounds); "Ni4Re precipitates D1a nickel
rhenium experiment", from 2014 (2; [1] and a thesis behind [2]); "Ni-Re short-range order
diffuse scattering", from 2013 (10; [2]); "rhenium alloys structure maps high-throughput"
(10; [4]); "Ni-Re binary alloy solubility rhenium in nickel peritectic thermodynamic
assessment" (10; [4] and two Ni–Mo–Re assessments); "diffuse x-ray scattering Ni-Re
short-range order" (10; the one measurement cited in [2] was not found); "Ni-Re alloy
long-range order annealing transmission electron microscopy superlattice reflections", from
2015 (10, none on Ni–Re). Wikipedia: no page for Ni₄Re, ReNi₄, nickel rhenide or the
Ni–Re system.

**Result.** Predicted by DFT before this database: as part of a high-throughput survey of
rhenium alloys (Levy et al., *J. Am. Chem. Soc.* 2011, cited in [1, 2, 4], not read), then
in detail by [1] and [2], and
assessed with Calphad free energies by [4]. One experiment looked for it, without a
decision [1]. No report of the ordered phase in a 20 at.% Re alloy was found; a search of
a structural database by a person is still owed.

1. S. B. Maisel, N. Schindzielorz, A. Mottura, R. C. Reed, S. Müller, "Nickel-rhenium
   compound sheds light on the potency of rhenium as a strengthener in high-temperature
   nickel alloys", *Phys. Rev. B* 90, 094110 (2014).
   https://doi.org/10.1103/PhysRevB.90.094110. **Full text read** (supplement not read):
   cluster-expansion ground-state search, Monte Carlo ordering temperature, EXAFS sample
   and fits.
2. S. He, P. Peng, O. I. Gorbatov, A. V. Ruban, "Effective interactions and atomic
   ordering in Ni-rich Ni-Re alloys", *Phys. Rev. B* 94, 024111 (2016).
   https://doi.org/10.1103/PhysRevB.94.024111. **Full text, paragraphs from pages 1–7 read** (of 11):
   phase-diagram summary, formation energies against ferromagnetic and non-magnetic Ni,
   magnetism of the alloys, effective interactions; the Monte Carlo result from the
   abstract.
3. H. Okamoto, "Ni-Re (Nickel-Rhenium)", *J. Phase Equilib. Diffus.* 33, 346 (2012).
   https://doi.org/10.1007/s11669-012-0053-9. **Full text read** (one page): assessed
   diagram, measured (Ni) and (Re) solvus; no intermetallic phase.
4. S. Zhu, A. van de Walle, "Computational assessment of novel predicted compounds in Ni-Re
   alloy system", *J. Phase Equilib. Diffus.* 42, 315–320 (2021).
   https://doi.org/10.1007/s11669-021-00884-y. **Full text read**: Calphad model from PBE
   SQS energies, end-member tables, computed phase diagram with the experimental points.
5. J. Niedbała, M. Popczyk, D. Kopyto et al., "Electrolytic production and
   characterization of nickel–rhenium alloy coatings", *Rev. Adv. Mater. Sci.* 60 (2021).
   https://doi.org/10.1515/rams-2021-0058. **Abstract read.**

## 10. Provenance

- **Data.** Alexandria database: `energy_runs_pbe` (selection and quoted structure),
  `energy_runs_pbe_mp`, `energy_runs_ps` (PBEsol), `energy_runs_scan`,
  `elastic_pbe_equflashv2` and `phonons_pbe_equflashv2` (machine-learned elastic tensor and
  harmonic phonons). The compound is not in the group's DFPT calculations.
- **Tools.** The group's reaction-graph tools (hull, routes, firing window, contact,
  margin at temperature), tuga-sp property models, the TugaFF potential (random-alloy
  cells), pymatgen, POV-Ray. The phase-diagram table uses the PBE table; routes, the
  composition window and the margin at temperature use the hull built on the
  Materials-Project-settings table.
- **Authorship.** Drafted by Claude (Anthropic) and reviewed by a person before
  publication. Corrections are welcome.
