### Version: 2.5.6

| Record | type| Values | comments|
|---|----|----| ----| 
| age | number | 0 - 120 | |
| sex | string | "male", "female"| |
| city_town | string | [free_text] | |
| street | string | [free_text] | |
| alias | dynamic string template |  "[gender] {{age}} from {{street}} {{city_town}}" | translateable content |
| dateFirstReport | string | [yyyy-MM-dd'T'HH:mm:ss.SSSZ] | |
| numPreviousReports | integer | how many previous reports were sent for the reporter from the device ||
| engagementSource | string | | depends on the referral link `source` parameter (i.e. URL://?source=email)|
| medical_staff_member | string | "true" / "false" | does the reporter works in a medical staff | | 
|preconditions_received | boolean | true / false | does the record include previous info of the reporter's precondition |
| precondition_chronic_diabetes | boolean | true / false | |
| precondition_chronic_hypertension | boolean | true / false | |
| precondition_chronic_ischemic_heart_disease_or_stroke | boolean | true / false | |
| precondition_chronic_lung_disease | boolean | true / false | |
| precondition_chronic_cancer | boolean | true / false | |
| precondition_chronic_kidney_failure | boolean | true / false | |
| precondition_chronic_immune_system_suppression | boolean | true / false | |
| precondition_smoking | string | "daily_smoker"/"short_past_smoker"/"long_past_smokre" / "never"| reporter's smoking report (current, short term past smoker, long term past smoker - typo to be fixed in future version) |
|exposure_status| string: insulation / diagnosed / insulation_with_family | reporter's exposure status |
|insulation_start_date | string | [yyyy-MM-dd] | reported date of the current insulation | |
| insulation_reason | string | 'back-from-abroad' / 'contact-with-patient' /  'has_symptoms' / 'voluntary'|| reported reason for insutlation status, if relevant | 
| insulation_returned_from_abroad_date | string | [yyyy-MM-dd] | reported arrival date | |
| insulation_patient_number | string | | the patient number of the approved covid patient met with the reporter 
| insulation_exposure_date | string | [yyyy-MM-dd]  | the date of the reporter's meeting with an approved covid patient|
| general_feeling| string | "feel_good" / "feel_bad" | | reporter's general feeling |
|temperature | float | 35 - 43 (0.1 scale) | |
|symptoms_sore_throat | boolean | true / false | | 
|symptoms_breath_shortness | boolean | true / false | | 
|symptoms_diarrhea | boolean | true / false | | 
|symptoms_nausea_and_vomiting | boolean | true / false | | 
|symptoms_chills | boolean | true / false | | 
|symptoms_confusion | boolean | true / false | | 
|symptoms_tiredness_or_fatigue | boolean | true / false | | 
|symptoms_smell_taste_loss | boolean | true / false | | 
|symptoms_clogged_nose | boolean | true / false | | 
|symptoms_dry_cough | boolean | true / false | | 
|symptoms_moist_cough | boolean | true / false | | 
|symptoms_muscles_pain | boolean | true / false | | 
|symptoms_headache | boolean | true / false | | 
| met_above_18 | integer | 0 - 99 | | how many people (adults) the reporter meet in the last day
| met_under_18 | integer | 0 - 99 | | how many people (minors) the reporter meet in the last day
| served_public_last_fortnight | boolean | true / false | did the reporter served a group of 10 during the last two weeks | see the `save_public_service_data` helper method to understand the relevant logic |
|layout | string | "mobile" / "desktop" | the device/layout type for submission |
| locale | string | [language abbreviation] | the UI language used for submission |
| notificationsEnabled| boolean | true / false | whether the user enabled browser reminder notification |
| version | string | | the site/data version on submission (Major.Minor.Patch)|
