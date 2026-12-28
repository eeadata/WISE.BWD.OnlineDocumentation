
# **Data Dictionary** 

**Definition of** 

Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 dataset 

Version: 2019 



**European Environment Agency** 




## **About this document** 

This document holds the technical specifications for a dataflow based on automatically generated output from the Data Dictionary application. The Data Dictionary is a central service for storing technical specifications for information requested in reporting obligations. The purpose of this document is to support countries in reporting good quality data. This document contains detailed specifications in a structured format for the data requested in a dataflow. Suggestions from users on how to improve the document are welcome. 

## **Index** 

1. General information for Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 dataset 

2. Overview of Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 dataset tables 

3. Tables 

- 3.1 Characterisation of the bathing water table 

- 3.2 Seasonal period table 

- 3.3 Monitoring result table 

4. Codelists 

- 4.1 Non-common Elements Codelists 

- 4.2 Common Elements Codelists 



## 1. General information for Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 dataset 

#### **Basic metadata:** 

|**Short name** <br>**Version**|BWD - Monitoring - 2019<br> 2019|
|---|---|
|**Definition**|The Bathing Water Quality reporting under Directive 2006/7/EC includes information on:<br>1) the characterisation of each bathing water; 2) the duration of the bathing season,<br>short-term pollution events, abnormal situations, etc.; 3) the monitoring results obtained<br>in the previous bathing season on two parameters (intestinal enterococci and<br>Escherichia coli).|
|**Short Description**|Data model published in 2019|
|**Planned updating**<br>**frequency**|As needed|
|**Methodology for**<br>**obtaining data**|The bathing water quality data must be compiled from the existing national and/or<br>regional monitoring networks and collected according to the criteria described in the<br>Directive 2006/7/EC.|



If you have any questions about the format and content of the data request please contact by e-mail at: bwd.helpdesk@eionet.europa.eu. 

## 2. Overview of Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 dataset tables 

|**Name**<br>**Definition**|**Short description**|
|---|---|
|Characterisation of the bathing<br>water||
|Seasonal period|Description of the bathing water season<br>and other applicable periods.|
|Monitoring result|Monitoring results on intestinal<br>Enterococci and Escherichia coli|




## **3. Tables** 

### 3.1 Characterisation of the bathing water table 

##### **<mark>Short name</mark>** <mark>Characterisation</mark> 

#### Columns in **Characterisation of the bathing water** table: 

