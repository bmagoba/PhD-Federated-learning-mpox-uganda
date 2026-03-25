# CHAPTER ONE: INTRODUCTION

## Background

Mpox is a zoonotic disease caused by the Monkeypox virus (Bakare et al., 2025). It is endemic in the central and western parts of the African continent (World Health Organization Regional Office for the Eastern Mediterranean et al., 2022). Mpox remains a public health event of international concern (PHEIC), as declared by the World Health Organization (WHO)(2025-Hea-Mpox, n.d.; World Health Organization, 2025a). According to WHO, 24,672 confirmed cases with a fatality rate of 0.3% from 75 countries worldwide were reported between January 1st and May 31st 2025 (World Health Organization, 2025b). However, the majority of cases were reported from the WHO African region, with the Democratic Republic of Congo (DRC), Uganda, Sierra Leone, and Burundi reporting the highest numbers (World Health Organization, 2025b). 

In Uganda, Mpox was declared by the Ministry of Health (MoH), with the first confirmed case reported in July 2024. (Bulafu et al., 2025).  According to Bulafu et al., during the response, the surveillance system benefited from strong coordination, effective surveillance through the 7-1-7 strategy, and community engagement (Bulafu et al., 2025). Additionally, an alert system using the “6767” code through an electronic surveillance platform was centralised, and the Public Health Emergency Operations Centre (PHEOC) was established to report unusual events from the community level (Nakkazi, 2025). This system enhanced the early warning surveillance system by receiving reports of suspected cases from village health teams (VHTs), including limited information such as age, residence, and key symptoms (Nakkazi, 2025). In addition to the alert system, the Health Information Systems Program (HISP) Uganda supported the configuration of Mpox reporting in the District Health Information System 2 (DHIS2) platform within the existing electronic Integrated Disease Surveillance and Response (eIDSR) system for case investigation and alerts management during routine surveillance and outbreaks (Health Information Systems Program Network, 2024) (World Health Organization, 2024). Additionally, a laboratory results dispatch system (RDS) was activated and operationalized during the response and for routine consolidation of laboratory results (WHO Interventions to Support the Mpox Response in Uganda December 2024_0, n.d.). Go.data was also operationalised to collect data on contact tracing and follow-up, to leverage the system's epidemiological transmission chain functionality (World Health Organization, 2024). Despite the introduction of these reporting platforms, data entry was delayed, resulting in the unavailability of timely data for decision-making. Therefore, the disease spread so fast, and by June 16, 2025, the country had recorded 6,862 confirmed cases with a fatality rate of 0.64% across 81% (118/146) of the country's districts (Mpox Incident Management Team, 2025). Additionally, with the vast volumes of data routinely collected during the Mpox outbreak, critical concerns emerged, including data privacy issues, poor infrastructure, and fragmented systems such as the eIDSR, Go. Data, OPENMRS, Laboratory Results Dispatch System, paper-based registers, and others (Benjamin, 2020; Hutchinson et al., 2018), [8]. Similarly, inadequate governance structures, resistance to the use of Information and Communication Technology (ICT) systems, and limited skills were reported by Andrew E A et al. (Alunyu et al., 2021),(Mpango & Nabukenya, n.d.; University of Abuja et al., 2023). Consequently, this fragmentation leads to asymmetric data access, poor data quality, limited real-time analytics, duplication of effort, and data exposure, thereby undermining the capacity of health authorities to make informed public health decisions (University of Abuja et al., 2023). 

Health data plays a vital role in patient management, service delivery, disease surveillance, resource allocation, and planning (Benjamin, 2020; World Health Organization, n.d.). Similarly, health data is the foundation and guide for appropriate public health decision-making and for strengthening health systems (Muhammad et al., 2019). Moreover, the demand is driven by results-based financing from major global donors (Chan et al., 2010; Hutchinson et al., 2018). Also, according to Rosemary et al., collecting high-quality data is critical to improving efficiency and effectiveness in health service delivery (Wyber et al., 2015). On the other hand, efforts to strengthen the health information systems have led to the adoption of digital systems (World Health Organization et al., 2016). Despite technological advances, interoperability across these systems remains a significant challenge in large-scale deployments like the Mpox response due to differences in data standards, formats, and data types, Application Programming Interface (API) complexities, outdated systems, resistance to change, and lack of coordination (Basajja et al., 2022). As a result, there is interrupted data exchange, inaccessibility, inaccurate reporting, and an inability to generate insights for research, innovation, and public health decision-making (The Learning Health System Series & National Academy of Medicine, 2018).

