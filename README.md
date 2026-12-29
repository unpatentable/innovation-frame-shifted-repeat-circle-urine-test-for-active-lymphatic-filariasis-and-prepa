# Frame-Shifted Repeat-Circle Urine Test for Active Lymphatic Filariasis and Prepatent Guinea Worm

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Infectious Disease Control](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=infectious-disease-control)

---

### Why We Invented This Technology
Docket: open problem #12697 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
This daytime urine test detects parasite DNA by treating a tandem repeat as a closed circle. Three 51-bp tiles are placed around the repeat, and a positive requires every tile. The same extract is then re-read in a second frame whose origin is shifted by half a step. Genuine parasite repeats survive the shift. Leftover amplicons cannot, because each one lacks the bases the shifted frame must copy. This gives contamination control without a clean room, suits the short DNA fragments found in urine, and targets shed DNA rather than persistent antigen or antibody. The design covers *Wuchereria*, *Brugia* and, once a target is confirmed, prepatent *Dracunculus* in dogs. Clinical performance is still unproven.

## Background & Prior Work
The incumbents are the finger-prick filarial antigen strip, which works by day but can stay positive after cure, and the 60 µL night smear. Urine PCR is not new. A [1998 study](https://pubmed.ncbi.nlm.nih.gov/9861400/) using a 188-bp SspI target found 59.7% of amicrofilaraemic cases in morning urine, with no significant time-of-day effect. A [later semi-nested PCR](https://www.researchgate.net/publication/268874389_Detection_of_Wuchereria_bancrofti_DNA_in_paired_serum_and_urine_samples_using_polymerase_chain_reaction-based_systems) found 2 of 20. For dogs, [DUF148 serology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12678139/) detected 76.6% of prepatent sera. None uses reciprocal repeat frames.

**Expected margin:** at 1 microfilaria/mL, about 16 times the detection probability of one night smear, without blood.
**Basis:** the smear samples 0.06 mL, so 1−e^(−0.06) = 5.8% (calculated). This design models about 28 templates per tile, giving >95% in principle; discounted to 93% for handling losses, 93/5.8 ≈ 16. This is a model estimate, not trial data.

## Competitive Landscape & Strategic Edge
Antigen strips are quick and simple, and they should remain the first choice where residual antigen is not a concern. Laboratory PCR is specific, but opening amplified tubes in a district laboratory risks false positives that could wrongly restart a campaign. Existing contamination controls use enzymes, modified nucleotides or [special annealing primers](https://patents.google.com/patent/US7914986B2/en). The blind spot is the repeat itself. Developers treat tandem repeats only as a source of high copy number. Their cyclic coordinate also provides interchangeable assay origins with equal target abundance. That allows independent confirmation from the same extract, and it permits low-cost open-tube strip readout where separate clean rooms are unavailable.

## Core Concept
**Principle, stated plainly.** The literal Aharonov–Bohm effect, a phase shift of coherent charged particles around enclosed flux, cannot identify a parasite in urine. The nearest usable principle is its logical structure: an observable belongs to a closed loop and does not depend on the arbitrary choice of origin (gauge). Here the loop is the repeat-unit coordinate, modulo its period P. The gauge is the tile origin. This is an engineering analogy, not quantum sensing.

**Tile geometry.** For the *W. bancrofti* SspI repeat, take P ≈ 195 bp and K = 3 tiles, so the step is S = P/K = 65 bp. Each tile is 51 bp: an 18-nt forward site, a 15-nt interior and an 18-nt reverse site. A 14-bp gap separates neighbouring tiles.

| Frame | Tile coordinates (mod 195) | Gaps |
|---|---|---|
| 0 | 0–50, 65–115, 130–180 | 51–64, 116–129, 181–194 |
| 1 (shift 32) | 32–82, 97–147, 162–17 | 83–96, 148–161, 18–31 |

Every frame-1 interior contains a complete frame-0 gap, and the reverse also holds. A frame-1 forward primer can bind a frame-0 amplicon, but it runs off the end before reaching the reverse site. The product from the neighbouring amplicon shares no overlap with it, so the two cannot splice together. Contaminating amplicons therefore give at most linear copying of stubs that lack the interior probe site. Together, the six tiles overlap to cover the whole circle.

For the *Brugia* HhaI repeat (P ≈ 322 bp), use K = 5, S ≈ 64.4 bp and a shift of 32 bp. For other targets, choose K so that S is 60–68 bp, then align natural sequence variants and avoid variable 3′ primer ends. Shift the origin until all primers pass. Primers may carry 2–4 locked nucleotides to bring AT-rich 18-mers to a melting temperature near 60 °C.

**Suppressing the repeat ladder.** On long repeat DNA, a primer pair can also produce a 246-bp product (195 + 51) that spans both frames and would defeat the logic. Three controls prevent this:
- Each tile is amplified in its own tube.
- Annealing/extension lasts 5–10 s.
- After five cycles at 95 °C, denaturation is capped 2–3 °C above the 51-bp product's measured melting point.

From the length term 675/L, a 51-bp product melts about 10 °C below a 246-bp product (13.2 versus 2.7 °C depression) at similar composition. The ladder product therefore stays double-stranded and stops amplifying.

**Human sample procedure**
1. Collect 40 mL of urine at any hour into a tube containing EDTA (40 mM final). Provisional ambient hold is up to 7 days, pending stability testing.
2. Add 2.3 g of clean table salt (about 1 M). Heat the closed, vented tube at 90–95 °C for 10 min to denature DNA and nucleases.
3. Cool to 45 °C. Add six dual-biotinylated, 3′-blocked 28-nt capture probes at 1 nM each, one centred on each tile interior. Mix for 45 min.
4. Add 0.5–1 mg of streptavidin magnetic beads for 10 min, collect with a permanent magnet, and wash twice.
5. Elute in 20 mM NaOH and neutralise to 60 µL. Probes stay on the beads and are discarded.
6. Load 8 µL into each frame-0 tile tube and 8 µL into a human short-repeat adequacy tube. Reserve three 8-µL aliquots for frame 1.
7. Run 40 cycles on a battery-capable thermocycler. Each tile's primer carries a distinct 5′ address tail behind a polymerase-blocking spacer. Pool the three products onto one strip, where each tail binds its own line. A latex-labelled probe to the 15-nt interior supplies colour, so primer-dimers stay invisible.

Capturing short urinary DNA by sequence-specific hybridisation is established in [tuberculosis work](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8373247/), which used a 40-bp PCR. It is an enabling step here, not the claimed novelty.

**Decision algorithm**
- Host line absent: inadequate sample; recollect.
- Frame 0 shows 0/3 lines: DNA not detected.
- Frame 0 shows 1–2/3: indeterminate; repeat using reserve urine.
- Frame 0 shows 3/3: run frame 1.
- Frame 1 shows 3/3: loop closed; parasite DNA confirmed.
- Frame 1 shows 0/3 after a strong frame-0 result: amplicon contamination; clean and recollect.
- Frame 1 shows 1–2/3: unresolved; recollect.

Frame 0 positive controls are three separate 51-mers. If spilled, they cannot pass frame 1.

**Separating active from past infection.** Survey samples are taken at least six months after the last treatment round, so DNA released by treatment has time to clear. Confirmed positives give a second urine about eight weeks later. "Active" requires loop closure at both visits; loss of signal indicates residual or resolving infection. For individuals, any real-time PCR version should compare parasite signal with host DNA, which reduces dilution effects.

**Dog embodiment.** Collect 15 mL free-catch urine, or use an EDTA-treated cotton sleeve under a perforated guard on the stake of an already tethered dog. Mount it at least 15 cm above ground, one dog per stake. Mine the *D. medinensis* assembly for a tandem family with at least 100 copies and tile it by the same rules. If none is specific, use two reciprocal frames on a conserved mitochondrial segment. That fallback keeps the contamination check but loses short-circle closure. Test monthly.

**Workaround for cost, supply and rules.** Borrowing from community platforms, laboratories share an open registry of sequences, lots and a monthly frame calendar. Screening and confirmation frames swap roles on schedule, so accumulated amplicons become unreadable to the next screening frame. Generic oligos, salt, beads and strips allow multiple suppliers.

## Physics & Logical Feasibility
**LF mass balance (estimate).** At 1 microfilaria/mL, 5 L of blood holds 5,000 larvae. A one-year lifespan implies about 14 deaths/day. At about 0.09 ng DNA each and 1% renal passage, 1.4 L of urine contains about 9 fg/mL. Forty millilitres holds 3.7 haploid genomes, or about 1,100 units at 300 copies. For 80-bp fragments, 50% capture and 8/60 loading, this gives about 28 templates per tile. The Poisson probability of missing a tile is negligible. At tenfold lower yield (λ = 2.8), three-tile detection falls to about 83%.

**Guinea worm.** One gravid worm may hold about 200 µg of larval DNA. If 10⁻⁵ leaks daily, a 100-copy repeat yields about seven templates per tile from 15 mL. That leakage rate is an assumption; no measurement was found.

## Implementation Readiness & Key Constraints
The individual methods are mature; their combination is untested. A 24-month plan costs an estimated $240,000:
- Repeat mining and oligos: $20,000
- Bench work: $75,000
- Human samples and ethics: $50,000
- Dog samples: $45,000
- Strip pilot: $25,000
- Field verification: $25,000

**Go/no-go gates**
1. 10⁶ frame-0 amplicons produce no frame-1 line in 40 cycles.
2. All tiles detect 10 templates per tube in at least 95% of replicates.
3. Paired urine and night blood confirm useful sensitivity.
4. Post-treatment urine shows DNA clearance.
5. Prepatent dog urine contains detectable worm DNA.

Failure at gate 4 or 5 stops that specific claim. Access to well-characterised samples is the main dependency.

## Utility & Purpose
Programmes need to know whether live, DNA-shedding infection remains, not whether someone was once infected. Daytime urine collection removes night teams, needles and blood handling, and it fits schools and clinics. A child with a persistent antigen result could be assessed without another night visit. A reproducible negative across a survey would support stopping mass treatment, while confirmed positives would direct treatment to remaining foci. For Guinea worm, a prepatent result could prioritise tethering and water protection before larvae are released. Immediate users are national elimination programmes, district laboratories, and veterinary teams in countries with infected dogs.

## Potential Applications & Impact
The first use is confirming antigen-positive people in stopping surveys, where the small number of tests limits workload. The second is primary urine screening once sensitivity is established. The geometry can be recalculated for other pathogens with abundant tandem repeats, including schistosomes and *Loa*, giving other antigen programmes a confirmation route. Each target needs its own clearance study, because some parasite DNA may persist after cure.

More broadly, reciprocal framing could make open-tube amplification safer in small laboratories. It turns contamination from an invisible error into a recognisable pattern. If validated, repeat annotation would become a design resource for quality control as well as sensitivity, and open publication would let regional manufacturers adopt it.

## Market/Adoption Feasibility (If Applicable)
Estimated consumables are about $3 per screened person: $0.40 collection, $1.00 beads and probes, $0.90 PCR and $0.70 strip. Confirmation adds roughly $1.20. This may exceed the price of an antigen strip, so savings must come from avoided night work and unnecessary treatment rounds, not the strip alone. One technician could batch 24 samples through a heat block, magnet and small thermocycler. District hubs suit the workflow better than doorstep testing. Adoption requires national evaluation, WHO review and quality-assured production. Starting with confirmation keeps volumes low while evidence accumulates, and non-proprietary components reduce supplier lock-in.

## Risk & Counterarguments
The largest risk is biological: urine may contain too little parasite DNA, particularly in light or adult-only infections. Dead worms might leak DNA for months, so a single positive must not be called active. Frame shifting rejects amplicons, but not contamination by another person's positive urine; sealed collection and extraction blanks remain necessary. Six tiles do not provide six independent biological confirmations. Repeat variants could cause missed tiles, and related worms could cross-react. A negative test does not prove a village is clear without proper survey sampling. Human studies need consent and treatment access; dog collection must prevent chewing, EDTA exposure and prolonged restraint.

## Open Questions & Future Research Directions
How quickly does filarial DNA disappear from urine after effective treatment, and does it differ between dead larvae and dead adults? What fragment lengths occur in infected urine? If most are below 51 bp, 40–45-bp tiles with stronger locked-nucleotide primers should be tested. How early does Guinea worm DNA become detectable, and does shedding vary by month? Further work should compare full voids with 40 mL samples, test pooling after capture rather than diluting urine, and evaluate saliva. Survey statisticians must set stopping thresholds, because existing antigen cut-offs cannot simply be transferred to DNA.

## Novelty Threshold Justification
**Medium Novelty.** Filarial repeat PCR in urine, short-target capture, multi-target confirmation and contamination detection all predate this design. The closest contamination art, [US7914986B2](https://patents.google.com/patent/US7914986B2/en), distinguishes amplicons by annealing temperature. [US8361712](https://patents.justia.com/patent/8361712) notes that primer sites lie near the ends of contaminating amplicons. The new element is a reciprocal pair of tilings on one tandem-repeat circle, in which each frame's interior contains the other's unamplified gap, combined with all-tile closure and melting-capped ladder suppression. One targeted search did not find this mechanism. That is not a freedom-to-operate opinion, and a full patent search remains advisable.

## References & Prior Art Checks
- [WHO profile, prepatent *D. medinensis*](https://www.who.int/publications/i/item/9789240090804)
- [*Brugia* HhaI real-time PCR](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4021971/)
- Recalled, unsearched: Aharonov & Bohm, 1959; Botezatu et al., 2000 (transrenal DNA). Repeat lengths, copy numbers and worm DNA inputs are recalled or estimated.

**Prior art searched** (result summaries reviewed, not full texts; the tool reported shortening queries 1 and 3):
1. "Wuchereria bancrofti cell-free DNA urine detection short fragment repeat PCR transrenal hybridization capture large volume active infection": 1998 urine PCR; paired serum/urine PCR; tuberculosis capture; HhaI PCR.
2. "carryover amplicon contamination discrimination staggered offset primer sets tandem repeat circular tiling assay distinguish true template from amplicon patent": US7914986B2; US8361712.
3. "Dracunculus medinensis prepatent infection dogs diagnostic cell-free DNA urine OR serum detection before worm emergence": TRX/DUF148 serology; WHO profile.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/frame-shifted-repeat-circle-urine-test-for-active-lymphatic-filariasis-and-prepatent-guinea-worm)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-frame-shifted-repeat-circle-urine-test-for-active-lymphatic-filariasis-and-prepatent-guinea-worm)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-frame-shifted-repeat-circle-urine-test-for-active-lymphatic-filariasis-and-prepatent-guinea-worm)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Frame-Shifted-Repeat-Circle-Urine-Test-for-Active-Lymphatic-Filariasis-and-Prepatent-Guinea-Worm.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Frame-Shifted-Repeat-Circle-Urine-Test-for-Active-Lymphatic-Filariasis.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Frame-Shifted-Repeat-Circle-Urine-Test-for-Active-Lymphatic-Filarias.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/FKtg6RYNLogNVTCB2fDoyGv3PbvWSZtu2wr-pwL94XQ)
- [View Implementation Guide on Arweave](https://arweave.net/aEwJzoiHerUZg4YGGpur-AGa0S9eqlHrCvS6ZRv5W9M)

**Suggested Citation:**
> Unpatentable.org (2026). *Frame-Shifted Repeat-Circle Urine Test for Active Lymphatic Filariasis and Prepatent Guinea Worm.* Defensive Publication Series.
> https://unpatentable.org/innovation/frame-shifted-repeat-circle-urine-test-for-active-lymphatic-filariasis-and-prepatent-guinea-worm

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Infectious Disease Control",
  "published": "2026-12-29",
  "arweave_main_tx": "FKtg6RYNLogNVTCB2fDoyGv3PbvWSZtu2wr-pwL94XQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "aEwJzoiHerUZg4YGGpur-AGa0S9eqlHrCvS6ZRv5W9M",
  "value_unlocked": "$0.19B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