||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.1.1|Bathing season<br>(season)<br>_Public attribute_|Year of the bathing season.|The year of the bathing season will<br>typically be the year of the reporting<br>exercise.<br>The re-submission of data deliveries for<br>previous bathing waters seasons are not<br>presently foreseen (contact<br>bwd.helpdesk@eionet.europa.eu for<br>assistance).|Datatype: gYear|
|3.1.2|Identifier of the Bathing Water<br>(bathingWaterIdentifier)<br>_Public attribute_|Unique identifier of the bathing water.|Must be a valid bathing water identifier in<br>the "WFDProtectedArea" registry (<br>https://dd.eionet.europa.eu/vocabulary/wis<br>~~e/WFDProtectedArea/~~).|Datatype: string<br>Minimum size: 3<br>Maximum size: 42|
||||New bathing water identifiers must be<br>reported under "Bathing Water Directive -<br>Identification of Bathing Waters - 2019" (<br>https://rod.eionet.europa.eu/obligations/78<br>~~8~~)||
||||Contact bwd.helpdesk@eionet.europa.eu<br>for support if you need to report additional<br>bathing water identifiers.||




||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.1.3|Identifier of the group of<br>bathing waters<br>(groupIdentifier)<br>_Public attribute_|Unique identifier of the group of bathing waters.|If the bathing water belongs to a group,<br>the groupIdentifier must be reported. In<br>accordance with Article 4.5 of the BWD,<br>the group must have at least two bathing<br>waters that are contiguous, received<br>similar assessments and have profiles that<br>identify common risk factors (or the<br>absence thereof).|Datatype: string<br>Minimum size: 3<br>Maximum size: 42|
||||Samples collected in the group of bathing<br>waters will be used for the assessment of<br>the bathing water quality in each of the<br>bathing waters.<br>The identifier must follow the syntax rules<br>set for the WISE identifiers.<br>The WISE identifiers must:<br>- Start with the ISO 3166-1 alpha-2<br>country code, except for Greece ('EL') and<br>the United Kingdom ('UK');<br>- Be followed by the national code, with a<br>maximum of 40 characters;<br>- Use only uppercase letters [A to Z] and<br>digits [0 to 9].<br>- The underscore character ('_') or the<br>hyphen character ('-') may be used as<br>separators within the code (but not to<br>separate the country code from the<br>national code, and not in the end of the<br>code).||




||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.1.4|Bathing water quality<br>classification<br>(qualityClass)<br>_Public attribute_|National bathing water quality classification.|According to Annex I and Annex II of the<br>BWD, the quality status calculation is<br>based on percentile evaluation. Standards<br>are separate for inland waters and for<br>coastal and transitional waters.|reference codelist:<br>seesection 4|
||||Use the value '0' (Not classified) for:<br>- bathing waters that do not yet have the<br>required number of samples (including<br>new bathing waters)<br>- bathing waters that have had quality<br>changes and do not yet have the required<br>number of samples<br>- former bathing waters that are 'delisted'<br>in the current season.||
|3.1.5|Special geographical<br>constraint<br>(geographicalConstraint)<br>_Public attribute_|Information on whether the bathing water is<br>situated in a region subject to special<br>geographical constraints in accordance with<br>Annex IV of BWD.|This may be for example applied to distant<br>locations such as remote islands or<br>separation created by a natural barrier<br>such as a mountain range. If there are<br>special geographical constraints, the<br>remarks element must describe them.|boolean codelist:<br>seesection 4|
|3.1.6|Link to bathing water profile<br>(link)<br>_Public attribute_|Hyperlink to document or web pages with the<br>bathing water profile established in accordance<br>with Article 6 and Annex III of BWD.|Only resolvable URLs are accepted (i.e.<br>no “broken” links).<br>Note that the link element also exists in<br>the spatial data table. The link element in<br>the Classification table allows Data<br>Providers to update the URL without<br>having to resubmit the spatial data.|Datatype: string<br>Minimum size: 0<br>Maximum size: 2083|
|3.1.7|Remarks<br>(Remarks)<br>_Public attribute_|Remarks, comments or explanatory notes.|This field can be used to provide additional<br>information about the record.|Datatype: string<br>Minimum size: 0<br>Maximum size: 1000|


 

### 3.2 Seasonal period table 

##### **<mark>Short name</mark>** <mark>SeasonalPeriod</mark> 

**Short Description** Description of the bathing water season and other applicable periods. 

#### Columns in **Seasonal period** table: 

||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.2.1|Bathing season<br>(season)<br>_Public attribute_|Year of the bathing season.|The year of the bathing season will<br>typically be the year of the reporting<br>exercise.<br>The re-submission of data deliveries for<br>previous bathing waters seasons are not<br>presently foreseen (contact<br>bwd.helpdesk@eionet.europa.eu for<br>assistance).|Datatype: gYear|
|3.2.2|Identifier of the Bathing Water<br>(bathingWaterIdentifier)<br>_Public attribute_|Unique identifier of the bathing water.|Must be a valid bathing water identifier in<br>the "WFDProtectedArea" registry (<br>https://dd.eionet.europa.eu/vocabulary/wis<br>~~e/WFDProtectedArea/~~).|Datatype: string<br>Minimum size: 3<br>Maximum size: 42|
||||New bathing water identifiers must be<br>reported under "Bathing Water Directive -<br>Identification of Bathing Waters - 2019" (<br>https://rod.eionet.europa.eu/obligations/78<br>~~8~~)||
||||Contact bwd.helpdesk@eionet.europa.eu<br>for support if you need to report additional<br>bathing water identifiers.||





||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.2.3|Period type<br>(periodType)<br>_Public attribute_|Specifies the type of seasonal period.|One or more seasonal period can be<br>reported for each bathing water, using<br>separate records.<br>See the definitions in the vocabulary for<br>further information.<br>Notes on the use of the different periods:<br>1) 'bathingSeason'<br>For each bathing water, one and only one<br>'bathingSeason' period must be reported,<br>except if the bathing water has been<br>'delisted' (see below).|reference codelist:<br>seesection 4|
||||The beginning and the end of the bathing<br>season must be reported in the startDate<br>and endDate elements. The duration of<br>the bathing season is determined with the<br>start and end dates inclusive.||
||||Additional information about the bathing<br>season and the bathing water<br>management can be reported in the<br>managementMeasures element. This<br>includes the description of significant<br>management measures (cleaning,<br>observing and additional monitoring,<br>preventing access, plans and programmes<br>of measures to prevent bathers' exposure<br>to pollution and reduce the risk of different<br>types of pollution etc.); information to the<br>public (media, newspapers, internet,<br>television, press releases, easy accessible<br>place in the vicinity of bathing water for<br>actively and promptly disseminating the<br>information to public such as information<br>points, posters, panels, signs, boards,<br>national reports and other publications<br>etc.); risk assessment reports; and other<br>information associated with overall bathing<br>water management.||




|**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|
|||2) shortTermPollution<br>For each bathing water, zero or more non-<br>overlapping 'shortTermPollution' periods<br>can be reported (using separate records).<br>The beginning and the end of the short-<br>term pollution event must be reported in<br>the startDate and endDate elements, so<br>that the monitoring samples taken during<br>short-term pollution events can be<br>correctly disregarded during the quality<br>assessment (Article 3.6 of the BWD).<br>Additional information must be reported in<br>the managementMeasures element. This<br>includes: the causes of the specific short-<br>term pollution event (e.g. conditions likely<br>to lead to short-term pollution such as<br>storms, sewage overflows etc.) and the<br>management measures that were taken<br>(e.g. surveillance, early warning systems,<br>reducing pollution and corresponding<br>impacts, prevent bathers' exposure to<br>pollution, information to public on media<br>and on site, preventing access, observing<br>and additional monitoring).<br>3) abnormalSituation<br>For each bathing water, zero or more non-<br>overlapping 'abnormalSituation' periods<br>can be reported (using separate records).<br>The beginning and the end of the<br>abnormal situation event must be reported<br>in the startDate and endDate elements, so<br>that the suspension of the monitoring<br>calendar can be taken into account.<br>However, new samples must be taken as<br>soon as possible after the end of the<br>abnormal situation to replace samples that||



 

|**Column name**|**Column definition**|**Methodology**<br>are missing due to abnormal situations<br>(Article 3.7 of the BWD).<br>Additional information must be reported in<br>the managementMeasures element. This<br>includes the causes of specific abnormal<br>situation (e.g. flood, drought) and the<br>management measures that were taken<br>(e.g. reducing pollution and corresponding<br>impacts, prevent bathers' exposure to<br>pollution, information to public on media<br>and on site, preventing access, observing<br>and additional monitoring).|**Data specifications**|
|---|---|---|---|
|||4) qualityChanges<br>For each bathing water, zero or more<br>'qualityChanges' period can be reported.<br>The beginning and the end of the period<br>must be reported in the startDate and<br>endDate elements, because the quality<br>assessment will be based solely on the<br>samples taken after the quality changes<br>occurred (Article 4.4 of the BWD). If the<br>changes likely to affect the classification of<br>the bathing water do not have a known<br>date, the conventional value of ‘9999-12-<br>31’ should be given as a startDate. If the<br>changes have not finished by the time of<br>the annual reporting, the endDate value<br>should be set to the conventional value<br>'9999-12-31'. In this case, the endDate<br>value should be reported in the next<br>annual data reporting or resubmitted to<br>CDR as soon as the value is known.<br>The description of changes that may affect<br>bathing water quality must be reported in<br>managementMeasures element. For<br>example: implementing UWWTD with<br>construction of new UWWT plants or<br>upgrading of existing wastewater||




|**Column name**|**Column definition**|**Methodology**<br>treatment, reducing sewer overflow,<br>rainwater reservoirs and reservoir conduits<br>that can store wastewater until there is<br>space again in the sewerage system,<br>measures to restrict the large number of<br>resting dogs, birds and other animals on<br>the beach, etc.<br>5) bathingProhibition<br>For each bathing water, zero or more non-<br>overlapping 'bathingProhibition' periods<br>can be reported (using separate records).|**Data specifications**|
|---|---|---|---|
|||The beginning and the end of the period<br>must be reported in the startDate and<br>endDate elements.<br>A permanent bathing prohibition lasts at<br>least one entire bathing season (Article 2<br>of the BWD): the startDate should be<br>equal to or earlier than the start date of the<br>bathing season; and the endDate should<br>be equal to or later than the end date of<br>the bathing season.<br>If a bathing water is classified as 'poor' for<br>five consecutive years, a permanent<br>bathing prohibition or permanent advice<br>against bathing shall be introduced.<br>However, a Member State may introduce<br>a permanent bathing prohibition or<br>permanent advice against bathing before<br>the end of the five year period if it<br>considers that the achievement of<br>'sufficient' quality would be infeasible or<br>disproportionately expensive. (Article 5 of<br>the BWD).<br>The description of management measures<br>must be reported in<br>managementMeasures element, together<br>with information on the prohibition/advice<br>against bathing. This may include<br>measures to prevent, reduce or eliminate||





|**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|
|||the causes of pollution, identification of the<br>causes and reasons for the failure to<br>achieve 'sufficient' quality status,<br>measures to prevent, reduce or eliminate<br>the causes of pollution and information of<br>alerting the public and informing them of<br>the causes of the pollution (Article 5.4 of<br>BWD).<br>6) inaccessible<br>For each bathing water, zero or more non-<br>overlapping 'inaccessible' periods can be<br>reported (using separate records).<br>The beginning and the end of the period<br>must be reported in the startDate and<br>endDate elements.<br>The description of management measures<br>must be reported in<br>managementMeasures element, together<br>with information on the inaccessibility<br>reasons.<br>7) delisted<br>A former bathing water (i.e. a bathing<br>water that has been reported in previous<br>seasons) must be 'delisted' if it is no<br>longer identified as a bathing water<br>(Articles 1.3 and 12.1 of the BWD). This<br>means that no further management<br>(including monitoring) is expected after the<br>day of delisting/declassification.<br>Does not include bathing waters that are<br>not being used due to a bathing prohibition<br>(according to Article 5.4 of the BWD) or<br>due to inaccessibility, but are still identified<br>as a bathing water with a view to use it for<br>bathing in the future. In such cases, the<br>codes 'bathingProhibition' or 'inaccessible'<br>should be used, respectively.||




|**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|
|||For each former bathing water, zero or<br>one 'delisted' periods can be reported.<br>Two cases are possible:<br>a) If the bathing water was delisted at the<br>end of the current season, then report the<br>all the normal information (characterisation<br>with the quality class, bathing season<br>period, and monitoring results), and<br>include a seasonal period with periodType<br>=  'delisted' and a start date after the end<br>of the bathing season. No additional<br>reporting is be expected in future data<br>calls.<br>b) If the bathing water was delisted before<br>the current season, report only the<br>characterisation with qualityClass = 0 and<br>a seasonal period with periodType =<br>'delisted'. No additional reporting is<br>expected.||
|||The date when the former bathing water<br>was delisted must be reported in the<br>startDate. The date  of delisting a bathing<br>water has to take place at least one day<br>after other reported periods (e.g.<br>bathingPeriod) ended.<br>The endDate element should have the<br>conventional value '9999-12-31' that is<br>used for indeterminate or unknown dates.<br>The description of reasons for delisting the<br>bathing water must be reported in<br>managementMeasures element.<br>8) cyanobacteriaBloom<br>Applicable to bathing waters where<br>cyanobacteria blooms have been noted.<br>For each bathing water, zero or more non-<br>overlapping 'cyanobacteriaBloom' periods<br>can be reported (using separate records).||




