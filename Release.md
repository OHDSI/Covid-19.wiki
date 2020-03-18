# Under construction - will be released soon
## ETL instructions for conversions of data assets for the purpose of research of Covid-19.

Here is what we changed compared to the previous standard release:
 
### 1. New Covid-19 related concept

A number of vocabularies updated and added concepts around COVID-19. We incorporated them into Standard Concept (SNOMED, LOINC) and non-standard source Concepts (ICD10, ICD10CM, KCD7, ICD10CN).

### 2. Revised mapping of new and existing concepts

We identified relevant existing concepts potentially used in cohort definitions for COVID-19 study-a-thon and subsequent research:

- Existing mappings.
- De-novo mapping of unmapped concepts (EDI, ...).
- Domain reassignments, e.g. some tests.

### 3. New concepts

In order to support Standard coding with COVED-19 related concepts, we created XX new concepts in our ‘OMOP Extension’ vocabulary of different Domains. They were placed into the existing SNOMED and LOINC hierarchy.

**Note: **These are concepts that might be overwritten later by the authoritative vocabularies. But we will deprecate and upgrade them appropriately if and when that happens.

### 4. Instructions for ETL 

- The Covid-19 diagnosis: SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) is the main representative concept, with a mixed pool (SNOMED, OMOP Extension) of concepts hierarchically under this concept, which should be selected based on granularity.

- For ICD10CM, instead of adding Covid-19 directly, the CDC introduced [coding guidelines](https://www.cdc.gov/nchs/data/icd/ICD-10-CM-Official-Coding-Gudance-Interim-Advice-coronavirus-feb-20-2020.pdf) based on post-coordination of codes. They have to be ETLed as following:

<details><summary><strong>Click to expand - ICD10CM mapping example</strong></summary>
<p>
source_vocabulary_id|source_code|target_concept_name|target_concept_code|target_domain_id|target_concept_class_id|target_vocabulary_id
|---|---|---|---|---|---|---|
ICD10CM|B97.29+J98.8|Respiratory infection caused by severe acute respiratory syndrome coronavirus 2|OMOP generatedXXXXX|Condition|Clinical Finding|OMOP Extension
ICD10CM|B97.29+J22|Infection of lower respiratory tract caused by severe acute respiratory syndrome coronavirus 2|OMOP generatedXXXXX|Condition|Clinical Finding|OMOP Extension
ICD10CM|B97.29+J40|Bronchitis caused by severe acute respiratory syndrome coronavirus 2|OMOP generatedXXXXX|Condition|Clinical Finding|OMOP Extension
ICD10CM|B97.29+J20.8|Acute bronchitis caused by severe acute respiratory syndrome coronavirus 2|OMOP generatedXXXXX|Condition|Clinical Finding|OMOP Extension
ICD10CM|B97.29+J12.89|Pneumonia caused by 2019 novel coronavirus|1240551000000105|Condition|Clinical Finding|SNOMED
ICD10CM|B97.29+J80|Acute respiratory distress syndrome (ARDS) caused by severe acute respiratory syndrome coronavirus 2|OMOP generatedXXXXX|Condition|Clinical Finding|OMOP Extension
</p>
</details>