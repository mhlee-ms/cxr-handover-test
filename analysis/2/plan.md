# Plan: CLEAR: an auditable foundation model for radiology grounded in clinical concepts

- Issue: #2
- Paper path: `recommended/2026-08-19/clear-auditable-cxr-foundation-model/paper.json`
- DOI: https://doi.org/10.1038/s41551-026-01741-4
- Physician focus: Does performance hold on our data, and does it differ between AP and PA? Is any difference due to the imaging technique or to patient condition (severity)?

## Proposed presentation

Dashboard entry, in this order:

1. **Summary card (text).** One-sentence question, cohort size (272 studies, AP 88 / PA 184), and the limits (synthetic-marked, small, no ground-truth severity). Puts the caveat before any number.
2. **Cohort balance (stacked bar).** X: AP vs PA; Y: number of studies, stacked by visit type (emergency, inpatient, outpatient, telemedicine). Visit type is the only available severity proxy, so this shows whether AP is actually the sicker group. It directly addresses "technique vs. severity".
3. **Performance by view (dot plot with 95% bootstrap CI).** X: AUROC for "any abnormal" plus findings with enough cases; Y: AP vs PA as paired dots. Intervals are shown because the small subgroups make point estimates misleading; bars without intervals would suggest false precision.
4. **Stratified comparison (small multiples).** The same metric for AP vs PA within visit-type strata (acute = emergency + inpatient vs. non-acute). If the gap persists inside strata it points to technique; if it vanishes it points to case mix. A table of N per cell sits beside it so thin cells are visible.
5. **Confounder audit (horizontal bar).** Effect size of view position, institution and visit type on prediction errors (e.g., logistic regression of error on these factors, patient-level bootstrap), in the spirit of the paper's confounder identification. Horizontal bars suit long category labels.
6. **Grad-CAM examples (viewer link only).** A few AP/PA false negatives reviewed in the local viewer; no images are stored in the repository.
7. **What we can / cannot conclude (text).** Plain-language box repeating the limits and that recommendations need physician review.

## Open questions

1. Which severity proxy is acceptable: visit type (emergency/inpatient = acute), number of labels per study, or something else you can define? The database has no direct severity score.
2. Should we evaluate the current torchxrayvision DenseNet (as in the CXR Lens viewer) rather than CLEAR itself? CLEAR weights are not assumed to be available.
3. Which findings matter most? Single-label counts are small (Nodule: 6 PA, 1 AP), so should we focus on "any abnormal" plus Infiltration and Atelectasis?
4. Should the decision threshold be fixed in advance (pooled) or set per view?
5. May we treat studies from the same patient as repeated measures (153 patients, 272 studies) and bootstrap by patient?