||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
||||The beginning and the end of the period<br>must be reported in the startDate and<br>endDate elements.<br>The description of management measures<br>must be reported in<br>managementMeasures element, together<br>with other relevant information (e.g.<br>causes of cyanobacteria bloom).<br>9) other<br>For each bathing water, zero or more non-<br>overlapping 'other' periods can be reported<br>(using separate records).<br>The beginning and the end of the period<br>must be reported in the startDate and<br>endDate elements.<br>The description of the event must be<br>reported in managementMeasures<br>element.||
|3.2.4|Start date<br>(startDate)<br>_Public attribute_|Start date (YYYY-MM-DD) of the seasonal<br>period.|For some period types if the startDate is<br>unknown or is yet undetermined, the<br>conventional value '9999-12-31' should be<br>reported.<br>Note that startDate and endDate cannot<br>both be set to '9999-12-31'.|Datatype: date|
|3.2.5|End date<br>(endDate)<br>_Public attribute_|End date (YYYY-MM-DD) of the seasonal<br>period.|For some period types if the endDate is<br>unknown or is yet undetermined, the<br>conventional value '9999-12-31' should be<br>reported.<br>Note that startDate and endDate cannot<br>both be set to '9999-12-31'.|Datatype: date|
|3.2.6|Management measures<br>(managementMeasures)<br>_Public attribute_|Description of significant management<br>measures taken in the scope of reported<br>seasonal period.|Additional information must be reported in<br>the managementMeasures element for all<br>period types except 'bathingPeriod'.<br>See the methodology for the periodType<br>element.|Datatype: string<br>Minimum size: 0<br>Maximum size: 5000|




