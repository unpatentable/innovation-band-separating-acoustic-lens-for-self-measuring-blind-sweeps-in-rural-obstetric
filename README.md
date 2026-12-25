# Band-Separating Acoustic Lens for Self-Measuring Blind Sweeps in Rural Obstetric Ultrasound

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Medical Devices](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=medical-devices)

---

### Why We Invented This Technology
Docket: open problem #12314 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
A passive stepped plate replaces the silicone lens of an ordinary low-cost convex ultrasound probe. The plate sends three frequency bands of each transmission into three fixed elevational planes, using no added channels, motors or trackers. Anatomy crosses the planes in sequence during a simple abdominal sweep. The time between crossings, measured across depth and width, yields the probe's sliding, rocking and yawing. An untrained worker therefore keeps moving instead of searching for a standard view, and the device returns a scaled volume for biometry, presentation, twins and placenta review. The same plate gives an air-echo self-test that guides local module replacement. The console is fanless, sealed, and sized for eight hours on battery with 12 V or solar charging.

## Background & Prior Work
Handheld scanners (Butterfly iQ, GE Vscan, Philips Lumify) reduced size, but routine use still needs image-finding skill. Blind-sweep research (Pokaprakarn et al., 2022) relaxes that need, but ordinary sweeps lack a reliable elevational scale.

