Federated Learning on Integrated Harmonized Multi-Source Health Data for Enhanced Disease Surveillance and Public Health Planning in Uganda: Study design and rationale towards Mpox scope

Bridget Magoba*a, e, Marc Twagirumukiza* d, f, Lars Halvorsen b, Claude Mambo Muvunyi c, Jean Claude Semuto Ngabonziza c, Pascal Coorevits f, Alex Riolexus Ario a, Charles Ruranga e	

*Contributed equally as first authors.

Affiliations

a Uganda National Institute of Public Health, Kampala, Uganda

b edenceHealth NV, EU EHDEN project Data Partner, Kontich, Belgium

c Rwanda Biomedical Center (RBC), Ministry of Health (MoH), Kigali, Rwanda

d College of Medicine and Health Sciences (CMHS), University of Rwanda (UR), Kigali, Rwanda

e Center of Excellence in Data Sciences, University of Rwanda (UR), Kigali, Rwanda

f Faculty of Medicine and Health Sciences, Ghent University, Ghent, Belgium

Corresponding author

Bridget Magoba – PhD Fellow in the BRIDGE NETWORK project. Cell: +256703260439, Email: bridget.magoba@gmail.com

### Abstract

Background: Epidemic-prone diseases such as Mpox and hemorrhagic fevers require timely, privacy-preserving analytics across siloed data sources. In Uganda, heterogeneous disease surveillance, clinical, and laboratory data constrain early warning and public health planning.
Methods: We present the study design and rationale for a federated learning (FL) program built on OMOP Common Data Model (CDM) harmonization and OHDSI tooling. The program comprises: (i) data mapping and Extract, Load, and Transform (ETL) to OMOP-CDM using (WhiteRabbit, Rabbit-In-A-Hat, Usagi tools), (ii) design of privacy-preserving recurrent models trained locally and aggregated securely (secure aggregation, differential privacy), (iii) evaluation against centralized baselines using open FL frameworks (Vantage6, Flower, TensorFlow Federated), and (iv) implementation research focused on usability and adoption with public health teams on real Mpox data.
Results: A problem tree identifies root causes including fragmented data, inconsistent case definitions, and limited analytical capacity, while a theory of change articulates the path from inputs (BRIDGE infrastructure, governance) to outputs (OMOP-mapped datasets, validated FL models, predictive dashboards) and outcomes (earlier signals, improved situational awareness).
Conclusion: Harmonized, federated analytics can strengthen outbreak detection and planning while preserving confidentiality. This manuscript outlines objectives, methods, governance, and evaluation metrics for operationalizing OMOP-based FL in Uganda with a focus on Mpox.

Keywords

OMOP Common Data Model; OHDSI; BRIDGE Network; Uganda; Mpox; Disease surveillance; Federated learning; Secure aggregation; Vantage6; Flower.



### Background

Background: Routine surveillance, laboratory, clinical, and outbreak data in Uganda are distributed across systems with variable interoperability and quality. Similarly, the vast volumes of data routinely collected have raised critical concerns, including data privacy issues, inadequate infrastructure, and fragmented systems such as the eIDSR and Go. Data, OPENMRS, Laboratory Results Dispatch System, paper-based registers, and others [1], [2], [3].  Consequently, inadequate governance structures, resistance to the use of Information and Communication Technology (ICT) systems, and limited skills were reported by Andrew E. A. et al. [4], [5], [6]. This fragmentation leads to asymmetric data access, poor data quality, limited real-time analytics, duplication of effort, and data exposure, thereby undermining health authorities' capacity to make informed public health decisions [6]. 

Literature Review: Nevertheless, prior work in Africa demonstrates the feasibility of harmonizing multi-source health data to the OMOP CDM and enabling federated analytics without centralizing patient-level data, as in the LAISDAR network in Rwanda [7], [8]. The project leveraged the Observational Health Data Sciences and Informatics (OHDSI) initiative to harmonize data across fifteen hospitals in different locations [9]. Building on these precedents and OHDSI/EHDEN best practices, we target Mpox and hemorrhagic fevers as priority use-cases for privacy-preserving prediction and situational awareness.

### Objectives