||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.2.7|Remarks<br>(Remarks)<br>_Public attribute_|Remarks, comments or explanatory notes.|This field can be used to provide additional<br>information about the record.|Datatype: string<br>Minimum size: 0<br>Maximum size: 1000|





### 3.3 Monitoring result table 

##### **<mark>Short name</mark>** <mark>MonitoringResult</mark> 

##### **Short Description** Monitoring results on intestinal Enterococci and Escherichia coli 

#### Columns in **Monitoring result** table: 

||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.3.1|Bathing season<br>(season)<br>_Public attribute_|Year of the bathing season.|The year of the bathing season will<br>typically be the year of the reporting<br>exercise.<br>The re-submission of data deliveries for<br>previous bathing waters seasons are not<br>presently foreseen (contact<br>bwd.helpdesk@eionet.europa.eu for<br>assistance).|Datatype: gYear|
|3.3.2|Identifier of the Bathing Water<br>(bathingWaterIdentifier)<br>_Public attribute_|Unique identifier of the bathing water.|Must be a valid bathing water identifier in<br>the "WFDProtectedArea" registry (<br>https://dd.eionet.europa.eu/vocabulary/wis<br>~~e/WFDProtectedArea/~~).|Datatype: string<br>Minimum size: 3<br>Maximum size: 42|
||||New bathing water identifiers must be<br>reported under "Bathing Water Directive -<br>Identification of Bathing Waters - 2019" (<br>https://rod.eionet.europa.eu/obligations/78<br>~~8~~)||
||||Contact bwd.helpdesk@eionet.europa.eu<br>for support if you need to report additional<br>bathing water identifiers.||




Dataset specification for Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 * Version 2019* created 05/12/2022 

||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.3.3|Sample date<br>(sampleDate)<br>_Public attribute_||Sampling date (YYYY-MM-DD).<br>All samples have to be taken within the<br>reported bathing season, except for pre-<br>season samples.<br>A monitoring calendar (i.e. a pre-fixed<br>sampling plan) must be established for<br>each bathing water before the start of the<br>season.<br>The monitoring calendar is implemented<br>when the interval between samples does<br>not exceed one month (Article 3.4 of the<br>BWD), the pre-season sample is taken,<br>and no fewer than 4 samples are analysed<br>per bathing season.<br>Since the sampling must take place no<br>later than four days after the date specified<br>in the monitoring calendar (Article 3.4), the<br>interval between two samples must not<br>exceed one month + 4 four days and the<br>interval between three consecutive<br>samples should not exceed 66 days.<br>Higher intervals are tolerated in case of<br>abnormal situations (Article 4.7).<br>Three samples are sufficient if the bathing<br>season duration does not exceed eight<br>weeks or if the bathing water is situated in<br>a region subject to special geographical<br>constraints (Annex IV, paragraph 2 of the<br>Directive).<br>Up to two samples per sampling date can<br>be taken in different points of large bathing<br>water with the aim of ensuring the<br>representativeness of the samples.<br>Samples for previous bathing seasons can<br>be reported in order to assess bathing<br>water according to Annex II of the<br>Directive.|Datatype: date|





||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.3.4|Concentration of intestinal<br>enterococci<br>(intestinalEnterococciValue)<br>_Public attribute_|Measured concentration of intestinal enterococci<br>per sample in "colony forming unit" per 100 ml<br>(cfu/100ml).|If the observed value was below the limit<br>of detection, then set the reported value to<br>the limit of detection, and set the flag to<br>intestinalEnterococciStatus =<br>'limitOfDetectionValue'<br>If the observation is missing, then set the<br>reported value to zero, and set the flag to<br>intestinalEnterococciStatus =<br>'missingValue'<br>For observed values above 185 for coastal<br>bathing waters, or above 330 for inland<br>bathing waters, it is recommended to<br>confirm that the reported value is correct<br>by setting  intestinalEnterococciStatus =<br>'confirmedValue'|Datatype: integer<br>Maximum size: 5<br>Minimum inclusive value: 0<br>Unit: cfu/100ml|
|3.3.5|Concentration of Escherichia<br>coli<br>(escherichiaColiValue)<br>_Public attribute_|Measured concentration of Escherichia coli per<br>sample in "colony forming unit" per 100 ml<br>(cfu/100ml).|If the observed value was below the limit<br>of detection, then set the reported value to<br>the limit of detection, and set the flag to<br>escherichiaColiStatus =<br>'limitOfDetectionValue'<br>If the observation is missing, then set the<br>reported value to zero, and set the flag to<br>escherichiaColiStatus = 'missingValue'<br>For observed values above 500 for coastal<br>bathing waters, or above 900 for inland<br>bathing waters, it is recommended to<br>confirm that the reported value is correct<br>by setting  escherichiaColiStatus =<br>'confirmedValue'|Datatype: integer<br>Maximum size: 5<br>Minimum inclusive value: 0<br>Unit: cfu/100ml|



Dataset specification for Bathing Water Directive - Monitoring and Classification of Bathing Waters - 2019 * Version 2019* created 05/12/2022 

|3.3.6|**Column name**<br>Sample status<br>(sampleStatus)<br>_Public attribute_|**Column definition**<br>Information regarding missing samples, samples<br>collected outside the bathing season, samples<br>collected during short-term pollution events, etc.|**Methodology**<br>This element is not required for "normal"<br>samples - i.e. for samples collected during<br>the bathing season, under normal bathing<br>water quality conditions, and according to<br>the predefined monitoring calendar.<br>If more than one value is applicable, use<br>the hierarchy below to select the value that<br>should be reported:|**Data specifications**<br>reference codelist:<br>seesection 4|
|---|---|---|---|---|
||||1 - missingSample (highest importance)<br>2 - confirmationSample<br>3 - shortTermPollutionSample<br>4 - replacementSample<br>5 - preSeasonSample (lowest importance)<br>Notes:<br>Confirmation samples must be reported on<br>the last day of short-term pollution event.<br>Additional information regarding the<br>sample can be reported in remarks<br>element.||
||||The 'missingSample' flag should not be<br>used if only one of the two parameters is<br>missing. In that case, use the<br>'missingValue' flag in the<br>intestinalEnterococciStatus or the<br>escherichiaColiStatus element, as<br>applicable.||
|3.3.7|Status flag for the intestinal<br>enterococci value<br>(intestinalEnterococciStatus)<br>_Public attribute_|Information regarding missing values, values<br>below the limit of detection, or exceptionally high<br>values.|See the specific codes for a description of<br>the cases where it is mandatory to the<br>report the observation status for intestinal<br>enterococci observations.|reference codelist:<br>seesection 4|
|3.3.8|Status flag for the Escherichia<br>coli value<br>(escherichiaColiStatus)<br>_Public attribute_|Information regarding missing values, values<br>below the limit of detection, or exceptionally high<br>values.|See the codes definition for a description<br>of the cases where it is mandatory to the<br>report the observation status for<br>Escherichia coli observations.|reference codelist:<br>seesection 4|




||**Column name**|**Column definition**|**Methodology**|**Data specifications**|
|---|---|---|---|---|
|3.3.9|Remarks<br>(Remarks)<br>_Public attribute_|Remarks, comments or explanatory notes.|This field can be used to provide additional<br>information about the record.|Datatype: string<br>Minimum size: 0<br>Maximum size: 1000|





## **4. Codelists** 

### **4.1 Non-common Elements Codelists** 

### 4.1.1 Codelists for Characterisation of the bathing water table 

### 4.1.1.1 Bathing water quality classification (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|0|Bathing water quality cannot be assessed and<br>classified.|Not classified|
|1|See Annex II (4) of BWD.<br>Bathing water quality status is 'Excellent' if:<br>for inland waters,<br>( p95(IE) <= 200 ) AND ( p95(EC) <= 500 )<br>for coastal and transitional waters,<br>( p95(IE) <= 100 ) AND ( p95(EC) <= 250 )<br>Where<br>p95(EC) is the 95-percentile evaluation of the<br>concentration of Escherichia coli in cfu/100ml,<br>p95(IE) is the 95-percentile evaluation of the<br>concentration of intestinal enterococci in<br>cfu/100ml.|Excellent|
|2|See Annex II (3) of BWD.<br>Bathing water quality status is 'Good' if:<br>for inland waters<br>( p95(IE) > 200 ) AND ( p95(IE) <= 400 )) OR ((<br>p95(EC) > 500 ) AND ( p95(EC) <= 1000 ))<br>for coastal and transitional waters<br>( p95(IE) > 100 ) AND ( p95(IE) <= 200 )) OR ((<br>p95(EC) > 250 ) AND ( p95(EC) <= 500 ))<br>Where<br>p95(EC) is the 95-percentile evaluation of the<br>concentration of Escherichia coli in cfu/100ml,<br>p95(IE) is the 95-percentile evaluation of the<br>concentration of intestinal enterococci in<br>cfu/100ml.|Good|





