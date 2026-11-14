# Data Availability

[Korean](./DATA_AVAILABILITY_KO.md) · [Back to README](./README.md)

**Access information last checked:** August 30, 2026

> I do not share raw participant data, face videos, body-signal recordings, or processed research datasets in this repository. Please get the data directly from its providers and follow their current terms of use.

## At a Glance

| Dataset | Role in My Research | Included Here? | Where to Find It |
|---|---|---|---|
| **DROZY** | Main dataset for forecasting with visual and physiological signals (measurements from the body) | **No** | University of Liège website and ORBi record |
| **YawDD** | Used only to check visual features across different datasets | **No** | Dataset access page and original research paper |

This repository does not give anyone permission to download, use, change, or share either dataset. Those rights depend on the data providers' terms.

## The ULg Multimodality Drowsiness Database (DROZY)

### How I Use It

DROZY is the main dataset for my current research on forecasting drowsiness with visual and physiological signals. **Multimodality** means that a dataset contains more than one type of signal. Using DROZY in my research does not change the rules set by its owner.

### Official Sources and Access

- [DROZY official website — University of Liège](https://www.drozy.uliege.be/)
- [DROZY record and files — University of Liège ORBi](https://orbi.uliege.be/handle/2268/191620)
- [DROZY research paper (DOI)](https://doi.org/10.1109/WACV.2016.7477715)

The ORBi record provides a compressed dataset and a separate DROZY license agreement. Before downloading or using the files, readers should check the latest agreement and the repository's terms. A **license agreement** explains the conditions for using the data.

According to the official DROZY website, the database has been available through ORBi since 2018. Some files are not included in the download. Because of storage limits, the package leaves out raw near-infrared intensity and range images. Near-infrared imaging uses light just beyond what our eyes can see. Intensity images record the strength of the light, while range images record distance information. Encoded intensity videos are included, but some test recordings are missing. Readers should check the official documentation instead of assuming every signal type or recording is complete.

### How to Cite DROZY

Please cite the dataset creators' WACV 2016 paper. Also follow any additional credit requirements in the license agreement and ORBi record.

## A Yawning Detection Dataset (YawDD)

### How I Use It

YawDD has a limited supporting role in my research. I use it only for a **Cross-dataset Visual Robustness Check (CVRC)**. This means checking whether selected visual features remain useful when the recordings come from a different dataset. It does not test every part of my forecasting system.

I do not use YawDD as evidence for physiological-signal forecasting, audio testing, full multimodal testing, clinical testing, or performance during real driving. The dataset description says its videos were recorded while the vehicles were parked.

### Information and Access

- [YawDD description and access information — QUALINET Databases](https://qualinet.github.io/databases/video/yawdd_a_yawning_detection_dataset/)
- [YawDD original research paper (DOI)](https://doi.org/10.1145/2557642.2563678)

The QUALINET page explains where to find the dataset and names its original authors at the University of Ottawa. Download links and access rules may change. Before getting or using the files, readers should check their current availability, terms, and citation requirements.

### How to Cite YawDD

Please cite the original ACM MMSys 2014 paper by Abtahi, Omidyeganeh, Shirmohammadi, and Hariri. Follow any other rules given by the data provider or hosting organization.

## What I Do Not Include

I do not put the following materials in this public repository:

- Original DROZY or YawDD dataset archives
- Copies from third-party sites such as Kaggle, GitHub, or cloud drives
- Raw face images, videos, physiological recordings, or participant information
- Extracted video frames, short analysis windows, participant IDs, or label files
- Processed features or model input arrays made from participant data
- Lists showing how participants were divided into training, validation, and test groups, if those lists could reveal restricted information
- Saved model states (**checkpoints**) or numerical representations (**embeddings**) made from identifiable participant data
- Artificial (**synthetic**) data presented as if it came from real observations

These rules also apply to Git history, Releases, Issue attachments, and large-file storage. I do not use those features to share excluded materials.

## Why I Do Not Redistribute the Datasets

### Provider Rules and Licenses

Outside research organizations created and distribute these datasets. They decide who may access and use them. A public GitHub repository cannot replace the process of accepting their terms.

### Participant Privacy

Both datasets contain information about people, including face recordings. DROZY also contains physiological measurements. Permission to use data for research does not automatically mean permission to post participant-level records in an unrelated public repository.

### Reliable Research

Directing readers to official sources lowers the risk of using incomplete, changed, outdated, or incorrectly labeled copies. It also helps readers find the provider's notes about dataset versions and required citations.

## Responsibilities of Data Users

If you want to use either dataset, you are responsible for these steps:

1. Get the files from an authorized source.
2. Read and accept the current license or terms of use.
3. Check whether your school or institution requires an ethics or data-security review.
4. Protect participant information and limit who can access it.
5. Cite the dataset and related papers correctly.
6. Check the dataset version, missing files, labels, and limits of each signal type.
7. Do not share original or processed participant data without permission.

Opening a GitHub Issue in this repository does not give you a right to receive dataset files from me.

## My Own Project Materials

The ISEF Quad Chart shown in this repository is a personal project document that I chose to share. It is not part of DROZY or YawDD. Sharing this chart does not give permission to reuse those datasets or other participant images.

## Materials I May Share Later

In the future, I may add educational examples that do not identify participants, synthetic-data demonstrations, summary tables, or public scripts. I will consider doing so only after checking privacy, license, publication, and intellectual-property requirements. **Intellectual property** includes rights related to creative work and inventions.

If I release any of these materials, I will label them clearly as one of the following:

- Synthetic data made for teaching or demonstration
- Summary or derived results that do not contain participant-level records
- Public code that requires users to obtain the original datasets separately
- Research results that have been reviewed for public release, with their evidence and limits explained

## Related Documents

- [Project Status](./PROJECT_STATUS.md)
- [Current Research Overview](./docs/02_current_research_overview.md)
- [Evaluation Principles](./docs/04_evaluation_principles.md)
- [Research Scope and Limitations](./docs/05_scope_and_limitations.md)