However, a range of tools and technologies has supported the implementation of systems interoperability, namely API management, metadata management solutions, and data standardization architectures (Data Engineering, 2024). Likewise, artificial intelligence and machine learning applications have been deployed to enable data interoperability through federated learning(Data Engineering, 2024). Federated Learning (FL) is a new machine learning approach that trains a model across distributed systems within multi-institutional collaborations, especially in public healthcare (Meduri et al., 2025). This approach enables decentralised model training at a central server using large datasets without sharing individual patient-identifiable information (PII)(Choudhury et al., 2025). Thus, preserving patient privacy, placing strict conditions on data sharing, and optimising system resource efficiency and scalability (Khan et al., 2025).

Due to the emergent global interest in federated learning, several studies have been conducted to preserve privacy in distributed healthcare systems for collaborative data analysis, particularly in low- and middle-income countries. This focus has remained primarily on technological accuracy(AFSANEH MAHMOUDI, 2025; Ahsan, 2025), without considering real-world context. Most studies focused on model performance under ideal conditions, using simulations that did not consider contextual, infrastructural, governance, and institutional factors in national health systems (Li et al., 2025), (Liao et al., 2022). Similarly, a significant gap exists in addressing heterogeneity and interoperability limitations in FL models (Cremonesi et al., 2023). According to Zhong, different normalisation techniques need to be adapted during training FL models to handle clients’ non-independent and non-identically distributed data (Zhong, 2024). Studies assume standardised, harmonised data, yet Uganda has diverse platforms that lack syntax and semantic alignment. Although efforts have been made to use CDM with the OMOP standard, its integration with FL has been underexplored due to the data heterogeneity of systems. It has mainly been applied in developed countries such as the Netherlands and the United States of America (Mateus et al., 2024) (Marc Overhage et al., 2012). This gap limits the ability to leverage FL models for secure, privacy-preserving real-time analytics in low-resource settings, such as heterogeneous, fragmented healthcare environments like those in Uganda. 

To overcome the challenges of data heterogeneity, international health research undertakings adopt the Common Data Model (CDM) and the Observational Medical Outcomes Partnership (OMOP) standards for data harmonization(Cremonesi et al., 2023). This approach standardizes data across diverse sources, enabling reproducibility and collaboration. Similarly, integrating OMOP with the federated learning model improves data quality and accelerates data analytics, notably disease predictions that inform public health interventions. Yet data-driven studies on this integration in low-resource countries have been sparse. Given Uganda’s efforts to integrate existing systems without compromising data privacy, as outlined in the Uganda National eHealth Policy (Ministry of Health, 2016), the Uganda Data Protection and Privacy Act No. 9 of 2019 (Parliament of Uganda, 2029), and the Uganda Computer Misuse Act 2011 (Parliament of Uganda, 2011). There is an opportunity to explore privacy-preserving approaches to enhance collaboration across heterogeneous data sources for infectious diseases with minimal resource requirements, such as costs, memory, and computational time. But also advance the privacy efforts in the FL environment through differential privacy mechanisms.

Therefore, this study will employ the above technologies to standardise the heterogeneous data, develop a federated learning model, and assess its performance with minimal resources. Beyond the technical aspects, the success of the federated learning implementation will be evaluated using Mpox surveillance data to assess its ability to support early case detection, strengthen disease surveillance, and facilitate a more coordinated and timely outbreak response.

---

## Problem Statement

There is increased volume and diversity of Mpox public health data sources for routine and outbreak response over the years, including hospitals, laboratories, and public and private health facilities. These data are in different formats and data types and are often stored in inaccessible systems (Francesco Branda & Antonella Maruotti, 2022). Furthermore, the data are fragmented across institutions due to privacy concerns and weak interoperability. This fragmentation hinders timely outbreak detection and accurate modelling of transmission dynamics, leading to ineffective response management and disease surveillance (Carter et al., 2021; Woolhouse et al., 2015). Consequently, the integration of FL models into fragmented, heterogeneous health systems environments in Uganda remains unclear.