|**Code**|**Definition**|**Label**|
|---|---|---|
|3|See Annex II (2) of BWD.<br>Bathing water quality status is 'Sufficient' if:<br>for inland waters<br>( p95(IE) > 400 ) AND ( p90(IE) <= 330 )) OR ((<br>p95(EC) > 1000 ) AND ( p90(EC) <= 900 ))<br>for coastal and transitional waters<br>( p95(IE) > 200 ) AND ( p90(IE) <= 185 )) OR ((<br>p95(EC) > 500 ) AND ( p90(EC) <= 500 ))<br>Where<br>p95(EC) is the 95-percentile evaluation of the<br>concentration of Escherichia coli in cfu/100ml,<br>p90(EC) is the 90-percentile evaluation of the<br>concentration of Escherichia coli in cfu/100ml,<br>p95(IE) is the 95-percentile evaluation of the<br>concentration of intestinal enterococci in<br>cfu/100ml,<br>p90(IE) is the 90-percentile evaluation of the<br>concentration of intestinal enterococci in<br>cfu/100ml.|Sufficient|
|4|See Annex II (1) of BWD.<br>Bathing water quality status is 'Poor' if:<br>for inland waters<br>( p90(IE) > 330 ) OR ( p90(EC) > 900 )<br>for coastal and transitional waters<br>( p90(IE) > 185 ) OR ( p90(EC) > 500 )<br>Where<br>p90(EC) is the 90-percentile evaluation of the<br>concentration of Escherichia coli in cfu/100ml,<br>p90(IE) is the 90-percentile evaluation of the<br>concentration of intestinal enterococci in<br>cfu/100ml.|Poor|