The closest art covers separate pieces. [US6057632A](https://patents.google.com/patent/US6057632A/en) steers a 1D probe in elevation by tuning frequency. [US7606114](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7606114) covers frequency-steered arrays with continuous angular dispersion. [US6012458](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6012458) tracks sweeps through speckle correlation, and [US5655535A](https://patents.google.com/patent/US5655535A/en) uses near-field echo timing. Dammann described colour-separation gratings in optics.

This design differs in two ways. It uses discrete diffraction orders, including a stationary zero order, to form three simultaneous planes. It then uses the passage time between those planes as the probe's odometer.

## Competitive Landscape & Strategic Edge
Premium vendors obtain several planes with matrix arrays, and trackers add cameras or inertial sensors. Each adds cost, calibration or parts that a district workshop cannot restore. Low-cost vendors retain the conventional probe and leave the skill burden with the operator. The blind spot is the lens: it is normally designed to suppress frequency-dependent behaviour, so its potential as a passive measuring instrument is overlooked. Here one moulded part supplies multi-plane steering, sweep calibration and a diagnostic reference. The array, receive chips, battery and tablet can remain multi-source commodity items. This suits existing probe factories, procurement channels and regulatory standards, while preserving stored video for remote reading.

## Core Concept
**Two inversions.** Conventional practice holds the probe still and treats chromatic behaviour as an error. This device requires motion and engineers the chromatic behaviour.

**Steering plate.** The base probe is an 80-element convex array: 60 mm radius, 0.65 mm pitch, 13.5 mm elevation, roughly 2.3–4.7 MHz, with no elevational curvature. Its plate has three 4.5 mm periods across elevation. Each period has four ridges 1.125 mm wide, running along azimuth. The steps are moulded in polymethylpentene (TPX, about 2,200 m/s, 1.83 MRayl) and filled on the array side with loaded silicone (about 1,000 m/s, 1.45 MRayl). Outer TPX is flat, wipeable and at least 0.4 mm thick; the total plate is about 2.2 mm. Adjacent steps differ in delay by:

τ = h(1/c_silicone − 1/c_TPX) = 1/f₀

For f₀ = 3.45 MHz, τ = 0.290 µs and h = 0.532 mm. Step tolerance is ±15 µm. This is a wavelength-scale, multilevel phase metasurface. Subwavelength resonators are deliberately avoided because they would narrow bandwidth and add loss.

**Band separation.** At f₀, neighbouring steps differ by a whole cycle, so the beam goes straight ahead. At 0.75f₀ and 1.25f₀, they differ by minus or plus a quarter cycle, selecting opposite first orders. In tissue, sinθ = mλ/d gives:

| Band | Centre | Plane angle | Offset at 120 mm |
|---|---|---|---|
| L | 2.59 MHz | +7.6° | +16.0 mm |
| C | 3.45 MHz | 0° | 0 |
| H | 4.31 MHz | −4.6° | −9.5 mm |

Diffraction-limited elevation widths are approximately 2.5°, 1.9° and 1.5°, so the planes separate beyond about 50–60 mm. First-order efficiency is sinc²(1/4) = 81% each way.

**Transmit and receive.** Three bursts, one per band, are fired back-to-back within about 6 µs. This avoids adding their peak pressures. All echoes return during one listening interval; digital filters 0.5 MHz wide (two-way, −6 dB) separate them, and each band receives its own time offset and depth gain. A 32-channel walking aperture forms 80 lines. At 160 mm depth, this supports about 48 frames/s; the default is 20 frames/s. Axial resolution is about 1.5 mm. Lateral resolution at 120 mm is about 2.6 mm at f₀.

**Passage-time odometry.** Speckle differs between bands, so the algorithm matches anatomical boundaries instead:

1. Normalise each band's log-envelope for depth gain and smooth it to approximately 3 mm.
2. Divide depths of 60–160 mm into 8 × 10 mm patches. Compare L–C, C–H and L–H independently over a four-second buffer, allowing ±5 mm of in-plane shift.
3. Accept normalised correlation peaks above 0.6 (initial setting). A patch seen by plane j at frame a and plane k at frame b supplies:

Σₙ₌ₐ₊₁ᵇ (Δyₙ + zΔψₙ + xΔζₙ) = z(tanθⱼ − tanθₖ)

Here y is elevational translation, ψ is rocking, ζ is yaw, z is depth and x is lateral position. Angles are in radians and use the small-angle approximation.

4. Solve all frame increments by Huber-weighted least squares with a weak smoothness term. Ordinary image registration supplies the three in-plane motions.
5. Place the three looks into one volume and compound them. Independent band speckle offers up to a √3 speckle-SNR gain.

Pure sliding produces lag proportional to depth; pure rocking produces the same lag at every depth; yaw makes lag vary laterally. Plane order reveals sweep direction. At 25 mm/s and 120 mm depth, L–C and C–H lags are about 0.64 s and 0.38 s. The display asks the worker to speed up below 8 mm/s.

**Consistency syndrome.** Borrowing parity checking from quantum error correction, the software tests t(L–C) + t(C–H) − t(L–H) = 0. A localised violation suggests fetal motion or a false match, and that patch is excluded. A widespread violation prompts a repeat sweep. This is classical computation, not quantum computing.

**Air self-test.** With the clean probe in air, its flat face reflects through the steps twice. The four return paths differ by 2τ, producing a spectral peak at f₀ and nulls near 0.75f₀ and 1.25f₀. The device measures the actual f₀, retunes all bands and updates the plane angles. A head thermistor interpolates between tests. Missing echoes identify dead elements; altered nulls indicate plate damage, detachment or residue.

**Complete device.** The probe contains the receive electronics and connects through a replaceable digital cable, avoiding an 80-core coaxial cable. It has four field modules: array-plus-plate head, probe board, cable and handle seal. The sealed console has a replaceable main board, battery and standard tablet. Swaps use one common screwdriver, and self-test codes name the suspect module. Seals are changed with each opening and checked using a hand pressure bulb.

**Workflow.** The worker applies gel, connects one plug, and performs three vertical and three transverse sweeps of about ten seconds each. Software presents scaled views for local reading or store-and-forward review. Two heads located in one volume reduce double-counting. A low or uncertain placenta triggers referral, not a definitive diagnosis.

## Physics & Logical Feasibility
The plate is passive and only redistributes acoustic energy. A scalar model with Gaussian bands gives average adjacent-plane leakage near −25 dB two-way, rising toward band edges. The first unwanted order is about −19 dB two-way, at three times the desired angle on the opposite side. Phantom validation is essential.

Assuming 0.5 dB/cm/MHz, band H suffers about 14 dB more loss than C at 160 mm. If H disappears in larger patients, L–C still measures motion, but the closure check is lost.

Estimated scanning power is 7 W, or 56 Wh for eight hours. A 12.8 V, 6 Ah LiFePO₄ pack stores 77 Wh, leaving 61 Wh at 80% health. At 92% conversion efficiency, 56 Wh remains deliverable. A 40 W panel yields about 130 Wh over five peak-sun hours at 65% system efficiency.

## Implementation Readiness & Key Constraints
Estimated timeline: months 0–6, simulate and machine plates, then measure beam maps in a water tank; months 6–14, build probes and test odometry on motorised phantoms; months 14–24, complete environmental, electrical and acoustic testing; months 24–36, conduct supervised clinical comparison and submit for approval.

An estimated $920,000 budget comprises plates and phantoms ($120,000), array engineering ($150,000), electronics ($250,000), software ($150,000), compliance ($130,000) and clinical evaluation ($120,000). Reaching this figure depends on modifying an existing array.

Go/no-go targets are leakage below −20 dB, sweep-length error within 5%, and correct module identification in at least 95% of seeded faults. TPX–silicone adhesion is a major dependency; plasma priming plus moulded perimeter interlocks is the initial route.

## Utility & Purpose
The intended users are nurses, midwives and community health workers who lack sonography training, supported by remote readers. The immediate use is routine antenatal screening for fetal number, presentation, heartbeat, gestational age and suspected low placenta. Heartbeat is checked separately, with the probe held still after detection. Shift-long battery operation removes dependence on continuous mains power, while accepted inputs include mains adapters, 12 V vehicles and solar panels. District technicians benefit from named, swappable modules instead of factory-only repair. Mothers benefit when equipment remains usable at the clinic they already attend, provided referral and emergency obstetric services are available.

## Potential Applications & Impact
Beyond pregnancy, the plate could support swept bladder-volume, thyroid, abdominal and vascular imaging after redesigning its bands and period. Researchers could add an inexpensive elevational scale to blind-sweep datasets, potentially making data from different operators more comparable. Industrial inspection probes could use the same passage-time principle on manually scanned composites.

The wider contribution is an enabling measurement method: a passive lens gives a one-dimensional array several known viewpoints. That could shift low-cost ultrasound from operator-dependent pictures toward reproducible volumes. Open plate dimensions and calibration data would let several manufacturers produce compatible heads. Long-term health impact would still depend on trained interpretation, referral pathways and evidence of improved care, not image quality alone.

## Market/Adoption Feasibility (If Applicable)
At about 1,000 units, an estimated bill of materials is $500–$650, including $120–$180 for the array head; this is not a quoted price. The plate adds no active component and can be compression- or injection-moulded. Seven-year ownership should be budgeted with spare cables, seals and one replacement head. LiFePO₄ cells rated above 2,000 cycles can approach seven years at 300 cycles annually, subject to heat ageing. Adoption can follow existing medical-device tenders, with DICOM export and offline storage. Barriers include regulatory cost, spare-parts stocking and readers' capacity; purchasing contracts should fund all three.

## Risk & Counterarguments
Weak anatomical contrast, rapid fetal movement or lost contact may defeat tracking; the device must then withhold measurements. Narrow bands sacrifice axial detail, so this is not a detailed anomaly scanner. Ghost planes could mimic anatomy and require reader training. In hot rooms, probe electronics run only during contact, scans are time-limited, and transmission stops at 43 °C face temperature. The proposed scanning range is 0–40 °C; charging is blocked below 0 °C. IP67 probe, IP65 console and one-metre drop performance are targets, not results. Safety, electromagnetic compatibility, usability and clinical software require regulatory review. Fetal-sex disclosure controls and patient privacy must reflect local law.

## Open Questions & Future Research Directions
Priority questions are how reliably cross-band matching works in homogeneous placenta, how maternal breathing affects reconstructed distance, and how plate adhesion ages under heat, humidity, bleach and alcohol. Five-step plates with 4:5:6 bands could reduce ghost orders but would require narrower bands. Aperiodic ridge spacing may spread residual ghosts. Reconstruction should be compared against motorised ground truth before any biometric claim. Clinical studies should include high-BMI patients, twins, anterior placentas and varied operators. An optional conventional-lens head could restore full bandwidth for trained sonographers, but would lose passage-time tracking. Accelerated tests must establish whether five- and seven-year service targets are met.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis with a specific new mechanism, not a new physical law. The closest art is [US6057632A](https://patents.google.com/patent/US6057632A/en) for frequency-tuned elevation and the [US7606114](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7606114) family for continuously frequency-steered arrays. Neither concept alone is claimed as new. The asserted advance is a one-cycle, four-step plate that creates three discrete orders at 3:4:5 frequencies, combined with depth- and width-dependent passage times to solve sliding, rocking and yaw. Plate-derived air-echo nulls calibrate that measurement. The three searches surfaced no disclosure of this combination; only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- H. Dammann, "Color separation gratings," *Applied Optics*, 1978 (recall).
- T. Pokaprakarn et al., blind-sweep gestational-age estimation, *NEJM Evidence*, 2022 (recall).
- Obstetric ultrasound TPP, 2025 (supplied brief).

**Prior art searched:**
1. "ultrasound probe frequency-dependent elevation steering diffraction grating lens metasurface 1D array multiple elevational planes simultaneous sub-band volumetric imaging": [US6057632A](https://patents.google.com/patent/US6057632A/en).
2. "sensorless freehand 3D ultrasound probe motion estimation multiple elevational image planes time lag cross-correlation between planes sweep speed out-of-plane transducer patent": [US5655535A](https://patents.google.com/patent/US5655535A/en), [US6012458](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6012458).
3. "color separation grating stepped echelon acoustic lens ultrasound frequency bands into separate diffraction orders multi-slice imaging probe passage time between tilted planes freehand sweep velocity": [US7606114](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7606114).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/band-separating-acoustic-lens-for-self-measuring-blind-sweeps-in-rural-obstetric-ultrasound)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-band-separating-acoustic-lens-for-self-measuring-blind-sweeps-in-rural-obstetric-ultrasound)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-band-separating-acoustic-lens-for-self-measuring-blind-sweeps-in-rural-obstetric-ultrasound)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Band-Separating-Acoustic-Lens-for-Self-Measuring-Blind-Sweeps-in-Rural-Obstetric-Ultrasound.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Band-Separating-Acoustic-Lens-for-Self-Measuring-Blind-Sweeps-in-Rural.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Band-Separating-Acoustic-Lens-for-Self-Measuring-Blind-Sweeps-in-Rur.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/0xfqmstGZRERGhLEfcLA492Ca2-c1DUOiZyVgbkOPQQ)
- [View Implementation Guide on Arweave](https://arweave.net/ut7sMLVs7rZeZHIjztIQooC34FxqJpTjj1TSX6jkAtQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Band-Separating Acoustic Lens for Self-Measuring Blind Sweeps in Rural Obstetric Ultrasound.* Defensive Publication Series.
> https://unpatentable.org/innovation/band-separating-acoustic-lens-for-self-measuring-blind-sweeps-in-rural-obstetric-ultrasound

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Medical Devices",
  "published": "2026-12-25",
  "arweave_main_tx": "0xfqmstGZRERGhLEfcLA492Ca2-c1DUOiZyVgbkOPQQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "ut7sMLVs7rZeZHIjztIQooC34FxqJpTjj1TSX6jkAtQ",
  "value_unlocked": "$0.22B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
