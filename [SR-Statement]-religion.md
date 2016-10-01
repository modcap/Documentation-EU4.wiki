<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>rank</sub>
# rank

<sup>*Disambiguation: Also available as a [trigger][trigger].*</sup>

Used in multiple contexts.

## Government Definition

Basic [statement][1] used to define a [government type][A] uses the theocracy [government form][2], wherein $TODO(finish description).

#### Government Form
The following statements cannot be used with this statement:
* [monarchy][3]
* [dictatorship][4]
* [republic][5]
* [papacy][6]
* [monastic][7]
* [tribal][8]
* [nomad][9]

#### Valid Scopes
`GOVERNMENT:definition`

#### Valid Values
`yes` or remove statement

#### Used By
* [Governments][A]

## Country History

Object [statement][1] used to define the primary religion of the country at a certain point in history.

#### Valid Scopes
`COUNTRY:history`

#### Valid Values
`<string>` Defined Religion ID

#### Used By
* [Governments][A]

[trigger]: [SR-Trigger]-religion
[1]: [SR]-Statements
[2]: [M]-Government-Forms
[3]: [SR-Statement]-monarchy
[4]: [SR-Statement]-dictatorship
[5]: [SR-Statement]-republic
[6]: [SR-Statement]-papacy
[7]: [SR-Statement]-monastic
[8]: [SR-Statement]-tribal
[9]: [SR-Statement]-nomad
[A]: [G]-Governments

[multi]: # (2)
[1:scope_array]: # ([COOR])
[1:string_value]: # ("yes")
[2:scope_array]: # ([COHI])
[2:value_type]: # ("religion_id")