1) Identify and characterize epidemiological disease-surveillance data and sources to form a holistic public health view; deliver an OMOP-mapped metadata catalog and sensitivity classifications; 2) Design and deploy privacy-preserving, localized recurrent neural networks (RNNs) within a federated architecture for source-specific epidemiological modeling; 3) Compare federated learning versus centralized approaches for outbreak prediction under local legal, ethical, and infrastructure constraints using standardized metrics (discrimination, calibration, privacy, and operational cost); 4) Apply and validate the end-to-end FL system in a real-world case study for Mpox and hemorrhagic fevers, including a user-facing predictive dashboard and usability evaluation with Public health teams.

### Methods and Study Design

## Setting & Data Sources

We will catalogue heterogeneous surveillance and clinical data streams (district reporting, laboratories, case investigations) and harmonize them to OMOP-CDM v5.4. ETL design will employ OHDSI tools (WhiteRabbit for source profiling; Rabbit-In-A-Hat for ETL specifications; Usagi for terminology mapping) with governance tagging and a living metadata catalog.

## Data Harmonization & Quality

Source-to-standard concept mappings will follow OMOP vocabulary conventions; conformance and quality will be assessed using OHDSI diagnostics. Outputs include OMOP-mapped datasets per participating site and a reproducible ETL specification.

## Federated Modeling

We will implement FL using open frameworks (Vantage6, Flower, TensorFlow Federated). Local RNNs for temporal outbreak signals will be trained on-site; model updates will be aggregated using secure aggregation and, where applicable, differential privacy. Comparative baselines will include centralized training on de-identified pooled data when permissible.

## Evaluation & Benchmarks

We will benchmark predictive performance (AUROC, AUPRC, calibration, and timeliness), privacy (formal guarantees or attack-surface analyses), and operations (compute time, bandwidth, administrative overhead). Usability testing with public health teams will assess the value of decision support and factors influencing adoption. We will report model cards and a risk/mitigation register.

## Governance, Ethics, and Security

Data sharing will occur in accordance with local approvals and DUA/SOPs. Privacy-preserving techniques (secure aggregation and feature minimization) and audit trails will be employed. No raw patient-level data leave sites; only model parameters or aggregate indicators are exchanged.

### Results to Date

Figure 1 and Figure 2 summarize the causal gaps and the pathway to impact. These visuals derive from the PhD plan table and were programmatically generated from the uploaded HTML content.


![Figures/Problem Tree.png](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Figures/Problem%20Tree.png)
Figure 1: Problem Tree

![Figures/Theory of Change.png](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Figures/Theory%20of%20Change.png)
Figure 2: Theory of Change




### Discussion

Our approach operationalizes an OMOP-based FL stack suitable for resource-constrained public-health environments. By aligning with OHDSI/EHDEN practices and leveraging open frameworks, we anticipate earlier outbreak signals without centralizing sensitive data. Key risks include data heterogeneity, infrastructure variability, and adoption barriers; these are mitigated through standard vocabularies, phased deployment, and participatory design.

### Conclusion

This study outlines a pragmatic pathway to deploy harmonized, federated analytics for Mpox surveillance and planning in Uganda. The methods, governance model, and evaluation plan are designed for replication in similar settings and diseases of epidemic potential.

### Declarations

Ethics approval and consent to participate

The research project has obtained ethical clearance from IRB Uganda under reference number xxxx/ABCD/2025.

Consent for publication

Not applicable.

### Funding

This work is funded by the BRIDGE NETWORK project – Funded by the European Union under Global Health EDCTP3 (Grant N°101145734 HORIZON-JU-GH-EDCTP3-2023-01-01). Views and opinions expressed are those of the author(s) only and do not necessarily reflect those of Global EDCTP3 nor its members. Neither of the parties can be held responsible for them.

### Authors’ contributions

BB and MT contributed equally to conceptualization, study design, and drafting. LH, CMM, JCSN, PC, and CR provided methodological input, supervision, and critical revisions. All authors read and approved the final manuscript.

### Competing interests

The authors declare that they have no competing interests.

### Data availability

Data generated or analyzed during this study will be available upon reasonable request and subject to governance and ethical approvals.

### Corresponding author

Bridget Magoba – PhD Fellow in BRIDGE NETWORK project. Cell: +256703260439. Email: bridget.magoba@gmail.com

### Acknowledgments

We thank the Uganda National Institute of Public Health (UNIPH) and Ministry of Health, the University of Rwanda (CMHS; Center of Excellence in Data Sciences), Ghent University, edenceHealth NV, and collaborators within the BRIDGE Network. We acknowledge the OHDSI and EHDEN communities for open-source tools, documentation, and training resources.

### References

