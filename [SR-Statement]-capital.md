<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>capital</sub>
# capital

<sup>*Disambiguation: Also available as a [trigger][trigger].*</sup>

Used in multiple contexts.

## Country History

Basic [statement][1] used to define the capital province of a country at a certain point in history. To force the country to never move it's capital from this province, use [fixed_capital][2] instead.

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

[trigger]: [SR-Trigger]-capital
[1]: [SR]-Statements
[2]: [SR-Statement]-fixed_capital
[A]: [G]-Countries

[multi]: # (2)
[1:scope_array]: # ([COHI])
[1:value_type]: # ("province_id")
[2:scope_array]: # ([PRHI])
[2:value_type]: # ("string")
