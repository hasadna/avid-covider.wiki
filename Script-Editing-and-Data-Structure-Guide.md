## Edit Script (script.yaml)

This section will include the milestone for defining/updating the usage script on [https://github.com/hasadna/avid-covider/blob/master/scripts/script.yaml](https://github.com/hasadna/avid-covider/blob/master/scripts/script.yaml)

*Note:* The YAML file is intended to enable a human-readable format. To check the updated version of your `script.yaml`, make sure to run the `avid-covider/tools/yaml_to_json.py` compiler and to include both `script.yaml` and `script.json` in your commit and pull request.

## Data Structure Guide

### Version 2.5.6
| Record | type| Values | comments|
|---|----|----| ----| 
| age | number | 0 - 120 | |
| sex | string | "male", "female"| |
| city_town | string | [free_text] | |
| street | string | [free_text] | |
| preconditions-diseases | | "chronic_diabetes"<br> "chronic_hypertension"<br>"chronic_ischemic_heart_disease_or_stroke"<br>"chronic_lung_disease"<br>"chronice_cancer"<br>"chronic_kidney_failure"<br>|
| alias | dynamic string template |  "[gender] {{age}} from {{street}} {{city_town}}" | translateable content |
| dateFirstReport | string | DateTime | |
| engagementSource | string | | depends on the referral link `source` parameter (i.e. URL://?source=email)|
| medical_staff_member | stsring | "true" / "false" | does the reporter works in a medical staff | | 
|precondition.* | boolean | true / false | reporter's health precondition | list of fields: chronic_diabetes, chronic_hypertension, chronic_ischemic_heart_disease_or_stroke, chronic_lung_disease, chronic_cancer, chronic_kidney_failure, chronic_immune_system_suppression | 
| precondition_smoking | string | "daily_smoer"/"short_past_smoker"/"long_past_smoker"| reporter's smoking report (current, short term past smoker, long term past smoker) |
|exposure_status| string | 
| general_feeling|


|_existing_user| string | `returning` / `new` | local storage variable (not sent to DB), to signify the current reporter type
|_report_options| object | {"show":[alias], "value": {[user details]} | local storage variable (not sent to DB, to enable returnning reporters flow
|_cityTownSuggestions | list of strings | | local variable (not sent to DB) to support city/town autocomplete mechanism|
|_is_adult | boolean | true / false | local variable (not sent to DB) to enable different flow for adult/minors reporters |
| _household_data_available | booelan | true / false | local variable (not sent to DB) to verify preexisting data of the reporter's household on the device |
| _household.* | 
| _public_service.* |

### Draft Version: 1.0.1 (Start date: March 24, 2020)
| Record | type| Values | comments|
|---|----|----| ----| 
| age | number | | |
| sex | string | "male", "female"| |
| city_town | string | [free_text] | |
| street | string | [free_text] | |
| preconditions-diseases | | "chronic_diabetes"<br> "chronic_hypertension"<br>"chronic_ischemic_heart_disease_or_stroke"<br>"chronic_lung_disease"<br>"chronice_cancer"<br>"chronic_kidney_failure"<br>|

Version: 0.2.1
Records / Values:
| Record | type| Values | comments|
|---|----|----| ----| 