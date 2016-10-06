<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>ruler_female</sub>
# ruler_female

Object [statement][1] used to define the feminine ruler titles for the [government type][A] at each Government Rank.

#### Valid Scopes
`GNAMES:definition`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses an integer as the statement and an unique ID as the value.

###### Structure
```
<--{GNAMES:definition}-->
ruler_female = {
  1 = unique_duchess_title
  2 = unique_queen_title
  3 = unique_empress_title
}
```

#### Used By
* [Government Names][A]

[1]: [SR]-Statements
[A]: [SR-Overview]-Government-Name

[1:scope_array]: # ([GNDE])
[1:value_type]: # ("object_statement")
