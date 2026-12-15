# Blackberry Zero-Circle Textile System

**Experimental design:** Modular parallel salt processing, moisture control, and Peltii thermal conditioning for blackberry-only textile fibers.

Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International CC BY-NC-ND 4.0

> **Status:** Research concept, not a validated textile manufacturing process. The proposed treatment settings and blends below are hypotheses for controlled testing, not proven recipes.

## Objective

Investigate whether fibers derived entirely from blackberry (*Rubus*) stems and canes can be conditioned into durable cordage, woven mats, or eventually fabric, without adding cotton, hemp, flax, wool, or synthetic reinforcement.

Water and sodium chloride (NaCl) are **processing agents**. The intended finished fiber material is blackberry-derived, with residual salt rinsed away.

## Zero-circle mathematical framework

Here, **zero-circle math** means a discrete, modular control scheme based on increments, ratios, addition, subtraction, comparisons, and parallel trials. It does not require circular geometry, trigonometry, or π.

For each treatment module, define the state vector:

\[
X_i=(S_i,W_i,T_i,M_i,t_i)
\]

- **S:** salt mass fraction in solution
- **W:** water mass or volume
- **T:** measured treatment temperature (°C)
- **M:** measured fiber moisture content
- **t:** treatment time

For a salt solution, calculate mass percentage as:

\[
S(\%)=100\times\frac{m_{\mathrm{NaCl}}}{m_{\mathrm{NaCl}}+m_{\mathrm{water}}}
\]

Use mass measurements rather than assuming a fixed volume has a fixed mass.

## Five parallel experimental modules

| Module | NaCl by solution mass | Temperature setpoint | Experimental role |
|---|---:|---:|---|
| A | 0% | 20°C | Water-only control |
| B | 1% | 20°C | Mild saline comparison |
| C | 3% | 40°C | Warm saline comparison |
| D | 5% | 5°C | Cold saline comparison |
| E | 3% | −5°C | Subzero saline / phase-behavior trial |

**Important:** At −5°C, inspect and record whether the solution remains liquid or partly freezes. The table specifies setpoints, not guaranteed physical states. The combined effects of temperature and salt are confounded in this first screening design; follow-up experiments should vary one factor at a time.

Use equivalent dry masses and comparable preparation of blackberry stems in every module. Record actual temperature, time, moisture, and salt concentrations. Include untreated material as an additional baseline where possible.

## Blackberry cane preparation

1. Select long, relatively straight blackberry canes.
2. Wear puncture-resistant gloves and remove thorns and side shoots.
3. Split canes lengthwise and remove soft pith for flexible weaving strips.
4. For yarn experiments, investigate whether finer usable fibers can be separated from the cane tissue. Do not assume basketry strips are spinnable textile fibers.
5. Divide comparable material among the modules and retain an untreated reference sample.

Splitting and shaving bramble stems is a documented basketry approach; turning them into fine clothing yarn remains experimental.

## Peltii heating and cooling integration

**Referenced project:** [TomAgacci/peltii](https://github.com/TomAgacci/peltii)

Proposed integration: use a thermoelectric heating/cooling system as a temperature-control layer for the independent treatment modules, subject to verifying the repository's actual hardware and software capabilities.

Suggested control functions:

- Read an independent temperature sensor in each module.
- Regulate a module toward its assigned temperature setpoint.
- Log measured temperature and elapsed treatment time.
- Measure or periodically weigh fiber samples to estimate moisture uptake.
- Record condensation, ice formation, and solution changes.
- Shut down heating or cooling if safe operating limits are exceeded.

**Safety:** Use electrically isolated liquid vessels, suitable heat sinking, condensation management, and independent thermal cutoffs. Do not assume a Peltier device can reach every setpoint under every load or ambient condition. Avoid direct contact between saline liquids and electronics.

## Treatment workflow

1. **Baseline:** Weigh and characterize untreated blackberry material.
2. **Hydration:** Expose equivalent samples to measured water quantities.
3. **Parallel treatment:** Run modules A–E independently and record all variables.
4. **Thermal observation:** Monitor actual temperature, moisture, freezing, and any visible fiber changes.
5. **Rinse:** Wash treated material to remove processing salt; monitor rinse-water conductivity if available.
6. **Condition:** Dry and re-equilibrate samples under comparable conditions.
7. **Combine:** Blend treated blackberry material by dry mass, then twist into cordage or weave into test swatches.
8. **Test:** Compare tensile strength, bending flexibility, abrasion resistance, and performance after wet/dry cycling.

Avoid assuming that saline treatment improves strength: salt residue, repeated freezing, or harsh processing may damage fibers.

## Incremental parallel blending

After treatment, rinsing, and conditioning, combine **blackberry fibers from different modules** in these proposed dry-mass ratios:

| Blend | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| 1 | 100% | 0% | 0% | 0% | 0% |
| 2 | 50% | 50% | 0% | 0% | 0% |
| 3 | 25% | 25% | 50% | 0% | 0% |
| 4 | 20% | 20% | 20% | 20% | 20% |
| 5 | 0% | 25% | 25% | 25% | 25% |

Each row totals 100%. These are experimental blend ratios, not validated strength formulas.

## Measuring textile resilience

Choose and normalize measurements before comparing samples:

- **R:** tensile-strength score
- **F:** flexibility score
- **D:** durability score, e.g. abrasion or wet/dry retention
- **B:** brittleness score (penalty)

A simple weighted quality index is:

\[
Q=aR+bF+cD-dB
\]

where \(a,b,c,d\) are predefined nonnegative weights. Compare all candidates by \(Q\), but also report the raw test measurements. Use multiple replicates per condition and do not interpret the index as an established textile standard.

## Target products and feasibility

| Product | Research outlook |
|---|---|
| Cane-strip woven mat | Plausible first prototype using established basketry principles |
| Blackberry cordage | Experimental; needs twist and tensile testing |
| Blackberry rope | Experimental; needs load and durability testing |
| Coarse blackberry canvas | Challenging; depends on separable, spinnable fibers |
| Soft clothing fabric | Longer-term goal; fine-fiber extraction and comfort are unresolved |

## Main scientific uncertainties

- Can blackberry canes yield sufficiently long, clean, flexible fibers for yarn?
- Does NaCl improve separation or conditioning relative to water alone?
- Do temperature and freeze/thaw treatments help or weaken the fibers?
- Does combining differently treated fibers outperform the strongest single treatment?
- Can processing salt be removed sufficiently to avoid stiffness, corrosion, or moisture sensitivity?
- Can the material withstand repeated washing and abrasion?

**Key distinction:** A finished textile made only from blackberry plant material is the objective, not an established result. Salt is not itself a reliable textile reinforcement.

## References

- [Peltii project repository](https://github.com/TomAgacci/peltii)
- [Basketry & Beyond: Using Brambles for Basketmaking](https://www.basketryandbeyond.org.uk/brambles-basketmaking/)
- [Reimagining the Textile Industry: Native Plant Fibers, including blackberry stems](https://www.ie.edu/school-architecture-design/student-projects/reimagining-the-textile-industry-embracing-the-diversity-of-native-plant-fibers/)

---

*Concept document for controlled experimentation. No textile-strength, chemical-treatment, or Peltii-system performance claims have been validated by this document.*
