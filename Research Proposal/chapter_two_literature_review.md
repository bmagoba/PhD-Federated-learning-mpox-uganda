# **CHAPTER TWO: LITERATURE REVIEW**

## **2.0. Introduction**

This chapter will examine the literature on Mpox surveillance and on
methods for designing federated learning models and Recurrent Neural
Networks (RNN), with a focus on heterogeneous and fragmented data
environments, and will identify clear methodological gaps. The chapter
comprises ten parts: the need for disease surveillance; methods for
disease surveillance; machine learning for disease surveillance;
heterogeneous data environments; federated learning as a paradigm shift
in health data analytics; and existing federated learning algorithms.
Federated learning with deep and RNN Models, Application of federated
learning to infectious diseases, Application of federated learning to
Mpox surveillance. The second part of the literature review is the
conceptual framework, which maps the relationships among the research
variables. Finally, in the conclusion, we discuss the contribution to
knowledge and the research gaps. This review aims to inform public
health researchers about innovative surveillance methods that can
improve outbreak detection and response.

## **2.1. The need for disease surveillance**

Mpox is a zoonotic viral disease that was first identified in Denmark in
1958 in monkeys used for laboratory research. It was later identified in
a nine-month-old child in the Democratic Republic of Congo in
1970[(Ladnyj et al., 1972)](https://www.zotero.org/google-docs/?kpNmKJ).
After 1980, there was a steady rise in Mpox cases across central,
eastern, and western Africa. Mpox is caused by the genus *Orthopoxvirus*
and belongs to the family Poxviridae, which includes viruses such as
cowpox and vaccinia. Symptoms of Mpox include skin rashes, swollen lymph
nodes, back pain, fever, and headaches, and it can lead to secondary
infections.

The virus emerged outside Africa in the late 2000s, and by 2022, it was
widely present in countries such as the United States of America,
France, and Germany. In 2022, the WHO declared Mpox as a Public Health
Emergency of International Concern (PHEIC). By 2024, nearly 116,000 Mpox
cases had been detected in over 126 countries worldwide. Uganda was one
of those countries and reported more than 5,000 Mpox cases and 40 deaths
in 2024. With such heightened transmission, public health systems faced
increasing pressure to manage the rising number of infections, revealing
gaps in existing healthcare management [(Nuzzo et al.,
2022)](https://www.zotero.org/google-docs/?3PBqAD). These cases
highlight the importance of disease surveillance systems in controlling
the disease. [The World Health Organization (WHO) introduced the
Integrated Disease Surveillance and Response (IDSR)
strategy]{.mark}[(Fall et al.,
2019)](https://www.zotero.org/google-docs/?fLJpOW)[, specifically aimed
at resource-poor countries, as a framework for reporting and responding
to emerging infectious diseases.]{.mark} Disease surveillance is thus
the ongoing collection and analysis of health data to monitor diseases,
risk factors, and overall population health. It enables early
identification of threats, supports informed decision-making, and guides
timely interventions. Disease surveillance includes functions such as
case detection, reporting, diagnosis, and action, and requires the
participation of several stakeholders, including local communities,
health workers, trained laboratory staff, administrators, and national
public health programs.

**Disease surveillance systems enable early detection**

Effective surveillance systems enable early detection and rapid response
to outbreaks, slowing and containing their spread. A classic example of
this was seen during the Ebola outbreak in West Africa in 2014. Contact
tracing and digital case reporting via database registration were
effectively implemented in Guinea, Sierra Leone, and Liberia as
surveillance measures, leading to a decline in case numbers[(McNamara et
al., 2016)](https://www.zotero.org/google-docs/?05Grgx).

**Disease surveillance systems expedite response mechanisms**

Surveillance systems can expedite diagnostics and vaccine development by
using genomic sequencing. Genomic surveillance is the routine sequencing
and analysis of pathogen genomes to monitor transmission and detect
emerging variants. Genomic surveillance of SARS-CoV-2 enabled the
identification of variants such as Alpha, Delta, and Omicron during the
2020 pandemic. This led public health authorities and researchers to
adjust vaccine formulations, implement booster campaigns, and update PCR
diagnostic assays, demonstrating how genomic data can directly inform
public health response during a pandemic[(Saravanan et al.,
2022)](https://www.zotero.org/google-docs/?g7dWtR).

**Disease surveillance systems protect vulnerable populations**

Surveillance can also be used to protect vulnerable populations during
outbreaks. Vulnerable populations have a higher risk of infection and
are more prone to adverse outcomes. WHO recommends that surveillance
systems include these populations to ensure that public health
interventions yield favourable outcomes in these groups.

## **2.2. Methods used for Disease surveillance**

Disease surveillance methods can vary depending on sensitivity,
timeliness, cost, and the public health question being addressed. There
are, therefore, many ways in which disease surveillance can be
conducted. Precisely describing the traditional methods of disease
surveillance, which include passive, active, sentinel, and syndromic,
among others. Passive surveillance is the backbone of most systems and
is popular for its low cost and broad coverage. The challenges
associated with passive surveillance include inconsistent data quality
and slow reporting. Active surveillance improves data quality and
reporting speed by tracking cases through follow-ups and field
investigations. Sentinel surveillance lowers the cost further through
targeted disease tracking concentrated in specific 'outbreak zones',
which can also lead to cases outside the sentinel sites being missed.
Syndromic surveillance uses symptom patterns (rather than confirmed lab
results) to detect signals early, which can be practical in low‑resource
settings with limited testing capacity. Digital surveillance can reduce
manual errors and enable near-real-time reporting, but it also carries
risks, including those related to data privacy, cybersecurity, and
scalability. Understanding which method to use will depend on the nature
of the public health question. Thus, Uganda, which has faced numerous
public health challenges such as Ebola, Sudan Virus Disease, Malaria,
TB, Mpox, and COVID-19, among others, has applied various surveillance
methods.

**Passive/routine surveillance**

Passive surveillance relies on routine reporting of cases by health
workers, laboratories, and other health institutions to public health
authorities. It is the most commonly used surveillance approach due to
its low cost and wide coverage, but it can be slow and cause delays.

White et al. [(White et al.,
2022)](https://www.zotero.org/google-docs/?Qs3KzU) compared the
reliability of routine TB surveillance data (IDSR/DHIS2) with that of
data collected and analysed using intensive research methods. In Uganda,
TB cases are reported through the Integrated Disease Surveillance and
Response (IDSR) framework, a strategy developed by the World Health
Organization to strengthen disease surveillance and response systems in
African countries. Case data are entered into the national District
Health Information Software database (DHIS2) by health facilities.
Comparison of the surveillance data with the research data showed
several inconsistencies in case counts. These were related to factors
such as, differences in case reporting practices between facilities,
delayed reporting and even delayed data entry. This study highlights
issues that are encountered during passive surveillance efforts.

Patient data routinely collected from malaria-suspected patients at
health facilities in Uganda are entered into the Health Management
Information System (HMIS). HMIS is a national platform used to routinely
capture health facility data, and is a core component of the passive
malaria surveillance in Uganda. HMIS-based case reporting frequently
underestimates the true malaria burden when compared with cohort-based
studies, largely because not all malaria cases seek care at public
health facilities. Epstein *et al.,* [(Epstein et al.,
2020)](https://www.zotero.org/google-docs/?84qzsj) tracked routine HMIS
data on malaria incidence and compared them with cohort-based data.
Adjusting for variables such as travel time and village of residence,
they found agreement between HMIS incidence and cohort measurements. The
analysis highlights that travel time and age are strong influences on
data captured in HMIS. Overall, the findings suggest that HMIS is a
practical and scalable tool for measuring changes in malaria burden over
time.

**Active surveillance**

Active surveillance involves proactive case detection, in which public
health authorities seek information through regular contact with
healthcare facilities, field investigations, or population screening. It
provides more complete and timely data, making it particularly useful
for outbreak detection and monitoring emerging diseases, but it is
resource-intensive and costly to maintain. Active surveillance is also
required when monitoring a specific group of individuals following
therapeutic intervention. A notable example of active surveillance in
Uganda was a study on malaria surveillance[(Nuwa et al.,
2022)](https://www.zotero.org/google-docs/?XzkR7c). A district-level
malaria surveillance and response team (DMSRT), supported by national
agencies, used DHIS2 data to identify high case areas, conducted field
assessments, and trained local health workers and community volunteers
to implement targeted surveillance and response activities. The study
showed that shifting from national to district-level surveillance
enabled early detection and improved malaria response.

**Sentinel surveillance**

Sentinel surveillance is a system in which only selected health
facilities ("sentinel sites") are closely monitored to systematically
report detailed data on a specific disease. Uganda's yellow fever
sentinel surveillance system was set up to track yellow fever cases in
high-risk areas. Wanyana *et al*. [(Wanyana et al.,
2024)](https://www.zotero.org/google-docs/?EjNJ4S) conducted a study to
review data collected by the sentinel system. The authors found that the
sentinel system successfully detected most confirmed cases of yellow
fever. However, there were several issues, including delays in sample
transport, incomplete data, and limited analytical use of surveillance
data.

**Syndromic surveillance**

Healthcare‑associated infections remain a major challenge in
low‑resource settings. Syndromic surveillance monitors disease symptoms
to allow early detection of disease outbreaks.

Syndromic surveillance has been proposed as an effective approach for
early detection of infectious diseases. Mwanja *et al*.[(Mwanja et al.,
2024)](https://www.zotero.org/google-docs/?3vJQ5s) conducted a review
examining how syndromic surveillance systems could be used to monitor
infections in low-resource settings. Effective syndromic surveillance
relies on real-time, reliable data collection, training of healthcare
workers, and continuous monitoring and evaluation. The review found that
monitoring symptoms such as fever, wound infection, or respiratory
symptoms can help identify potential outbreaks earlier than
laboratory-confirmed surveillance, which is often delayed due to limited
diagnostic capacity.

**Event-based surveillance**

Event‑based screening is a form of community surveillance where testing
is organised at temporary community events. It differs from passive
screening, which relies on people visiting health services. Sung *et
al*.[(Sung et al., 2026)](https://www.zotero.org/google-docs/?6n9Ruj)
conducted a systematic community screening for TB in Uganda using both
door‑to‑door and event‑based approaches. The team screened adults and
adolescents using Xpert MTB/RIF Ultra on sputum collected through
door‑to‑door and event‑based approaches. Ultra can report "trace" when
low levels of MTB DNA are detected in a sample, which may indicate a low
copy number of TB, contamination, or early-stage TB. The authors
followed up trace‑positive people with detailed validation experiments,
including clinical and microbiological assays. Laboratory results showed
that TB was confirmed to be present in only a minority of 'trace'
positive samples. Overall, this study showed that event‑based screening
can help by reaching people outside clinics.

**Case-based surveillance, including contact tracing**

Measles surveillance in Uganda is typically conducted through passive
surveillance within the Integrated Disease Surveillance and Response
(IDSR) framework. Under this mode, data on suspected patients are
collected when they visit local health centres and are reported
regularly via the electronic Health Management Information System
(eHMIS). To support passive surveillance, another form of surveillance,
case-based surveillance, was initiated in Uganda in 2003 and involves
combining routine passive reporting with laboratory confirmation of each
measles case at the Uganda Virus Research Institute (UVRI). Kabami *et
al*. [(Kabami et al., 2023)](https://www.zotero.org/google-docs/?9WzZdm)
conducted a descriptive analysis of case-based surveillance data
collected between 2016 and 2020. The study reported that case-based
surveillance enhances the sensitivity and specificity of disease
monitoring through laboratory-based verification. The study found a
higher incidence of malaria cases than the WHO threshold. They also
showed lower vaccination rates among reported cases, highlighting the
need for intensified vaccination efforts.

**Laboratory-based and genomic surveillance**

Laboratory‑based surveillance is a disease-surveillance approach in
which laboratory testing is used to identify cases. Commonly used
diagnostic methods include polymerase chain reaction (PCR), antigen or
antibody detection, and serological assays, all of which improve
diagnostic accuracy. In recent years, genomic surveillance, particularly
whole-genome sequencing, has been increasingly incorporated to support
pathogen characterization and transmission tracking. Pimundu *et al*.
[(Pimundu et al., 2026)](https://www.zotero.org/google-docs/?3WO4Ks)
provide a detailed operational overview of the sample collection,
processing, and data dissemination process adopted during the 2022--2023
Sudan virus outbreak in Uganda. As part of the national response, a
mobile laboratory was set up at the epicentre to reduce diagnostic times
and enable quicker diagnosis measures. This was achieved by shortening
sample transport times and minimizing risks to sample integrity. This
mobile laboratory was deployed again during the Marburg outbreak,
further demonstrating the value of laboratory-based surveillance
systems.

Genomic surveillance is the routine whole-genome sequencing of pathogens
collected from patient samples. The method is very useful for
understanding viral transmission and evolutionary change, and can guide
appropriate public health measures. Genomic surveillance became standard
practice in many countries during the COVID-19 pandemic as a tool to (i)
support the development and updating of vaccines for emerging strains,
and (ii) monitor which viral variants were circulating in the
population. Uganda's genomic surveillance during the COVID-19 pandemic
was conducted at the Uganda Virus Research Institute (UVRI). Using this
technology, UVRI tracked the emergence of virus variants throughout the
pandemic, enabling the detection of all strains of importance, including
A.23.1 and Delta[(Bugembe et al.,
2021)](https://www.zotero.org/google-docs/?DMZkwa).

**Community-based surveillance**

A COVID‑19 community surveillance study was conducted in Uganda through
community engagement to improve case detection and contact
tracing[(Bukenya et al.,
2024)](https://www.zotero.org/google-docs/?i4D6US). It involved selected
households and three public health facilities. Engagement activities
included meetings with local government officials, religious leaders,
health workers, and community advisory boards to explain the study
objectives, COVID‑19 prevention measures, and surveillance procedures.

**Digital and integrated surveillance**

Digital disease surveillance systems were established in Uganda in 2013,
with the adoption of DHIS2, an open-source software platform, to improve
the accuracy and timeliness of case-based surveillance during outbreaks.
This system was later adapted for the COVID-19 outbreak, and a new
module for capturing point-of-entry (POE) data to screen, test, and
clear patients in Uganda was integrated into the DHIS2 system[(Kinkade
et al., 2022)](https://www.zotero.org/google-docs/?MRxF8j).

In low and middle-income countries, diagnostic networks for infectious
diseases such as TB and HIV are largely manual, relying on expert
judgment, and frequently cause delays in diagnosis. Therefore, if
routinely generated laboratory data from diagnostic instruments can be
digitally connected, it could minimize human error and enable real-time
surveillance of infectious diseases. This was shown by Mujuni *et al*.
[(Mujuni et al., 2024)](https://www.zotero.org/google-docs/?72cHXr)in
their diagnostic connectivity solution for the collection and real-time
aggregation of tuberculosis-related data. Data from GeneXpert, Truenat,
and digital chest X‑ray systems were aggregated and connected digitally,
enabling automated, real‑time analysis across all 15 regions of Uganda.
Results were presented to stakeholders through interactive dashboards
and automated reports, making it easy to visualise trends in case
reports.

## **2.3. Machine Learning for Disease Surveillance**

[Traditional disease surveillance s]{.mark}ystems only describe events
that have already occurred. Machine learning (ML) surveillance methods,
on the other hand, offer a predictive approach by building models that
anticipate trends and risks, enabling proactive decision-making to
prepare for emerging outbreaks. This is a significant advantage ML
offers over traditional surveillance methods. Moreover, in ML methods,
models are continuously improved as additional data are collected,
becoming increasingly accurate over time.

[Traditional disease surveillance syste]{.mark}ms typically rely on
structured data such as tabular data. Tabular data is mostly made up of
case counts and may include metadata such as age, sex, or
geography-level indicators. While these approaches are effective for
monitoring overall trends, they are limited in their ability to
incorporate high-volume, complex data from diverse sources, such as
satellite images, clinical notes, social media posts, or genome sequence
data. Machine Learning algorithms, on the other hand, are well-suited to
integrate data from diverse data sources. For example, García-Cremades
*et al.* [(García-Cremades et al.,
2021)](https://www.zotero.org/google-docs/?MCkXFv) combined historical
COVID-19 case counts with mobility data (to understand patterns of human
movement) and used machine learning and statistical methods to improve
the accuracy of short-term forecasts of COVID-19 transmission, showing
the utility of different data sources in tracking diseases in real time.

[ML methods can capture com]{.mark}plex, non-linear relationships that
are not easily detected through traditional disease surveillance
methods. A study conducted in Uganda[(Kananura,
2022)](https://www.zotero.org/google-docs/?DvBvUg) applied
gradient-boosted ML models to identify the key predictors of Acute
Respiratory Infection (ARI) and diarrhoea among children. Because these
diseases are influenced by multiple, correlated variables, traditional
regression approaches may exclude important variables due to
collinearity or significance thresholds. In contrast, gradient-boosted
algorithms identified a broader set of predictors for ARI and diarrhoea.
The ML model captures non-linear relationships that may not be fully
detected otherwise.

Machine learning approaches therefore offer several advantages for
disease surveillance, including the ability to integrate heterogeneous
data sources, capture complex nonlinear relationships, and improve
predictive performance. However, in public health settings, surveillance
data are often distributed across multiple healthcare systems and
jurisdictions, making large-scale data aggregation difficult. These
limitations highlight the need for distributed ML approaches. Federated
learning has emerged as a promising framework for addressing these
challenges by enabling models to be trained across multiple
decentralized datasets without requiring direct data sharing.

**2.4. Heterogeneous data environments**

[In public health surv]{.mark}eillance, heterogeneous data may include
traditional sources such as electronic health records, laboratory
reports, and emergency department data, as well as non-traditional
sources such as social media posts, news reports, search queries, and
sales records. These datasets vary in volume, format (structured and
unstructured), reporting speed, and reliability, making integration and
interpretation complex.

An example of heterogeneous data is surveillance data of SARS-CoV-2
collected across different countries. This data is heterogeneous due to
differences in testing, case definitions, and public health responses in
these countries. Strong spatial heterogeneity exists between urban and
rural regions, with rural areas often experiencing longer diagnostic
delays due to limited resources. Significant temporal heterogeneities
were also observed: delays decreased over time in Brazil and Mexico but
increased in Argentina and Colombia, reflecting differences in epidemic
progression and testing capacity in these countries. In a study
conducted by Inward et al., [(Inward et al.,
2022)](https://www.zotero.org/google-docs/?Rq2JgJ)the authors argue that
epidemiological models built from heterogeneous data should account for
these spatial and temporal factors.

Mathieu Roche[(Roche, n.d.)](https://www.zotero.org/google-docs/?NwOvlF)
highlights two more types of heterogeneity (1) lexical heterogeneity in
textual data, such as inconsistent spellings, hashtags, or the use of
emoticons, all of which can complicate text mining tasks, and (2)
heterogeneity across document types, especially when integrating text
and images. The author proposes extracting only the key features from
such documents, such as a) domain-specific terms, b) spatial
information, and date and time information only. The author applied this
framework to animal disease surveillance data and agricultural sector
data.

In another study[(Villanueva-Miranda & Akbar,
2021)](https://www.zotero.org/google-docs/?9WOz5b) the authors highlight
the challenges of integrating web-search data containing
non-standardised terms to detect outbreaks. The authors propose building
a multi-disease outbreak-detection framework that integrates
heterogeneous data sources to improve infectious-disease surveillance.
The framework combines medical data from scientific literature, Google
search data that reflects public behavior, and official CDC case reports
that represent confirmed infections. These sources differ in structure
(lists of symptoms, weekly numerical trends, or case counts),
reliability (scientific and official data versus noisy search behavior),
and scale (some diseases have only a few dozen cases, while others have
millions). They used several measures to reduce heterogeneity, including
using medically validated symptom lists instead of raw search terms,
applying weighting to highlight disease-specific symptoms, converting
all data into a consistent weekly state-level format, and normalizing
the datasets to handle differences in scale and noise.

Collectively, these studies illustrate that heterogeneity in public
health data arises from differences in data sources, structures,
semantics, scales, geographies, and time, and that effective
surveillance systems must incorporate normalization, feature
standardization, and modeling strategies to manage these differences.
Therefore, this study proposes applying the Observational Medical
Outcomes Partnership (OMOP) common data model to standardise contrasting
healthcare data into a unified format and vocabulary. OMOP CDM not only
improves data quality and consistency but also standardizes
heterogeneous data and enables real-world evidence research.

**2.5. Observational Medical Outcomes Partnership (OMOP) Common Data
Model (CDM)**

[OMOP CDM enables transformation, standardization and categorization of
data ensuring compatibility across participating clients or
institutions]{.mark}[(Sheikhalishahi et al.,
2025)](https://www.zotero.org/google-docs/?9GGg2h) [supporting FL
implementation. Geun et al]{.mark}[(Lee et al.,
2023)](https://www.zotero.org/google-docs/?dwiVmu)[, implemented OMOP
CDM in an FL platform in South Korea across 33 distributed institutions
for medical data analysis to verify its feasibility on predicting side
effects of prescriptions or injections. The OMOP CDM was on each
institution data source and the central server manages only the number
of rounds and weight information from each insitution. The study
revealed that the OMOP CDM was not only used for statistical analysis
but also feasible for artificial intelligence using federated learning
for more active multi-institutional research using medical data.
However, the study is conducted in a high-income country with high
levels of technology. A study conducted on anaesthesia data warehouse
for clinical and critical care reports was implemented using the OMOP
CDM in France. The need for OMOP CDM use arose from an analysis need
from physicians on specific clinical indicators, which was not feasible
at the time. However, the data was specific to one hospital making
collaboration difficult and a proof of concept was conducted and not
with real-world data. The study recommends the use of OMOP CDM to
facilitate collaboration and data sharing across distributed datasets
and institutions]{.mark}[(Lamer et al.,
2023)](https://www.zotero.org/google-docs/?YKhSH1)[. According to Daniel
et al]{.mark}[(Kapitan et al.,
2025)](https://www.zotero.org/google-docs/?UDJj80)[, OMOP CDM acts as an
interoperable open standard for distributed systems to enable
longitudinal analysis. The authors reveal that the OMOP CDM alone,
doesnt address interoperability but availability of open-source software
and implementation tools is key. With heterogeneous, fragmented nature
of health data across institutions especially hospitals, the data needs
to be standardized using a common data model before training it on
federated learning models for informed analytics. This article findings
and recommendations are inline with our proposed study which aims at
designing a privacy-preserving data analytics platform using federated
learning on OMOP CDM across a diverse set of datasets and institutions
for collaborative data analysis, predictions and public health response
and resource planning.]{.mark}

## **2.6. Federated Learning as a Paradigm Shift in Health Data Analytics**

[Federated learning FL) is a machine learning approach used to share an
Artificial Intelligence (AI) model across different servers or physical
locations, thereby helping to decentralise the model across different
institutions or regions. It differs from traditional machine learning
approaches because, in traditional approaches, the data is first
aggregated at a central location, and then the AI model is trained.
Federated learning, therefore, has the advantage that data from local
institutions never have to leave their local environments, making it
safer for data privacy.]{.mark}

Federated learning offers a transformative alternative by enabling
collaborative machine learning without centralized data aggregation.
Instead, models are trained across distributed datasets, preserving
privacy by design[(Benjamin,
2020)](https://www.zotero.org/google-docs/?ZfQ3AM). FL has shown promise
in medical imaging[(Hutchinson et al.,
2018)](https://www.zotero.org/google-docs/?sQdmQk) and electronic health
record analysis[(Alunyu et al.,
2021)](https://www.zotero.org/google-docs/?2GHBAN), proving its
viability for privacy-sensitive applications. For example, the Federated
Tumor Segmentation (FeTS) initiative demonstrated that FL could achieve
accuracy comparable to that of centralized models while maintaining data
locality[(Mpango & Nabukenya,
n.d.)](https://www.zotero.org/google-docs/?gQKXqF). However,
implementation in low-resource environments remains challenging due to
data heterogeneity, unreliable hardware, and limited
bandwidth[(University of Abuja et al.,
2023)](https://www.zotero.org/google-docs/?VWn3tu). To mitigate privacy
risks, techniques such as differential privacy, secure aggregation, and
homomorphic encryption have been integrated into FL frameworks[(World
Health Organization, n.d.)](https://www.zotero.org/google-docs/?NXFTjJ).
Recent advances in lightweight FL algorithms (e.g., FedProx, which
handles straggler devices) show promise for low-bandwidth
settings[(Muhammad et al.,
2019)](https://www.zotero.org/google-docs/?PB42bL).

Similarly, FL has been successfully implemented in mental health
research, using large datasets to assess the model\'s performance and
computational power. According to Devi et al[^1], the application of an
adaptive Neuro Fuzzy Inference system to improve the prediction of
mental health patients has a fast learning rate, and the system\'s
performance tuning is flexible as the number of client nodes increases.
However, the system has high computational costs and is highly sensitive
to noise, making it unsuitable for large datasets and for low- and
middle-income countries running heterogeneous systems. Therefore, there
is a need for a sub-optimal approach to reduce computational costs and
improve noise resolution. Additionally, Wang et al.[(C. Wang et al.,
2020)](https://www.zotero.org/google-docs/?Fu1X2T) trained mental health
data using the Gradient Boosting Algorithm to assess student anxiety
levels. The algorithm exhibited high accuracy, handled missing values in
the dataset, and ran efficiently. However, the model\'s complexity and
high computational costs pose a challenge for fragmented, siloed systems
in Uganda. There is a need for an improved algorithm for system
interoperability with minimal computational cost.

Qirtas et al[(Qirtas et al.,
2022)](https://www.zotero.org/google-docs/?nvsrIJ) used a multimodal
hybrid algorithm to detect loneliness using cardiovascular data in
Ireland. The hybrid model used logistic regression, Support Vector
Machine (SVM), Random Forest (RF), and XGBoost, which confirmed XGBoost
as the best-performing algorithm due to its ability to handle large
datasets, avoid overfitting, and handle missing data and reporting bias,
unlike the other simple models. However, XGBoost incurs high
computational costs and does not address data heterogeneity, thereby
reducing FL performance on some client nodes. Hence, there is a need to
design an algorithm capable of addressing data heterogeneity while
operating at minimal costs. This study suggests a multimodal FL approach
to address data heterogeneity, privacy concerns, system fragmentation,
data gaps, and high computational costs.

## **2.7. Federated learning algorithmic foundation**

This study applies a multimodal approach which will be guided by the
Federated Averaging (FedAvg), Federated Proximal (FedProx), Federated
Knowledge Distillation (FedKD), and Stochastic Controlled Averaging for
Federated Learning (SCAFFOLD) algorithms to optimize resource usage,
such as communication costs, time, and memory, at client nodes and the
global server---finally, differential privacy to address the data
privacy and security leakages throughout the entire model training
process as well as data heterogeneity.

### **2.7.1. Federated Averaging**

Federated Averaging (FedAvg) is an optimization technique in federated
learning that facilitates training machine learning models across
multiple decentralized devices, systems, and servers while preserving
privacy. There is no need to access raw case data from the source. It
ensures balanced updates across all participating clients/nodes to avoid
dominance by large datasets [(Maya & Suganya,
2025)](https://www.zotero.org/google-docs/?3a37LL). Federated averaging
supports a large number of clients, with each client keeping its data
locally for privacy and security [(Sun et al.,
2021)](https://www.zotero.org/google-docs/?ymrZXh). Federated averaging
is an iterative process following equation 1 below.

Federated averaging is mathematically represented as:

![](media/image3.png){width="3.6666666666666665in"
height="1.4270833333333333in"}

Equation 1: Federated Averaging mathematical expression

Where k represents the client(s)/node(s) and n^k^ represents the local
data samples. n^k^/N = weight proportional to client data size, and w =
parameters of the temporal model. W^t^ = Global model parameters at
round t. By aggregating only compressed gradients, communication
overhead is reduced while preserving convergence during learning.
Consequently, the high computational costs limit scalability in
low-connectivity settings like Uganda.

**[Federated Averaging process]{.mark}**

[The first step is for the central server to initialize the global
model, and 2) prompting the selection of clients. Client selection is
determined by a set of standards defined by the model. 3) The global
model is distributed to the client nodes to enable local training. The
model at the client nodes is trained on local data to improve
performance. The training process is iterative until a desired output is
achieved. 4) Model updates from each client are aggregated at the
central server, and 5) parameters are averaged using the FedAvg
algorithm. The averaging process ensures the global model benefits from
the knowledge learned from different clients while preserving privacy.
The client selection and model averaging process is iterated until a
desired performance is achieved]{.mark}[^2][. See the proposed FedAvg
process in Figure 1 below.]{.mark}

### ![](media/image2.png){width="6.5in" height="4.027777777777778in"}

*Figure 1: Graphical representation of the Federated Averaging function*

FedAvg preserves data privacy by exchanging only updates rather than raw
data; it serves as the baseline for FL. Additionally, FedAvg minimizes
bandwidth by transmitting only parameter updates for aggregation and
averaging, thereby enhancing the model\'s robustness by aggregating
diverse updates from a range of client nodes[(Isha Chhatwal,
2024)](https://www.zotero.org/google-docs/?aoCOl5).

[Although FedAvg has emerged as one of the most widely used algorithms
in FL, it faces challenges in addressing heterogeneity, thereby leading
to client drift and high computational and communication costs]{.mark}
[^3][. Consequently, the original FedAvg algorithm assumed homogeneous
data; thus, participating clients are expected to have similar features
and model architectures to enable accurate sharing of model
parameters]{.mark}[(McMahan et al.,
2023)](https://www.zotero.org/google-docs/?KvgOLd) [which isnt the case
in real-world settings. These challenges lead to unstable training and
dominance of strong clients, thereby biasing the model. Therefore, this
study proposes a multimodal approach to overcome the limitations of
FedAvg, combining FedAvg, FedProx, SCAFFOLD, and Knowledge Distillation.
This combination has not been studied, unless a combination of two or
three algorithms as demonstrated by]{.mark} [(Zhu et al.,
2022)](https://www.zotero.org/google-docs/?iH7dVq)[,]{.mark} [(P. Wang
et al., 2025)](https://www.zotero.org/google-docs/?8HeOCH)[. The FedProx
algorithm minimizes client drift, thereby stabilizing federated
learning. Other algorithms are described in the subsections
below.]{.mark}

### **2.7.2. Federated Proximal**

[Federated Proximal (FedProx) is a federated algorithm designed to
address the data heterogeneity challenge that the baseline algorithm
FedAvg, did not resolve. It also prevents client drift, where clients
with minimal updates, also called stragglers, are retained on the model.
The FedProx complements the FedAvg algorithm by introducing
modifications to local optimization and proximal regularization]{.mark}
[(Apxml,
2017)](https://www.zotero.org/google-docs/?NkXHaX)[^,^]{.mark}[^4][^,^]{.mark}[(Li
et al., 2020)](https://www.zotero.org/google-docs/?V0Sgo8)[. The FedProx
process is represented in Equation 2 below at the global model
level:]{.mark}

$\frac{\min}{w}$[=F(w) =]{.mark} $\sum_{k = 1}^{K}$$\frac{nk}{n}$
[F~k~(w)]{.mark}

[Where w = Global model parameters, K = Number of clients, n~k~ =
samples on client k,]{.mark}

[n =]{.mark} $\sum_{k = 1}^{k}$ [=nk, F~k~(w) = Local empirical risk
(loss) on client k.]{.mark}

[According to Zheng et al.]{.mark} [(Zheng et al.,
2024)](https://www.zotero.org/google-docs/?OSAMBT)[, applying the
FedProx algorithm over a wireless network increases convergence rate,
reducing communication rounds and saving time and energy; however, the
user selection process is biased toward good user channels. This was
applied to simulated datasets rather than real-world data, which
doesn\'t reflect real-world challenges such as underreporting and data
inconsistencies. Similarly, FedProx was applied to a heart disease
dataset with varying data types, including sex, age, resting blood
pressure, serum, among others, which combines the privacy-preserving
capability with the proximal parameter, benefiting robustness to
non-Independent and Identically Distributed (IID) data, though the data
was simulated, from a single disease, one institution and small dataset
which does not give accurate performance outputs as compared to
real-life big datasets from vast geographical locations]{.mark}[(Asad et
al., 2026)](https://www.zotero.org/google-docs/?OWAKo4)[.]{.mark}

[Tian et al]{.mark}[(Li et al.,
2020)](https://www.zotero.org/google-docs/?XljcHZ) [confirmed that
FedProx resolves both system and statistical heterogeneity by evaluating
the variation in the speed, weight, accuracy, and bandwidth of the
client nodes, which also allows epochs to vary based on the client
network connectivity. Nevertheless, it was observed that convergence
worsens as the data becomes more heterogeneous and slows down in IID
data, thus making it more prone to model poisoning. There is a need to
apply FedProx to larger datasets across diverse geographical locations
to assess the model\'s performance across multiple client nodes in a
real-world setting while preserving privacy.]{.mark}

**2.7.3. Federated Knowledge Distillation technique**

Federated Knowledge Distillation (FKD) is an algorithm that leverages
knowledge distillation to improve the performance of federated learning
models[(Seo et al.,
2020)](https://www.zotero.org/google-docs/?urxWbh)^,^ [(Jiang et al.,
2020; Seo et al., 2020)](https://www.zotero.org/google-docs/?RLnEgq).
The algorithm guides knowledge transfer from one model to another among
clients without requiring identical model architectures. FKD is a
communication-efficient algorithm that minimizes communication overhead
in FL models by transferring logits (also known as soft labels) instead
of model updates, thereby making the updates lightweight[(Seo et al.,
2020)](https://www.zotero.org/google-docs/?768md1)^,^ [(Petrosian et
al., 2025)](https://www.zotero.org/google-docs/?jxKiIZ).
Resource-constrained environments require FKD to minimize resource
utilization. Similarly, according to Rakibul and Juan under a Diabetes
study, integrating knowledge distillation across a diverse health care
system enables effective model aggregation across non-IID clients and
participants [(Hasan & Li,
2026)](https://www.zotero.org/google-docs/?hzjI6k) which mitigates data
and systems heterogeneity.

The FKD process is explained as follows: to enable successful
collaborative and distributed learning without exposing raw data,
clients generate logits that contain rich information from their local
data sources. The logits are shared with the central aggregator
(FedAvg), which enables knowledge transfer. The logits create an
interoperable representation across heterogeneous model types [(Hasan &
Li, 2026)](https://www.zotero.org/google-docs/?HT0E7e). The FKD
mathematical equations for the client and server aggregation logits are
shown below in equations 3 and 4, respectively [(Hinton et al.,
2015)](https://www.zotero.org/google-docs/?71PaFL)^,^ [(Jiang et al.,
2020)](https://www.zotero.org/google-docs/?IQf4or).

For the client logit aggregation, where client k computes:

z~k~(x) = ${fk(x)}_{}^{}$, x$\in Dpub$ ${}_{}$

For server aggregation logits:

z~global~ (x) = $\sum_{k = 1}^{K}$$\frac{nk}{n}$z~k~(x)

Where k = number of clients

n~k~ - size of the client k's dataset

n = $\sum_{k = 1}^{k}$n~k~

Several studies have implemented FKD integrated with FL algorithms,
including Convolutional Neural Networks (CNN), for diagnosis[(Petrosian
et al., 2025)](https://www.zotero.org/google-docs/?J9xSRV), which aligns
with our study, which will integrate Recurrent Neural Networks (RNN), to
improve data privacy. However, there is a need to integrate FKD into
real-world datasets and resource-limited environments.

### **2.7.4. Stochastic Controlled Averaging for Federated Learning (SCAFFOLD)** 

### Standard federated algorithm FedAvg has emerged as the most widely used due to its simplicity. However, it assumes that the data across clients is similar and homogeneous, which is not the reality in low-resource settings like Sub-Saharan Africa [(Karimireddy et al., n.d.)](https://www.zotero.org/google-docs/?5LS4Xx). Therefore, this study proposes a multimodal approach that combines FedAvg with other algorithms, including Stochastic Controlled Averaging for Federated Learning (SCAFFOLD), to reduce client variance and mitigate drift. Client drift in federated learning is a performance-degrading issue in which local models on clients\' devices diverge from the global model due to data or system heterogeneity (e.g., non-IID). The more logits are shared between the global model and local clients, the more the federated learning process degrades, leading some clients to drop out of the loop. This is because each client has different features, sample sizes, and resource constraints (bandwidth, speed, latency, etc.), which can cause slow convergence.

Several studies implemented a combination of FedAvg, FedProx, and
SCAFFOLD to ensure high model performance. According to Alqazzaz
[(Alqazzaz, 2026)](https://www.zotero.org/google-docs/?vS9whO),
implementation with SCAFFOLD increased communication costs, and there
was a need to evaluate performance using a larger and more diverse
dataset and in real-world settings. Similarly, Wang[(Zhu et al.,
2022)](https://www.zotero.org/google-docs/?ZZPvlY)et al confirmed the
high computational cost, which reduces the number of training
iterations. Therefore, this study proposes implementing and evaluating
the performance of FedAvg, FedProx, and SCAFFOLD, as in several studies,
in a heterogeneous, real-world public health setting using larger, more
diverse datasets.

### **2.7.5. Differential Privacy**

Differential privacy (DP) is a privacy preserving technique that
protects sensitive data by adding random noise to the data so that
individual and case-based patient records are not identified[(Zhao et
al., 2021)](https://www.zotero.org/google-docs/?2EMrxC)^,^ [(Shaista
Ashraf Farooqi et al.,
2025)](https://www.zotero.org/google-docs/?bwxUve). Zhao et al added
noise to the user device at the client end before data is shared with
the central and global server. Additionally, DP prevents attackers from
reconstructing original user data from gradients uploaded to the server,
there is no raw data sharing, suitable for untrusted servers and above
all, it works with federated learning. However, the study conducted by
Zhao showed that DP reduces model accuracy due to the noise added, the
noise also causes variance while leads to unstable and biased model
updates and communication overhead with limited focus on internet of
Things (IoT) only. The major gap to this application of DP is the effect
on model accuracy especially in heterogeneous and multi-source data. Our
study will similarly apply DP, combined with other FL algortithms at the
client or local device before updates are sent to the model, however,
the study proposes to standardize and harmonise the multi-source data
using OMOP CDM before deploying the model to it which resolves the
reduction in model accuracy applied in a real-world distributed health
systems setting. Mohammad et al applied DP on both the local and central
servers to increase robustness and privacy of the model updates and
clients[(Naseri et al.,
2022)](https://www.zotero.org/google-docs/?r6cXnH). The local DP adds
noise to the client nodes before sending updates to the central server
whiile the central DP adds noise to the central server during
aggregation. The approach mitigates the inference and backdoor attacks,
however, the experiments were done through simulations missing out the
real-world experience, there is increased communication overhead and
higher computational costs. Therefore our study proposes training a few
clients at each round to reduce the computational costs as proposed by
Wei et al[(Wei et al.,
2020)](https://www.zotero.org/google-docs/?Ph6F2v) and apply federated
knowledge distillation for client logits instead of weights. Similarly,
Wei et al proposed adding noise before aggregation in FL to prevent
leakeage, also, increasing the number of clients participating improves
model convergence as well as combining DP with FKD. This study had
variations in the dataset size which will be resolved by the proposed
approach. Furthermore, Farooqi et al[(Shaista Ashraf Farooqi et al.,
2025)](https://www.zotero.org/google-docs/?q9y6oM) recommends the use of
intelligent client selection based on data quality and reliability as
well as personalized federated learning to improve on the model
performance which corresponds with our proposed approach. Consequently,
in a review conducted by Gu et al[(Gu et al.,
2023)](https://www.zotero.org/google-docs/?a3MFWi), they reviewed the
most common privacy preserving techniques in federated learning
especially in electronic health recirds, medical imaging, patient
demographic, and sensor monitoring data. The findings highlighted DP as
one of the techniques citing gaps including privacy accuracy tradeoff,
privacy leakage, high computational costs and high communication
overhead, which is inline with other studies. However, combining two or
more privacy preserving techniques resolves the challenges as well as
model compression to reduce communication costs. Our study will develop
a compressed model to minimise the computational costs challenge
highlighted by several researchers.

The application of DP in deep learning models that require big data sets
is done through adding controlled noise to the datasets, model updates
and query outputs which shows central DP. However, the study does not
show a practical deployment thus missing out on the outcomes of a
real-world experiment. Similarly, like other studies, with deep
learning, the computational costs and communication overhead are
constraints to privacy preservation[(Ouadrhiri & Abdelhadi,
2022)](https://www.zotero.org/google-docs/?jW13pL). Therefore the
proposed approach to a practical real-life experiments using Recurrent
Neural Networks (RNN) due to the diverse clients beyond healthcare,
client selection at each training time will resolve the communication
and computational costs challenge.

### **2.7.6. Personalization** 

### Personalized FL is when a shared global model is adapted to the unique, features of individual clients (users or devices). It addresses performance drops caused by non-IID (not identically and independently distributed) data, enabling better accuracy, customized user experiences, and increased client incentive to participate[(Peng et al., 2022)](https://www.zotero.org/google-docs/?8QH5W3). Additionally, Peng et al[(Peng et al., 2022)](https://www.zotero.org/google-docs/?o9UH9e) recommend expanding client nodes to the personalized FL model , adapt to the client dataset characteristic to improve performance and accuracy. This recommendation is in line with our study to personalize the client models before aggregation using a real-world architectural approach. Data fragmentation and lack of real-world implementation were highlighted as major gaps during FL in a study conducted by Hector et al which combined digital twins with personal health environment and FL to enable personalized cardiovascular disease risk prediction[(Cadavid et al., 2025)](https://www.zotero.org/google-docs/?Y9fUoS). The study shows the real-world challenges in healthcare systems and data, and recommend improving scalable health data harmonization, where a solution is proposed by our study using OMOP CDM so as to improve performance and enhance interoperability. Several studies applying personalized FL did not deploy in a real-world environment as stated by Kim et al[(Bokhari et al., 2025)](https://www.zotero.org/google-docs/?A2Bpyb), Bhokari et al[(Kim et al., 2024)](https://www.zotero.org/google-docs/?Api74E), Hasan et al[(Hasan et al., 2024)](https://www.zotero.org/google-docs/?sJ6FX6), and Wang et al[(Tongnian Wang, Kai Zhang, Jiannan Cai, Yanmin Gong, Kim-Kwang Raymond Choo & Yuanxiong Guo, 2024)](https://www.zotero.org/google-docs/?Hn5a69) and therefore, unable to resolve current ahcllenges faced in the healthcare system especially in Subsaharan Africa. Real-world deployments show the gaps in data fragmentation, heterogeneity in diverse data sources which contribute to model performance degradation. Therefore, our study will be deployed in a real-world environment, evaluated for performance, and applying a diverse set of data sources including disease surveillance, laboratory, mobility, meteorology and electronic health records. Similarly, our proposed study will deploy a multimodal approach combining FL with personalization and DP for privacy preservation across all participating clients as recommended by Wang et al[(T. Wang et al., 2023)](https://www.zotero.org/google-docs/?GrTLr2). To also overcome the computational and communication costs as proved by several studies[(Bokhari et al., 2025)](https://www.zotero.org/google-docs/?0466kp)^,^[(Hasan et al., 2024)](https://www.zotero.org/google-docs/?v8nzj4)^,^[(Rahim et al., 2026)](https://www.zotero.org/google-docs/?zVwKol)^,^[(Javeed et al., 2024)](https://www.zotero.org/google-docs/?2gIcpr)^,^[(T. Wang et al., 2023)](https://www.zotero.org/google-docs/?JCQX5b), our study proposes to improve the personalization by adding the Federated Knowledge distillation algorithm.

##  **2.8. Federated learning with Recurrent Neural Network (RNN) Models**

Recurrent Neural Networks (RNNs) are a type of neural networks designed
for processing sequential data. They are also used in time-series data
sets, maintain memory of past inputs, and include feedback
loops[(Geekdforgeeks,
2026)](https://www.zotero.org/google-docs/?9C1Gyx). Similarly, Ding et
al[(Ding et al., 2025)](https://www.zotero.org/google-docs/?x3wg8f),
stated that RNNs capture contextual relationships within sequences and
have a cyclic structure due to the iterative nature with backward and
forward processes[(Sav et al.,
2023)](https://www.zotero.org/google-docs/?HKeiDn). The RNN process
includes inputs, the hidden state and outputs. The current RNN outputs
are influenced by the previous and current inputs enabling time-series
modeling, forecasting, predictions and classification which is in
agreement with this study which aims at improving Mpox early case
detection, outbreak response, and predictions.

According to Xinyi and Juan[(Yang & Li,
2025)](https://www.zotero.org/google-docs/?9KRbGb), RNN addresses
heterogeneity, scalability, and flexibility of data. However, the
authors also acknowledged the need for implementation of RNNs with
real-world data instead of simulations, including the use of patient
data , and scalability to large healthcare systems. Also, Anbazhagu et
al[(V et al., 2023)](https://www.zotero.org/google-docs/?6RomLj),
highlighted the need for deployment of RNNs in a real-world low-resource
setting, the use of diverse data types and sources as well as
integration with the national health system. Despite implementation of
FL with RNNs by several studies using multimodal approach and deploying
privacy-preserving techniques like Differential Privacy, evaluating with
similar metrics as this study aims to use but a gap in the computational
overhead was highlighted[(Dubey et al.,
2025)](https://www.zotero.org/google-docs/?XgItFH). Also, another gap in
the use of simulated datasets in most implementations with a focus on
specific disease conditions like heart disease, mental health, diabetes,
cancer, and brain tumor was highlighted[(Dr. G. R. Damodaran College of
Science, India et al.,
2025)](https://www.zotero.org/google-docs/?lnouUC)^,^ [(Jayalakshmi &
Tamilvizhi, 2025)](https://www.zotero.org/google-docs/?A5NAhM)^,^[(Yang
& Li, 2025)](https://www.zotero.org/google-docs/?pk6Cgu)^,^[(Oise et
al., 2025)](https://www.zotero.org/google-docs/?7nXxxf)^,^[(Berghout,
2024)](https://www.zotero.org/google-docs/?eON3Qm) . Therefore this
study will employ a multimodal approach combining FL, RNN and DP to
preserve privacy, integrate with the electronic health records (eHR),
use a diverse set of datasets including mobility and meteorological
data, deploy on a real-world Mpox dataset in a low-resource setting.

## **2.9. Application of Federated learning to Infectious diseases**

Federated learning adoption is growing in healthcare especially in non
communicable diseases such as heart disease, diabetes, and cancers.
However its application to infectious disease surveillance, particularly
for high-threat pathogens remains underexplored. Pilot studies in Uganda
have focused on small-scale imaging datasets[(Fabila et al.,
2024)](https://www.zotero.org/google-docs/?74MoJ9); few have examined
FL's ability to integrate multi-source epidemiological data (e.g.,
contact tracing, lab diagnostics, syndromic surveillance) for real-time
outbreak prediction. A notable exception is a study conducted by Wajeeha
et al, which used a public dataset using efficient Neural Networks
gradient based learning to detect COVID-19 by chest-X-ray images but did
not use distributed systems and a real-world dataset[(Malik et al.,
2025)](https://www.zotero.org/google-docs/?XZe60A). Similarly, a study
conducted in China using the hybrid homormophic encryption and
stochastic gradient descent algorithm for COVID-19 and pulmonary
influenza prediction modeling with balanced training reduced
communication overhead in distributed systems[(X. Wang et al.,
2026)](https://www.zotero.org/google-docs/?tulX8G). However, there was
limited diversity of data types and geographical locations and only
focused on preserving privacy. Another global study on federated
learning in patients with COVID-19 using electonic medical X-ray
records, vital signs and laboratory data revealed significant
performance improvement in predicting clinical outcomes[(Dayan et al.,
2021)](https://www.zotero.org/google-docs/?951ANG). Consequently, the
focus was only on predicting clinical outcomes and not early detection
and improved disease surveillance, the data was not harmonized, and poor
quality of the data used for training. Therefore majority of the studies
conducted on FL in infectious diseases focused on COVID-19,
Tuberculosis, Degue fever, HIV, and Ebola virus with little or no
exploration on Mpox[(Ouyang et al.,
2021)](https://www.zotero.org/google-docs/?yC5fnc)^,^[(Nguyen et al.,
2024)](https://www.zotero.org/google-docs/?PyRK2v).

The gaps highlight an opportunity for policymakers to support
decentralized, privacy-preserving systems that can enhance situational
awareness and accelerate public health responses---vital for effective
disease control and resource allocation with a focus on Mpox in
low-resource settings.

## **2.10. Application of Federated Learning to Mpox Surveillance**

Mpox remains a persistent public health threat, particularly in
sub-Saharan Africa, where recurrent outbreaks expose systemic weaknesses
in surveillance and response systems. However, the application of FL to
Mpox disease surveillance has been underexplored, to enable
decentralized data sharing while preserving data privacy. Eventhough
Maheskumar and Vijayarajeswari[(Maheskumar & Vijayarajeswari,
2025)](https://www.zotero.org/google-docs/?SkhN0D) detected high
accuracy in implementation of FL on a skin lesion dataset to detect
Mpox, there was no use of real-world dataset, limited data type to
images and there was no evaluation of performance on distributed
systems. Additionally, a study to detect Mpox using ensemble machine
learning algorithms reported high accuracy and precision in the results.
However, there was limited geographical diversity through the use of a
public dataset, a centralized server which compromised data privacy,
absence of clinical workflows and epidemiology focus on only
classification of the skin lesions[(Pal et al.,
2025)](https://www.zotero.org/google-docs/?BXR5m8). Similar gaps in a
study by Jahan et al were revealed on an FL-assisted Convolutional
Neural network for Mpox diagnosis[(Jahan et al.,
2023)](https://www.zotero.org/google-docs/?hv5uUf). Therefore there is
need for application of FL in Mpox disease surveillance to improve
detection, response, and prediction.

There has been limited implementation of FL for Mpox disease
surveillance in Sub-Saharan African countries such as Democratic Rublic
of Congo due to weak infrastructure, fragmented systems which constrain
data sharing[(Ugwu et al.,
2025)](https://www.zotero.org/google-docs/?l5Beed). Compounding these
issues across several studies are interoperability barriers, privacy
regulations, and technological constraints, which collectively delay
outbreak containment and predictions[(Ahmed et al.,
2025)](https://www.zotero.org/google-docs/?L5Wbct). For instance,
majority of the studies focus on skin lesions which limits diversity of
data types , limited data sources, no real-world data sets, and poor
data quality. Therefore this study will implement at multimodal FL
approach on real-world distributed Mpox datasets with a diversity of
data types, including disease surveillance, laboratory, hospital
clinical records, mobility, and meteorological data as shown in Figure 2
below.

## 

## 

## 

## 

## 

## 

## 

## 

## 

## 

## 

## 

## **2.11. Conceptual Framework**

![](media/image1.png){width="6.5in" height="5.097222222222222in"}

*Figure 2: Conceptual Framework*

The conceptual framework in Figure 2 above integrates distributed data
sources across institutions with varying data structures, data types,
sample sizes and standards within a federated learning architecture. The
framework has six layers including the data inputs, methods, core
federated learning layer, governamcne and legal, evaluation and output
layer. Additionally, there is a feedback loop for the data systems,
model improvement and policy refinement.

The distributed data systems in the framework include the electronic
disease surveillance and response system (eIDSR), for disease
surveillance data. The laboratory results dispatch system (RDS) and
genomic data as the laboratory data source. Contact tracing data and
case investigation data stored in the Go.Data system. Mobility data from
Meta and MTN Uganda to show movement of people from one place to another
showing possible spread of disease. Meteological data focusing on
weather data for Uganda from the European Centre for Medium-Range
Weather Forecasts (ECMWF). And finally the electronic health records
from one hospital in Kampala using the e-Afya system. The distributed
data sources show a typical implementation of federated learning, data
sharing across distributed systems without sharing raw data.

The second layer, methods will employ a mixed-methods approach,
wherequalittaiove data will be used to understand the gaps , data
structure, data sharing limitations, infrastructure of the different
data systems to inform model design. Similarly, the quantitative data
will be used for model performance evaluation and Mpox predictions.

The third layer, indicating the core federated learning will be designed
using the recurrent neural networks (RNN) combining a hybrid of
algorithms for several purposes. The model will use RNNs due to the
nature of sequential data and time-series predictions required in the
study. The RNN will be combined with FedAvg as the baseline algorithm
for model update aggregation, FedProx to prevent client drift, Knowledge
distillation for logits transfer of knowledge from the data sources to
the central server to reduce computational costs, SCAFFOLD algorithm to
handle data and systems heterogeneity. Also, Differential Privacy (DP)
will be employed to ensure privacy preservation. Finally, the framework
will ensure personalization of the client nodes to reduce computational
costs and communication overhead.

The fourth layer ensures national governance and legal considerations
without compromising data privacy. The study will emphasize the use of
the Uganda Data Protection and Privacy Act, 2019 and the Privacy
regulations, 2021 as well as the electronic transactions Act, 2011.

The fifth layer shows the evaluation framework. The model will be
evaluated on several metrics including accuracy, scalability, precision,
F1-score, AUC and cost-efficiency. The evaluation will be conducted on
the Mpox datasets as described in the input layer.

The sixth and final layer are the outcomes of the model implementation.
Following the processes across all layers, the model is expected to
improve the analytical insights of the Mpox outbreak, improve
predictions, early detection and improve Mpox disease surveillance for
informed decision making.

SInce the study will employ RNN, with an iterative structure, there is a
feedback loop which ensures data systems scalability, mocel improvement
and policy enhancement.

**2.12. Research gaps and contribution**

This study advances global health security by pioneering the application
of federated learning (FL) for real-time Mpox surveillance in Uganda,
addressing critical gaps in data integration and privacy-preserving
outbreak analytics. Unlike existing FL research focused on high-income
settings or medical imaging, this work develops and validates a
decentralized framework tailored to Africa's heterogeneous health
systems that enables secure collaboration across fragmented data sources
(clinical, laboratory, epidemiology, meteorology and community reports)
without exchanging raw data. By testing the model in Uganda, a frequent
Mpox hotspot with complex surveillance challenges, the research provides
the first empirical evidence of FL's feasibility for epidemic response
in low-resource contexts, while ensuring compliance with local data
protection laws. The findings offer a scalable blueprint for
neighbouring outbreak-prone countries (e.g., the DRC and Guinea) and
contribute to Africa's growing leadership in AI-driven public health
innovation.

Most existing FL studies focus on high-income settings or specific data
types (e.g., medical images), with little emphasis on harmonizing
multi-source epidemiological data for outbreak surveillance in
low-resource contexts. Furthermore, there is limited empirical
evaluation of FL's scalability, accuracy, and privacy safeguards when
applied to complex, distributed health datasets in countries such as
Uganda. This study aims to address these gaps by designing,
implementing, and evaluating a hybrid federated learning model tailored
for MPOX surveillance. The research will contribute to knowledge by
demonstrating how federated approaches can support secure, decentralized
health data integration that is compliant with national privacy laws and
improve real-time outbreak detection.

**References**

[Ahmed, K. R., Sarkar, S. C., Masum, A. K. M., Khan, M. F. I., Hossain,
Z., Miah, I., & Mahmud, F. U. (2025). XceptMPX: A Robust Deep
Learning-Powered Web System for Mpox Detection and Classification. *IEEE
Access*, *13*, 150970--150991.
https://doi.org/10.1109/ACCESS.2025.3600282](https://www.zotero.org/google-docs/?xR8vIr)

[Alqazzaz, A. (2026). SecuFL-IoT: An adaptive privacy-preserving
federated learning framework for anomaly detection in smart industrial
networks. *Scientific Reports*, *16*(1), 4107.
https://doi.org/10.1038/s41598-025-11883-1](https://www.zotero.org/google-docs/?xR8vIr)

[Alunyu, A., Wamema, J., Kiwanuka, A., Moses, B., Amiyo, M., Kambugu,
A., & Nabukenya, J. (2021). Investigating the Impediments to Accessing
Reliable, Timely and Integrated Electronic Patient Data in Healthcare
Sites in Uganda: *Proceedings of the 14th International Joint Conference
on Biomedical Engineering Systems and Technologies*, 522--532.
https://doi.org/10.5220/0010266705220532](https://www.zotero.org/google-docs/?xR8vIr)

[Apxml. (2017). *FedProx: Addressing Statistical Heterogeneity*
\[Educational\]. Courses.
https://apxml.com/courses/federated-learning/chapter-2-advanced-aggregation-algorithms/fedprox-algorithm](https://www.zotero.org/google-docs/?xR8vIr)

[Asad, F., Khan, J. S., Tariq, M., Munir, S., & Khan, M. A. (2026).
*Federated Proximal Optimization for Privacy-Preserving Heart Disease
Prediction: A Controlled Simulation Study on Non-IID Clinical Data*
(arXiv:2601.17183). arXiv.
https://doi.org/10.48550/arXiv.2601.17183](https://www.zotero.org/google-docs/?xR8vIr)

[Benjamin, S. (2020, May 1). *The Emerging Public Health Challenges of
Data Access in an Era of Globalization*.
The-Emerging-Public-Health-Challenges-of-Data-Access-in-an-Era-of-Globalization/.
https://www.nbr.org/publication/the-emerging-public-health-challenges-of-data-access-in-an-era-of-globalization/](https://www.zotero.org/google-docs/?xR8vIr)

[Berghout, T. (2024). The Neural Frontier of Future Medical Imaging: A
Review of Deep Learning for Brain Tumor Detection. *Journal of Imaging*,
*11*(1), 2.
https://doi.org/10.3390/jimaging11010002](https://www.zotero.org/google-docs/?xR8vIr)

[Bokhari, S. M., Sohaib, S., & Shafi, M. (2025). Fusion of Personalized
Federated Learning (PFL) with Differential Privacy (DP) Learning for
Diagnosis of Arrhythmia Disease. *PLOS One*, *20*(7), e0327108.
https://doi.org/10.1371/journal.pone.0327108](https://www.zotero.org/google-docs/?xR8vIr)

[Bugembe, D. L., Phan, M. V. T., Ssewanyana, I., Semanda, P., Nansumba,
H., Dhaala, B., Nabadda, S., O'Toole, Á. N., Rambaut, A., Kaleebu, P., &
Cotten, M. (2021). Emergence and spread of a SARS-CoV-2 lineage A
variant (A.23.1) with altered spike protein in Uganda. *Nature
Microbiology*, *6*(8), 1094--1101.
https://doi.org/10.1038/s41564-021-00933-9](https://www.zotero.org/google-docs/?xR8vIr)

[Bukenya, D., Mpairwe, B., Naluwugge Ssentongo, J., Ssenyomo, G., Fox,
J., Newton, R., Seeley, J., & Okello Mugisha, J. (2024). Experiences of
community engagement for SARS-COV-2 and COVID-19 community surveillance
in a rural and urban population in South Western Uganda. *African Health
Sciences*, *24*(3), 10--20.
https://doi.org/10.4314/ahs.v24i3.3](https://www.zotero.org/google-docs/?xR8vIr)

[Cadavid, H., Mo, H., Arends, B., Dziopa, K., Bron, E. E., Bos, D.,
Georgievska, S., & Van Der Harst, P. (2025). MyDigiTwin: A
privacy-preserving framework for personalized cardiovascular risk
prediction and scenario exploration. *Computers in Biology and
Medicine*, *198*, 111180.
https://doi.org/10.1016/j.compbiomed.2025.111180](https://www.zotero.org/google-docs/?xR8vIr)

[Dayan, I., Roth, H. R., Zhong, A., Harouni, A., Gentili, A., Abidin, A.
Z., Liu, A., Costa, A. B., Wood, B. J., Tsai, C. S., Wang, C. H., Hsu,
C. N., Lee, C. K., Ruan, P., Xu, D., Wu, D., Huang, E., Kitamura, F. C.,
Lacey, G., ... Li, Q. (2021). Federated learning for predicting clinical
outcomes in patients with COVID-19. *Nature Medicine*, *27*(10),
1735--1743.
https://doi.org/10.1038/s41591-021-01506-3](https://www.zotero.org/google-docs/?xR8vIr)

[Devi, S., Kumar, S., & Kushwaha, G. S. (2016). An adaptive neuro fuzzy
inference system for prediction of anxiety of students. *2016 Eighth
International Conference on Advanced Computational Intelligence
(ICACI)*, 7--13.
https://doi.org/10.1109/ICACI.2016.7449795](https://www.zotero.org/google-docs/?xR8vIr)

[Ding, H., Hou, H., Wang, L., Cui, X., Yu, W., & Wilson, D. I. (2025).
Application of Convolutional Neural Networks and Recurrent Neural
Networks in Food Safety. *Foods*, *14*(2), 247.
https://doi.org/10.3390/foods14020247](https://www.zotero.org/google-docs/?xR8vIr)

[Dr. G. R. Damodaran College of Science, India, G, S., G, K., & Sri
Ramakrishna College of Arts and Science for Women, India. (2025).
FEDERATED IMPROVED RE-FED INCREMENTAL LEARNING WITH SPIKING LONG
SHORT-TERM MEMORY NETWORK FOR SMART HEALTHCARE SYSTEMS. *ICTACT Journal
on Soft Computing*, *16*(2), 3877--3885.
https://doi.org/10.21917/ijsc.2025.0537](https://www.zotero.org/google-docs/?xR8vIr)

[Dubey, P., Dubey, P., & Bokoro, P. N. (2025). Federated learning for
privacy-enhanced mental health prediction with multimodal data
integration. *Computer Methods in Biomechanics and Biomedical
Engineering: Imaging & Visualization*, *13*(1), 2509672.
https://doi.org/10.1080/21681163.2025.2509672](https://www.zotero.org/google-docs/?xR8vIr)

[Epstein, A., Namuganga, J. F., Kamya, E. V., Nankabirwa, J. I., Bhatt,
S., Rodriguez-Barraquer, I., Staedke, S. G., Kamya, M. R., Dorsey, G., &
Greenhouse, B. (2020). Estimating malaria incidence from routine health
facility-based surveillance data in Uganda. *Malaria Journal*, *19*(1),
445.
https://doi.org/10.1186/s12936-020-03514-z](https://www.zotero.org/google-docs/?xR8vIr)

[Fabila, J., Campello, V. M., Martín-Isla, C., Obungoloch, J., Leo, K.,
Ronald, A., & Lekadir, K. (2024). *Democratizing AI in Africa: FL for
Low-Resource Edge Devices* (arXiv:2408.17216). arXiv.
https://doi.org/10.48550/arXiv.2408.17216](https://www.zotero.org/google-docs/?xR8vIr)

[Fall, I. S., Rajatonirina, S., Yahaya, A. A., Zabulon, Y., Nsubuga, P.,
Nanyunja, M., Wamala, J., Njuguna, C., Lukoya, C. O., Alemu, W., Kasolo,
F. C., & Talisuna, A. O. (2019). Integrated Disease Surveillance and
Response (IDSR) strategy: Current status, challenges and perspectives
for the future in Africa. *BMJ Global Health*, *4*(4), e001427.
https://doi.org/10.1136/bmjgh-2019-001427](https://www.zotero.org/google-docs/?xR8vIr)

[García-Cremades, S., Morales-García, J., Hernández-Sanjaime, R.,
Martínez-España, R., Bueno-Crespo, A., Hernández-Orallo, E.,
López-Espín, J. J., & Cecilia, J. M. (2021). Improving prediction of
COVID-19 evolution by fusing epidemiological and mobility data.
*Scientific Reports*, *11*(1), 15173.
https://doi.org/10.1038/s41598-021-94696-2](https://www.zotero.org/google-docs/?xR8vIr)

[Geekdforgeeks. (2026, February 7). *Introduction to Recurrent Neural
Networks* \[Academic\]. Geeksforgeeks. Machine Learning.
https://www.geeksforgeeks.org/machine-learning/introduction-to-recurrent-neural-network/](https://www.zotero.org/google-docs/?xR8vIr)

[Gu, X., Sabrina, F., Fan, Z., & Sohail, S. (2023). A Review of Privacy
Enhancement Methods for Federated Learning in Healthcare Systems.
*International Journal of Environmental Research and Public Health*,
*20*(15), 6539.
https://doi.org/10.3390/ijerph20156539](https://www.zotero.org/google-docs/?xR8vIr)

[Hasan, M. R., & Li, J. (2026). Privacy-Preserving Collaborative
Diabetes Prediction in Heterogeneous Health Care Systems: Algorithm
Development and Validation of a Secure Federated Ensemble Framework.
*JMIR Diabetes*, *11*, e79166--e79166.
https://doi.org/10.2196/79166](https://www.zotero.org/google-docs/?xR8vIr)

[Hasan, M. R., Li, Q., Saha, U., & Li, J. (2024). Decentralized and
Secure Collaborative Framework for Personalized Diabetes Prediction.
*Biomedicines*, *12*(8), 1916.
https://doi.org/10.3390/biomedicines12081916](https://www.zotero.org/google-docs/?xR8vIr)

[Hinton, G., Vinyals, O., & Dean, J. (2015). *Distilling the Knowledge
in a Neural Network* (arXiv:1503.02531). arXiv.
https://doi.org/10.48550/arXiv.1503.02531](https://www.zotero.org/google-docs/?xR8vIr)

[Hutchinson, E., Nayiga, S., Nabirye, C., Taaka, L., & Staedke, S. G.
(2018). Data value and care value in the practice of health systems: A
case study in Uganda. *Social Science & Medicine*, *211*, 123--130.
https://doi.org/10.1016/j.socscimed.2018.05.039](https://www.zotero.org/google-docs/?xR8vIr)

[Inward, R. P. D., Jackson, F., Dasgupta, A., Lee, G., Battle, A. L.,
Parag, K. V., & Kraemer, M. U. G. (2022). Impact of spatiotemporal
heterogeneity in COVID-19 disease surveillance on epidemiological
parameters and case growth rates. *Epidemics*, *41*, 100627.
https://doi.org/10.1016/j.epidem.2022.100627](https://www.zotero.org/google-docs/?xR8vIr)

[Isha Chhatwal. (2024, September 26). *Federated Averaging: The backbone
of Federated learning* \[Educational\]. RTInsights. Artificial
Intelligence Technologies.
https://www.rtinsights.com/federated-averaging-the-backbone-of-federated-learning/?utm_source=chatgpt.com](https://www.zotero.org/google-docs/?xR8vIr)

[Jahan, N., Bajwa, G., & Akilan, T. (2023). Federated Learning-assisted
Self-supervised CNN for Monkeypox Diagnosis. *2023 IEEE Western New York
Image and Signal Processing Workshop (WNYISPW)*, 1--5.
https://doi.org/10.1109/WNYISPW60588.2023.10349384](https://www.zotero.org/google-docs/?xR8vIr)

[Javeed, D., Saeed, M. S., Kumar, P., Jolfaei, A., Islam, S., & Islam,
A. K. M. N. (2024). Federated Learning-Based Personalized Recommendation
Systems: An Overview on Security and Privacy Challenges. *IEEE
Transactions on Consumer Electronics*, *70*(1), 2618--2627.
https://doi.org/10.1109/TCE.2023.3318754](https://www.zotero.org/google-docs/?xR8vIr)

[Jayalakshmi, R., & Tamilvizhi, T. (2025). Privacy preservation in
diabetic disease prediction using federated learning based on efficient
cross stage recurrent model. *Scientific Reports*, *15*(1), 37258.
https://doi.org/10.1038/s41598-025-21229-6](https://www.zotero.org/google-docs/?xR8vIr)

[Jiang, D., Shan, C., & Zhang, Z. (2020). Federated Learning Algorithm
Based on Knowledge Distillation. *2020 International Conference on
Artificial Intelligence and Computer Engineering (ICAICE)*, 163--167.
https://doi.org/10.1109/ICAICE51518.2020.00038](https://www.zotero.org/google-docs/?xR8vIr)

[Kabami, Z., Simbwa, B. N., Kizito, S. N., Agaba, B., Kayiwa, J.,
Kadobera, D., Bulage, L., & Migisha, R. (2023). *Epidemiological
characteristics and trends of measles cases reported through the
case-based surveillance system, Uganda, 2016 -- 2020*.
*8*(4).](https://www.zotero.org/google-docs/?xR8vIr)

[Kananura, R. M. (2022). Machine learning predictive modelling for
identification of predictors of acute respiratory infection and
diarrhoea in Uganda's rural and urban settings. *PLOS Global Public
Health*, *2*(5), e0000430.
https://doi.org/10.1371/journal.pgph.0000430](https://www.zotero.org/google-docs/?xR8vIr)

[Kapitan, D., Heddema, F., Dekker, A., Sieswerda, M., Verhoeff, B.-J., &
Berg, M. (2025). Data Interoperability in Context: The Importance of
Open-Source Implementations When Choosing Open Standards. *Journal of
Medical Internet Research*, *27*, e66616.
https://doi.org/10.2196/66616](https://www.zotero.org/google-docs/?xR8vIr)

[Karimireddy, S. P., Kale, S., Mohri, M., Reddi, S. J., Stich, S. U., &
Suresh, A. T. (n.d.). *SCAFFOLD: Stochastic Controlled Averaging for
Federated Learning*.](https://www.zotero.org/google-docs/?xR8vIr)

[Kim, T. H., Yu, J. Y., Jang, W. S., Heo, S. C., Sung, M., Hong, J.,
Chung, K., & Park, Y. R. (2024). PPFL: A personalized progressive
federated learning method for leveraging different healthcare
institution-specific features. *iScience*, *27*(10), 110943.
https://doi.org/10.1016/j.isci.2024.110943](https://www.zotero.org/google-docs/?xR8vIr)

[Kinkade, C., Russpatrick, S., Potter, R., Saebo, J., Sloan, M., Odongo,
G., Singh, T., & Gallagher, K. (2022). Extending and Strengthening
Routine DHIS2 Surveillance Systems for COVID-19 Responses in Sierra
Leone, Sri Lanka, and Uganda. *Emerging Infectious Diseases*, *28*(13).
https://doi.org/10.3201/eid2813.220711](https://www.zotero.org/google-docs/?xR8vIr)

[Ladnyj, I. D., Ziegler, P., & Kima, E. (1972). A human infection caused
by monkeypox virus in Basankusu Territory, Democratic Republic of the
Congo. *Bulletin of the World Health Organization*, *46*(5),
593--597.](https://www.zotero.org/google-docs/?xR8vIr)

[Lamer, A., Moussa, M. D., Marcilly, R., Logier, R., Vallet, B., &
Tavernier, B. (2023). Development and usage of an anesthesia data
warehouse: Lessons learnt from a 10-year project. *Journal of Clinical
Monitoring and Computing*, *37*(2), 461--472.
https://doi.org/10.1007/s10877-022-00898-y](https://www.zotero.org/google-docs/?xR8vIr)

[Lee, G. H., Park, J., Kim, J., Kim, Y., Choi, B., Park, R. W., Rhee, S.
Y., & Shin, S.-Y. (2023). Feasibility Study of Federated Learning on the
Distributed Research Network of OMOP Common Data Model. *Healthcare
Informatics Research*, *29*(2), 168--173.
https://doi.org/10.4258/hir.2023.29.2.168](https://www.zotero.org/google-docs/?xR8vIr)

[Li, T., Sahu, A. K., Zaheer, M., Sanjabi, M., Talwalkar, A., & Smith,
V. (2020). *Federated Optimization in Heterogeneous Networks*
(arXiv:1812.06127). arXiv.
https://doi.org/10.48550/arXiv.1812.06127](https://www.zotero.org/google-docs/?xR8vIr)

[Liu, J., Lou, J., Xiong, L., Liu, J., & Meng, X. (2021). Projected
federated averaging with heterogeneous differential privacy.
*Proceedings of the VLDB Endowment*, *15*(4), 828--840.
https://doi.org/10.14778/3503585.3503592](https://www.zotero.org/google-docs/?xR8vIr)

[Maheskumar, V., & Vijayarajeswari, R. (2025). Enhanced detection of
Mpox using federated learning with hybrid ResNet-ViT and adaptive
attention mechanisms. *Scientific Reports*, *15*(1), 24728.
https://doi.org/10.1038/s41598-025-05391-5](https://www.zotero.org/google-docs/?xR8vIr)

[Malik, W., Javed, R., Tahir, F., & Rasheed, M. A. (2025). *COVID-19
Detection by Chest X-Ray Images through Efficient Neural Network
Techniques*. *2025*.](https://www.zotero.org/google-docs/?xR8vIr)

[Maya, G., & Suganya, A. (2025). Enhancing workplace productivity with
secure AI using federated contrastive learning model for performance
optimization. *Scientific Reports*, *15*(1), 41296.
https://doi.org/10.1038/s41598-025-25153-7](https://www.zotero.org/google-docs/?xR8vIr)

[McMahan, H. B., Moore, E., Ramage, D., Hampson, S., & Arcas, B. A. y.
(2023). *Communication-Efficient Learning of Deep Networks from
Decentralized Data* (arXiv:1602.05629). arXiv.
https://doi.org/10.48550/arXiv.1602.05629](https://www.zotero.org/google-docs/?xR8vIr)

[McNamara, L. A., Schafer, I. J., Nolen, L. D., Gorina, Y., Redd, J. T.,
Lo, T., Ervin, E., Henao, O., Dahl, B. A., Morgan, O., Hersey, S., &
Knust, B. (2016). Ebola Surveillance---Guinea, Liberia, and Sierra
Leone. *MMWR Supplements*, *65*(3), 35--43.
https://doi.org/10.15585/mmwr.su6503a6](https://www.zotero.org/google-docs/?xR8vIr)

[Mpango, J., & Nabukenya, J. (n.d.). *A Qualitative Study to Examine
Approaches used to Manage Data about Health Facilities and their
Challenges: A Case of
Uganda*.](https://www.zotero.org/google-docs/?xR8vIr)

[Muhammad, I. R., Muhammad, I., & Guandong, X. (2019). Big data
analytics for preventive medicine. *Neural Comput Appl .*, *32*(9).
https://doi.org/10.1007/s00521-019-04095-y](https://www.zotero.org/google-docs/?xR8vIr)

[Mujuni, D., Tumwine, J., Musisi, K., Otim, E., Farhat, M. R., Nabulobi,
D., Abdunoor, N., Tumuhairwe, A. K., Mugisa, M. D., Oola, D., Semitala,
F., Byaruhanga, R., Turyahabwe, S., & Joloba, M. (2024). Beyond
diagnostic connectivity: Leveraging digital health technology for the
real-time collection and provision of high-quality actionable data on
infectious diseases in Uganda. *PLOS Digital Health*, *3*(8), e0000566.
https://doi.org/10.1371/journal.pdig.0000566](https://www.zotero.org/google-docs/?xR8vIr)

[Mwanja, H., Waswa, J. P., Kiggundu, R., Mackline, H., Bulwadda, D.,
Byonanebye, D. M., Kambugu, A., & Kakooza, F. (2024). Utility of
syndromic surveillance for the surveillance of healthcare-associated
infections in resource-limited settings: A narrative review. *Frontiers
in Microbiology*, *15*, 1493511.
https://doi.org/10.3389/fmicb.2024.1493511](https://www.zotero.org/google-docs/?xR8vIr)

[Naseri, M., Hayes, J., & Cristofaro, E. D. (2022). *Local and Central
Differential Privacy for Robustness and Privacy in Federated Learning*
(arXiv:2009.03561). arXiv.
https://doi.org/10.48550/arXiv.2009.03561](https://www.zotero.org/google-docs/?xR8vIr)

[Nguyen, T. P. V., Yang, W., Tang, Z., Xia, X., Mullens, A. B., Dean, J.
A., & Li, Y. (2024). Lightweight federated learning for STIs/HIV
prediction. *Scientific Reports*, *14*(1), 6560.
https://doi.org/10.1038/s41598-024-56115-0](https://www.zotero.org/google-docs/?xR8vIr)

[Nuwa, A., Oola, J., Obonyo, S. O., Feldman, M., Karungi, S., Kertho,
E., Odong, D. S., Kimera, I., Magumba, G., Beinomugisha, G., Chitty, A.,
Tibenderana, J., Opigo, J., & Abwaimo, F. (2022). District-led malaria
surveillance and response as an effective way to manage malaria upsurges
following the withdrawal of indoor residual spraying: A case study from
Nwoya District, northern Uganda. *Malaria Journal*, *21*(1), 55.
https://doi.org/10.1186/s12936-022-04066-0](https://www.zotero.org/google-docs/?xR8vIr)

[Nuzzo, J. B., Borio, L. L., & Gostin, L. O. (2022). The WHO Declaration
of Monkeypox as a Global Public Health Emergency. *JAMA*, *328*(7), 615.
https://doi.org/10.1001/jama.2022.12513](https://www.zotero.org/google-docs/?xR8vIr)

[Oise, G. P., Onwuzo, C. J., Fole, M., Oyedotun, S. A., Odimayomi, J.
A., Unuigbokhai, N. B., Ejenarhome, P. O., & Akilo, B. E. (2025).
DECENTRALIZED DEEP LEARNING IN HEALTHCARE: ADDRESSING DATA PRIVACY WITH
FEDERATED LEARNING. *FUDMA JOURNAL OF SCIENCES*, *9*(6), 19--26.
https://doi.org/10.33003/fjs-2025-0906-3714](https://www.zotero.org/google-docs/?xR8vIr)

[Ouadrhiri, A. E., & Abdelhadi, A. (2022). Differential Privacy for Deep
and Federated Learning: A Survey. *IEEE Access*, *10*, 22359--22380.
https://doi.org/10.1109/ACCESS.2022.3151670](https://www.zotero.org/google-docs/?xR8vIr)

[Ouyang, L., Yuan, Y., Cao, Y., & Wang, F.-Y. (2021). A novel framework
of collaborative early warning for COVID-19 based on blockchain and
smart contracts. *Information Sciences*, *570*, 124--143.
https://doi.org/10.1016/j.ins.2021.04.021](https://www.zotero.org/google-docs/?xR8vIr)

[Pal, M., Branda, F., Alkhedaide, A. Q., Sarangi, A. K., Samal, H. B.,
Tripathy, L., Barik, B., El-Bahy, S. M., Patel, A., Mohapatra, R. K.,
Tuglo, L. S., & Youssef, M. (2025). Early detection of human Mpox: A
comparative study by using machine learning and deep learning models
with ensemble approach. *DIGITAL HEALTH*, *11*, 20552076251344135.
https://doi.org/10.1177/20552076251344135](https://www.zotero.org/google-docs/?xR8vIr)

[Peng, L., Luo, G., Walker, A., Zaiman, Z., Jones, E. K., Gupta, H.,
Kersten, K., Burns, J. L., Harle, C. A., Magoc, T., Shickel, B.,
Steenburg, S. D., Loftus, T., Melton, G. B., Gichoya, J. W., Sun, J., &
Tignanelli, C. J. (2022). Evaluation of federated learning variations
for COVID-19 diagnosis using chest radiographs from 42 US and European
hospitals. *Journal of the American Medical Informatics Association*,
*30*(1), 54--63.
https://doi.org/10.1093/jamia/ocac188](https://www.zotero.org/google-docs/?xR8vIr)

[Petrosian, O., Li, P., He, Y., Liu, J., Sun, Z., Fu, G., & Meng, L.
(2025). Lightweight bearing fault diagnosis via decoupled distillation
and low rank adaptation. *Scientific Reports*, *15*(1), 36136.
https://doi.org/10.1038/s41598-025-06734-y](https://www.zotero.org/google-docs/?xR8vIr)

[Pimundu, G., Muyigi, T., Nambozo, E. J., Okiira, C., Kanamwanji, B.,
Nalwanga, R., Sekate, J., Mugabe, R., Naiga, J., Sewanyana, I., Lutwama,
J., Balinandi, S., Kaleebu, P., Aceng, J. R., Atwiine, D., Mwebesa, H.,
Bosa, H. K., Kagirita, A., Olaro, C., ... Nabadda, S. (2026).
Investigating the Sudan virus outbreak in Uganda through the deployment
of a mobile laboratory. *BMC Infectious Diseases*, *26*(1), 175.
https://doi.org/10.1186/s12879-026-12556-8](https://www.zotero.org/google-docs/?xR8vIr)

[Qirtas, M. M., Pesch, D., Zafeiridi, E., & White, E. B. (2022). Privacy
Preserving Loneliness Detection: A Federated Learning Approach. *2022
IEEE International Conference on Digital Health (ICDH)*, 157--162.
https://doi.org/10.1109/ICDH55609.2022.00032](https://www.zotero.org/google-docs/?xR8vIr)

[Rahim, T., Bollipo, L. M., & Verma, P. (2026). Personalizing Federated
Learning Models: Methods, Applications, and Challenges in Healthcare
5.0. *IEEE Communications Standards Magazine*, *10*(1), 80--86.
https://doi.org/10.1109/MCOMSTD.2025.3610620](https://www.zotero.org/google-docs/?xR8vIr)

[Roche, M. (n.d.). *How to deal with heterogeneous
data?*](https://www.zotero.org/google-docs/?xR8vIr)

[Saravanan, K. A., Panigrahi, M., Kumar, H., Rajawat, D., Nayak, S. S.,
Bhushan, B., & Dutt, T. (2022). Role of genomics in combating COVID-19
pandemic. *Gene*, *823*, 146387.
https://doi.org/10.1016/j.gene.2022.146387](https://www.zotero.org/google-docs/?xR8vIr)

[Sav, S., Diaa, A., Pyrgelis, A., Bossuat, J.-P., & Hubaux, J.-P.
(2023). Privacy-Preserving Federated Recurrent Neural Networks.
*Proceedings on Privacy Enhancing Technologies*, *2023*(4), 500--521.
https://doi.org/10.56553/popets-2023-0122](https://www.zotero.org/google-docs/?xR8vIr)

[Seo, H., Park, J., Oh, S., Bennis, M., & Kim, S.-L. (2020). *Federated
Knowledge Distillation* (arXiv:2011.02367). arXiv.
https://doi.org/10.48550/arXiv.2011.02367](https://www.zotero.org/google-docs/?xR8vIr)

[Shaista Ashraf Farooqi, Aedah Abd Rahman, & Amna Saad. (2025). Advanced
Privacy-Utility Optimization Techniques in Federated Learning with
Differential Privacy for IoMT -- A Review. *International Journal of
Interactive Mobile Technologies (iJIM)*, *19*(19), 134--150.
https://doi.org/10.3991/ijim.v19i19.57619](https://www.zotero.org/google-docs/?xR8vIr)

[Sheikhalishahi, S., Schwinn, J., Morhart, M., Kaspar, M., & Hinske, L.
C. (2025). Federated Learning for Predictive Analytics in Weaning from
Mechanical Ventilation. In E. Andrikopoulou, P. Gallos, T. N. Arvanitis,
R. Austin, A. Benis, R. Cornet, P. Chatzistergos, A. Dejaco, L.
Dusseljee-Peute, A. Mohasseb, P. Natsiavas, H. Nakkas, & P. Scott
(Eds.), *Studies in Health Technology and Informatics*. IOS Press.
https://doi.org/10.3233/SHTI250418](https://www.zotero.org/google-docs/?xR8vIr)

[Sun, T., Li, D., & Wang, B. (2021). *Decentralized Federated Averaging*
(arXiv:2104.11375). arXiv.
https://doi.org/10.48550/arXiv.2104.11375](https://www.zotero.org/google-docs/?xR8vIr)

[Sung, J., Nantale, M., Nalutaaya, A., Biché, P., Mukiibi, J.,
Akampurira, J., Kiyonga, R., Kayondo, F., Mukiibi, M., Visek, C.,
Kamoga, C. E., Dowdy, D. W., Katamba, A., & Kendall, E. A. (2026).
Long-term risk of tuberculosis among individuals with Xpert Ultra trace
screening results in Uganda: A longitudinal follow-up study. *The Lancet
Infectious Diseases*, *26*(2), 203--212.
https://doi.org/10.1016/S1473-3099(25)00536-5](https://www.zotero.org/google-docs/?xR8vIr)

[Tongnian Wang, Kai Zhang, Jiannan Cai, Yanmin Gong, Kim-Kwang Raymond
Choo & Yuanxiong Guo. (2024). Analyzing the Impact of Personalization on
Fairness in Federated Learning for Healthcare. *Springer Nature, BMC
Infectious Diseases*, *8*(1267), 181--205.
https://doi.org/10.1007/s41666-024-00164-7](https://www.zotero.org/google-docs/?xR8vIr)

[Ugwu, C. L. J., Woldegerima, W. A., Omame, A., & Hashimi, F. A. (2025).
*Predictive Intelligence for Mpox Virus Control in the Democratic
Republic of Congo: Opportunities, Equity, and Pathways Forward*. Public
Health and Healthcare.
https://doi.org/10.20944/preprints202508.1267.v1](https://www.zotero.org/google-docs/?xR8vIr)

[University of Abuja, Olorunlogbon Joshua, K., Ibrahim Bisallah, H., &
University of Abuja. (2023). Challenges and Opportunities of Secondary
Use of health Data in Developing Countries. *KIU Journal of Science,
Engineering and Technology*, *2*(1), 176--181.
https://doi.org/10.59568/KJSET-2023-2-1-22](https://www.zotero.org/google-docs/?xR8vIr)

[V, A. U., Tamilarasi, K., Maheswari, K., Ramesh, S., Isaac, S., &
Rajaram, A. (2023). *A Decentralized Smart Healthcare Monitoring System
using Deep Federated Learning Technique for IoMT*. In Review.
https://doi.org/10.21203/rs.3.rs-3339998/v1](https://www.zotero.org/google-docs/?xR8vIr)

[Villanueva-Miranda, I., & Akbar, M. (2021). Integrating Heterogeneous
Data for a Multi-disease Outbreak Detection Framework. *2021 IEEE
International Conference on Big Data (Big Data)*, 2828--2837.
https://doi.org/10.1109/BigData52589.2021.9671841](https://www.zotero.org/google-docs/?xR8vIr)

[Wang, C., Zhao, H., & Zhang, H. (2020). Chinese College Students Have
Higher Anxiety in New Semester of Online Learning During COVID-19: A
Machine Learning Approach. *Frontiers in Psychology*, *11*, 587413.
https://doi.org/10.3389/fpsyg.2020.587413](https://www.zotero.org/google-docs/?xR8vIr)

[Wang, P., Zhong, Z., & Wang, J. (2025). Efficient federated learning
via aggregation of base models. *PLOS One*, *20*(8), e0327883.
https://doi.org/10.1371/journal.pone.0327883](https://www.zotero.org/google-docs/?xR8vIr)

[Wang, T., Du, Y., Gong, Y., Raymond Choo, K. K., & Guo, Y. (2023).
Applications of Federated Learning in Mobile Health: Scoping Review.
*Journal of Medical Internet Research*, *25*.
https://doi.org/10.2196/43006](https://www.zotero.org/google-docs/?xR8vIr)

[Wang, X., Jiang, Y., Pan, G., Luo, Z., Xiao, M., Yang, L., Shi, X.,
Huo, Y., Li, M., & Zhang, L. (2026). A data privacy protection method
for infectious disease prediction models with balanced training speed
and accuracy. *Scientific Reports*, *16*(1), 7415.
https://doi.org/10.1038/s41598-026-38906-9](https://www.zotero.org/google-docs/?xR8vIr)

[Wanyana, M. W., King, P., Migisha, R., Kwesiga, B., Okello, P. E.,
Kadobera, D., Bulage, L., Kayiwa, J., Nankya, A. M., Ario, A. R., &
Harris, J. R. (2024). Evaluation of the sentinel yellow fever
surveillance system in Uganda, 2017--2022: Strengths and weaknesses.
*BMC Infectious Diseases*, *24*(1), 686.
https://doi.org/10.1186/s12879-024-09580-x](https://www.zotero.org/google-docs/?xR8vIr)

[Wei, K., Li, J., Ding, M., Ma, C., Yang, H. H., Farokhi, F., Jin, S.,
Quek, T. Q. S., & Vincent Poor, H. (2020). Federated Learning With
Differential Privacy: Algorithms and Performance Analysis. *IEEE
Transactions on Information Forensics and Security*, *15*, 3454--3469.
https://doi.org/10.1109/TIFS.2020.2988575](https://www.zotero.org/google-docs/?xR8vIr)

[White, E. B., Hernández-Ramírez, R. U., Majwala, R. K., Nalugwa, T.,
Reza, T., Cattamanchi, A., Katamba, A., & Davis, J. L. (2022). Is
aggregated surveillance data a reliable method for constructing
tuberculosis care cascades? A secondary data analysis from Uganda. *PLOS
Global Public Health*, *2*(11), e0000716.
https://doi.org/10.1371/journal.pgph.0000716](https://www.zotero.org/google-docs/?xR8vIr)

[World Health Organization. (n.d.). *WHO Toolkit for Routine health
Information Systems Data, modules*.
Data-Collection-Tools/Health-Service-Data/Toolkit-for-Routine-Health-Information-System-Data.
Retrieved November 5, 2025, from
https://www.who.int/data/data-collection-tools/health-service-data/toolkit-for-routine-health-information-system-data/modules](https://www.zotero.org/google-docs/?xR8vIr)

[Yang, X., & Li, J. (2025). A clustering-based federated deep learning
approach for enhancing diabetes management with privacy-preserving edge
artificial intelligence. *Healthcare Analytics*, *7*, 100392.
https://doi.org/10.1016/j.health.2025.100392](https://www.zotero.org/google-docs/?xR8vIr)

[Zhao, Y., Zhao, J., Yang, M., Wang, T., Wang, N., Lyu, L., Niyato, D.,
& Lam, K.-Y. (2021). Local Differential Privacy-Based Federated Learning
for Internet of Things. *IEEE Internet of Things Journal*, *8*(11),
8836--8853.
https://doi.org/10.1109/JIOT.2020.3037194](https://www.zotero.org/google-docs/?xR8vIr)

[Zheng, P., Zhu, Y., Hu, Y., Zhang, Z., & Schmeink, A. (2024). Federated
Learning in Heterogeneous Networks With Unreliable Communication. *IEEE
Transactions on Wireless Communications*, *23*(4), 3823--3838.
https://doi.org/10.1109/TWC.2023.3311824](https://www.zotero.org/google-docs/?xR8vIr)

[Zhu, W., Luo, J., & White, A. D. (2022). Federated learning of
molecular properties with graph neural networks in a heterogeneous
setting. *Patterns*, *3*(6), 100521.
https://doi.org/10.1016/j.patter.2022.100521](https://www.zotero.org/google-docs/?xR8vIr)

[^1]: [Devi et al., "An Adaptive Neuro Fuzzy Inference System for
    computationally intensive, posing a challenge for the
    fragmentedwhichrediction of Anxiety of
    Students."](https://www.zotero.org/google-docs/?evLSTT)

[^2]: [Educative, "What Is Federated
    Averaging."](https://www.zotero.org/google-docs/?broken=JhKVst)

[^3]: [Liu et al., "Projected Federated Averaging with
    Heterogeneominimizes client drift, thereby stabilizing federated
    learningus Differential Privacy.Otherminimizesalgorthat the baseline
    algorithm FedAvg does not resolveithmthe
    ,"](https://www.zotero.org/google-docs/?Pblxpi)

[^4]: [Asad et al., "Federated Proximal Optimization for
    Privacy-,Preserving Heart Disease Prediction"; Li et al., "Federated
    Optimization in Heterogeneous
    Networks."](https://www.zotero.org/google-docs/?rp1VbL)
