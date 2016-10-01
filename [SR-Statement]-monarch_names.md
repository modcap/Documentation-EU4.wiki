<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>monarch_names</sub>
# monarch_names

Object [statement][1] used to define the given names of the country's rulers.

#### Valid Scopes
`COUNTRY:origin`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses a given name as the statement and a weighting as the value. Both the given name and weighting have unique characteristics.

###### Given Name
If you want any monarch names to include trailing titles, like "the Third" add "#3" to the end of each name.

###### Weight Value
If a ruler name is masculine, use a positive value; where a higher value increases the likelihood of that name being picked. If a ruler name is feminine, use a negative value; where a lower value increases the likelihood of that name being picked.

###### Structure
```
monarch_names = {
  "Calvin" = 1
  "Diego #2" = 5
  "Edwin #1" = 3
  "Franklin" = 1
  "Elle #4" = -5
  "Daphne" = -1
  "Celia #2" -3
}
```

#### Used By
* [Countries][A]

[1]: [SR]-Statements
[A]: [G]-Countries

[scope_array]: # ([COOR])
[value_type]: # ("string_array")
