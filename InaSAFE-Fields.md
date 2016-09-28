# InaSAFE Fields
## Overview
InaSAFE fields are special fields in the layer that will be needed or will be created during the analysis. here are the list of special fields in InaSAFE's layer

<img width="898" alt="screen shot 2016-09-28 at 09 05 31" src="https://cloud.githubusercontent.com/assets/1421861/18898329/30e053f0-855b-11e6-85e2-11c59902e5c1.png">


Link to the RealtimeBoard for this diagram https://realtimeboard.com/app/board/o9J_k0qTg8c=/ to get clearer view of the InaSAFE fields.

For impact layer's field we have defined the standard field name. For the other layers' fields, we have inasafe_fields keywords in the metadata to define the mapping.

## Details
### Exposure Fields
| Key | Name | Field Name |
| --- | ---- | ---------- |
| exposure_id_field | Exposure ID | exp_id |
| feature_type_field | Feature Type | feature_type |
| population_count_field | Population count | population |
| feature_value_field | Feature Value | exp_value |
| feature_rate_field | Feature Rate | exp_rate |
| women_count_field | Women Count | women |
| youth_count_field | Youth Count | youth |
| adult_count_field | Adult Count | adult |
| elderly_count_field | Elderly Count | elderly |
### Hazard Fields
| Key | Name | Field Name |
| --- | ---- | ---------- |
| hazard_id_field | Hazard ID | haz_id |
| hazard_value_field | Hazard Value | haz_value |
| hazard_class_field | Hazard Class | haz_class |
### Aggregation Fields
| Key | Name | Field Name |
| --- | ---- | ---------- |
| aggregation_id_field | Aggregation ID | agg_id |
| aggregation_name_field | Aggregation Name | agg_name |
| female_ratio_field | Female Ratio | female_r |
| youth_ratio_field | Youth Ratio | youth_r |
| adult_ratio_field | Adult Ratio | adult_r |
| elderly_ratio_field | Elderly Ratio | elderly_r |
### Impact Fields
| Key | Name | Field Name |
| --- | ---- | ---------- |
| exposure_id_field | Exposure ID | exp_id |
| exposure_class_field | Exposure Class | exp_class |
| population_count_field | Population count | population |
| feature_value_field | Feature Value | exp_value |
| feature_rate_field | Feature Rate | exp_rate |
| hazard_id_field | Hazard ID | haz_id |
| hazard_class_field | Hazard Class | haz_class |
| aggregation_id_field | Aggregation ID | agg_id |
| aggregation_name_field | Aggregation Name | agg_name |
| female_ratio_field | Female Ratio | female_r |
| youth_ratio_field | Youth Ratio | youth_r |
| adult_ratio_field | Adult Ratio | adult_r |
| elderly_ratio_field | Elderly Ratio | elderly_r |
| women_count_field | Women Count | women |
| youth_count_field | Youth Count | youth |
| adult_count_field | Adult Count | adult |
| elderly_count_field | Elderly Count | elderly |