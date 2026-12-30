# **WISE BWD Guidance**

Guidance on the reporting of Bathing Water data to WISE 

Version 2026.1.1 12/06/2026 WATER INFORMATION WISE SYSTEM FOR EUROPE 



### Contents 

```{contents} Contents
:depth: 3
```



### List of Figures

- [Figure 1. BWD data model diagram](figure-1)


### List of Tables 

- [Table 1. Bathing water classification table (`Characterisation`)](table-1)
- [Table 2. Bathing water quality status vocabulary (`BWDStatus`)](table-2)
- [Table 3. Bathing water seasonal periods table (`SeasonalPeriod`)](table-3)
- [Table 4. Bathing water seasonal period type vocabulary (`BWDPeriodType`)](table-4)
- [Table 5. Bathing water monitoring results table (`MonitoringResult`)](table-5)
- [Table 6. Bathing water sample status (`BWDSampleStatus`)](table-6)
- [Table 7. Bathing water observation status vocabulary (`BWDObservationStatus`)](table-7)
- [Table 8. Bathing water spatial data](table-8)
- [Table 9. WISE evolution type vocabulary](table-9)






## Introduction 

1. [The Bathing Water Directive reporting includes: the identification of the designated bathing waters and](http://data.europa.eu/eli/dir/2006/7/2014-01-01) their location [Article 13(2) of the BWD]; and the monitoring results and the classification of the bathing waters [Article 13(1) of the BWD]. 

2. The reporting of the identification and location of a designated bathing water is done before the start of bathing season. If, compared to the previous season, no changes were introduced to the list in terms of identification, delisting, or attributes (name, coordinates, etc.), the submission of the list is not necessary. 

3. For Data Providers reporting under the Bathing Water Directive, this document provides guidance on the preparation and reporting of spatial data. 

4. [Bathing waters are protected areas under the Water Framework Directive](http://data.europa.eu/eli/dir/2000/60/2014-11-20) [Article 6 and Annex IV.1 (iii) of the WFD]. An online register of the bathing waters reported by EU Member States is kept in the WISE <u>[WFDProtectedArea](http://dd.eionet.europa.eu/vocabulary/wise/WFDProtectedArea)</u> vocabulary. For operational purposes, this register also includes bathing waters voluntarily reported by Albania and Switzerland. The register is also used to simplify the WFD reporting, avoiding the need to report the same information twice. 

5. The reporting of the classification and quality status of each bathing water [Article 5 of the BWD] and of the monitoring calendar and results for each bathing season [Article 3 of the BWD] takes place annually, until the 31<sup>st</sup> of December. Information about the abnormal situations, short-term pollution events, etc., is provided in the same reporting. 

6. [From 2019 onwards, the bathing water data are delivered to the EIONET Central Data Repository (CDR)](http://cdr.eionet.europa.eu/) according to the revised data model for the following reporting obligations: 

   - <u>[Bathing Water Directive - Identification of Bathing Areas](https://rod.eionet.europa.eu/obligations/788)</u> [Article 13(2)] 

   - <u>[Bathing Water Directive - Monitoring and Classification of Bathing Waters](https://rod.eionet.europa.eu/obligations/787)</u> [Article 13(1)] 

7. The data model has 4 data sets (Figure 1) that are described in the present document. 




(figure-1)=

```{mermaid} mmd/bwd_data_model.mmd
:caption: BWD data model diagram.
:align: center
```




## Monitoring and Classification of Bathing Waters 

### Characterisation table 

The Characterisation table describes: the quality status of each bathing water; the group that it belongs to, if applicable; and any geographical constraints that may apply (see Table 1). 
(table-1)=
```{table} . Bathing water classification table (Characterisation).

|Element|Datatype|Reporting|Description|
|---|---|---|---|
|season|Year(YYYY)|Mandatory|Year of the bathing season.<br>The year of the bathing season will typically be the year of the reporting exercise.<br>Contact bwd.helpdesk@eionet.europa.eu for assistance if you require the<br>re-submission of data deliveries forprevious bathingwaters seasons.|
|bathingWaterIdentifier|String(42)|Mandatory|Unique identifier of the bathing water.<br>Must be a valid bathing water identifier in the WFDProtectedArearegistry.<br>New bathing water identifiers must be reported under "Bathing Water Directive-<br>Identification of Bathing Waters-2019". Contact bwd.helpdesk@eionet.europa.eu<br>for support ifyou need to report additional bathingwater identifiers.|
|groupIdentifier|String(42)|Conditional|Unique identifier of the group of bathing waters. If the bathing water belongs to a<br>group, thegroupIdentifiermust be reported. In accordance with Article 4.5 of the<br>BWD, the group must have at least two bathing waters that are contiguous, received<br>similar assessments and have profiles that identify common risk factors (or the<br>absence thereof).<br>Samples collected in the group of bathing waters will be used for the assessment of<br>the bathing water quality in each of the bathing waters.<br>The identifier must follow the syntax rules set for the WISE identifiers.|
|qualityClass|BWDStatus|Mandatory|National bathing water quality classification. According to Annex I and Annex II of the<br>BWD, the quality status calculation is based on percentile evaluation. Standards are<br>separate for inland waters and for coastal and transitional waters.  See the<br>description of the codes in Table 2.|
|geographicalConstraint|Boolean|Mandatory|Information on whether the bathing water is situated in a region subject to special<br>geographical constraints in accordance with Annex IV of BWD. This may be for<br>example applied to distant locations such as remote islands or separation created by<br>a natural barrier such as a mountain range. If there are special geographical<br>constraints, theremarkselement must describe them.|
|link|link|Optional|Hyperlink to document or web pages with the bathing water profile established in<br>accordance with Article 6 and Annex III of BWD. Only resolvable URLs are accepted<br>(i.e. no “broken” links).<br>Note that thelinkelement also exists in the spatial data table. Thelinkelement in the<br>Classification table allows Data Providers to update the URL without having to<br>resubmit the spatial data.|
|remarks|String(max)|Conditional|Additional information on special geographical constrains, bathing water groups,<br>assigned quality class, bathing water profiles, hyperlinks to regional/national bathing<br>water portals etc. If there are special geographical constraints, theremarkselement<br>must describe them.|
```





(table-2)=
```{table} . Bathingwaterqualitystatus vocabulary(BWDStatus).

|Code|Label|Definition|
|---|---|---|
|0|Not classified|Bathingwaterqualitycannot be assessed and classified.|
|1|Excellent|See Annex II (4) of BWD.<br>Bathing water quality status is 'Excellent' if: for inland waters, ( p95(IE) <= 200 ) AND ( p95(EC) <=<br>500 ); for coastal and transitional waters, ( p95(IE) <= 100 ) AND ( p95(EC) <= 250 )<br>Where p95(EC) is the 95-percentile evaluation of the concentration of Escherichia coli in cfu/100ml,<br>p95(IE)is the 95-percentile evaluation of the concentration of intestinal enterococci in cfu/100ml.|
|2|Good|See Annex II (3) of BWD.<br>Bathing water quality status is 'Good' if: for inland waters ( p95(IE) > 200 ) AND ( p95(IE) <= 400 ))<br>OR (( p95(EC) > 500 ) AND ( p95(EC) <= 1000 )); for coastal and transitional waters ( p95(IE) > 100 )<br>AND ( p95(IE) <= 200 )) OR (( p95(EC) > 250 ) AND ( p95(EC) <= 500 ))<br>Where p95(EC) is the 95-percentile evaluation of the concentration of Escherichia coli in cfu/100ml,<br>p95(IE) is the 95-percentile evaluation of the concentration of intestinal enterococci in cfu/100ml.|
|3|Sufficient|See Annex II (2) of BWD.<br>Bathing water quality status is 'Sufficient' if: for inland waters ( p95(IE) > 400 ) AND ( p90(IE) <= 330<br>)) OR (( p95(EC) > 1000 ) AND ( p90(EC) <= 900 )) for coastal and transitional waters ( p95(IE) > 200 )<br>AND ( p90(IE) <= 185 )) OR (( p95(EC) > 500 ) AND ( p90(EC) <= 500 ))<br>Where p95(EC) is the 95-percentile evaluation of the concentration of Escherichia coli in cfu/100ml,<br>p90(EC) is the 90-percentile evaluation of the concentration of Escherichia coli in cfu/100ml, p95(IE)<br>is the 95-percentile evaluation of the concentration of intestinal enterococci in cfu/100ml, p90(IE) is<br>the 90-percentile evaluation of the concentration of intestinal enterococci in cfu/100ml.|
|4|Poor|See Annex II (1) of BWD.<br>Bathing water quality status is 'Poor' if: for inland waters ( p90(IE) > 330 ) OR ( p90(EC) > 900 ) for<br>coastal and transitional waters ( p90(IE) > 185 ) OR ( p90(EC) > 500 )<br>Where p90(EC) is the 90-percentile evaluation of the concentration of Escherichia coli in cfu/100ml,<br>p90(IE) is the 90-percentile evaluation of the concentration of intestinal enterococci in cfu/100ml.|
```





### SeasonalPeriod table 

For each bathing water, the duration of bathing season is reported in the SeasonalPeriod table (Table 3). Other events related to the bathing water quality or management, such as short-term pollution events, abnormal situations, bathing prohibition, or inaccessibility, are also reported using this table. Some of these periods could not be reported systematically in the old data model but are required for the clear assessment of quality status. 

More than one period type can be reported for the same bathing water and period. For example, both shortTermPollution and bathingProhibition can be reported for the same dates, in two rows. 
(table-3)=
```{table} . Bathing water seasonal periods table (SeasonalPeriod)

|Element|Datatype|Reporting|Description|
|---|---|---|---|
|season|Year(YYYY)|Mandatory|Year of the bathing season.<br>The year of the bathing season will typically be the year of the reporting exercise.<br>Contact bwd.helpdesk@eionet.europa.eu for assistance if you require the<br>re-submission of data deliveries forprevious bathingwaters seasons.|
|bathingWaterIdentifier|String(42)|Mandatory|Unique identifier of the bathing water.<br>Must be a valid bathingwater identifier in the WFDProtectedArearegistry.|
|periodType|BWDPeriodType|Mandatory|One or more seasonal period can be reported for each bathing water, using<br>separate records. The 'bathingSeason' period must be reported for all active<br>bathingwaters. See Table 4 for further information.|
|startDate|Date(YYYY-MM-DD)|Mandatory|Start date (YYYY-MM-DD) of the seasonal period.<br>For some period types if thestartDateis unknown or is yet undetermined, the<br>conventional value '9999-12-31' should be reported.<br>Note thatstartDateandendDatecannot both be set to '9999-12-31'.|
|endDate|Date(YYYY-MM-DD)|Mandatory|End date (YYYY-MM-DD) of the seasonal period.<br>For some period types if theendDateis unknown or is yet undetermined, the<br>conventional value '9999-12-31' should be reported.<br>Note thatstartDateandendDatecannot both be set to '9999-12-31'.|
|managementMeasures|String(max)|Conditional|Description of significant management measures taken in the scope of reported<br>seasonal period (see Table 4). Additional information must be reported in the<br>managementMeasureselement for allperiod types except ‘bathingPeriod’.|
|remarks|String(max)|Optional|Additional information applicable to the seasonalperiod.|
```

(table-4)=
```{table} . Bathingwater seasonal period type vocabulary(BWDPeriodType).

|Code|Label|Definition|
|---|---|---|
|bathingSeason|Bathing<br>season period|The bathing season period is necessary for the assessment and must be reported annually for each<br>operating bathing water.|
|||For each bathing water, one and only one 'bathingSeason' period must be reported, except if the<br>bathing water has been 'delisted' (see below).<br>The beginning and the end of the bathing season must be reported in thestartDateandendDate<br>elements. The duration of the bathing season is determined with the start and end dates inclusive.<br>Additional information about the bathing season and the bathing water management can be reported in<br>themanagementMeasureselement. This includes the description of significant management measures<br>(cleaning, observing and additional monitoring, preventing access, plans and programmes of measures<br>to prevent bathers' exposure to pollution and reduce the risk of different types of pollution etc.);<br>information to the public (media, newspapers, internet, television, press releases, easy accessible place<br>in the vicinity of bathing water for actively and promptly disseminating the information to public such as<br>information points, posters, panels, signs, boards, national reports and other publications etc.); risk<br>assessment reports; and other information associated with overall bathing water management.<br>(Note: In theprevious data model, this information was reported in the Bathing seasontable.)|
|shortTermPollution|Short term<br>pollution<br>period|Period of short-term pollution during the bathing season.<br>Short-term pollution means microbiological contamination that has clearly identifiable causes, is not<br>normally expected to affect bathing water quality for more than approximately 72 hours after the<br>bathing water quality is first affected and for which the competent authority has established procedures<br>to predict and deal with.<br>Applicable to bathing waters where one or more short-term pollution events have occurred.<br>For each bathing water, zero or more non-overlapping 'shortTermPollution' periods can be reported<br>(using separate records).<br>The beginning and the end of the short-term pollution event must be reported in thestartDateand<br>endDateelements, so that the monitoring samples taken during short-term pollution events can be<br>correctly disregarded during the quality assessment (Article 3.6 of the BWD).<br>Additional information must be reported in themanagementMeasureselement. This includes: the<br>causes of the specific short-term pollution event (e.g. conditions likely to lead to short-term pollution<br>such as storms, sewage overflows etc.) and the management measures that were taken (e.g.<br>surveillance, early warning systems, reducing pollution and corresponding impacts, prevent bathers'<br>exposure to pollution, information to public on media and on site, preventing access, observing and<br>additional monitoring).|
|||(Note: In theprevious data model, this information was reported in theShort-term pollutiontable.)|
|abnormalSituation|Abnormal<br>situation<br>period|Event or combination of events affecting the bathing water quality at the location concerned and not<br>expected to occur on average more than once every four years (Article 2.9 of the BWD).<br>Applicable to bathing waters where one or more abnormal situations have occurred.<br>For each bathing water, zero or more non-overlapping 'abnormalSituation' periods can be reported<br>(using separate records).<br>The beginning and the end of the abnormal situation event must be reported in thestartDateand<br>endDateelements, so that the suspension of the monitoring calendar can be taken into account.<br>However, new samples must be taken as soon as possible after the end of the abnormal situation to<br>replace samples that are missing due to abnormal situations (Article 3.7 of the BWD).<br>Additional information must be reported in themanagementMeasureselement. This includes the<br>causes of specific abnormal situation (e.g. flood, drought) and the management measures that were<br>taken (e.g. reducing pollution and corresponding impacts, prevent bathers' exposure to pollution,<br>information to public on media and on site, preventing access, observing and additional monitoring).<br>(Note: In theprevious data model, this information was reported in the Abnormal situationstable.)|
|qualityChanges|Quality<br>changes<br>period|<br>Period where such changes have occurred that are likely to affect the classification of the bathing water<br>(Article 4.4 of the BWD). Applicable only to bathing waters where such changes have occurred.<br>For each bathing water, zero or more 'qualityChanges' period can be reported.<br>The beginning and the end of the period must be reported in thestartDateandendDateelements,<br>because the quality assessment will be based solely on the samples taken after the quality changes<br>occurred (Article 4.4 of the BWD). If the changes likely to affect the classification of the bathing water do<br>not have a known date, the conventional value of ‘9999-12-31’ should be given as astartDate. If the<br>changes have not finished by the time of the annual reporting, theendDatevalue should be set to the<br>conventional value '9999-12-31'. In this case, theendDatevalue should be reported in the next annual<br>data reporting or resubmitted to CDR as soon as the value is known.<br>The description of changes that may affect bathing water quality must be reported in<br>managementMeasureselement. For example: implementing UWWTD with construction of new UWWT<br>plants or upgrading of existing wastewater treatment, reducing sewer overflow, rainwater reservoirs<br>and reservoir conduits that can store wastewater until there is space again in the sewerage system,<br>measures to restrict the large number of resting dogs, birds and other animals on the beach, etc.<br>(Note: In the previous data model, this information was reported in the Changeselement of the Bathing<br>season table.)|
|bathingProhibition|Bathing<br>prohibition<br>period|Temporary or permanent bathing prohibition period.<br>Applicable to bathing waters where bathing was prohibited for part of the bathing season (temporary<br>bathing prohibition), or for the entire season (permanent bathing prohibition), due to low water quality.<br>When a bathing water is subject to prohibition or advice against bathing to prevent the bathers'<br>exposure to pollution, it should be sampled and classified. The prohibition can be removed only when<br>the bathing is again assessed as safe.<br>For each bathing water, zero or more non-overlapping 'bathingProhibition' periods can be reported<br>(using separate records).<br>The beginning and the end of the period must be reported in thestartDateandendDateelements.<br>A permanent bathing prohibition lasts at least one entire bathing season (Article 2 of the BWD): the<br>startDateshould be equal to or earlier than the start date of the bathing season; and theendDate<br>should be equal to or later than the end date of the bathing season.<br>If a bathing water is classified as 'poor' for five consecutive years, a permanent bathing prohibition or<br>permanent advice against bathing shall be introduced. However, a Member State may introduce a<br>permanent bathing prohibition or permanent advice against bathing before the end of the five-year<br>period if it considers that the achievement of 'sufficient' quality would be infeasible or<br>disproportionately expensive. (Article 5 of BWD).<br>Whenever a permanent bathing prohibition or permanent advice against bathing is introduced, the area<br>concerned is no longer a bathing water. Member States shall ensure that such information is actively<br>disseminated and promptly made available during the bathing season (Article 12 of BWD).<br>The description of management measures must be reported inmanagementMeasureselement,<br>together with information on the prohibition/advice against bathing. This may include measures to<br>prevent, reduce or eliminate the causes of pollution, identification of the causes and reasons for the<br>failure to achieve 'sufficient' quality status, measures to prevent, reduce or eliminate the causes of<br>pollution and information of alerting the public and informing them of the causes of the pollution<br>(Article 5.4 of BWD).|
|inaccessible|Inaccessibility<br>period|Period when the bathing water was inaccessible for bathers for part or an entire season due to reasons<br>not associated to bathing water quality (for example: dangerous access to the bathing water because of<br>erosion, damaged infrastructure surrounding the bathing water, engineering/construction works,<br>reduction in water levels, administrative/legal issues).<br>For each bathing water, zero or more non-overlapping 'inaccessible' periods can be reported (using<br>separate records).<br>The beginning and the end of the period must be reported in thestartDateandendDateelements.<br>The description of management measures must be reported inmanagementMeasureselement,<br>together with information on the inaccessibility reasons.<br>(Note: In the previous data model, this information was reported in the Closedelement of the Identified<br>bathing waters table.)|
|delisted|Delisted<br>bathing water|A former bathing water (i.e. a bathing water that has been reported in previous seasons) must be<br>'delisted' if it is no longer considered a bathing water due to a reduced number of bathers or to other<br>factors_not related to the bathing water quality._Does not include bathing prohibitions nor inaccessibility.<br>The value 'delisted'must notbe used for situations when there there was a permanent bathing<br>prohibition or permanent advice against bathing: those cases must be reported using the<br>'bathingProhibition' code. The value 'delisted'must notbe used for situations when a bathing water is<br>inaccessible to bathers but is still part of the official bathing water list: those cases must be reported<br>using the 'inacessible' code.<br>For each former bathing water, zero or one 'delisted' periods can be reported.<br>Two cases are possible:<br>1) If the bathing water was delisted at the end of the current season, then report the all the normal<br>information (characterisation with the quality class, bathing season period, and monitoring results),<br>and include a seasonal period with periodType =  'delisted' and a start date after the end of the<br>bathing season. No additional reporting is be expected in future data calls.<br>2) If the bathing water was delisted before the current season, report only the characterisation with<br>qualityClass = 0 and a seasonal period with periodType =  'delisted'. No additional reporting is<br>expected.<br>The date when the former bathing water was delisted must be reported in thestartDate.The date of<br>delisting a bathing water has to take place at least one day after other reported periods (e.g.<br>bathingPeriod) ended. TheendDateelement should have the conventional value '9999-12-31' that is<br>used for indeterminate or unknown dates.<br>The description of reasons for delisting the bathing water must be reported inmanagementMeasures<br>element.|
|cyanobacteriaBloom|Cyanobacteri<br>a bloom<br>period|Period when cyanobacteria proliferation occurred during the bathing season.<br>According to Article 2 of the BWD, cyanobacterial proliferation means an accumulation of cyanobacteria<br>in the form of a bloom, mat or scum. Appropriate monitoring should be carried and adequate<br>management measures should be taken when potential for cyanobacterial proliferation has been<br>indicated (Article 8 of the BWD).<br>Applicable to bathing waters where cyanobacteria blooms have been noted.<br>For each bathing water, zero or more non-overlapping 'cyanobacteriaBloom' periods can be reported<br>(using separate records).<br>The beginning and the end of the period must be reported in the startDate and endDate elements.<br>The description of management measures must be reported in managementMeasures element,<br>together with other relevant information (e.g. causes of cyanobacteria bloom).|
|other|Other period|Other periods/events associated with overall bathing water management.<br>For each bathing water, zero or more non-overlapping 'other' periods can be reported (using separate<br>records).<br>The beginning and the end of the period must be reported in thestartDateandendDateelements.<br>The description of the event must be reported inmanagementMeasureselement.|
```




### MonitoringResult table 

The MonitoringResult table contains the results of the monitoring of intestinal enterococci and _Escherichia coli_ . 
(table-5)=
```{table} . Bathing water monitoringnresults table (Monitoring Result). 
Element|Data type|Reporting|Description|
|---|---|---|---|
|season|Year(YYYY)|Mandatory|Year of the bathing season.<br>The year of the bathing season will typically be the year of the<br>reporting exercise.<br>Contact bwd.helpdesk@eionet.europa.eu for assistance if you<br>require the re-submission of data deliveries for previous<br>bathingwaters seasons.|
|bathingWaterIdentifier|String (42)|Mandatory|Unique identifier of the bathing water.<br>Must be a valid bathing water identifier in the<br>WFDProtectedArea registry.|
|sampleDate|Date (YYYY-MM-DD)|Mandatory|Sampling date (YYYY-MM-DD).<br>All samples have to be taken within the reported bathing<br>season, except for pre-season samples (see Table 6) or samples<br>taken to replace samples missing from the pre-defined<br>monitoring calendar due to justified reasons (e.g. short-term<br>pollution or abnormal situation at the end of the season).<br>A monitoring calendar (i.e. a pre-fixed sampling plan) must be<br>established for each bathing water before the start of the<br>season.<br>The monitoring calendar is implemented when the interval<br>between samples does not exceed one month (Article 3.4 of<br>the BWD), the pre-season sample is taken, and no fewer than<br>four samples are analysed per bathing season.<br>Since the sampling must take place no later than four days<br>after the date specified in the monitoring calendar (Article 3.4),<br>the interval between two samples must not exceed one month<br>+ four days and the interval between three consecutive<br>samples should not exceed 66 days. Higher intervals are<br>tolerated in case of abnormal situations (Article 4.7).<br>Three samples are sufficient if the bathing season duration<br>does not exceed eight weeks or if the bathing water is situated<br>in a region subject to special geographical constraints (Annex<br>IV, paragraph 2 of the Directive).<br>Up to two samples per sampling date can be taken in different<br>points of large bathing water with the aim of ensuring the<br>representativeness of the samples. Samples for previous<br>bathing seasons can be reported in order to assess bathing<br>water accordingto Annex II of the Directive.|
|intestinalEnterococciValue|Integer|Mandatory|Measured concentration of intestinal enterococci per sample in<br>"colony forming unit" per 100 ml (CFU/100ml).<br>If the observed value was zero or below the limit of detection,<br>then set the reported value to the limit of detection, and set<br>the flag to intestinalEnterococciStatus =<br>'limitOfDetectionValue'.<br>If the observation is missing, then set the reported value to<br>zero, and set the flag to intestinalEnterococciStatus =<br>'missingValue'.<br>For observed values above 185 for coastal bathing waters, or<br>above 330 for inland bathing waters, it is recommended to<br>confirm that the reported value is correct by setting<br>intestinalEnterococciStatus = 'confirmedValue'.|
|escherichiaColiValue|Integer|Mandatory|Measured concentration of_Escherichia coli_per sample in<br>"colony forming unit" per 100 ml (CFU/100ml).<br>If the observed value was zero or below the limit of detection,<br>then set the reported value to the limit of detection, and set<br>the flag to escherichiaColiStatus = 'limitOfDetectionValue'<br>If the observation is missing, then set the reported value to<br>zero, and set the flag to escherichiaColiStatus = 'missingValue'<br>For observed values above 500 for coastal bathing waters, or<br>above 900 for inland bathing waters, it is recommended to<br>confirm that the reported value is correct by setting<br>escherichiaColiStatus = 'confirmedValue'.|
|sampleStatus|BWDSampleStatus|Conditional|Information regarding missing samples, samples collected<br>outside the bathing season, samples collected during short-<br>term pollution events, etc. This element is not required for<br>"normal" samples - i.e. for samples collected during the bathing<br>season, under normal bathing water quality conditions, and<br>according to the predefined monitoring calendar. See Table 6<br>for a description of the cases where the reporting the sample<br>status is mandatory.<br>If more than one value is applicable, use the hierarchy below to<br>select the value that should be reported:<br>1 - missingSample (highest importance)<br>2 - confirmationSample<br>3 - shortTermPollutionSample<br>4 - replacementSample<br>5 -preSeasonSample (lowest importance)|
|intestinalEnterococciStatus|BWDObservationStatus|Conditional|Information regarding missing values, values below the limit of<br>detection, or exceptionally high values.<br>See Table 6 for a description of the cases where it is mandatory<br>to the report the observation status for intestinal enterococci<br>observations.|
|escherichiaColiStatus|BWDObservationStatus|Conditional|Information regarding missing values, values below the limit of<br>detection, or exceptionally high values.<br>See Table 6 for a description of the cases where it is mandatory<br>to the report the observation status for_Escherichia coli_<br>observations.|
|remarks|String(max)|Optional|Additional information regarding preventing sampling, short-<br>term pollution samples, replacement samples, pre-season<br>samples, missing samples etc. should be provided within this<br>element. Other information regarding specific bathing water<br>sample can be also entered into this field when applicable.|
```

(table-6)=
```{table} . Bathingwater sample status(BWDSampleStatus).

|Code|Label|Definition|
|---|---|---|
|missingSample|Missing<br>sample|Status flag to confirm that both of the required parameters have not been<br>sampled/measured/reported. If only one of the two parameters is missing, report this under<br>intestinalEnterococciStatus or escherichiaColiStatus, respectively.|
|confirmationSample|Confirmation<br>Sample|Status flag to confirm that the sample is a confirmation sample. (In the event of short-term<br>pollution, one additional sample is to be taken to confirm that the incident has ended. This<br>sample is not part of the set of bathing water quality data.)<br>This sample must be reported on the last day of short-term pollution.<br>Additional information regardingthe sample can be reported inremarkselement.|
|preSeasonSample|Pre-season<br>sample|Status flag to confirm that corresponding sample is a pre-season sample (sample taken<br>shortly before season start).|
|||The practice of using a 10-day interval before the start of the bathing season has been<br>endorsed for a pre-season sample. The validity of samples taken before the 10-day period will<br>be accepted if the general interval between samples is satisfied. If bathing water operates the<br>whole year (e.g. in case of overseas territories), the pre-season sample concept is not<br>applicable.|
|||Additional information regardingthe sample can be reported inremarkselement.|
|shortTermPollutionSample|Short-term<br>pollution<br>sample|Status flag to confirm that the sample is affected by a short-term pollution and to be<br>disregarded from the assessment dataset.<br>Samples taken during short-term pollution may be disregarded from quality assessment<br>dataset in accordance with Article 3.6 of BWD.|
|||Additional information regardingthe sample can be reported inremarkselement.|
|replacementSample|Replacement<br>sample|Status flag to confirm that corresponding sample is an additional sample taken no later than<br>seven days after the end of the short-term pollution in order to substitute a disregarded<br>sample taken within short-term pollution event (Annex IV of BWD). Additional information<br>regardingthe sample can be reported inremarkselement.|
```


(table-7)=
```{table} . Bathingwater observation status vocabulary(BWDObservationStatus).

|Code|Label|Definition|
|---|---|---|
|missingValue|Missing value|Status flag to confirm that a specific observation value is missing.|
|||The flag can be used in theintestinalEnterococciValueelement and/or in the<br>escherichiaColiValueelement. Additional explanations regarding the value can be provided in<br>theremarkselement.|
|confirmedValue|Confirmed<br>value|Status flag to confirm that the reported observation value is correct. It is not necessary to<br>apply this flag to all valid records: it is intended for extreme values or for other special cases<br>where confirmation is needed or relevant.<br>The flag can be used in theintestinalEnterococciValueelement and/or in the<br>escherichiaColiValueelement. Additional explanations regarding the value can be provided in<br>theremarkselement.|
|limitOfDetectionValue|Limit of<br>detection<br>value|Status flag to inform that a specific observed value was below the limit of detection, and<br>therefore the value reported is the limit of detection.<br>The flag can be used in theintestinalEnterococciValueelement and/or in the<br>escherichiaColiValueelement. Additional explanations regarding the value can be provided in<br>theremarkselement.|
```



## Identification of Bathing Waters 

According to the Article 13(1) of the BWD, Member States report "annually before the start of the bathing season of all waters identified as bathing waters, including the reason for any change compared to the preceding year". 

To simplify the reporting, the spatial data set needs to be reported only once. If there are no changes to the bathing waters, it is not necessary to report it in subsequent years. If there are changes, the full data set should be resubmitted, with the appropriate updates to the modified bathing waters and/or the new bathing waters. 

The Guidance on the reporting of spatial data to the Water Information System for Europe are available on [the following link.](https://cdr.eionet.europa.eu/help/WFD/WFD_780_2022/GISGuidance/WISE_GIS_Guidance.pdf) 

### Protected Areas under the Water Framework Directive 

Bathing waters are protected areas under the Water Framework Directive (Article 6 and Annex IV of the <u>[WFD). The register of WFD protected areas identifiers is kept in the WISE WFDProtectedArea vocabulary.](http://data.europa.eu/eli/dir/2000/60/oj)</u> 

In accordance with the principle "report once, use many times", the bathing waters reported under the BWD annual reporting do not need to be reported under WFD (ENV 2016, pg.4). 

_The annual reporting under Bathing Water Directive 2006/7/EC (…) requires the identification of bathing waters by providing a point (longitude and latitude). As optional element, the WFD code and name of the surface water body and the River Basin District information are provided for each bathing water site (…). If Member States have delineated bathing water areas and these are spatially different from WFD water bodies (or are even delineated outside WFD water bodies), they can report this information using the GML ProtectedArea schema under the WFD. As described in the GIS guidance and quoted above, the attribute 'zoneType' should be 'bathingWaters'. The reporting of this spatial information is optional._ 

In practice, the bathing waters reported under BWD will be integrated into the WFD reference spatial datasets (together with information reported under other reporting flows, such as UWWTD or WFD). [The identifiers of the bathing waters will be integrated into the WISE WFDProtectedArea register, and can be](http://dd.eionet.europa.eu/vocabulary/wise/WFDProtectedArea) referenced and reused both in BWD and in other data flows. 

To facilitate the reuse of the information in WISE, the reporting of the bathing waters is aligned with the WFD Protected Areas reporting and uses the same data model. 

This also facilitates the reuse of the data in the scope of the INSPIRE priority data sets, since the WFD spatial [data model follows the requirements of the INSPIRE Area Management/Restriction/Regulation Zones and](https://inspire.ec.europa.eu/id/document/tg/am) <u>[Reporting Units](https://inspire.ec.europa.eu/id/document/tg/am)</u> theme. 





### Coordinate reference systems 

The spatial data sets must be provided in one of the following coordinate reference systems (CRS): 

- ETRS89-GRS80 (urn:ogc:def:crs:EPSG::4258) 

- ETRS89-LAEA (urn:ogc:def:crs:EPSG::3035) 

- WGS 84 (urn:ogc:def:crs:EPSG::4326) 

The geometry of spatial objects should be reported in the ETRS89-GRS80 geodetic coordinate system (urn:ogc:def:crs:EPSG::4258). For areas outside the scope of ETRS89, such as overseas territories, WGS 84 (urn:ogc:def:crs:EPSG::4326) must be used. 

The geometry of spatial objects may also be reported in the ETRS89-LAEA projected coordinate system (urn:ogc:def:crs:EPSG::3035). Again, an exception applies for areas outside the scope of ETRS89, where the geodetic coordinate system WGS 84 (urn:ogc:def:crs:EPSG::4326) must be used. 

#### Projection metadata files (.prj) 

- Valid projection metadata files (.prj) for the _shapefile_ format are provided below:For ETRS89-GRS80 (urn:ogc:def:crs:EPSG::4258) 

   - GEOGCS["ETRS89",DATUM["D_ETRS_1989",SPHEROID["GRS_1980",6378137.0,298.257222101]],PRIMEM["Greenwich",0.0],UNIT["Degree ",0.0174532925199433]] 

- For ETRS89-LAEA (urn:ogc:def:crs:EPSG::3035) PROJCS["ETRS_1989_LAEA",GEOGCS["GCS_ETRS_1989",DATUM["D_ETRS_1989",SPHEROID["GRS_1980",6378137.0,298.257222101]],PRI MEM["Greenwich",0.0],UNIT["Degree",0.0174532925199433]],PROJECTION["Lambert_Azimuthal_Equal_Area"],PARAMETER["False_Easti ng",4321000.0],PARAMETER["False_Northing",3210000.0],PARAMETER["Central_Meridian",10.0],PARAMETER["Latitude_Of_Origin",52.0], UNIT["Meter",1.0]] 

- For WGS 84 (urn:ogc:def:crs:EPSG::4326) GEOGCS["GCS_WGS_1984",DATUM["D_WGS_1984",SPHEROID["WGS_1984",6378137.0,298.257223563]],PRIMEM["Greenwich",0.0],UNI T["Degree",0.0174532925199433]] 

### Data exchange 

#### Character encoding 

The character encoding for all data must be UTF-8. 

#### File formats 

The spatial data sets must be reported using GML files. Data Providers may prepare the data using the _shapefile_ format. _Shapefile_ templates are available, and a _shapefile_ to GML conversion tool is also available in the envelope itself. Users can either upload the GML file directly to the envelope or use the SHP to GML converter tool available in the envelope itself (see “Upload and convert file” tool). 

Some restrictions were adopted in the schemas to allow a similar description of the data sets regardless of the file format (GML or _shapefile_ ). For example, each type of geometry is reported in a separate data file (due to the limitations of the _shapefile_ format). 

[See the BWD help website](https://cdr.eionet.europa.eu/help/BWD/) or further information. 
 



#### Shapefile format 

_Shapefile_ [templates are provided in the BWD help page. The templates must be used when preparing the](http://cdr.eionet.europa.eu/help/BWD/BWD_788) data and using the conversion tools from _shapefile_ to GML. Once a new _Identification of Bathing Waters_ envelope has been created in CDR, data provider may obtain the latest version of the dataset (applicable to the latest season) by clicking the "Add prefilled file(s)" button. The data provider may then download, update, and correct the data as needed.  See page 3, section “Downloading the prefilled files”, of the <u>[Reportnet2 CDR Guidance for detailed instructions.](https://cdr.eionet.europa.eu/help/WFD/WFD_780_2022/GISGuidance/WISE_Reportnet2_Guidance.pdf)</u> 

_Shapefiles_ must have the three structural files (*.shp, *.shx and *.dbf) and the *.prj and *.cpg files. _Shapefiles_ without the *.prj projection file (or with an incorrect definition of the coordinate system) will not be processed by the conversion tools. The *.cpg file is also mandatory as it explicitly identifies the character encoding used in the *.dbf file. Remember that the mandatory encoding is UTF-8. 

_Shapefiles_ with different fields in the attribute table will not be processed. This includes: additional fields, different field names or different field types. Note that the field names in a _shapefile_ must have a maximum of 10 characters, so a "short" version of the GML names was defined for the _shapefile_ templates (see the "Quick Reference Card" in page 2). 

The DBF format used in the _shapefile_ attribute table does not support NULL values (i.e. there is no difference between a NULL string and an empty string, or between a NULL value and a zero value). Also, the structure of the table is fixed for all records (i.e. even if an optional attribute is not provided or is not applicable to a given record). To circumvent these limitations, Data Providers are requested to explicitly provide the conventional null values depending on the field type: 

- Use 'NotApplicable' for string fields; 

- Use -9999 for numeric fields; 

- Use 9999-12-31 for date fields. 

The DBF format has a maximum length of 254 characters for string fields. Be aware of this limitation. 




### Data submission and resubmission 

Data must be uploaded in the Reportnet Central Data Repository (CDR). 

For Data Providers reporting under BWD, collections have already been created in CDR for the reporting of spatial data: 

- https://cdr.eionet.europa.eu/ _{country_code}_ /eu/bwd/bwd_788/ 

If data is resubmitted or updated, then complete data sets must be uploaded. Incomplete spatial data sets will not pass the referential integrity quality control and thus cannot be further processed. 

[Contact bwd.helpdesk@eionet.europa.eu if you require assistance with an update or resubmission.](mailto:bwd.helpdesk@eionet.europa.eu) 

### BWD spatial data set 

#### Reporting predecessors and successors 

Predecessors are identified through their thematic identifiers, using two elements: 

- predecessorsIdentifier which must contain a comma-separated list of the identifiers (thematicIdIdentifier) of the object(s) that have been deactivated/replaced by the presently reported object; 

- predecessorsIdentifierScheme which must contain the identifiers’ scheme. 

These elements are conditional: predecessors must be reported if the current object is replacing something. For example, if bathing water 'ZZ123' is replacing previously reported bathing water 'ZZ12', then 'ZZ12' must be reported as predecessor of 'ZZ123'. 

The **wiseEvolutionType** element explicitly states what type of event generated the object. This element is mandatory (even if there are no predecessors or successors to be reported). 

For BWD, the value of the wiseEvolutionType element is one of the following: 'creation', 'deletion', 'aggregation', 'splitting', 'change' 'changeCode', 'changeBothAggregationAndSplitting' and 'noChange'. 

For more information see Table 9. 

#### Reporting re-identified bathing waters 

In the WFD data flows, it is not possible to manually bring back European identifiers that were deprecated in the past. The appropriate reporting mechanism to re-establish continuity of the time series is to create a new European thematic identifier (thematicIdIdentifier) and report the deprecated identifier as a predecessor (to be noted that this only affects the European identifiers - all national INSPIRE IDs can remain unchanged). The value of wiseEvolutionType element should be ‘changeCode’. 




Bathing water and link to WFD SWBs (relatedZoneIdentifier) 

The alignment and simplification of electronic reporting under the WFD requires a minor change to BWD spatial data reporting. For countries reporting under both the WFD and the BWD, the _relatedZoneIdentifier_ value – i.e., the surface water body (SWB) associated with each bathing water - should, where possible, be reported under the BWD only. 

_relatedZoneIdentifier_ values not reported under the BWD in the 2025 reporting cycle were aligned with WFD descriptive reporting where the proximity criterion was met and the _specialisedZoneType_ of both the bathing water and the SWB belonged to the same water domain. The resulting BWD-SWB links are available in the latest version of the dataset which can be downloaded from CDR Reportnet 2 using the prefilled file tool, or requested from <u>[bwd.helpdesk@eionet.europa.eu.](mailto:bwd.helpdesk@eionet.europa.eu)</u> 

Bathing waters identified for the 2026 bathing season should be assigned to WFD SWBs reported under the third WFD RBMP reporting obligation. These links should be established within the same water domain. For example, a lake bathing water may be linked to a river surface water body if both are located within the same catchment. <u>[The WISE Freshwater map viewer may be used to support this process, as it allows bathing](https://discomap.eea.europa.eu/wise-freshwaterviewer/)</u> waters and SWBs to be visualised together on a single interactive map, thereby facilitating the identification of BW-SWB relations. 




### Bathing water spatial data 
(table-8)=
```{table} . Bathingwater spatial data.

|Element|Datatype|Reporting|Description|
|---|---|---|---|
|geometry|GM_MultiPoint|Mandatory|Use the location of the monitoring point (see BWD, Annex III, §1(f))<br>as the representative point for the bathing water.<br>The geometry of spatial objects should be reported in the ETRS89-<br>GRS80 geodetic coordinate system<br>(urn:ogc:def:crs:EPSG::4258).  For areas outside the scope of<br>ETRS89, such as overseas territories, WGS 84<br>(urn:ogc:def:crs:EPSG::4326) must be used.|
|inspireIdLocalId|String(254)|Mandatory|A local identifier, assigned by the data provider. The local identifier<br>is unique within the namespace. It is recommended to use the same<br>value used in the thematicIdIdentifier.|
|inspireIdNamespace|String(254)|Mandatory|Namespace, assigned by the data provider, uniquely identifying the<br>data source of the spatial object.|
|inspireIdVersionId|String(25)|Conditional|This element is reported when changes to the object are applied<br>(e.g. minor changes in the geometry, or corrections/updates to<br>other information that does not change the identity of the object<br>itself).|
|thematicIdIdentifier|String(42)|Mandatory|Unique identifier of the bathing water.<br>The identifier must follow the syntax rules set for the WISE<br>identifiers<sup>(1)</sup>. The identifier must be equal to bathingWaterIdentifier<br>as reported under ROD 788.|
|thematicIdIdentifierScheme|IdentifierScheme|Mandatory|For BWD, the value of the thematicIdIdentifierScheme element is<br>always 'euProtectedAreaCode'.|
|beginLifespanVersion|Date(YYYY-MM-DD)|Conditional|Must be filled with a valid date when wiseEvolutionType is one of<br>the following: 'creation', 'aggregation', 'change', 'changeCode',<br>'splitting', 'changeBothAggregationAndSplitting'.|
|endLifespanVersion|Date(YYYY-MM-DD)|Conditional|Must be filled with a valid date) when wiseEvolutionType is<br>‘deletion’.|
|predecessorsIdentifier|String(42)|Conditional|This value is only reported when the bathing water is replacing<br>other(s) that where previously reported. The predecessor(s)<br>identifier must exist in the WFDProtectedAreavocabulary.|
|predecessorsIdentifierScheme|IdentifierScheme|Conditional|This value is only reported when the predecessorsIdentifier is<br>reported.<br>For BWD, the value of the thematicIdIdentifierScheme element is<br>always 'euProtectedAreaCode'.|
|successorsIdentifier|String(42)|Conditional|This value is only reported when the wiseEvolutionType value is<br>'deletion' and the bathingwater has been replaced byother(s).|
|successorsIdentifierScheme|IdentifierScheme|Conditional|This value is only reported when the successorsIdentifier is<br>reported.<br>For BWD, the value of the thematicIdIdentifierScheme element is<br>always 'euProtectedAreaCode'.|
|wiseEvolutionType|WiseEvolutionTypeValue|Mandatory|For BWD, the value of the wiseEvolutionType element is one of the<br>following: 'creation', 'deletion', 'aggregation', 'splitting', 'change'<br>'changeCode', 'changeBothAggregationAndSplitting' and 'noChange'.|
|nameTextInternational|String(254)|Mandatory|English exonym or an understandable English version of the bathing<br>water name. The nameTextInternationalvalue can only contain<br>letters of the basic Latin character set (A-Z), digits (0-9) spaces or<br>hyfens.Diacritics, special characters, accents, etc., are not allowed.|
|nameText|String(254)|Mandatory|Name of the bathingwater in a national language.|
|nameLanguage|ISO 639-2 language codes|Mandatory|ISO 639-2/B code of the national language|
|designationPeriodBegin|Date(YYYY-MM-DD)|Mandatory|Use the start of the bathing season of the first year that the bathing<br>water was designated as such.|
|designationPeriodEnd|Date(YYYY-MM-DD)|Conditional|This value must be reported when the wiseEvolutionType value is<br>'deletion'.|
|Element|Datatype|Reporting|Description|
|zoneType|ZoneTypeCode|Mandatory|For BWD, the value of the zoneType element is always<br>'bathingWaters'|
|specialisedZoneType|SpecialisedZoneTypeCode|Mandatory|For BWD, the value of the specialisedZoneType element is one of<br>the following: 'coastalBathingWater', 'transitionalBathingWater',<br>'lakeBathingWater' or 'riverBathingWater'.|
|legalBasisName|String(254)|Mandatory|For BWD, the default value of the legalBasisName element is<br>'Directive 2006/7/EC of the European Parliament and of the Council<br>of 15 February 2006 concerning the management of bathing water<br>qualityand repealingDirective 76/160/EEC .'|
|legalBasisLink|URLType|Mandatory|For BWD, the default value of thelegalBasisLinkelement is<br>'_http://data.europa.eu/eli/dir/2006/7/oj_'.|
|legalBasisLevel|LegislationLevelValue|Mandatory|For BWD, the default value of thelegalBasisLevelelement is<br>'_european'._|
|relatedZoneIdentifier|String(254)|Conditional|For BWD, therelatedZoneIdentifiershould contain the identifier of<br>the SurfaceWaterBody where the bathing water is located. These<br>links should be established within the same water domain. For<br>example, a lake bathing water may be linked to a river surface water<br>bodyif both are located within the same catchment.|
|relatedZoneIdentifierScheme|IdentifierScheme|Conditional|TherelatedZoneIdentifierSchemevalue is defined by the related<br>zone chosen above.|
|sizeValue|PositiveDecimalType|Optional|For BWD, this element is not required (but can beprovided).|
|sizeUom|UomSize|Optional|For BWD, this element is not required (but can beprovided).|
|link|URLType|Optional|For BWD, thelinkelement should contain a resolvable URL to the<br>bathing water profile.<br>This information can also be provided in thelinkelement of the<br>Characterisationtable, if it is not known when the spatial data is<br>reported or if it changed after the spatial data was first reported.|
```

> 1 The WISE identifiers must:
> 
> • Start with the ISO 3166-1 alpha-2 country code, except for Greece ('EL');
>
> • Be followed by the national code, with a maximum of 40 characters;
>
> • Use only uppercase letters [A to Z] and digits [0 to 9].
> 
> • The underscore character ('_') or the hyphen character ('-') may be used as separators within the code (but not to separate the country code from the national code, and not in the end of the code).
>
> [[Source: WISE GIS Guidance page 52]](https://cdr.eionet.europa.eu/help/WFD/WFD_780_2022/GISGuidance/WISE_GIS_Guidance.pdf) 


(table-9)=
```{table} . WISE evolutio|n type vocabulary||

|Code|Label|Definition|
|---|---|---|
|creation|Creation|The spatial object being reported is new and does not replace any previously reported objects. The<br>designationPeriodBeginelement must be filled with a valid date.|
|changeCode|Change in the<br>identifier|The spatial object being reported replaces a previously reported object, simply due to a change in<br>thethematicIdIdentifier. Minor changes to the geometry can be reported (e.g. minor adjustments<br>to the delineation or locations, improved geometry resulting from a new spatial data source, etc.).<br>Updates to other attributes can also be reported. Note that the previously reported object will be<br>flagged for 'deletion' and is replaced by the newly report object.<br>Onepredecessor must be identified: the object bearingthethematicIdIdentifier.|
|change|Change|The spatial object identifier has not changed since the object was last reported. This code is used if<br>minor changes to the geometry are reported (e.g. minor adjustments to the bathing water location,<br>improvedgeometryresultingfrom a new spatial data source, etc.), or updates to other attributes.|
|aggregation|Aggregation|The spatial object being reported is the result of the spatial aggregation of two or more existing<br>spatial objects, and replaces the previously reported objects (i.e. two or more bathing waters are<br>replaced by only one).<br>Two (or more) comma-separatedpredecessors must be reported.|
|splitting|Splitting|The spatial object being reported is the result of the spatial splitting of one existing spatial object,<br>and replaces the previously reported object (i.e. one bathing water is split to two or more bathing<br>waters).<br>Onepredecessor must be reported.|
|changeBothAggrega<br>tionAndSplitting|Change due to<br>both aggregation<br>and splitting|The spatial object being reported is the result of the combined spatial aggregation and splitting of<br>two or more existing spatial objects, and replaces the previously existing objects (i.e. the objects<br>being aggregated and/or split).<br>Two or morepredecessors must be reported.|
|deletion||The spatial object being reported is no longer in use. Depending of the specific case, the object may<br>be replaced by other objects (e.g. if it was split), or it may simply be retired (in which case it it will<br>have no successors). If a bathing water site will no longer be reported because it is 'delisted' and is<br>no longer considered a bathing water, thedesignationPeriodEndelement must be provided, with a<br>valid date value.<br>A typical example for the use of the 'deletion' option is the reporting of a bathing water that was<br>operating in previous season but it is no longer considered a bathing water due to a reduced<br>number of bathers or other reasons.|
|noChange|Change in the<br>identifier|The spatial object identifier and geometry have not changed since the object was last reported.<br>Updates to other attributes can be reported (e.g. missing information may be available that was not<br>previouslyreported).|
```




## Data delivery in the Central Data Repository 

### Data submission in Reportnet 2 

Data can be uploaded in the Reportnet 2 Central Data Repository (CDR). For detailed guidance, see the [document “How to use Reportnet for BWD reporting” at the BWD Help](http://cdr.eionet.europa.eu/help/BWD) section. 

Collections have already been created in CDR for the reporting of spatial data: 

- <u>http://cdr.eionet.europa.eu/</u> _<u>[{country_code}](http://cdr.eionet.europa.eu/%7bcountry_code%7d/eu/bwd/bwd_788/)</u>_ <u>/eu/bwd/bwd_788/</u> 

Data submission in Reportnet 3 

<mark>This section will be updated when Reportnet 3 becomes available for reporting.</mark> 

### Resubmissions and updates 

If data is resubmitted or updated, then complete data sets have to be uploaded. Incomplete data sets will not pass the referential integrity quality control and thus cannot be further processed. 




## References 

EC, 2006, Directive 2006/7/EC of the European Parliament and of the Council of 15 February 2006 concerning the management of bathing water quality and repealing Directive 76/160/EEC, OJ L 64, 4.3.2006, [pp. 37–51. URL: http://data.europa.eu/eli/dir/2006/7/oj](http://data.europa.eu/eli/dir/2006/7/oj) 

EEA, 2015, _European bathing water quality in 2014,_ EEA Report No 1/2015, European Environment Agency. 

EEA, 2015b, WISE - Bathing Water Quality Reporting under Directive 2006/7/EC (October 2015), URL: <u>http://dd.eionet.europa.eu/datasets/latest/BWQ_2006</u> 

EEA, 2016, WISE GIS Guidance, Guidance on the reporting of spatial data to WISE. Version 6.0.6. 2016-04-29. [URL: http://cdr.eionet.europa.eu/help/WFD/WFD_521_2016/GISGuidance/WISE_GISGuidance.pdf](http://cdr.eionet.europa.eu/help/WFD/WFD_521_2016/GISGuidance/WISE_GISGuidance.pdf) 

ENV, 2016, Clarification note in relation to the reporting of spatial data for Water Framework Directive (WFD) protected areas, in the context of the March 2016 reporting of the second River Basin Management Plans (RBMPs). 23 February 2016. URL: 

<u>[http://cdr.eionet.europa.eu/help/WFD/WFD_521_2016/GISGuidance/Clarification%20note%20protected%2](http://cdr.eionet.europa.eu/help/WFD/WFD_521_2016/GISGuidance/Clarification%20note%20protected%20areas.pdf) [0areas.pdf](http://cdr.eionet.europa.eu/help/WFD/WFD_521_2016/GISGuidance/Clarification%20note%20protected%20areas.pdf)</u> 

ETC/ICM, 2020, Guidelines for assessment under 

the Bathing Water Directive, European Topic Centre on Inland, Coastal and Marine waters, (https://cdr.eionet.europa.eu/help/BWD/Guidelines_for_assessment_under_the_BWD.pdf), accessed 10 October 2021. 

WHO, 2003, _Guidelines for safe recreational water environments_ , World Health Organization, Geneva [(http://www.who.int/water_sanitation_health/bathing/srwe1/en/), accessed 19 October 2015.](http://www.who.int/water_sanitation_health/bathing/srwe1/en/) 

WRc, 2014, _Reference Document for the monitoring and assessment requirements of the revised Bathing Water Directive,_ Water Research Centre. 

19 