### 4.1.1.2 Special geographical constraint (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|false|Value auto-created by DD|Auto-created by DD|
|true|Value auto-created by DD|Auto-created by DD|



### 4.1.2 Codelists for Seasonal period table 

### 4.1.2.1 Period type (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|abnormalSituatio<br>n|Event or combination of events affecting<br>bathing water quality at the location concerned<br>and not expected to occur on average more<br>than once every four years.<br>Applicable to bathing waters where one or more<br>abnormal situations have occurred.|Abnormal situation period|





|**Code**|**Definition**|**Label**|
|---|---|---|
|bathingProhibitio<br>n|Temporary or permanent bathing prohibition<br>period.<br>Applicable to bathing waters where bathing was<br>prohibited for part of the bathing season, or for<br>the entire season, due to low water quality.|Bathing prohibition period|
|bathingSeason|The bathing season period is necessary for the<br>assessment and must be reported annually for<br>all operating bathing waters.|Bathing season period|
|cyanobacteriaBl<br>oom|Period when cyanobacteria proliferation<br>occurred during bathing season.<br>Applicable to bathing waters where<br>cyanobacteria blooms have been noted.|Cyanobacteria bloom period|
|delisted|A former bathing water (i.e. a bathing water that<br>has been reported in previous seasons) must<br>be 'delisted' if it is no longer considered a<br>bathing water due to a reduced number of<br>bathers or to other factors not related to the<br>bathing water quality. Does not include bathing<br>prohibitions nor inaccessibility.|Delisted bathing water|
|inaccessible|Period when the bathing water was<br>inaccessible for bathers for part or an entire<br>season due to reasons not associated with<br>bathing water quality (e.g. construction works,<br>administrative or legal issues, dangerous<br>access, lack of water…).|Inaccessibility period|
|other|Other periods/events associated with overall<br>bathing water management.|Other period|
|qualityChanges|Period where such changes have occurred that<br>are likely to affect the classification of the<br>bathing water.<br>Applicable only to bathing waters where such<br>changes have occurred.|Quality changes period|
|shortTermPolluti<br>on|Period of short-term pollution during the bathing<br>season.<br>Short-term pollution means microbiological<br>contamination that has clearly identifiable<br>causes, is not normally expected to affect<br>bathing water quality for more than<br>approximately 72 hours after the bathing water<br>quality is first affected and for which the<br>competent authority has established<br>procedures to predict and deal with.<br>Applicable to bathing waters where one or more<br>short-term pollution events have occurred.|Short-term pollution period|



