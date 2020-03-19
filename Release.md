# Under construction - will be released soon
# ETL instructions for conversions of data assets for the purpose of research of COVID-19.

### Here is what we changed compared to the previous routine releases:
 
### 1. New COVID-19 related concept.

A number of vocabularies updated and added concepts around COVID-19. We incorporated them into Standard Concept (SNOMED, LOINC, CPT4, HCPCS) and non-standard source Concepts (ICD10, KCD7, ICD10CN).

<details><summary><strong>Click to expand - New concepts added</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id
|---|---|---|---|
|||||

</p>
</details>

### 2. Revised mapping of new and existing concepts.

We identified relevant [existing concepts](https://github.com/OHDSI/COVID-19/tree/vocabularies_for_phenotypes/Vocabulary/sql/phenotypes) potentially used in cohort definitions for COVID-19 study-a-thon and subsequent research. [We worked on](https://github.com/OHDSI/Covid-19/wiki/Vocabularies-Progress-status):
- Existing mappings review/update.
- De-novo mapping of unmapped concepts (ICD10, ICD10CM, ICD10CN, KCD7, Read, EDI, LOINC).
- Domain reassignments, e.g. some tests to Measurement Domain & suspected diseases to Condition Domain. 

### 3. New OMOP concepts.

In order to support Standard coding with COVID-19 related concepts, we created 64 new concepts in our ‘OMOP Extension’ vocabulary of different Domains. They were placed into the existing SNOMED and LOINC hierarchy.

<details><summary><strong>Click to expand - New OMOP concepts added</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id|concept_class_id
|---|---|---|---|---|
756023|Acute bronchitis caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756031|Bronchitis caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756039|Respiratory infection caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756044|Acute respiratory distress syndrome (ARDS) caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756061|Asymptomatic infection caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756081|Infection of lower respiratory tract caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension|Clinical Finding
756029|Detection of severe acute respiratory syndrome coronavirus 2 in Respiratory specimen|Measurement|OMOP Extension|Procedure
756055|Measurement of severe acute respiratory syndrome coronavirus 2|Measurement|OMOP Extension|Procedure
756065|Detection of severe acute respiratory syndrome coronavirus 2 in Unspecified specimen|Measurement|OMOP Extension|Procedure
756084|Detection of severe acute respiratory syndrome coronavirus 2 using polymerase chain reaction technique in Unspecified specimen|Measurement|OMOP Extension|Procedure
756085|Detection of severe acute respiratory syndrome coronavirus 2 using polymerase chain reaction technique in Respiratory specimen|Measurement|OMOP Extension|Procedure
756022|Exposure to patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756027|Healthcare contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756035|Healthcare contact of Patient with another patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756037|Presence in a laboratory handling suspected or confirmed cases samples of disease caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756041|Close contact with symptomatic patient with confirmed or presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756045|Household contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756047|Healthcare contact of Healthcare worker with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756050|Exposure to patient with severe acute lower respiratory distress (SARS) of unknown etiology|Observation|OMOP Extension|Event
756062|Community contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756064|Suspected exposure (but ruled out after evaluation) to severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756068|Close contact with patient with presumptive/probable (then not confirmed) case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756069|Close contact with patient with confirmed or presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756072|Presence in a healthcare facility where disease caused by severe acute respiratory syndrome coronavirus 2 has been managed|Observation|OMOP Extension|Event
756075|Exposure to patient with presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756076|Close contact with patient with presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756077|Close contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756079|Healthcare contact of Visitor with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756082|Exposure to patient with presumptive/probable (then not confirmed) case caused by severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756083|Suspected exposure to severe acute respiratory syndrome coronavirus 2|Observation|OMOP Extension|Event
756024|History of Close contact with patient with presumptive/probable (then not confirmed) case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756025|History of Exposure to patient with presumptive/probable (then not confirmed) case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756026|History of travel to Wuhan in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756028|History of Close contact with symptomatic patient with confirmed or presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756030|History of Contact with live/dead animals, raw meat or insect bites in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756032|History of travel to Hubei in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756033|History of Healthcare contact of Visitor with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756034|History of Exposure to patient with severe acute lower respiratory distress (SARS) of unknown etiology in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756036|History of Close contact with patient with confirmed or presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756038|History of Exposure to patient with presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756040|History of Close exposure to severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756042|History of Community contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756043|History of travel to an area with documented cases of infection caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756046|Person Employed as a Healthcare Worker|Observation|OMOP Extension|Context-dependent
756048|History of Suspected exposure to severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756049|History of Suspected exposure (but ruled out after evaluation) to severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756051|Person Employed in a Microbiology laboratory|Observation|OMOP Extension|Context-dependent
756052|History of Exposure to patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756053|History of travel to Italy in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756054|History of Presence in a laboratory handling suspected or confirmed cases samples of disease caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756056|History of travel to South Korea in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756057|Travel in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756058|History of Healthcare contact of Patient with another patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756059|History of travel to Iran in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756060|History of Close contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756063|History of Animal exposure in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756066|History of Exposure to severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756067|History of Healthcare contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756070|History of Direct contact with animals in countries where COVID-19 is known to be circulating in animal populations or where human infections have occurred as a result of presumed zoonotic transmission in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756071|History of Presence in a healthcare facility where disease caused by severe acute respiratory syndrome coronavirus 2 has been managed in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756073|History of Healthcare contact of Healthcare worker with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756074|History of travel to China in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756078|History of Close contact with patient with presumptive/probable case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent
756080|History of Household contact with patient with confirmed case caused by severe acute respiratory syndrome coronavirus 2 in the 14 days prior to illness onset|Observation|OMOP Extension|Context-dependent

</p>
</details>

##### **Note: These are concepts that might be overwritten later by the authoritative vocabularies. But we will deprecate and upgrade them appropriately if and when that happens.

### 4. Instructions for ETL.

#### 4.1 The usage of previously existing codes for COVID-19 coding in timing context.

When COVID-19 appeared, the coding systems around the world were not able to provide immediate solution for coding. On this reason, the coding was and being performed by the usage of previously existing non-specific codes or their combinations.
To address this issue, we do not change the previously existing mappings for the codes that are not specifically created for the COVID-19. This is a task of ETL to asses such codes in the timing context and to map them properly: using old mappings from concept_relationship table in pre-epidemic period and using the described rules during the epidemic.


#### 4.2 The COVID-19 diagnosis Standard terminology.
SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) is the main representative concept, with a mixed pool (SNOMED, OMOP Extension) of concepts hierarchically under this concept, which should be selected based on granularity.


