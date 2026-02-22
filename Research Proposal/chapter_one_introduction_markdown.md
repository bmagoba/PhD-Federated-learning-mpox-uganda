# CHAPTER ONE: INTRODUCTION

## Background

Mpox is a zoonotic disease caused by the Monkeypox virus [1]. It is endemic in the central and western parts of the African continent [2]. Mpox remains a public health event of international concern (PHEIC), as declared by the World Health Organization (WHO) [3], [4]. According to WHO, 24,672 confirmed cases with a fatality rate of 0.3% from 75 countries worldwide were reported between January 1st and May 31st 2025 [5]. However, the majority of cases were reported from the WHO African region, with the Democratic Republic of Congo (DRC), Uganda, Sierra Leone, and Burundi reporting the highest numbers [5].

In Uganda, Mpox was declared by the Ministry of Health (MoH), with the first confirmed case reported in July 2024 [6]. According to Bulafu et al., during the response, the surveillance system benefited from strong coordination, effective surveillance through the 7‑1‑7 strategy, and community engagement [6]. Additionally, an alert system using the “6767” code through an electronic surveillance platform was centralised, and the Public Health Emergency Operations Centre (PHEOC) was established to report unusual events from the community level [7]. This system enhanced the early warning surveillance system by receiving reports of suspected cases from village health teams (VHTs), including limited information such as age, residence, and key symptoms [7].

In addition to the alert system, the Health Information Systems Program (HISP) Uganda supported the configuration of Mpox reporting in the District Health Information System 2 (DHIS2) platform within the existing electronic Integrated Disease Surveillance and Response (eIDSR) system for case investigation and alerts management during routine surveillance and outbreaks [8], [9]. Additionally, a laboratory results dispatch system (RDS) was activated and operationalized during the response and for routine consolidation of laboratory results [10]. Go.Data was also operationalised to collect data on contact tracing and follow‑up, to leverage the system's epidemiological transmission chain functionality [9].

Despite the introduction of these reporting platforms, data entry was delayed, resulting in the unavailability of timely data for decision‑making. Therefore, the disease spread rapidly, and by June 16, 2025, the country had recorded 6,862 confirmed cases with a fatality rate of 0.64% across 81% (118/146) of the country's districts [11].

With the vast volumes of data routinely collected during the Mpox outbreak, critical concerns emerged, including data privacy issues, poor infrastructure, and fragmented systems such as the eIDSR, Go.Data, OpenMRS, Laboratory Results Dispatch System, paper‑based registers, and others [12], [13], [8]. Similarly, inadequate governance structures, resistance to the use of information and communication technology (ICT) systems, and limited skills were reported by Andrew E. A. et al. [14]–[16]. Consequently, this fragmentation leads to asymmetric data access, poor data quality, limited real‑time analytics, duplication of effort, and data exposure, thereby undermining the capacity of health authorities to make informed public health decisions [16].

Health data plays a vital role in patient management, service delivery, disease surveillance, resource allocation, and planning [12], [17]. It is also the foundation for public health decision‑making and strengthening health systems [18]. Moreover, the demand for quality data is driven by results‑based financing from major global donors [13], [19]. According to Rosemary et al., collecting high‑quality data is critical to improving efficiency and effectiveness in health service delivery [20].

Despite technological advances and the adoption of digital systems [21], interoperability across these systems remains a significant challenge in large‑scale deployments like the Mpox response due to differences in data standards, formats, and data types, API complexities, outdated systems, resistance to change, and lack of coordination [22]. As a result, data exchange is interrupted, reporting becomes inaccurate, and the generation of insights for research, innovation, and public health decision‑making is constrained [23].

However, tools such as API management, metadata management solutions, and data standardization architectures have supported interoperability [24]. Artificial intelligence and machine learning approaches, including federated learning (FL), have also been deployed to enable data interoperability [24]. Federated learning is a machine learning approach that trains models across distributed systems in multi‑institutional collaborations, particularly in public healthcare [25]. It enables decentralised model training without sharing patient‑identifiable information, thereby preserving privacy, enforcing strict data‑sharing conditions, and optimising system resource efficiency and scalability [26], [27].

