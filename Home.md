# M2-BLIPI Composites Wiki

Welcome to the wiki for the **M2-BLIPI Composites** study, part of the M2-BLIPI research
program at Johns Hopkins University.

> **Status:** The study is in progress. Code, data, and results are not public yet and will
> be released when the research is published. Until then, this wiki describes the project
> only.

---

## About the study

Burkitt lymphoma (BL) is an aggressive B-cell cancer and a major cause of childhood cancer
deaths in malaria-endemic regions of sub-Saharan Africa. The standard prognostic tool, the
Burkitt Lymphoma International Prognostic Index (BL-IPI), uses clinical variables only, so it
cannot reflect biological differences between tumors.

The M2-BLIPI program asks whether tumor metabolism, inferred from gene expression, can add
prognostic information beyond that clinical baseline. This study focuses on one part of that
question: **literature-derived composite metabolic scores**, compact features that summarize
driver-linked metabolic biology. Before scores like these can support a risk model, they have
to be shown to be trustworthy, and this study tests them directly.

## Aims

1. **Rigorous internal validation.** Determine whether the composite scores add prognostic
   information beyond the clinical index, using bias-corrected internal validation and formal
   equivalence testing, and whether the available sample is large enough to detect a
   clinically meaningful gain.
2. **Independent, correctly signed information.** Determine whether each score contributes
   beyond a reference panel of established pathway measures, and whether its direction of
   effect matches the biology it was designed to capture.
3. **Limits of generalization.** Characterize how far the scores can be carried to other
   cohorts, given the clinical information that public BL cohorts record.

## Approach (high level)

- Publicly accessible BL genomic, transcriptomic, and clinical data, used under the terms of
  the originating cohorts.
- Sample-level pathway activity inferred from gene expression with Gene Set Variation
  Analysis (GSVA).
- Survival modeling evaluated with nested cross-validation, with every data-dependent step
  fitted inside the training folds, benchmarked against a clinical-variable-only baseline.
- Analyses stratified by EBV status to separate subgroup-associated signals from
  EBV-associated ones.

## Wiki contents

Pages will be added as the project develops. Planned pages:

- **Background** - Burkitt lymphoma, genetic subgroups, and tumor metabolism
- **Glossary** - terms and abbreviations used across the project
- **Publications** - papers and presentations, added as they appear
- **FAQ** - common questions about the study and its data

## Guidelines for editing this wiki

This wiki is public once the repository is public, and its edit history is permanent. Before
adding anything, check that it contains:

- no patient-level or cohort data
- no unpublished results, figures, or performance numbers
- no internal notes, meeting notes, or student names (unless the person has approved it)
- no credentials, private links, or contact details other than the ones below

## Links

- Program website: <https://sjarso1.github.io/M2-BLIPI-public/>
- Repository: <https://github.com/Jarso-Lab/M2-BLIPI-Composites-public>

## Contact

Samson Jarso, PhD, Applied Biomedical Engineering, Johns Hopkins University.