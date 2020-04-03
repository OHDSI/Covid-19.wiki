# Novel vocabulary for COVID-19

## KCD7 (Korean version of ICD)

### Suspected COVID-19
-> Currently mapped to [36712851](http://athena.ohdsi.org/search-terms/terms/36712851), Suspected SARS
-> Will be mapped to [45763724](http://athena.ohdsi.org/search-terms/terms/45763724), Suspected coronavirus infection

### Diagnosis of COVID-19: Confirmed positive case by RT-PCR

|source_voc_id|source_code|Eng|synonym|valid_start|valid_end
|---|---|---|---|---|---|
|KCD7|B342|Coronavirus infection, unspecified site|상세불명 부위의 코로나바이러스 감염|2020-01-04|2020-01-28|
|KCD7|B972|Coronavirus as the cause of diseases classified to other chapters|다른 장에서 분류된 질환의 원인으로서 코로나 바이러스|2020-01-04|2020-01-28|
|KCD7|U18|Provisional assignment of new diseases or emergency use|신종질환의 국내 임시적 지정이나 응급사용|2020-01-28|2020-02-03|
|KCD7|U181|Novel coronavirus infection|신종 코로나바이러스 감염|2020-01-28|2020-02-03|
|KCD7|U071|Coronavirus disease 2019[COVID-19]|코로나바이러스질환2019[코로나-19]|2020-02-03|2999-12-31|

->Currently mapped to [320651](http://athena.ohdsi.org/search-terms/terms/320651), Severe acute respiratory syndrome
-> Will be mapped to [37311061](http://athena.ohdsi.org/search-terms/terms/37311061), Disease caused by 2019 novel coronavirus

### Diagnosis of COVID-19: Confirmed negative case by RT-PCR

|source_voc_id|source_code|Eng|synonym|valid_start|valid_end
|---|---|---|---|---|---|
|KCD7|Z038|Observation for other suspected diseases and conditions|기타 의심되는 질환 및 병태의 관찰|2020-01-28|2020-02-03|
-> Will be mapped to [37310281](http://athena.ohdsi.org/search-terms/terms/37310281), 2019 novel coronavirus not detected

### Exposure history to COVID-19

|source_voc_id|source_code|Eng|synonym|valid_start|valid_end
|---|---|---|---|---|---|
|KCD7|Z208|Contact with and exposure to other communicable diseases|기타 감염 질환에 접촉 및 노출|2020-01-04||
|KCD7|Z209|Contact with and (suspected) exposure to unspecified communicable disease|기타 전염성 질환에 접촉 및 노출|||

### Isolation due to COVID-19

|source_voc_id|source_code|Eng|synonym|valid_start|valid_end
|---|---|---|---|---|---|
|KCD7|Z290|Isolation|격리|2020-01-4||

### Lab test (RT-PCR) for COVID-19

|source_voc_id|source_code|Eng|synonym|valid_start|valid_end
|---|---|---|---|---|---|
|KCD7|Z115|Special test for COVID-19|기타 바이러스질환에 대한 특수 선별검사|2020-02-03||

### Change notice of COVID-19 associated KCD7 codes
#### Application : 2020-01-04 ~ 01-28

|code|Kor|note|
|---|---|---|
|B34.2|상세불명 부위의 코로나바이러스 감염|검사를 통해 신종 코로나 바이러스 감염으로 확진된 경우 함께 기재|
|B97.2|다른 장에서 분류된 질환의 원인으로서 코로나 바이러스|검사를 통해 신종 코로나 바이러스 감염으로 확진된 경우 함께 기재|
|Z20.8|기타 감염 질환에 접촉 및 노출|신종 코로나바이러스 감염 환경에 노출된 경우|
|Z29.0|격리|신종 코로나바이러스 감염 환경으로부터 개인을 보호하거나 감염성 질환을 접촉 한 사람을 격리시키기 위한 경우|
|Z20.9|기타 바이러스질환에 대한 특수 선별검사|신종 코로나바이러스 감염 여부에 대한 선별 검사를 시행하는 경우||

#### Application : 2020-01-28 ~ 02-03

|code|Kor|note|
|---|---|---|
|U18|신종질환의 국내 임시적 지정이나 응급사용|검사를 통해 신종 코로나 바이러스 감염으로 확진된 경우 함께 기재|
|U18.1|신종 코로나바이러스 감염<br>(Novel coronavirus infection)|검사를 통해 신종 코로나 바이러스 감염으로 확진된 경우 함께 기재|
|Z03.8|기타 의심되는 질환 및 병태의 관찰|검사를 통해 신종 코로나바이러스의 비감염자로 확진된 경우|
|Z11.5|기타 바이러스질환에 대한 특수선별검사|신종 코로나바이러스 감염 여부에 대한 선별 검사를 시행하는 경우|
|Z20.8|기타 전염성 질환에 접촉 및 노출|신종 코로나바이러스 감염 환경에 노출된 경우|
|Z29.0|격리|신종 코로나바이러스 감염 환경으로부터 개인을 보호하거나 감염성질환에 접촉한 사람을 격리시키기 위한 경우||

#### Application : 2020-02-03 ~

|code|Kor|note|
|---|---|---|
|U07.1|2019-nCoV 급성 호흡기 질환<br>2019-nCoV acute respiratory disease|검사를 통해 신종 코로나 바이러스 감염으로 확진된 경우||

### 2019-02-19 name change

|before|after|
|---|---|
|(U07.1) 2019-nCoV 급성 호흡기 질환<br>2019-nCoV acute respiratory disease|(U07.1) 코로나바이러스질환 2019[코로나-19]<br>Coronavirus disease 2019[COVID-19]||

***

## EDI codes already mapped in Vocabularies:

### Intubation
|Domain|Concept_ID|Concept_Name|Vocabulary_ID|Source_vocabulary|Source_code_value
|---|---|---|---|---|---|
|Procedure|   |   |   |EDI|M5859;M0859|


### Oxygen therapy
|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Drug |   |   |   |EDI|M0040|

### ICU care
|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Procedure|   |   |   |EDI|AJ100~AJ390|


### Ventilator care

|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Procedure|   |   |   |EDI|M5858|

### Extracorporeal membrane oxygenation (ECMO)

|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Procedure|NA|   |   |EDI|O1903;O1905;O1890|

### Continuous Renal Replacement therapy

|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Procedure|NA|   |   |EDI|O7031;O7032|
|Procedure|NA|   |   |EDI|O7033;O7034|
|Procedure|NA|   |   |EDI|O7051;O7052|
|Procedure|NA|   |   |EDI|O7053;O7054|

### RT-PCR for SARS-2-Coronavirus -> Target Concept Id : 37310255
|domain_id|concept_id|concept_name|voc_id|source_voc_id|source_code
|---|---|---|---|---|---|
|Measurement|NA|   |   |EDI|D658404|