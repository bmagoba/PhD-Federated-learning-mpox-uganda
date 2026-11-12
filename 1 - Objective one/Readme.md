# Objective one documentation

Characterize and harmonize clinical and contextual data using the OMOP CDM to support privacy-preserving federated learning in Uganda by December 2027.

# Phase One

## Stakeholder mapping

# Phase Two

## Datasets Identified

### Clinical

1. Go.Data - Cases
2. Go.Data - Contacts
3. eAfya 
4. Results Dispatch System

### Contextual

1. Environmental - Rainfall, Temperature, Humidity
2. Mobility - Movement patterns

### Proceedings

## A. Data Inventory and Access assessment

Data inventory and access assessment is an initial stage of data preprocessing that involves identifying available data sources, understanding their characteristics, and assessing whether the data can be accessed and used for the intended analysis. It helps establish what data exist, where they are stored, who owns them, and whether they are suitable and accessible for the study. The table includes the structure below:

```
1. Data Sources
```
2. Geographical coverage
3. Periods covered
4. Legal and source custodians
5. Technical operator and hosting environment
6. Accountable data steward
7. Data dictionary available?
8. Type of data - Patient-level or aggregate-level?

### [Output: Inventory and metadata catalogue_version1_11/11/2026](https://github.com/bmagoba/PhD-Federated-learning-mpox-uganda/blob/main/Objective%20one/Data%20Preprocessing/Step%20A%20-%20Inventory%20data%20access%20assessment/Data%20Inventory%20and%20metadata%20catalogue_Version1_11112026.docx)

## B. Data Profiling and Characterzation

This step establishes the structure, content and quality of each dataset before harmonisation. The following steps were followed for each dataset:

1. Structural characteristics: Number of variables, variable types, tables and relationships.
2. Completeness: Proportion of missing values for important variables.
3. Consistency: Differences in definitions, coding and formatting.
4. Uniqueness: Duplicate cases, laboratory records and patient identifiers.
5. Temporal characteristics: Reporting frequency, date coverage and reporting delays.
6. Geographic characteristics: District names, administrative codes and spatial resolution.
7. Semantic characteristics: Whether similar variables have equivalent clinical or epidemiological meanings.

### Output: Multisource data characterization and profiling report

## C. Integration and Interoperability Assessment

This step involves revieweing data dictionaries to determine linkage feasibility at individual, health facility, district or time-period level. A cross-source variable mapping matrix has been developed and accessed hereXXX

### Output: Data integration and interoperability feasibility assessment

## D. OMOP CDM  mapping and ETL design

We shall use the OHDSI tools to develop mappings from the source datasets into the OMOP CDM. Tools include the WhiteRabbot for profiling the dataset, Rabbit-in-a-hat for structural mapping and ETL specification, and USAGI + Athen for vocabulary/semantic mapping.

### Output: OMOP Source-to-target mapping specification (Scan reports, semantic mappings, ETL design, Vocabulary mappings) 


## E. Implementation and harmonization

## F. Data quality and validation

## G. Federated Learning readiness
