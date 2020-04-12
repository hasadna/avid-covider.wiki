## Edit Script (script.yaml)

This section will include the milestone for defining/updating the usage script on [https://github.com/hasadna/avid-covider/blob/master/scripts/script.yaml](https://github.com/hasadna/avid-covider/blob/master/scripts/script.yaml)

*Note:* The YAML file is intended to enable a human-readable format. To check the updated version of your `script.yaml`, make sure to run the `avid-covider/tools/yaml_to_json.py` compiler and to include both `script.yaml` and `script.json` in your commit and pull request.

## Data Structure Guide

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
|precondition_* | boolean | true / false | reporter's health precondition | list of fields (variables): chronic_diabetes, chronic_hypertension, chronic_ischemic_heart_disease_or_stroke, chronic_lung_disease, chronic_cancer, chronic_kidney_failure, chronic_immune_system_suppression | 
| precondition_smoking | string | "daily_smoer"/"short_past_smoker"/"long_past_smoker"| reporter's smoking report (current, short term past smoker, long term past smoker) |
|exposure_status| string: insulation / diagnosed / insulation_with_family | reporter's exposure status |
|insulation_start_date | string | Date | reported date of the current insulation | |
| insulation_reason | string | 'back-from-abroad' / 'contact-with-patient' /  'has_symptoms' / 'voluntary'|| reported reason for insutlation status, if relevant | 
| insulation_returned_from_abroad_date | string | Date | reported arrival date | |
| insulation_patient_number | string | | the patient number of the approved covid patient met with the reporter 
| insulation_exposure_date | string | date | the date of the reporter's meeting with an approved covid patient|
| general_feeling| string | "feel_good" / "feel_bad" | | reporter's general feeling |
| temperature | float | 35 - 43 (0.1 scale) | | 
| symptoms_* | boolean | true / false | reporter's health symptoms | list of fields (variables): sore_throat, breath_shortness, diarrhea, nausea_and_vomiting, chills, confusion, tiredness_or_fatigue, smell_taste_loss, symptoms_clogged_nose, symptoms_dry_cough, symptoms_moist_cough, muscles_pain, headache |

### local variables (not sent to DB)
| Record | type| Values | comments|
|---|----|----| ----| 
|_existing_user| string | `returning` / `new` | to signify the current reporter type
|_report_options| object | {"show":[alias], "value": {[user details]} | to enable returnning reporters flow
|_cityTownSuggestions | list of strings | | support city/town autocomplete mechanism|
|_is_adult | boolean | true / false | local variable enable different flow for adult/minors reporters |
| _household_data_available | booelan | true / false | verify preexisting data of the reporter's household on the device |
| _household_adults | integer | 0-99 / 1-99 | number of adults in the household | minimum value depends on the reporter's age | 
| _household_minors | integer | 0-99 / 1-99 | number of adults in the household | minimum value depends on the reporter's age
| _met_above_18 | integer | 0 - 99 | | how many people did the reporter meet in the last day, to be added to relevant age group value in household, before submitting to DB
| _met_under_18 | integer | 0 - 99 | | how many people did the reporter meet in the last day, to be added to relevant age group value in household, before submitting to DB
| _public_service_status | string | true / false | current status of the reporter's answer to the group service question | being used to define when should the relevant question pop up again| 
| _served_public_last_fortnight | string | true / false | did the reporter served a group of 10 during the last two weeks | see the `save_public_service_data` helper method to understand the relevant logic |
