<sub>[Script Reference](Script Reference)>[Statements]([SR]-Statements)>monarch</sub>
# monarch

Object [statement][1] used to define a country's monarch at a certain moment in history.

#### Valid Scopes
`COUNTRY:history`

#### Components

###### Optional
* [adm][2]
* [age][3]
* [birth_date][4]
* [claim][5]
* [death_date][6]
* [dip][7]
* [dynasty][8]
* [female][9]
* [mil][10]
* [name][11]


###### Structure
```
<--{:history}-->
1399.1.1 = {
  monarch = {
    <--{RULER:definition}-->
		name = "Stadtrat"
		adm = 3
		dip = 3
		mil = 3
  }
}
```

#### Used By
* [Countries][A]

[1]: [SR]-Statements
[2]: [SR-Statements]-adm
[3]: [SR-Statements]-age
[4]: [SR-Statements]-birth_date
[5]: [SR-Statements]-claim
[6]: [SR-Statements]-death_date
[7]: [SR-Statements]-dip
[8]: [SR-Statements]-dynasty
[9]: [SR-Statements]-female
[10]: [SR-Statements]-mil
[11]: [SR-Statements]-name
[A]: [G]-Countries

[scope_array]: # ([COHI])
[value_type]: # ("object_statement")
