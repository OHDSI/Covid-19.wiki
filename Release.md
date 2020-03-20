# Under construction - will be released soon
# ETL instructions for conversions of data assets for the purpose of research of COVID-19.

Friends: This is an ad-hoc release for the purpose of creating harmonized data assets for our Covid-19 Study-a-thon on the 26-Mar-2020. Here is what you need to know about this release and how it differs from the usual releases:

### 1. Revised mapping of new and existing concepts.

We identified relevant [existing concepts](https://github.com/OHDSI/COVID-19/tree/vocabularies_for_phenotypes/Vocabulary/sql/phenotypes) potentially used in cohort definitions for COVID-19 study-a-thon and subsequent research.

[We worked on](https://github.com/OHDSI/Covid-19/wiki/Vocabularies-Progress-status):

#### 1.1 Existing mappings review/update.
#### 1.2 De-novo mapping of unmapped concepts (ICD10, ICD10CM, ICD10CN, KCD7, Read, EDI, LOINC).
#### 1.3 Domain reassignments, e.g. some tests to Measurement Domain and [suspected diseases](http://athena.ohdsi.org/search-terms/terms/4219847) to Condition Domain. 

<details><summary>Click to expand - Concepts with updated Domain.</summary>
<p>

old_domain_id|new_domain_id|concept_id|concept_name|vocabulary_id|concept_class_id
|---|---|---|---|---|---|
Observation|Condition|4219847|Disease suspected|SNOMED|Clinical Finding|41769001
Condition|Measurement|764933|Virus not detected|SNOMED|Clinical Finding|871000124102
Condition|Measurement|4038778|O/E -skin temperature abnormal|SNOMED|Clinical Finding|163633002
Condition|Measurement|4039791|O/E - rectal temperature|SNOMED|Clinical Finding|164294007
Condition|Measurement|4039792|O/E - core temperature|SNOMED|Clinical Finding|164295008
Condition|Measurement|4039794|O/E - temperature normal|SNOMED|Clinical Finding|164300005
Condition|Measurement|4039795|O/E - temperature elevated|SNOMED|Clinical Finding|164303007
Condition|Measurement|4039796|O/E - hyperpyrexia - greater than 40.5 degrees Celsius|SNOMED|Clinical Finding|164304001
Condition|Measurement|4040104|O/E - groin temperature|SNOMED|Clinical Finding|164293001
Condition|Measurement|4040106|O/E - temperature low|SNOMED|Clinical Finding|164301009
Condition|Measurement|4040267|O/E - fever - general|SNOMED|Clinical Finding|164285001
Condition|Measurement|4040474|O/E - method fever registered|SNOMED|Clinical Finding|164290003
Condition|Measurement|4040476|O/E - axillary temperature|SNOMED|Clinical Finding|164292006
Condition|Measurement|4061901|O/E - rate of respiration|SNOMED|Clinical Finding|162913005
Condition|Measurement|4077057|O/E - oral temperature|SNOMED|Clinical Finding|275874003
Condition|Measurement|4141062|Fever greater than 100.4 Fahrenheit|SNOMED|Clinical Finding|426000000
Condition|Measurement|4151775|O/E - tympanic temperature|SNOMED|Clinical Finding|315632006
Condition|Measurement|4164378|O/E - hyperpyrexia|SNOMED|Clinical Finding|274308003
Condition|Measurement|4231947|Virus present|SNOMED|Clinical Finding|438508001
Condition|Measurement|4276586|Finding of HIV status|SNOMED|Clinical Finding|365866002
Condition|Measurement|37310281|2019 novel coronavirus not detected|SNOMED|Clinical Finding|1240591000000102
Condition|Measurement|46272568|Bacteria present|SNOMED|Clinical Finding|710954001


</p>
</details>
 
> **Note: All the descendants inherit the parent's Domain.
 
***
 
### 2. New COVID-19 related concept.

A number of vocabularies updated and added concepts around COVID-19. We incorporated them into Standard concepts (SNOMED, LOINC, CPT4, HCPCS) and non-standard Source concepts (ICD10, KCD7, ICD10CN).

<details><summary><strong>Click to expand - New concepts added</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id|concept_class_id|concept_code
|---|---|---|---|---|---|
700360|Infectious agent detection by nucleic acid (DNA or RNA); severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2) (Coronavirus disease [COVID-19]), amplified probe technique|Procedure|CPT4|CPT4|87635
40218805|Testing for SARS-CoV-2 in CDC laboratory|Observation|HCPCS|HCPCS|U0001
40218804|Testing for SARS-CoV-2 in non-CDC laboratory|Observation|HCPCS|HCPCS|U0002
45756093|Emergency use of U07.1 \| Disease caused by severe acute respiratory syndrome coronavirus 2|Condition|ICD10|ICD10 code|U07.1
710159|Confirmed COVID-19, excluding pneumonia (machine translation)|Observation|ICD10CN|ICD10 code|U07.100x002
710158|COVID-19 (machine translation)|Observation|ICD10CN|ICD10 code|U07.100
710155|COVID-19 pneumonia (machine translation)|Observation|ICD10CN|ICD10 code|U07.100x003
710156|COVID-19 pneumonia (machine translation)|Observation|ICD10CN|ICD10 code|U07.100x001
710160|Emergency use of U07.1 \| Disease caused by severe acute respiratory syndrome coronavirus 2|Observation|ICD10CN|ICD10 code|U07.1
710157|Suspected case of COVID-19 (machine translation)|Procedure|ICD10CN|ICD10 code|Z03.800x001
42501115|Emergency use of U07.1 \| Disease caused by severe acute respiratory syndrome coronavirus 2|Condition|KCD7|KCD7 code|U07.1
586414|Novel coronavirus infection|Condition|KCD7|KCD7 code|U18.1
586415|Provisional assignment of new diseases or emergency use|Condition|KCD7|KCD7 code|U18
706164|Middle East respiratory syndrome coronavirus (MERS-CoV) RNA [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94501-4
706162|Respiratory viral pathogens DNA and RNA panel - Respiratory specimen Qualitative by NAA with probe detection|Measurement|LOINC|Lab Test|94499-1
706166|SARS coronavirus 2 E gene [Cycle Threshold #] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94509-7
706174|SARS coronavirus 2 E gene [Presence] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94315-9
706181|SARS coronavirus 2 IgG Ab [Presence] in Serum or Plasma by Immunoassay|Measurement|LOINC|Lab Test|94507-1
706177|SARS coronavirus 2 IgG Ab [Units/volume] in Serum or Plasma by Immunoassay|Measurement|LOINC|Lab Test|94505-5
706179|SARS coronavirus 2 IgG and IgM panel - Serum or Plasma by Immunoassay|Measurement|LOINC|Lab Test|94504-8
706176|SARS coronavirus 2 IgG and IgM panel - Serum or Plasma Qualitative by Immunoassay|Measurement|LOINC|Lab Test|94503-0
706180|SARS coronavirus 2 IgM Ab [Presence] in Serum or Plasma by Immunoassay|Measurement|LOINC|Lab Test|94508-9
706178|SARS coronavirus 2 IgM Ab [Units/volume] in Serum or Plasma by Immunoassay|Measurement|LOINC|Lab Test|94506-3
706167|SARS coronavirus 2 N gene [Cycle Threshold #] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94510-5
706157|SARS coronavirus 2 N gene [Cycle Threshold #] in Unspecified specimen by Nucleic acid amplification using primer-probe set N1|Measurement|LOINC|Lab Test|94311-8
706155|SARS coronavirus 2 N gene [Cycle Threshold #] in Unspecified specimen by Nucleic acid amplification using primer-probe set N2|Measurement|LOINC|Lab Test|94312-6
706161|SARS coronavirus 2 N gene [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94533-7
706175|SARS coronavirus 2 N gene [Presence] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94316-7
706156|SARS coronavirus 2 N gene [Presence] in Unspecified specimen by Nucleic acid amplification using primer-probe set N1|Measurement|LOINC|Lab Test|94307-6
706154|SARS coronavirus 2 N gene [Presence] in Unspecified specimen by Nucleic acid amplification using primer-probe set N2|Measurement|LOINC|Lab Test|94308-4
706168|SARS coronavirus 2 ORF1ab region [Cycle Threshold #] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94511-3
706160|SARS coronavirus 2 RdRp gene [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94534-5
706173|SARS coronavirus 2 RdRp gene [Presence] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94314-2
706158|SARS Coronavirus 2 RNA panel - Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94531-1
706169|SARS Coronavirus 2 RNA panel - Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94306-8
706163|SARS coronavirus 2 RNA [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94500-6
706170|SARS coronavirus 2 RNA [Presence] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94309-2
706159|SARS coronavirus+SARS-like coronavirus+SARS coronavirus 2+MERS coronavirus RNA [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94532-9
706165|SARS coronavirus+SARS-like coronavirus+SARS coronavirus 2 RNA [Presence] in Respiratory specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94502-2
706172|SARS-like Coronavirus N gene [Cycle Threshold #] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94313-4
706171|SARS-like Coronavirus N gene [Presence] in Unspecified specimen by NAA with probe detection|Measurement|LOINC|Lab Test|94310-0
37310269|Disease caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240751000000100
37311061|Disease caused by severe acute respiratory syndrome coronavirus 2|Condition|SNOMED|Clinical Finding|840539006
37310284|Encephalopathy caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240561000000108
37310283|Gastroenteritis caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240571000000101
37310286|Infection of upper respiratory tract caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240541000000107
37310287|Myocarditis caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240531000000103
37310254|Otitis media caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240521000000100
37310285|Pneumonia caused by 2019 novel coronavirus|Condition|SNOMED|Clinical Finding|1240551000000105
37310268|Suspected disease caused by 2019 novel coronavirus|Condition|SNOMED|Context-dependent|1240761000000102
37311060|Suspected disease caused by severe acute respiratory coronavirus 2|Condition|SNOMED|Context-dependent|840544004
37310282|2019 novel coronavirus detected|Measurement|SNOMED|Clinical Finding|1240581000000104
37310281|2019 novel coronavirus not detected|Measurement|SNOMED|Clinical Finding|1240591000000102
37310255|Detection of 2019 novel coronavirus using polymerase chain reaction technique|Measurement|SNOMED|Procedure|1240511000000106
37310258|Measurement of 2019 novel coronavirus antibody|Measurement|SNOMED|Procedure|1240461000000109
37310257|Measurement of 2019 novel coronavirus antigen|Measurement|SNOMED|Procedure|1240471000000102
37310279|Did not attend 2019 novel coronavirus vaccination|Observation|SNOMED|Clinical Finding|1240631000000102
37310280|High priority for 2019 novel coronavirus vaccination|Observation|SNOMED|Clinical Finding|1240601000000108
37310277|2019 novel coronavirus vaccination contraindicated|Observation|SNOMED|Context-dependent|1240661000000107
37310278|2019 novel coronavirus vaccination declined|Observation|SNOMED|Context-dependent|1240651000000109
37310267|2019 novel coronavirus vaccination invitation short message service text message sent|Observation|SNOMED|Context-dependent|1240781000000106
37310275|2019 novel coronavirus vaccination not done|Observation|SNOMED|Context-dependent|1240681000000103
37310276|2019 novel coronavirus vaccination not indicated|Observation|SNOMED|Context-dependent|1240671000000100
37310274|2019 novel coronavirus vaccine not available|Observation|SNOMED|Context-dependent|1240701000000101
37310271|Advice given about 2019 novel coronavirus by telephone|Observation|SNOMED|Context-dependent|1240731000000107
37310272|Advice given about 2019 novel coronavirus infection|Observation|SNOMED|Context-dependent|1240721000000105
37310273|Educated about 2019 novel coronavirus infection|Observation|SNOMED|Context-dependent|1240711000000104
37310260|Close exposure to 2019 novel coronavirus infection|Observation|SNOMED|Event|1240441000000108
37310261|Exposure to 2019 novel coronavirus infection|Observation|SNOMED|Event|1240431000000104
37311059|Exposure to severe acute respiratory syndrome coronavirus 2|Observation|SNOMED|Event|840546002
37310270|2019 novel coronavirus serology|Observation|SNOMED|Observable Entity|1240741000000103
37310266|2019 novel coronavirus|Observation|SNOMED|Organism|1240381000000105
37311065|Severe acute respiratory syndrome coronavirus 2|Observation|SNOMED|Organism|840533007
37310259|Telephone consultation for suspected 2019 novel coronavirus|Observation|SNOMED|Procedure|1240451000000106
37310262|Serotype 2019 novel coronavirus|Observation|SNOMED|Qualifier Value|1240421000000101
37310264|Antibody to 2019 novel coronavirus|Observation|SNOMED|Substance|1240401000000105
37311063|Antibody to severe acute respiratory syndrome coronavirus 2|Observation|SNOMED|Substance|840535000
37310265|Antigen of 2019 novel coronavirus|Observation|SNOMED|Substance|1240391000000107
37311062|Antigen of severe acute respiratory syndrome coronavirus 2|Observation|SNOMED|Substance|840536004
37310263|Ribonucleic acid of 2019 novel coronavirus|Observation|SNOMED|Substance|1240411000000107
37310256|2019 novel coronavirus vaccination|Procedure|SNOMED|Procedure|1240491000000103
37311064|Severe acute respiratory syndrome coronavirus 2 vaccination|Procedure|SNOMED|Procedure|840534001

</p>
</details>

There are some duplicates among them, so we made them non-Standard and remapped to unified Standard equivalent.

<details><summary><strong>Click to expand - Remapped duplicates list</strong></summary>
<p>

concept_id|concept_name|vocabulary_id|relationship_id|target_concept_id|target_concept_name|target_vocabulary_id
|---|---|---|---|---|---|---|
37310256|2019 novel coronavirus vaccination|SNOMED|Maps to|37311064|Severe acute respiratory syndrome coronavirus 2 vaccination|SNOMED
37310261|Exposure to 2019 novel coronavirus infection|SNOMED|Maps to|37311059|Exposure to severe acute respiratory syndrome coronavirus 2|SNOMED
37310264|Antibody to 2019 novel coronavirus|SNOMED|Maps to|37311063|Antibody to severe acute respiratory syndrome coronavirus 2|SNOMED
37310265|Antigen of 2019 novel coronavirus|SNOMED|Maps to|37311062|Antigen of severe acute respiratory syndrome coronavirus 2|SNOMED
37310266|2019 novel coronavirus|SNOMED|Maps to|37311065|Severe acute respiratory syndrome coronavirus 2|SNOMED
37310268|Suspected disease caused by 2019 novel coronavirus|SNOMED|Maps to|37311061|Disease caused by severe acute respiratory syndrome coronavirus 2|SNOMED
37310269|Disease caused by 2019 novel coronavirus|SNOMED|Maps to|37311061|Disease caused by severe acute respiratory syndrome coronavirus 2|SNOMED
37311060|Suspected disease caused by severe acute respiratory coronavirus 2|SNOMED|Maps to|37311061|Disease caused by severe acute respiratory syndrome coronavirus 2|SNOMED


</p>
</details>

***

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

> **Note: These are concepts that might be overwritten later by the authoritative vocabularies. But we will deprecate and upgrade them appropriately if and when that happens.

***

### 4. Instructions for ETL.

#### 4.1 The usage of previously existing codes for COVID-19 coding in timing context.

When COVID-19 appeared, the coding systems around the world were not able to provide immediate solution for coding. On this reason, the coding was and being performed by the usage of previously existing non-specific codes or their combinations.
To address this issue, we do not change the previously existing mappings for the codes that are not specifically created for the COVID-19. This is a task of ETL to asses such codes in the timing context and to map them properly:
- using the old mappings from concept_relationship table (when coding is coming from pre-epidemic period);
- using the rules described below (when coding is coming from epidemic period).

***

#### 4.2 The COVID-19 diagnosis Standard terminology.
SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) is the main representative concept, with a mixed pool (SNOMED, OMOP Extension) of concepts hierarchically under this concept, which should be selected based on granularity.

***

#### 4.3 Emergency use codes.
Emergency use codes (ICD10, KCD7, ICD10CN) were mapped in vocabularies to SNOMED [‘Disease caused by severe acute respiratory syndrome coronavirus 2’](http://athena.ohdsi.org/search-terms/terms/37311061) and might be ETLed using the concept_relationship if coded separately. In case of using of dual coding, the combination of COVID-19-specific code and manifestations-specific code should be ETLed in the same way as described for ICD10CM.

<details><summary><strong>Click to expand - Emergency use codes and mapping</strong></summary>
<p>

concept_id|concept_name|domain_id|vocabulary_id|target_concept_id|target_concept_name|target_domain_id|target_vocabulary_id
|---|---|---|---|---|---|---|---|
||||||||

</p>
</details>

***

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


> **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

***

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

> **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

***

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

> **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

***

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

> **Note: These mappings are not incorporated to the concept_relationship table and just demonstrate the example of how the source data should be converted during ETL.

***

#### 4.8 SARS-CoV-2 testing Standard terminology.

***

#### 4.9 SARS-CoV-2 Exposure/Suspected exposure Standard terminology.

***

#### 4.10 SARS-CoV-2 History of Exposure/Suspected exposure Standard terminology.

***

#### 4.11 History of travelling Standard terminology.

***

#### 4.12 History of Animal exposure Standard terminology.

***

#### 4.13 History of Animal exposure Standard terminology.







