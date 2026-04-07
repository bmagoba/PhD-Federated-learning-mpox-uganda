Federated Learning on Integrated Harmonized Multi-Source Data for Enhanced Disease Surveillance and Public Health Planning in Uganda: Study design and rationale towards Mpox scope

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
Methods: We present the study design and rationale for a federated learning (FL) program built on Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM) harmonization and Observational Health Data Sciences and Informatics (OHDSI) tooling. The program comprises: (i) data mapping and Extract, Load, and Transform (ETL) to OMOP-CDM using (WhiteRabbit, Rabbit-In-A-Hat, Usagi tools), (ii) design of privacy-preserving recurrent models trained locally and aggregated securely (secure aggregation, differential privacy), and (iii) implementation research focused on usability and adoption with public health teams on real Mpox data which is evaluated against a centralized baseline using FL frameworks (Vantage6, Flower, TensorFlow Federated).
Results: A problem tree identifies root causes, including fragmented data, inconsistent case definitions, and limited analytical capacity, while a theory of change articulates the path from inputs (BRIDGE infrastructure, governance) to outputs (OMOP-mapped datasets, validated FL models, predictive dashboards) and outcomes (earlier signals, improved situational awareness).
Conclusion: Harmonized, federated analytics can strengthen outbreak detection and planning while preserving confidentiality. This manuscript outlines objectives, methods, governance, and evaluation metrics for operationalizing OMOP-based FL in Uganda with a focus on Mpox.

Keywords

OMOP Common Data Model; OHDSI; BRIDGE Network; Uganda; Mpox; Disease surveillance; Federated learning; Secure aggregation; Vantage6; Flower.

### Background

Routine surveillance, laboratory, clinical, and outbreak data in Uganda are distributed across systems with variable interoperability and quality. Similarly, the vast volumes of data routinely collected have raised critical concerns, including data privacy issues, inadequate infrastructure, and fragmented systems such as the eIDSR and Go. Data, OPENMRS, Laboratory Results Dispatch System (RDS), paper-based registers, and others [1], [2], [3].  Consequently, Andrew E. A. et al. [4], [5], [6] reported inadequate governance structures, resistance to the use of Information and Communication Technology (ICT) systems, and limited skills. This fragmentation leads to asymmetric data access, poor data quality, limited real-time analytics, duplication of effort, and data exposure, thereby undermining health authorities' capacity to make informed public health decisions [4]. 
Nevertheless, a study conducted by Pedro et al. [7] established a federated learning infrastructure across nine cohort studies in the Netherlands on cognitive decline and dementia. They employed the OMOP CDM for data mapping and harmonization across all cohorts, including the use of Observational Health Data Sciences and Informatics (OHDSI) tools for data standardization and medical vocabulary identification. The study successfully integrated OMOP CDM, clearly demonstrating standardized semantics and structures, and conducted successful data analysis in a decentralized setting, extending interoperability; however, there was a need to apply the ETL process to a real-world dataset to improve the available vocabularies.
Additionally, prior work in Africa demonstrates the feasibility of harmonizing multi-source health data to the OMOP CDM and enabling federated analytics without centralizing patient-level data, as in the LAISDAR network in Rwanda [5], [6]. The project leveraged the OHDSI initiative to harmonize data across fifteen hospitals in different locations [7]. Building on these precedents and OHDSI/EHDEN[8] best practices, we target Mpox and hemorrhagic fevers as priority use-cases for privacy-preserving prediction and situational awareness. 
Therefore this study aims to: 1) Identify and characterize heterogeneous data sources to form a holistic public health view; deliver an OMOP-mapped metadata catalog and sensitivity classifications; 2) Design and deploy privacy-preserving, localized recurrent neural networks (RNNs) within a federated architecture for source-specific epidemiological modeling; 3) Implement and validate the end-to-end FL system in a real-world case study for Mpox, including a user-facing predictive dashboard, comparison with a centralized baseline, and usability evaluation with Public health teams.

### Methods and Study Design

## Study design

This study employs a multi-site observational study design, typical for a federated learning setting. 

## Setting & Data Sources

