<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>revolt</sub>
# revolt

Object [statement][1] used to define a revolt in a province at a certain point in history.

#### Valid Scopes
`PROVINCE:history`

#### Components

###### Required
* [type][2] value should be a Defined Rebel Type ID

###### Optional
* [friend][3]
* [leader][4]
* [size][5] value should be a positive integer

###### Structure
```
<--{PROVINCE:history}-->
1652.2.14 = {
  revolt = {
    type = "revolutionary_rebels"
    friend = AUS
    leader = "Dominic de Darien"
    size = 1
  }
}
```

#### Used By
* [Countries][A]

[1]: [SR]-Statements
[2]: [SR-Statement]-type
[3]: [SR-Statement]-friend
[4]: [SR-Statement]-leader
[5]: [SR-Statement]-size
[A]: [G]-Countries

[scope_array]: # ([PRHI])
[value_type]: # ("object_statement")