Although global interest in FL is growing, most studies focus on technological accuracy under ideal simulation conditions and overlook contextual, infrastructural, governance, and institutional factors, particularly in low‑ and middle‑income countries [28]–[31]. Significant gaps remain in addressing heterogeneity and interoperability limitations [32]. Normalisation techniques are required to handle non‑independent and non‑identically distributed client data [33]. While common data models (CDMs) such as OMOP have been applied in developed countries [34], [35], their integration with FL in heterogeneous environments like Uganda remains underexplored.

To address data heterogeneity, international health research increasingly adopts the OMOP Common Data Model for harmonisation [32]. Integrating OMOP with FL improves data quality and accelerates analytics, including disease prediction. However, evidence from low‑resource settings remains limited. Uganda’s policy environment, including the National eHealth Policy [36], the Data Protection and Privacy Act (2019) [37], and the Computer Misuse Act (2011) [38], presents an opportunity to explore privacy‑preserving collaboration across heterogeneous data sources with minimal resource requirements and enhanced differential privacy mechanisms.

Therefore, this study will standardise heterogeneous data, develop a federated learning model, and evaluate its performance using Mpox surveillance data to support early case detection, strengthen surveillance, and improve coordinated outbreak response.

---

## Problem Statement

Despite the increased volume and diversity of Mpox public health data sources—including hospitals, laboratories, and public and private health facilities—data remain fragmented, heterogeneous, and often stored in inaccessible systems [39]. Privacy concerns and weak interoperability further hinder integration, delaying outbreak detection and accurate modelling of transmission dynamics, and resulting in ineffective surveillance and response management [40], [41]. Consequently, the integration of FL models into fragmented health systems in Uganda remains unclear.

Although FL has been widely applied in medical imaging, cancer, cardiovascular disease, kidney disease, and COVID‑19 research, its application to Mpox public health data is limited [42]–[45]. Furthermore, implementation science is underutilised in FL research, overlooking organisational, environmental, and behavioural factors that affect sustainability [32], [35].

Geographically, most FL implementation studies originate from high‑income countries, with limited evidence from African health systems. This gap neglects challenges related to privacy, fragmented infrastructures, and weak interoperability. To address this, the study proposes a holistic, multimodal implementation of a context‑appropriate FL framework to harmonise Mpox data in Uganda and enhance surveillance and early detection while complying with national data protection regulations.

---

## 1.3 Goal and Objectives

### 1.3.1 Main Objective

To design, enhance and evaluate a secure, resource‑efficient, and personalised federated learning framework that enhances early Mpox case detection while preserving data privacy across distributed health systems.

### 1.3.2 Specific Objectives

- Identify and characterise epidemiological surveillance data sources that provide a holistic public‑health view.
- Design and enhance a privacy‑preserving federated learning architecture for secure, cost‑efficient, decentralised modelling across heterogeneous data sources.
- Deploy, test, and evaluate model performance in terms of disease insight generation, security, and resource use, and investigate the challenges and opportunities of the application of FL to centralized approaches
- Apply and validate the system in a real‑world surveillance context.

---

## 1.4 Research Questions

1. How can heterogeneous Mpox and epidemic‑prone data streams in Uganda be identified, mapped, and structured for harmonised, privacy‑preserving analytics?
2. How can secure federated recurrent neural networks be designed to learn from harmonised Ugandan health data while preserving site‑level privacy?
3. What is the performance of federated approaches for outbreak prediction in Uganda, what are the challenges and opportunities for the application of FL to Centralized approaches?
4. How can an OMOP‑based federated predictive analytics solution be deployed within routine public‑health workflows?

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

The study is limited to electronically available epidemiological Mpox data from platforms such as eIDSR, Go.Data, RDS, mobility data from telecom companies, climate and weather data in Uganda.
Mobility data will be limited to movements of phone operators from one tower to another

---

## 1.8 Scope of the Study

The study focuses on clinical, surveillance, laboratory Mpox data, mobility, and meteorology data for federated model design, training, and evaluation. It covers all districts reporting Mpox cases and engage stakeholders from health facilities and the Ministry of Health. Data from suspected and confirmed cases over the past (2021 - 2025) five years will be used for model training across local servers.
