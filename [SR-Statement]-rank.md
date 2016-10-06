<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>rank</sub>
# rank

Used in multiple contexts.

## Government Type Definition

Object [statement][1] used to define the available ranks and associated modifiers applied for the [government type][A]. Governments types have three ranks:
1. Duchy
2. Kingdom
3. Empire

#### Valid Scopes
`GOVERN:definition`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses an integer as a [Scope Function][2] which sets the subscope to `{GOVERN:modifier}` which is in the `{COUNTRY}` superscope.

###### Structure
```
<--{GOVERN:definition}-->
rank = {
  1 = {
    <--{PREV:modifier}-->
    ...modifiers
  }
  2 = {
    <--{PREV:modifier}-->
    ...modifiers
  }
  3 = {
    <--{PREV:modifier}-->
    ...modifiers
  }
}
```

#### Used By
* [Government Types][A]

## Government Names Definition

Object [statement][1] used to define the name of the [government type][A] for each [government rank][3].

#### Valid Scopes
`GNAMES:definition`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses an integer as the statement and a unique ID as the value.

###### Structure
```
<--{GNAMES:definition}-->
rank = {
  1 = unique_duchy_name
  2 = unique_kingdom_name
  3 = unique_empire_name
}
```

#### Used By
* [Government Names][B]

[1]: [SR]-Statements
[2]: [SR-Functions]-Scope-Functions
[3]: [M]-Government-Rank
[A]: [SR-Overview]-Government-Type
[B]: [SR-Overview]-Government-Name

[multi]: # (2)
[1:scope_array]: # ([GODE])
[1:value_type]: # ("object_statement")
[2:scope_array]: # ([GNDE])
[2:value_type]: # ("object_statement")