### 4.1.3 Codelists for Monitoring result table 

### 4.1.3.1 Sample status (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|confirmationSam<br>ple|Status flag to confirm that the sample is a<br>confirmation sample (In the event of short-term<br>pollution, one additional sample is to be taken<br>to confirm that the incident has ended. This<br>sample is not part of the set of bathing water<br>quality data.)|Confirmation Sample|
|missingSample|Status flag to confirm that value of at least one<br>of the required parameters has not been<br>sampled/measured/reported.|Missing sample|




|**Code**|**Definition**|**Label**|
|---|---|---|
|preSeasonSamp<br>le|Status flag to confirm that the sample is a pre-<br>season sample (sample taken shortly before<br>the bathing season start).<br>The practice of using a 10-day interval before<br>the start of the bathing season has been<br>endorsed for a pre-season sample. The validity<br>of samples taken before the 10-day period will<br>be accepted if the general interval between<br>samples is satisfied. If bathing water operates<br>the whole year (e.g. in case of overseas<br>territories), the pre-season sample concept is<br>not applicable.|Pre-season sample|
|replacementSam<br>ple|Status flag to confirm that the sample is an<br>additional sample taken no later than seven<br>days after the end of the short-term pollution in<br>order to substitute a disregarded sample taken<br>within short-term pollution event (Annex IV of<br>BWD).|Replacement sample|
|shortTermPolluti<br>onSample|Status flag to confirm that a sample was taken<br>during a short-term pollution period. Samples<br>taken during short-term pollution may be<br>disregarded from quality assessment in<br>accordance with Article 3.6 of the BWD.|Short-term pollution sample|



