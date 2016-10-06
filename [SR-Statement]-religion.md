<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>rank</sub>
# rank

<sup>*Disambiguation: Also available as a [trigger][trigger].*</sup>

Used in multiple contexts.

___
## Government Type Definition

Basic [statement] used to define that the [government type] uses the theocracy [government form], wherein the clergy rule the nation and the next heir is elected.

#### Government Form
The following statements cannot be used with this statement:
* [dictatorship]
* [monarchy]
* [republic]
* [nomad]

The use of this statement unlocks the use of the following statements:
* [has_devotion]
* [monastic]
* [papacy]

#### Valid Scopes
`GOVERN:definition`

#### Valid Values
`yes` or omit statement

#### Used By
* [Government Type]

___
## Country History Definition

Object [statement] used to define the primary religion of the country at a certain point in history.

#### Valid Scopes
`COUNTRY:history`

#### Valid Values
`<string>` Defined Religion ID

#### Used By
* [Government Type]

___


[trigger]: [SR-Trigger]-religion
[dictatorship]: [SR-Statement]-dictatorship
[government form]: $TODO
[government type]: [SR-Overview]-Government-Type
[has_devotion]: [SR-Statement]-has_devotion
[monarchy]: [SR-Statement]-monarchy
[monastic]: [SR-Statement]-monastic
[nomad]: [SR-Statement]-nomad
[papacy]: [SR-Statement]-papacy
[republic]: [SR-Statement]-republic
[statement]: [SR]-Statements

[multi]: # (2)
[1:scope_array]: # ([GODE])
[1:string_value]: # ("yes")
[2:scope_array]: # ([COHI])
[2:value_type]: # ("religion_id")