The study will be conducted in Uganda, located in the Eastern part of Africa. Uganda is a landlocked country bordered by Kenya to the east, South Sudan to the North, the Democratic Republic of Congo (DRC) to the West, Rwanda to the South-West and Tanzania to the South. Uganda is divided into four main administrative regions, 17-sub-regions, and 135 districts[9] as shown in Figure 1.

![Figure 1 - Map of Uganda](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Figures/Figure%201%20-%20Map%20of%20Uganda.png)

We will catalogue heterogeneous surveillance, laboratory, and clinical data streams (district reporting, laboratories, case investigations). Data sources including disease surveillance (electronic Integrated Disease Surveillance and Response (eIDSR) and Go.data) for case notification, case investigation, contact tracing data. The second data source is the laboratory which includes the Results Dispatch system (RDS) for laboratory results and Genomics. The third is the electronic medical records (eMR) system known as eAfya. Additionally, this study will integrate mobility data form Meta on people travel patterns and metrological data from European Centre for Medium-Range Weather Forecasts (ECMWF).
The data sources will be harmonized to OMOP-CDM v5.4. OMOP is an open community data standard designed to standardize the structure observational health data from a wide variety of sources supporting evidence-based analytics. The OMOP CDM is publicly maintained and available[10], [11]. The Extract, Transform, Load (ETL) design will employ OHDSI tools (WhiteRabbit for source profiling; Rabbit-In-A-Hat for ETL specifications; Usagi for terminology mapping) with governance tagging and a living metadata catalog. According to Pedro et al[12], “an ETL process focuses on providing a framework that assists in extracting the data from the source, transforming the information to the correct format and loading the data into the common data model”. This study will the WhiteRabbit to perform a scan of the data sources, providing detailed information on the tables, fields, and values. The scan will then generate a report that can be used as a reference when designing the ETL. This will be followed by the use of Rabbitinahat to read the scanned report through a graphical user interface to allow the user connect to the tables and columns within the CDM. Therefore producing documentation for the ETL process (designs the ETL mapping) [13]. Additionally, the study will employ Usagi (A Japanese word to mean rabbit) for mapping codes from the source system into standard terminologies such as SNOMED, ICD11. Source codes from local systems or datasets that need mapping are loaded in Usagi and a Usagi map is created[14].

## Data Harmonization & Quality

Source-to-standard concept mappings will follow OMOP vocabulary conventions; ETL scripts will be extracted from the standardized data across all the client nodes using R software. The scripts are then run in each of the client node databases thereby filling OMOP CDM with data at the source. This will ensure conformance and quality will be assessed using OHDSI diagnostics. Data quality after OMOP will be assessed through metrics including: 1) completeness – to check if a data value exists, 2) consistency or plausibility – are the data values believable, 3) conformance to OMOP standard – to confirm if the data values adhere to the standards and formats[15]. The outputs at this stage include OMOP-mapped datasets per client node and a reproducible ETL specification.

## Federated Modeling

We will implement FL using open frameworks (Vantage6, Flower, TensorFlow Federated). The study will employ TensorFlow Federated, an open-source machine learning framework for decentralized data. It enables experimentation with FL algorithms on data by defining federated computations, handling data distributions, and aggregating model updates [16]. Similarly, TensorFlow allows writing federated learning algorithms through creating two types of computations, such as the federated learning process - showing how the models are updated, and the client update function – defining how each client performs local training. Even though TensorFlow has advantages such as flexibility and open source, it also has challenges such as complexity, which requires both machine learning and distributed computing principles, as well as being resource-intensive [17].
The study will also employ the Flower framework with TensorFlow. According to [18], “Flower offers a stable, language and ML framework-agnostic implementation of the core components of an FL system.” Flower also supports extending implementations to mobile and edge devices. In this study, integrating mobility data will require the use of this framework. This study will be conducted in real-world settings and datasets; the use of Flower will enable this implementation. Additionally, Flower can enable federated learning on large-cohort datasets and heterogeneous data [19]. It is divided into global and local components: the global level is handled on the server side, while the local level is handled on the client side.
Alongside Flower, the study will employ the Vantage6 framework. It is an open-source priVAcy-preserviNg federaTed learning infrastructurE for Secure Insight eXchange without sharing raw data (with the capitalized words forming Vantage6). First, this study will employ vantage6 to enable the delivery of algorithms to local sites and the collection of aggregated results. Also, Vantage6 provides security and control at the local sites, including managing users, organizations, and collaborations. Secondly, Vantage6 infrastructure is fundamental to autonomy, heterogeneous data management, and flexibility, given that the data sources in this study have different characteristics [20], [21].
Similarly, Arturo et al. [21] described the architectural design and application of Vantage6 in cancer observational data in the Netherlands. The study revealed that data remains local at the source and end-to-end encryption ensures privacy. Also, the study demonstrated real-world applicability for survival analysis across countries and logistic regression on vertically partitioned datasets. However, the study was limited by complex implementation, including significant gaps such as unstandardized OMOP data, a lack of integrated data quality assessment, and limited availability of FL algorithms.  
The study will train local RNNs, with each participating client training the model on their dataset for temporal outbreak signals and time-series analytics; model updates will be aggregated securely via the FedAvg algorithm and, where applicable, differential privacy. Similarly, to address heterogeneous data sources, the Federated Proximal (FedProx) algorithm will be used, the SCAFFOLD algorithm to prevent client drift during model training, Federated Knowledge Distillation to reduce computational costs by submitting logits rather than model weights, and personalization for each participating client or node. Comparative baselines will include centralized training on de-identified pooled data when permissible.