### 4.1.3.2 Status flag for the intestinal enterococci value (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|confirmedValue|Status flag to confirm that the reported<br>observation value is correct. It is not necessary<br>to apply this flag to all valid records: it is<br>intended for extreme values or for other special<br>cases where confirmation is needed or relevant<br>(for example, high values in samples taken<br>outside short-term pollution events).|Confirmed value|
|limitOfDetection<br>Value|Status flag to inform that a specific observed<br>value was below the limit of detection, and<br>therefore the value reported is the limit of<br>detection.|Limit of detection value|
|missingValue|Status flag to confirm that a specific observation<br>value is missing.|Missing value|



### 4.1.3.3 Status flag for the Escherichia coli value (Released at 18 Nov 2019) codelist 

|**Code**|**Definition**|**Label**|
|---|---|---|
|confirmedValue|Status flag to confirm that the reported<br>observation value is correct. It is not necessary<br>to apply this flag to all valid records: it is<br>intended for extreme values or for other special<br>cases where confirmation is needed or relevant<br>(for example, high values in samples taken<br>outside short-term pollution events).|Confirmed value|
|limitOfDetection<br>Value|Status flag to inform that a specific observed<br>value was below the limit of detection, and<br>therefore the value reported is the limit of<br>detection.|Limit of detection value|




|**Code**|**Definition**|**Label**|
|---|---|---|
|missingValue|Status flag to confirm that a specific observation<br>value is missing.|Missing value|



### **4.2 Common Elements Codelists** 

