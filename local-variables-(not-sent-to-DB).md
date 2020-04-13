### Version: 2.5.6

| Record | type| Values | comments|
|---|----|----| ----| 
|_existing_user| string | `returning` / `new` | to signify the current reporter type
|_report_options| object | {"show":[alias], "value": {[user details]} | to enable returnning reporters flow
| _met_above_18 | integer | 0 - 99 | how many people (adults) the reporter meet in the last day, to be added to _household_adults --> `met_above_18 |
| _met_under_18 | integer | 0 - 99 | how many people (minors) the reporter meet in the last day, to be added to _household_minors --> `met_under_18
|_cityTownSuggestions | list of strings | | support city/town autocomplete mechanism|
|_is_adult | string | "true" / "false" | local variable enable different flow for adult/minors reporters |
| _household_data_available | string | "true" / "false" | verify preexisting data of the reporter's household on the device |
| _household_adults | integer | 0-99 / 1-99 | number of adults in the household | minimum value depends on the reporter's age | 
| _household_minors | integer | 0-99 / 1-99 | number of adults in the household | minimum value depends on the reporter's age
| _public_service_status | string | "true" / "false" | current status of the reporter's answer to the group service question | being used to define when should the relevant question pop up again| 
