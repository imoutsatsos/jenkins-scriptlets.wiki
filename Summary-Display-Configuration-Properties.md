| KEY                | FUNCTION       | REQUIRED | OPTIONS                                  | VALUE.EXAMPLE                                     | COMMENT                                                                                                                                                                                                                                                                              |
|--------------------|----------------|----------|------------------------------------------|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| report.style       | report.display | yes      | tab                                      | tab                                               | Defines the report style that will be generated. Currently only tab style reports are supported , but in the future we may add others                                                                                                                                                |
| tab.header         | report.display | yes      | comma delimited tab name (TAB_NAME) list | DESCRIPTION,METADATA,MEASUREMENTS,PROPERTIES      | List of the tab names in the order that they will appear in the report                                                                                                                                                                                                               |
|                    |                |          |                                          |                                                   | The name of each of the tab headers (TAB_NAME) is then used to create additional specification for the content of each tab.                                                                                                                                                          |
| summary.properties | data           | yes      | file_path                                | C:/Jenkins/userContent/data.properties            | Reference to a properties style file that can provide values to be displayed as field:value pairs.  The properties file may be generated during the build so the field:data values can be dynamic. The same properties file may supply values for multiple tabs with field content.  |
|                    |                |          | URL                                      | http://localhost:8080/userContent/data.properties | The properties file can be a file accessible via http or on a local path.                                                                                                                                                                                                            |
|                    |                |          | none                                     | none                                              | If the report will not include a tab with field:value pairs then this key should be set to 'none'                                                                                                                                                                                    |
| field.key.TAB_NAME | data.selector  | yes      | key_prefix                               | data                                              | A key selector. The key_prefix selects which keys from the summary.properties file will be reported in the named tab                                                                                                                                                                 |
| field.key.color    | data.display   | no       | Valid HTML color name                    | black                                             | The color used for the field key display                                                                                                                                                                                                                                             |
| field.value.color  | data.display   | no       | Valid HTML color name                    | blue                                              | The color used for the field value display                                                                                                                                                                                                                                           |

## Example of a report configuration file

```
# Build Report Configuration
# 11/May/2016 16:30

summary.properties=JData_MD.properties
report.style=tab

tab.header=DESCRIPTION,METADATA,MEASUREMENTS,CALCULATED,PROPERTIES,WELL_TREATMENT

content.DESCRIPTION=field
field.key.DESCRIPTION=data
field.key.color=black
field.value.color=blue

content.METADATA=table
table.data.METADATA=meta.csv

content.MEASUREMENTS=table
table.data.MEASUREMENTS=measure.csv

content.CALCULATED=table
table.data.CALCULATED=calculated.csv

content.PROPERTIES=table
table.data.PROPERTIES=JData_MD.properties
separator.PROPERTIES==

content.WELL_TREATMENT=table
table.data.WELL_TREATMENT=aeos.txt
separator.WELL_TREATMENT=\t
table.length.WELL_TREATMENT=20
```