## Evaluation & Benchmarks

We will benchmark predictive performance using the following metrics: Area under the Receiver Operating Characteristic Curve (AUROC), Area under the precision-recall–Recall Curve (AUPRC), calibration, timeliness, privacy (formal guarantees or attack-surface analyses), and operations (compute time, bandwidth, administrative overhead). Usability testing with public health teams will assess the value of decision support and factors influencing adoption. We will report model cards and a risk/mitigation register.

## Governance, Ethics, and Security

Data sharing will occur in accordance with local approvals, Data User agreements (DUAs), and standard Operating procedures (SOPs). Privacy-preserving techniques (secure aggregation and feature minimization) and audit trails will be employed. No raw patient-level data will leave sites; only model parameters or aggregate indicators are exchanged.
Ethical clearance to conduct the study will be obtained from the Uganda School of Public Health Ethics Committee (SPHREC), serving as the Institutional Research Board (IRB).

### Results to Date

Figure 2 and Figure 3 summarize the causal gaps and the pathway to impact. These visuals are derived from the PhD plan table.


![Figure 2/Problem Tree.png](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Figures/Problem%20Tree.png)
Figure 2: Problem Tree

Figure 2 above shows the problem tree, which identifies fragmented data systems that limit timely, privacy-preserving analytics as the central problem the study will focus on. The problem is driven by data heterogeneity, privacy and legal restrictions, poor infrastructure, and limited technical capacity, resulting in delayed outbreak detection, poor outbreak prediction, weak public health response, and insufficient disease surveillance systems.

![Figure 3/Theory of Change.png](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Figures/Theory%20of%20change%20V2.png)
Figure 3: Theory of Change

The Theory of Change (ToC) in Figure 3 illustrates how the interventions will lead to the anticipated change. The ToC shows the pathway from inputs. Activities, outputs, outcomes, and impact, including the assumptions and risks. At the input level, the study will leverage the existing Mpox data sources, such as the electronic Integrated Disease Surveillance and Response (eIDSR), Go.Data, electronic Health Records (eHR), Laboratory results dispatch system, and the Mpox genomics data. Additionally, the study will integrate mobility data from Meta and meteorological data from the European Center for Medium-Range Weather Forecasts (ECMWF). The study will also draw on financial and technical resources from the BRIDGE NETWORK. These inputs will enable activities such as 1) Map existing Mpox data systems, 2) Harmonize the data sources to OMOP CDM, 3) Design, optimize, and deploy a privacy-preserving FL model, 4) Train data managers and ICT staff on model training as well as stakeholder engagement.
The activities are expected to produce outputs such as: 1) metadata catalog and sensitivity classification report, 2) OMOP-mapped datasets, 3) Validated RNN models and performance reports, 4) Predictive dashboard and policy recommendations. The study outputs will lead to short- and medium-term outcomes, not limited to: 1) improved data harmonization and interoperability, 2) increased institutional readiness for privacy-preserving analytics, 3) increased confidence in data sharing and collaboration across multiple institutions, and 4) policy briefs for FL scaling. Eventually, the short- and medium-term outcomes contribute to the study's long-term impact, including sustainable, secure national data systems that enable early detection of infectious diseases, strengthened data-driven public health decision-making, and enhanced research capacity through FL analytics. The ToC is guided by assumptions such as stakeholder willingness to collaborate and share data for model training, supportive data governance and ethical frameworks, and adequate technical infrastructure. 

