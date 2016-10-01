<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>capital</sub>
# capital

Used in multiple contexts.

## Country History

Basic [statement][1] used to define the capital province of a country at a certain point in history.

#### Valid Scopes
`COUNTRY:history`

#### Valid Values
`<integer>` - Defined Land Province ID

#### Used By
* [Countries][A]

## Province History

Basic [statement][1] used to define the name of the capital city within a province at a certain point in history.

#### Valid Scopes
`PROVINCE:history`

#### Valid Values
`<string>` - Name of Capital City within a province

#### Used By
* [Countries][A]

[1]: [SR]-Statements
[A]: [SR]-Countries

[multi]: # (2)
[1:scope_array]: # ([CH])
[1:value_type]: # ("province_id")
[2:scope_array]: # ([PH])
[2:value_type]: # ("string")