#### 4.3 Emergency use codes.
Emergency use codes (ICD10, KCD7, ICD10CN) were mapped in vocabularies to SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) and might be ETLed using the concept_relationship if coded separately. In case of using of dual coding, the combination of COVID-19-specific code and manifestations-specific code should be ETLed in the same way as described for ICD10CM.

<details><summary><strong>Click to expand - Emergency use codes and mapping</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|---|---|
||||||||

</p>
</details>


#### 4.4 ICD10CM mapping to Standard terminology.

For ICD10CM, instead of adding COVID-19 directly, the CDC introduced [coding guidelines](https://www.cdc.gov/nchs/data/icd/ICD-10-CM-Official-Coding-Gudance-Interim-Advice-coronavirus-feb-20-2020.pdf) based on post-coordination of codes. They have to be ETLed as following:

<details><summary><strong>Click to expand - ICD10CM mapping example</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
ICD10CM|B97.29+J98.8|756039|Respiratory infection caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension
ICD10CM|B97.29+J22|756081|Infection of lower respiratory tract caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension
ICD10CM|B97.29+J40|756031|Bronchitis caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension
ICD10CM|B97.29+J20.8|756023|Acute bronchitis caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension
ICD10CM|B97.29+J12.89|37310285|Pneumonia caused by 2019 novel coronavirus|Condition|SNOMED
ICD10CM|B97.29+J80|756044|Acute respiratory distress syndrome (ARDS) caused by severe acute respiratory syndrome coronavirus 2|Condition|OMOP Extension

</p>
</details>


##### **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.



#### 4.5 New Visit introduction.
In order to represent the fact of patient's isolation or being under investigation, the Visit concepts were added. Such information should be ETLs in the following way:

<details><summary><strong>Click to expand - Mapping to Visit Domain</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
CDC case definition|Person under investigation|32761|Person Under Investigation (PUI)|Visit|Visit
| | |32759|Home isolation|Visit|Visit
| | |32760|Isolation in inpatient setting|Visit|Visit

</p>
</details> 

##### **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

#### 4.6 COVID-19 case definition and suspected COVID-19.
A representation of the patient's status (in accordance to COVID-19 case defenition) should be implemented using the condition_status_concept_id field in the following way:

<details><summary><strong>Click to expand - Mapping to Condition Status</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
WHO/ECDC case definition|Suspected case|4217851|Suspected|Observation|SNOMED
ICD10CM|Z20.828|4217851|Suspected|Observation|SNOMED
WHO/ECDC case definition|Probable case|764222|Probable|Observation|SNOMED
CDC case definition|Presumptive positive case|36715206|Presumptive positive|Meas Value|SNOMED
CDC case definition|Laboratory-confirmed case|4194404|Disorder confirmed|Observation|SNOMED
WHO/ECDC case definition|Confirmed case|4194404|Disorder confirmed|Observation|SNOMED
ICD10CM|B97.29|4194404|Disorder confirmed|Observation|SNOMED

</p>
</details>

##### **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

#### 4.7 Testing laboratory type.
In order to represent the laboratory that performed testing, the measurement_type_concept_id field should be used in the following way:

<details><summary><strong>Click to expand - Mapping to measurement type</strong></summary>
<p>

source_vocabulary_id|source_code|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|
HCPCS|U0001|32762|Reference Lab result|Type Concept|Meas Type
HCPCS|U0002|44818702|Lab result|Type Concept|Meas Type

</p>
</details>

##### **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.


#### 4.8 SARS-CoV-2 testing Standard terminology.

#### 4.9 SARS-CoV-2 Exposure/Suspected exposure Standard terminology.

#### 4.10 SARS-CoV-2 History of Exposure/Suspected exposure Standard terminology.

#### 4.11 History of travelling Standard terminology.

#### 4.12 History of Animal exposure Standard terminology.

#### 4.13 History of Animal exposure Standard terminology.







