
# References and Source Notes

[Back to the main README](../README.md)

**Links and access information last checked:** August 30, 2026

> This folder provides a concise public index of sources that support the datasets and high-level concepts discussed in this repository. It is not the complete bibliography of a finished manuscript.

## Purpose and Boundaries

The references collected here serve three purposes:

1. direct readers to authoritative information about the datasets;
2. identify selected methodological sources behind the public discussion of physiological signals, calibration, and uncertainty; and
3. make clear which source supports which part of the repository.

This folder does not contain copyrighted article PDFs, licensed datasets, participant data, internal Evidence Notes, detailed experimental protocols, confidential patent material, or a complete unpublished manuscript bibliography.

Inclusion of a source means that it supports a dataset description or a high-level research concept. It does **not** mean that every procedure in that source has been adopted as the final method of this ongoing study.

## Dataset Sources

### DROZY

**Primary citation**

Q. Massoz, T. Langohr, C. François, and J. G. Verly, “The ULg Multimodality Drowsiness Database (called DROZY) and examples of use,” in *Proceedings of the 2016 IEEE Winter Conference on Applications of Computer Vision (WACV)*, 2016. [DOI: 10.1109/WACV.2016.7477715](https://doi.org/10.1109/WACV.2016.7477715)

**Role in this repository**

DROZY is identified as the primary dataset for the current high-level vision–physiological forecasting study. This repository does not redistribute the dataset or change its provider’s terms.

**Authoritative records**

- [University of Liège ORBi record](https://orbi.uliege.be/handle/2268/191620)
- [DROZY official information page](https://www.drozy.uliege.be/)
- [Data availability statement in this repository](../DATA_AVAILABILITY.md#drozy)

### YawDD

**Primary citation**

S. Abtahi, B. Omidyeganeh, S. Shirmohammadi, and B. Hariri, “YawDD: A yawning detection dataset,” in *Proceedings of the 5th ACM Multimedia Systems Conference*, pp. 24–28, 2014. [DOI: 10.1145/2557642.2563678](https://doi.org/10.1145/2557642.2563678)

**Role in this repository**

YawDD has a limited auxiliary role as a Cross-dataset Visual Robustness Check (CVRC). It is not presented as physiological, full multimodal, clinical, or real-driving validation.

**Authoritative records**

- [ACM Digital Library record](https://dl.acm.org/doi/10.1145/2557642.2563678)
- [QUALINET dataset description and access listing](https://qualinet.github.io/databases/video/yawdd_a_yawning_detection_dataset/)
- [Data availability statement in this repository](../DATA_AVAILABILITY.md#yawdd)

## Selected Methodological Background

### Heart-rate variability measurement and interpretation

Task Force of the European Society of Cardiology and the North American Society of Pacing and Electrophysiology, “Heart rate variability: Standards of measurement, physiological interpretation, and clinical use,” *Circulation*, vol. 93, no. 5, pp. 1043–1065, 1996. [DOI: 10.1161/01.CIR.93.5.1043](https://doi.org/10.1161/01.CIR.93.5.1043)

This consensus report is listed as foundational background for the responsible measurement and interpretation of heart-rate variability. Its inclusion does not turn the present work into a clinical study or support a medical-diagnosis claim.

### Predictive confidence and calibration

C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, “On Calibration of Modern Neural Networks,” in *Proceedings of the 34th International Conference on Machine Learning*, PMLR, vol. 70, pp. 1321–1330, 2017. [Official PMLR record](https://proceedings.mlr.press/v70/guo17a.html)

This paper provides background for the repository’s explanation that predictive accuracy and confidence quality are different questions. It is cited for the general concept of calibration; its specific experiments or calibration method should not be assumed to be the final procedure used in the current study.

## Citation and Evidence Policy

Public references in this repository follow these principles:

- prefer original publications, official institutional records, and publisher pages;
- distinguish a dataset description from permission to obtain or redistribute its files;
- distinguish background literature, planned analyses, and observed results;
- use a source only for claims that it directly supports;
- avoid presenting targets, hypotheses, or cited prior results as findings of this project;
- interpret cross-dataset evidence only within the stated role of each dataset; and
- update citations and links when public methods or approved results are added.

Readers should verify current access conditions, licenses, versions, and required citation formats at the authoritative source.

## Materials Not Hosted Here

This folder intentionally excludes:

- copies of journal or conference PDFs;
- DROZY, YawDD, or files derived from identifiable participant data;
- internal literature-review tables, Evidence Notes, decision packages, and research logs;
- unpublished implementation details, exact configurations, thresholds, and model checkpoints;
- provisional or unapproved experimental results; and
- confidential patent claims or technical specifications.

## Related Repository Documents

- [Current Research Overview](../docs/02_current_research_overview.md)
- [Statistics and Personalization](../docs/03_statistics_and_personalization.md)
- [Evaluation Principles](../docs/04_evaluation_principles.md)
- [Scope and Limitations](../docs/05_scope_and_limitations.md)
- [Data Availability](../DATA_AVAILABILITY.md)
- [Project Status](../PROJECT_STATUS.md)

The reference list may expand after the research, publication, licensing, privacy, and intellectual-property review for a public release has been completed.
