# Under construction - will be released soon
## ETL instructions for conversions of data assets for the purpose of research of COVID-19.

Here is what we changed compared to the previous routine releases:
 
### 1. New COVID-19 related concept

A number of vocabularies updated and added concepts around COVID-19. We incorporated them into Standard Concept (SNOMED, LOINC, CPT4, HCPCS) and non-standard source Concepts (ICD10, KCD7, ICD10CN).

<details><summary><strong>Click to expand - New concepts added</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id
|---|---|---|---|
|||||

</p>
</details>

### 2. Revised mapping of new and existing concepts

We identified relevant [existing concepts](https://github.com/OHDSI/COVID-19/tree/vocabularies_for_phenotypes/Vocabulary/sql/phenotypes) potentially used in cohort definitions for COVID-19 study-a-thon and subsequent research. [We worked on](https://github.com/OHDSI/Covid-19/wiki/Vocabularies-Progress-status):
- Existing mappings review/update.
- De-novo mapping of unmapped concepts (ICD10, ICD10CM, ICD10CN, KCD7, Read, EDI, LOINC).
- Domain reassignments, e.g. some tests to Measurement Domain & suspected diseases to Condition Domain. 

### 3. New OMOP concepts

In order to support Standard coding with COVID-19 related concepts, we created 64 new concepts in our ‘OMOP Extension’ vocabulary of different Domains. They were placed into the existing SNOMED and LOINC hierarchy.

<details><summary><strong>Click to expand - New OMOP concepts added</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id
|---|---|---|---|
|||||

</p>
</details>

**Note: **These are concepts that might be overwritten later by the authoritative vocabularies. But we will deprecate and upgrade them appropriately if and when that happens.

### 4. Instructions for ETL 

- The COVID-19 diagnosis: SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) is the main representative concept, with a mixed pool (SNOMED, OMOP Extension) of concepts hierarchically under this concept, which should be selected based on granularity.

- For ICD10CM, instead of adding COVID-19 directly, the CDC introduced [coding guidelines](https://www.cdc.gov/nchs/data/icd/ICD-10-CM-Official-Coding-Gudance-Interim-Advice-coronavirus-feb-20-2020.pdf) based on post-coordination of codes. They have to be ETLed as following:

<details><summary><strong>Click to expand - ICD10CM mapping example</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
|||||||

</p>
</details>

- Emergency use codes (ICD10, KCD7, ICD10CN) were mapped in vocabularies to SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) and might be ETLed using the concept_relationship if coded separately. In case of using of dual coding, the combination of COVID-19-specific code and manifestations-specific code should be ETLed in the same way as described for ICD10CM.

<details><summary><strong>Click to expand - Emergency use codes and mapping</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|---|---|
||||||||

</p>
</details>


- In order to represent the fact of patient's isolation or being under investigation, the Visit concepts were added. Such information should be ETLs in the following way:

<details><summary><strong>Click to expand - Mapping to Visit Domain</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
|||||||

</p>
</details> 


- A representation of the patient's status (in accordance to COVID-19 case defenition) should be implemented using the condition_status_concept_id field in the following way:

<details><summary><strong>Click to expand - Mapping to Condition Status</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
|||||||

</p>
</details>

- In order to represent the laboratory that performed testing, the measurement_type_concept_id field should be used in the following way:

<details><summary><strong>Click to expand - Mapping to measurement type</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
|||||||

</p>
</details> 