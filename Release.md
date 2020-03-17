# Under construction - will be released soon
## In order to address the COVID-19, the vocabulary team would like to announces the result of vigorous work done:

### 1. The vocabularies that provided the special novel concepts for the COVID-19 have been updated. They includes Standard concept (SNOMED, LOINC) and Source non-standard concepts (ICD10, ICD10CM, KCD7, ICD10CN).

### 2. We identified all the concepts that are relevant to COVID-related stuff and the concepts that potentially might be used in cohort definition during the COVID-19 study-a-thon. Then these concepts were worked on:

- We reviewed and corrected where needed the existing mappings.
- We get mapped a sufficient portion of non-mapped concepts (EDI, ...).
- For some SNOMED laboratory tests and instrumental tests, the Domain was reassigned to ‘Measurement’.

### 3. In order to provide the possibility of Standard coding of COVED-19 related stuff, we created XX brand new concepts that raised a novel ‘OMOP Extension’ vocabulary that might be used among the different Domains. Also, a comprehensive hierarchy between SNOMED, LOINC and OMOP Extension has been built.

### 4. To support the ETL process we’d like to address some points:
- COVID-19 diagnosis coding. We assembled a mixed pool (SNOMED, OMOP Extension) of concepts that all hierarchically located under the SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) concept now. Depending on the granularity of the source data, the mentioned concept or any of the descendants representing different forms of COVID-19 may be used.

E.g., ICD10CM dual coding done in accordance with [the U.S. CDC’s guidelines](https://www.cdc.gov/nchs/data/icd/ICD-10-CM-Official-Coding-Gudance-Interim-Advice-coronavirus-feb-20-2020.pdf) should be converted to OMOP CDM in such a way:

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