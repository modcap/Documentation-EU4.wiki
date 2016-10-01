<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>rank</sub>
# rank

Used in multiple contexts.

## Government Definition

Object [statement][1] used to define the available ranks and associated modifiers applied for the [government type][A]. Governments types have three ranks:
1. Duchy
2. Kingdom
3. Empire

#### Valid Scopes
`COUNTRY:origin`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses an integer as a [Scope Function][2] which sets the subscope to `{:modifier}`.

###### Structure
```
<--{COUNTRY:origin}-->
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
* [Governments][A]

## Government Names Definition

Object [statement][1] used to define the name of the [government type][A] for each government rank.

#### Valid Scopes
`GNAMES:definition`

#### Components

This Object statement is a bit of an oddity, it doesn't use defined statements within it's body, instead it uses an integer as the statement and an unique ID as the value.

###### Structure
```
<--{COUNTRY:origin}-->
rank = {
  1 = unique_duchy_name
  2 = unique_kingdom_name
  3 = unique_empire_name
}
```

#### Used By
* [Governments][A]

[1]: [SR]-Statements
[2]: [SR-Functions]-Scope-Functions
[A]: [G]-Governments

[multi]: # (2)
[1:scope_array]: # ([COOR])
[1:value_type]: # ("object_statement")
[2:scope_array]: # ([GNDE])
[2:value_type]: # ("object_statement")