### Discussion

This study aims to design and deploy a federated learning architecture for distributed Mpox data sources using OMOP-standardized data to enhance disease surveillance and public health response. Our approach operationalizes an OMOP-based FL stack suitable for resource-constrained public-health environments. By aligning with OHDSI/EHDEN[22] practices and leveraging open frameworks, we anticipate earlier outbreak signals without centralizing sensitive data. Similarly, we will have multi-institutional collaboration through the Innovative Health Initiative (IHI), which will foster trust and enable access to large datasets [23]. 
Existing studies in FL have focused on COVID-19, chest X-ray images, Tuberculosis, Malaria, HIV, and Ebola [24], [25], [26], [27], whereas this study will focus on Mpox, which remains underexplored. Nevertheless, several Mpox in FL studies were conducted on image data type-skin lesions to classify and diagnose cases; no clinical comparison was done, as well as application on centralized systems[28], [29], [30]. Therefore, this study will focus on the privacy-preserving feature using FL across distributed data sources, using real-world data in Uganda. Additionally, the study will employ OMOP CDM standards to harmonize data across the participating data sources, using open-source tools such as OHDSI tools, Flower, TensorFlow, and Vantage6 as described in the methods section.
The study key risks include data heterogeneity, infrastructure variability, and adoption barriers; these are mitigated through standard vocabularies, phased deployment, and participatory design. The expected impact of the study is improved public health response and early outbreak detection. The study recommends future scalability of the FL model at the cross-country level and its applicability to other disease conditions, including non-communicable and other infectious diseases.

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
[4]	University of Abuja, K. Olorunlogbon Joshua, H. Ibrahim Bisallah, and University of Abuja, “Challenges and Opportunities of Secondary Use of health Data in Developing Countries,” KJSET, vol. 2, no. 1, pp. 176–181, Apr. 2023, doi: 10.59568/KJSET-2023-2-1-22.
[5]	A. Nishimwe et al., “Leveraging artificial intelligence and data science techniques in harmonizing, sharing, accessing and analyzing SARS-COV-2/COVID-19 data in Rwanda (LAISDAR Project): study design and rationale,” BMC Med Inform Decis Mak, vol. 22, no. 1, p. 214, Aug. 2022, doi: 10.1186/s12911-022-01965-9.
[6]	L. Halvorsen et al., “LAISDAR – A federated data network to support COVID-19 research in Rwanda”.
[7]	A. Nishimwe et al., “Leveraging artificial intelligence and data science techniques in harmonizing, sharing, accessing and analyzing SARS-COV-2/COVID-19 data in Rwanda (LAISDAR Project): study design and rationale,” BMC Med Inform Decis Mak, vol. 22, no. 1, p. 214, Aug. 2022, doi: 10.1186/s12911-022-01965-9.
[8]	“European Health Data Evidence Network,” ehden.eu. Accessed: Apr. 07, 2026. [Online]. Available: https://www.ehden.eu/
[9] Government of Uganda, “National Population and Housing Census 2024 final report.” Uganda Bureau of Statistics, Kampala, Dec. 2024. Accessed: Mar. 27, 2026. [Online]. Available: file:///C:/Users/Anna%20Jammeh/Documents/Bridget%20backup%20-%202025/Bridget/PhD/Manuscripts%20-%20Publications/Research%20articles/National-Population-and-Housing-Census-2024-Final-Report-Volume-1-Main.pdf
[10] HL7 International, “FHIR to OMOP FHIR IG,” Informative. Accessed: Mar. 27, 2026. [Online]. Available: https://build.fhir.org/ig/HL7/fhir-omop-ig/en/
[11] OHDSI, “Standardized Data: The OMOP Common Data Model,” Data Standardization. Accessed: Mar. 27, 2026. [Online]. Available: https://www.ohdsi.org/data-standardization/
[12] P. Mateus et al., “Data harmonization and federated learning for multi-cohort dementia research using the OMOP common data model: A Netherlands consortium of dementia cohorts case study,” Journal of Biomedical Informatics, vol. 155, Jul. 2024, doi: 10.1016/j.jbi.2024.104661.
[13] OHDSI and maximmoinat, “White Rabbot,” ETL Best Practices. Accessed: Mar. 27, 2026. [Online]. Available: https://www.ohdsi.org/web/wiki/doku.php?id=documentation:software:whiterabbit
[14] OHDSI, “Usagi,” Usagi. Accessed: Mar. 27, 2026. [Online]. Available: https://www.ohdsi.org/web/wiki/doku.php?id=documentation:software:usagi
[15] W. Andrew and B. Clair, “Data Quality.” OHDSI, n.d. Accessed: Mar. 27, 2026. [Online]. Available: https://www.ohdsi.org/wp-content/uploads/2019/09/2-Plenary-1-OMOP-DQ-Clair-Andrew.pdf
[16] Milvus, “How does TensorFlow Federated support federated learning,” Informative.
[17] Geeksforgeeks, “Federated Learning with TensorFlow Federated,” Tutorial. Accessed: Mar. 28, 2026. [Online]. Available: https://www.geeksforgeeks.org/deep-learning/federated-learning-with-tensorflow-federated/
[18] D. J. Beutel et al., “Flower: A Friendly Federated Learning Framework”.
[19] A. Salem, “Exploring Flower: A Federated Learning Framework,” Blog post. Accessed: Apr. 02, 2026. [Online]. Available: https://salemal.medium.com/exploring-flower-a-federated-learning-framework-29111892b389
[20] Sphinx and Pradyunsg’s Furo, “Vantage6,” Overview. Accessed: Mar. 27, 2026. [Online]. Available: https://docs.vantage6.ai/en/main/
[21] A. Moncada-Torres, F. Martin, and M. Sieswerda, “VANTAGE6: an open source priVAcy preserviNg federaTed leArninG infrastructurE for Secure Insight eXchange”.
[22] “EHDEN Project sheet.” 
[23] E. Vaudano, “The Innovative Health Initiative public–private partnership: a catalyst for big data-driven health research and innovation,” Front. Med., vol. 12, p. 1554948, Apr. 2025, doi: 10.3389/fmed.2025.1554948.
[24] W. Malik, R. Javed, F. Tahir, and M. A. Rasheed, “COVID-19 Detection by Chest X-Ray Images through Efficient Neural Network Techniques,” vol. 2025, 2025.
[25] X. Wang et al., “A data privacy protection method for infectious disease prediction models with balanced training speed and accuracy,” Sci Rep, vol. 16, no. 1, p. 7415, Feb. 2026, doi: 10.1038/s41598-026-38906-9.
[26] T. Zhou and B. Wang, “Cross paradigm fusion of federated and continual learning on multilayer perceptron mixer architecture for incremental thoracic infection diagnosis,” Sci Rep, vol. 15, no. 1, p. 24449, Jul. 2025, doi: 10.1038/s41598-025-06077-8.
[27] T. P. V. Nguyen et al., “Lightweight federated learning for STIs/HIV prediction,” Sci Rep, vol. 14, no. 1, p. 6560, Mar. 2024, doi: 10.1038/s41598-024-56115-0.
[28] V. Maheskumar and R. Vijayarajeswari, “Enhanced detection of Mpox using federated learning with hybrid ResNet-ViT and adaptive attention mechanisms,” Sci Rep, vol. 15, no. 1, p. 24728, Jul. 2025, doi: 10.1038/s41598-025-05391-5.
[29] M. Pal et al., “Early detection of human Mpox: A comparative study by using machine learning and deep learning models with ensemble approach,” DIGITAL HEALTH, vol. 11, p. 20552076251344135, May 2025, doi: 10.1177/20552076251344135.
[30] N. Jahan, G. Bajwa, and T. Akilan, “Federated Learning-assisted Self-supervised CNN for Monkeypox Diagnosis,” in 2023 IEEE Western New York Image and Signal Processing Workshop (WNYISPW), Rochester, NY, USA: IEEE, Nov. 2023, pp. 1–5. doi: 10.1109/WNYISPW60588.2023.10349384.