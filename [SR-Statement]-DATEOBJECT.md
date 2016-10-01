<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>DATEOBJECT</sub>
# DATEOBJECT

Object [statement][1] used to define a moment in an entities history.

#### Valid Scopes
`COUNTRY:history`
`PROVINCE:history`

#### Components

###### Definition
`YYYY.M.D = {}`

###### Required
At least one [statement][1] valid in `:history` subscope

###### Structure
```
<--{:history}-->
1399.1.1 = {
  monarch = {
    ...statements
  }
}
1798.1.1 = {
  government = constitutional_republic
}
```

#### Used By
* [Countries][A]

[1]: [SR]-Statements
[A]: [G]-Countries

[scope_array]: # ([COHI,PRHI])
[value_type]: # ("object_statement")