[1]	S. Benjamin, “The Emerging Public Health Challenges of Data Access in an Era of Globalization,” the-emerging-public-health-challenges-of-data-access-in-an-era-of-globalization/. Accessed: Nov. 05, 2025. [Online]. Available: https://www.nbr.org/publication/the-emerging-public-health-challenges-of-data-access-in-an-era-of-globalization/

[2]	E. Hutchinson, S. Nayiga, C. Nabirye, L. Taaka, and S. G. Staedke, “Data value and care value in the practice of health systems: A case study in Uganda,” Social Science & Medicine, vol. 211, pp. 123–130, Aug. 2018, doi: 10.1016/j.socscimed.2018.05.039.

[3]	Health Information Systems Program Network, “Leveraging DHIS2 for mpox response,” News. Accessed: Apr. 12, 2025. [Online]. Available: https://dhis2.org/mpox-response/

[4]	A. Alunyu et al., “Investigating the Impediments to Accessing Reliable, Timely and Integrated Electronic Patient Data in Healthcare Sites in Uganda:,” in Proceedings of the 14th International Joint Conference on Biomedical Engineering Systems and Technologies, Online Streaming, --- Select a Country ---: SCITEPRESS - Science and Technology Publications, 2021, pp. 522–532. doi: 10.5220/0010266705220532.

[5]	J. Mpango and J. Nabukenya, “A Qualitative Study to Examine Approaches used to Manage Data about Health Facilities and their Challenges: A Case of Uganda”.

[6]	University of Abuja, K. Olorunlogbon Joshua, H. Ibrahim Bisallah, and University of Abuja, “Challenges and Opportunities of Secondary Use of health Data in Developing Countries,” KJSET, vol. 2, no. 1, pp. 176–181, Apr. 2023, doi: 10.59568/KJSET-2023-2-1-22.

[7]	A. Nishimwe et al., “Leveraging artificial intelligence and data science techniques in harmonizing, sharing, accessing and analyzing SARS-COV-2/COVID-19 data in Rwanda (LAISDAR Project): study design and rationale,” BMC Med Inform Decis Mak, vol. 22, no. 1, p. 214, Aug. 2022, doi: 10.1186/s12911-022-01965-9.

[8]	L. Halvorsen et al., “LAISDAR – A federated data network to support COVID-19 research in Rwanda”.

[9]	A. Nishimwe et al., “Leveraging artificial intelligence and data science techniques in harmonizing, sharing, accessing and analyzing SARS-COV-2/COVID-19 data in Rwanda (LAISDAR Project): study design and rationale,” BMC Med Inform Decis Mak, vol. 22, no. 1, p. 214, Aug. 2022, doi: 10.1186/s12911-022-01965-9.



1. Halvorsen L, Descamps F, Houghtaling J, et al. LAISDAR – A federated data network to support COVID-19 research in Rwanda. OHDSI 2021 Global Symposium.

2. Nishimwe A, Ruranga C, Musanabaganwa C, et al. Leveraging artificial intelligence and data science techniques in harmonizing, sharing, accessing, and analyzing SARS‑CoV‑2/COVID‑19 data in Rwanda (LAISDAR Project): study design and rationale. BMC Med Inform Decis Mak. 2022;22:214.

3. OHDSI. OMOP Common Data Model – Overview.

4. OHDSI. OMOP Common Data Model – Specification (v5.4).

5. OHDSI. Software Tools: WhiteRabbit, Rabbit-In-A-Hat, Usagi.

6. Rabbit-In-A-Hat documentation.

7. WhiteRabbit repository.

8. European Health Data & Evidence Network (EHDEN) Portal.

9. Innovative Health Initiative (IHI). EHDEN project factsheet.

10. Moncada‑Torres A, Martin F, Sieswerda M, van Soest J, Geleijnse G. VANTAGE6: an open‑source infrastructure for federated learning.

11. Choudhury A, Volmer L, Martin F, et al. Advancing privacy‑preserving health care analytics and implementation of the Personal Health Train: federated deep learning study.

12. Beutel DJ, Topal T, Mathur A, et al. Flower: A Friendly Federated Learning Research Framework.

13. TensorFlow Federated. Using TFF for federated learning research.

14. Bonawitz K, Ivanov V, Kreuter B, et al. Practical Secure Aggregation for Privacy‑Preserving Machine Learning.

15. Blacketer C, Philofsky M. OMOP CDM ETL Tutorial (OHDSI Symposium 2022).

16. OHDSI European OMOP Initiatives / EHDEN overview (June 2024).