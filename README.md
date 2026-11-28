<div align="center">

<img src="assets/banner.svg" alt="Abdur Rahman Siam — explainable AI, digital health, multimodal sensing and cybersecurity researcher" width="100%">

[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--5904--9477-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-5904-9477)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdur%20Rahman%20Siam-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rahman-siam-86a705353)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=3IRGku4AAAAJ)
[![Instagram](https://img.shields.io/badge/Instagram-siamabdurrahman-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/siamabdurrahman)
[![Facebook](https://img.shields.io/badge/Facebook-Profile-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/Sultan.Murad.04/)
[![Open to](https://img.shields.io/badge/Open%20to-PhD%20%C2%B7%20Research%20Roles-0B1F3A?style=flat-square)](#open-to)
[![Based at](https://img.shields.io/badge/Based%20at-Canterbury%20Christ%20Church%20University-10394F?style=flat-square)](https://www.canterbury.ac.uk)

[Research](#research-interests) · [Selected work](#selected-work) · [Publications](#publications) · [Methods](#methods-and-tools) · [Experience](#experience-and-education) · [Contact](#open-to)

</div>

---

> **Abstract.** I am an early-career researcher building interpretable, privacy-aware machine-learning systems for physiological sensing, rehabilitation and secure connected environments. My work emphasises rigorous evaluation, transparent limitations and human oversight wherever models operate in clinically or operationally sensitive settings.

## Research interests

| Trustworthy and explainable AI | Multimodal physiological sensing | Secure and private health systems |
| :--- | :--- | :--- |
| SHAP for structured sensor models<br>Grad-CAM for medical imaging<br>Model cards and documented limitations | EEG, EMG, IMU and force-plate fusion<br>Remote and intelligent gait assessment<br>Participant-independent evaluation | Privacy-preserving machine learning<br>IoT threat detection and governance<br>Human-in-the-loop decision support |

## Selected work

| Study | Approach and evidence | Artefacts |
| :--- | :--- | :--- |
| **Multimodal gait assessment for telerehabilitation**<br><sub>MSc research · ongoing</sub> | Participant-independent modelling of gait speed and BMI classes from EEG, EMG, IMU and force-plate data. 51 participants, four sensing modalities, deterministic subject-wise five-fold validation with training-fold-only preprocessing, and SHAP explanations. | <sub>Repository is private while the work is unpublished. Details available on request.</sub> |
| **Explainable brain tumour classification**<br><sub>Deep learning · medical imaging</sub> | Custom CNN versus MobileNetV2 transfer learning on 5,450 MRI images with a stratified 70/15/15 split. MobileNetV2 reached 93.64% test accuracy and 0.9858 ROC AUC, cutting false negatives from 120 to 19. Grad-CAM is used as a qualitative aid only. | [Repository](https://github.com/siamabdurrahman/explainable-brain-tumour-mri) · [Model card](https://github.com/siamabdurrahman/explainable-brain-tumour-mri/blob/main/MODEL_CARD.md) |
| **Slow eye movement detection**<br><sub>Biosignal classification · preprint</sub> | K-nearest-neighbour classification of slow and non-slow eye movements, comparing k from 1 to 25. The selected five-neighbour model reached 0.870 accuracy on the supplied fixed split. | [Repository](https://github.com/siamabdurrahman/slow-eye-movement-knn) · [Preprint](https://doi.org/10.36227/techrxiv.176704421.12448344) |
| **Applied AI and data intelligence**<br><sub>Coursework portfolio</sub> | Notebooks on healthcare classification, PCA, image analysis and explainable machine learning from the AI for Data Intelligence module. | [Repository](https://github.com/siamabdurrahman/applied-ai-data-intelligence) |

## Current research

**Explainable multimodal gait analysis.** My principal MSc project investigates EEG, EMG, IMU and force-plate representations for remote gait assessment. It compares conventional machine-learning models with 1D-CNNs under subject-wise validation and explains random-forest models with SHAP.

**Privacy-preserving IoT security.** I am developing a closed-loop research framework that connects explainable threat detection, data governance, human-in-the-loop decision support and guardrailed LLM-assisted remediation, with verification, rollback and auditable escalation.

## Research practice

- **Participant-independent evaluation.** Subject-wise folds and preprocessing fitted on training data only, so reported performance is not inflated by leakage.
- **Explanations as evidence, not decoration.** Attribution methods are reported with their limits and are not treated as proof of causal or clinical importance.
- **Documented limitations.** Model cards, scope statements and responsible-use notes accompany public projects.
- **Reproducibility.** Pinned requirements, deterministic splits and machine-readable `CITATION.cff` files.

## Publications

| Year | Output | Type |
| :--- | :--- | :--- |
| 2026 | **Siam, A. R.** *A survey of recent graph-based methods for skeleton-based action recognition.* Journal of Advanced Artificial Intelligence, Engineering and Technology, 2(1). [doi:10.56147/aaiet.2.1.11](https://doi.org/10.56147/aaiet.2.1.11) | Journal article |
| 2025 | **Siam, A. R.** *Slow Eye Movement Detection Using K-Nearest Neighbour Classification.* TechRxiv. [doi:10.36227/techrxiv.176704421.12448344](https://doi.org/10.36227/techrxiv.176704421.12448344) | Preprint |

## Methods and tools

| | |
| :--- | :--- |
| **Languages** | Python · MATLAB · SQL · C · Java |
| **Machine learning** | Logistic regression · SVM · random forest · XGBoost · KNN · CNN · 1D-CNN |
| **Feature analysis** | PCA · PLS · ANOVA · mRMR · SHAP · Grad-CAM |
| **Security** | Threat modelling · network traffic analysis · digital forensics · GDPR and data governance |
| **Systems** | Linux · TCP/IP · DNS · DHCP · MikroTik · Cisco Packet Tracer · GNS3 |
| **Environment** | Jupyter · scikit-learn · TensorFlow |

## Experience and education

**Research Assistant**, Canterbury Christ Church University
Testing and usability assessment for a 3D telerehabilitation system. Research data handling, Python-based technical support and evaluation planning across brain activity, muscle activity, inertial sensing and ground-force measurements.

**MSc Cybersecurity Technology (with Distinction)**, Canterbury Christ Church University · awarded November 2026

**BEng Computer Science and Technology**, Changzhou University · CGPA 4.6/5.0 (93%)
Jiangsu Province Scholarship · Jiangsu Outstanding International Student Scholarship · Dean's List across four semesters · Lean Six Sigma Yellow Belt

## Open to

PhD, research-assistant and research-oriented industry roles in trustworthy AI, generative AI in healthcare, multimodal physiological sensing, intelligent rehabilitation, privacy-aware machine learning and secure IoT systems.

For collaboration or research discussion, reach me on [LinkedIn](https://www.linkedin.com/in/abdur-rahman-siam-86a705353), or find my work on [ORCID](https://orcid.org/0009-0002-5904-9477) and [Google Scholar](https://scholar.google.com/citations?hl=en&user=3IRGku4AAAAJ).