Despite the widespread use of FL models in medical and other fields, including medical imaging, cancer, cardiovascular, kidney, COVID-19, and other diseases, their application to Mpox public health data remains limited (Hu et al., 2025; Nishimwe et al., 2022; Pati et al., 2022; Ullah et al., 2024).

Also, implementation science is underutilised in FL studies, which overlooks the organisational, environmental, and behavioural determinants that hinder its sustainability (Cremonesi et al., 2023; Marc Overhage et al., 2012). There is a need for a collaborative effort among stakeholders—not only experts in model development and training—but also users and capacity-building for sustainability—to achieve user acceptance, build capacity for sustainability, and improve disease predictions. 

Therefore, geographically, literature on FL model implementation remains concentrated in high-income countries, with limited evidence from the African health data systems. This imbalance overlooks challenges related to data privacy and security, fragmented, heterogeneous systems, and weak interoperability that affect their surveillance and policy mechanisms. To address these gaps, this study proposes a holistic, multimodal implementation of a context-appropriate FL framework to harmonize Mpox disease data in Uganda, aiming to enhance disease surveillance and early case detection while ensuring compliance with data privacy regulations, such as the Uganda Data Protection and Privacy Act, 2019. 

---

## 1.3 Goal and Objectives

### 1.3.1 Main Objective

To design, optimize, and evaluate a secure, resource-efficient, and personalized federated learning framework that improves early Mpox case detection while preserving data privacy across distributed health systems.

### 1.3.2 Specific Objectives

1. To standardize and characterize heterogeneous data using OMOP CDM, assess quality with defined metrics, and support federated learning implementation.
2. To design and optimize a hybrid privacy-preserving federated architecture that supports secure and decentralized modelling on heterogeneous data.
3. To implement and evaluate a federated learning model on 5-year Mpox data​.

---

## 1.4 Research Questions

1. How can heterogeneous data sources be standardized using OMOP CDM, and how can it be suitable for federated learning?
2. How can a secure federated RNN be designed and optimized to learn from heterogeneous data?
3. How effective is the federated learning model on Mpox data?

---

## 1.5 Hypotheses

1. ETL‑driven identification and structured characterisation of epidemiological data using OMOP CDM significantly enhances federated model quality and interoperability.
2. Locally trained RNN models using harmonised data improve performance and privacy in federated systems.
3. Federated machine learning model achieves comparable predictive performance to centralized while preserving privacy and governance policies.
4. Harmonised multi‑source data in federated systems improves early outbreak prediction and health‑resource planning.

---

## 1.6 Significance of the Study

This study addresses critical gaps in public health surveillance in low‑resource settings by introducing privacy‑preserving federated learning models to enhance early detection, decision‑making, and coordinated response. It contributes methodologically by adapting FL to heterogeneous real‑world environments and supports institutional collaboration without exposing sensitive data.

At the policy level, the framework strengthens regulatory compliance and inter‑sectoral collaboration. Overall, the study promotes a resilient, secure, and data‑driven public‑health system for Mpox surveillance in Uganda.

---

## 1.7 Limitations of the Study

This study will be limited to epidemiological Mpox data collected electronically and available on digital platforms such as the electronic Integrated Disease Surveillance and Response (eIDSR), Go.Data, Results Dispatch System (RDS), and electronic Health records running on the e-Afya system in Uganda. 

---

## 1.8 Scope of the Study

The study scope will be categorized into content, geographic, and period. The study will focus on Mpox data sources, including clinical, surveillance, and laboratory data, for model design, training, and evaluation. The model focus will be on federated learning models combined with OMOP standards and the application of implementation science frameworks, with a comparison to centralized models at the evaluation stage.

The study will focus on epidemiology and laboratory Mpox data in Uganda, engaging key stakeholders from selected health facilities and the Ministry of Health programs at all levels of the health system.
Mpox data on suspected and confirmed cases from the past 5 years will be used to train the model on local servers.
