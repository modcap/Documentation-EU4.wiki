[$TODO01]: # ("issues/1 [localisation]")
<sub>[Script Reference](Script Reference)>[Overviews]([SR]-Overviews)>Government Type</sub>
# Government Type Overview

A government type defines how a ruler comes to power and the framework under which they rule their country.
___
## Files

### Base Game Files
The government types defined in Europa Universalis 4 can be found in:
```
$EU4ROOT/common/governments/00_governments.txt
```
<sup>*Note: $EU4ROOT is the installation directory for the game.*</sup>

### Mod Files
The proper directory for mod files that define government types is:
```
$MODROOT/common/governments/
```
<sup>*Note: $MODROOT is the root directory for your mod.*</sup>

### Modding Existing Government Types
If you intend to make any changes to the government types included in the base game, you must copy the `00_governments.txt` file to the above directory for mod files, and edit that copy. ***Do not*** change the name of the file.

### Creating New Government Types
To make one or more new government types for your mod, make one or more new text files to the above directory for mod files. A good practice is to make one file per new government type, and name the file with the [government_id] described in the next section. Doing so will help prevent confusion as your mod grows in size and complexity.

___
## Structure

### Declaration
To define a new government type, a unique [government_id] must be chosen. Each new [government_id] should reflect the government type clearly. A good convention for [government_id]s is to use the *MODPREFIX* for your mod and then describe the government type concisely.

If you are making a fictional nomad republic for the Mongol Hordes and your mod is called **Super Awesome Mod** you would probably use a *MODPREFIX* like `sam`, which would make the [government_id] for this new government type `sam_nomad_khangate_republic`.

In a new text file named:
```
$MODROOT/common/governments/sam_nomad_khangate_republic.txt
```
Declare the new government type using the [government_id]:
```html
sam_nomad_khangate_republic = {}

```
Within the brackets you will use statements and scope functions to specify the details of this government type.

### Scope
A government is directly related to a country, and as such it is defined entirely within a `{{COUNTRY}}` superscope. Since a government type has unique components, the technical scope of a government type definition is `{GOVERN:definition}`; where the `GOVERN` inherits the `COUNTRY` superscope and the `:definition` is the subscope. See [Scopes Overview][scopes] for more information.

```html
sam_nomad_khangate_republic = {
  <!--{GOVERN:definition}-->
  ...components
}

```

### Components
There are several required and optional components in a government type definition, some are only valid when others are used, while others are always valid.

#### Grouped Components

##### AI Specific Components
###### Required

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [unique_government] | `yes` `no` | - | If unique, countries cannot convert to this government type |
| [valid_for_new_country] | `yes` `no` | - | If valid, newly formed countries can use this government type |

###### Optional
Only use if `unique_government = no` and/or `valid_for_new_country = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [ai_importance] | `<integer>` | Range ( 1, 5 ) | How the AI will prioritize converting to this government type |
| [ai_will_do] | `{ }` | [see link][ai_will_do] | Weights the chances of the AI converting to this government type |

##### Government Form
###### Required
Exactly one of these must be used:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [dictatorship] | `yes` | omit if `no` | Uses the dictatorship government form |
| [monarchy] | `yes` | omit if `no` | Uses the monarchy government form |
| [religion] | `yes` | omit if `no` | Uses the theocracy government form |
| [republic] | `yes` | omit if `no` | Uses the republic government form |

Use all with `republic = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [duration] | `<integer>` | positive | Length of election cycle |
| [republican_name] | `yes` `no` | - | Use the default republic ruler titles |

###### Optional
Only use with `dictatorship = yes`, `monarchy = yes` or `republic = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [nomad] | `yes` | omit if `no` | Government is a Steppe Horde |

Only use with `monarchy = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [is_elected] | `yes` | omit if `no` | Elections determine new monarch on ruler death |

Only one, use with `religion = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [monastic] | `yes` | omit if `no` | Government is a Monastic Order |
| [papacy] | `yes` | omit if `no` | Government is a Papal Theocracy |

Only use with `religion = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [has_devotion] | `yes` | omit if `no` | Uses the Devotion Mechanic |

Only use with `republic = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [boost_income] | `yes` | - | Merchant Republic income boost |
| [dutch_mechanics] | `yes` | omit if `no` | Uses the Orangist/Statist Faction Mechanic |

##### Nation Designer
###### Required

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [valid_for_nation_designer] | `yes` `no` | - | Can be used when creating Custom Nations |

Only use if `valid_for_nation_designer = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [nation_designer_cost] | `<integer>` | Range ( 0, 50 ) | Nation Designer Points needed to select this government type |

###### Optional
Only use if `valid_for_nation_designer = yes`:

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [nation_designer_trigger] | `{ }` | [see link][nation_designer_trigger] | {{COUNTRY}} triggers to unlock government type in Nation Designer |

#### Individual Components

###### Required

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [allow_convert] | `yes` `no` | - | Can convert from this government type using standard game mechanics |
| [color] | `{ }` | [see link][color] | RGB Value for this government type on Government Map Mode |
| [max_states] | `<integer>` | positive | Number of bonus States for this government type |
| [rank] | `{ }` | [see link][rank] | Government Rank definition for this government type |
| [royal_marriage] | `yes` `no` | - | Government type can enter into dynastic marriages |

###### Optional

| Component | Usage | Value | Note |
|:--------- |:-----:|:-----:|:---- |
| [allow_migration] | `yes` | omit if `no` | While a single province country, can move to neighboring empty province |
| [allow_vassal_alliance] | `yes` | omit if `no` | Vassalized Subjects can form alliances with other countries |
| [allow_vassal_war] | `yes` | omit if `no` | Vassalized Subjects can declare war on other countries |
| [allow_westernize] | `no` | omit if `yes` | Countries with this government type can westernize through standard in-game mechanics |
| [can_form_trade_league] | `yes` | omit if `no` | Countries with this government type can form Trade Leagues |
| [can_use_trade_post] | `yes` | omit if `no` | Countries with this government type can establish Trade Posts |
| [faction] | `<string>` | Defined [faction_id] | Countries with this government type must appease this faction |
| [fixed_rank] | `<integer>` | Range ( 1, 3 ) | Countries with this government type can are unable to change government rank with standard in-game mechanics |
| [free_city] | `yes` | omit if `no` | Single province HRE Member Countries with this government type use the Free City Mechanics |
| [has_parliament] | `yes` | omit if `no` | Countries with this government type will have Parliamentary Debates |
| [min_autonomy] | `0` | Range ( 1, 100 )|  Countries with this government type will have a minimum autonomy in all non-capital provinces |
| [native_mechanic] | `yes` | omit if `no` | Countries with this government type can must use the Native Mechanics |
| [rulers_can_be_generals] | `no` | omit if `yes` | Countries with this government type cannot have their rulers lead armies into battle |
| [tribal] | `yes` | omit if `no` | Tribal government types are grouped in the Tribal section in the Nation Designer |

### Example
```
File: $MODROOT/common/governments/sam_nomad_khangate_republic.txt
```
```html
sam_nomad_khangate_republic = {
  <!--{GOVERN:definition}-->

  # AI
  unique_government = yes
  valid_for_new_country = yes
  ai_importance = 4
  ai_will_do = {
    <!--{PREV:chance}-->
    factor = 1
    modifier = {
      <!--{PREV:trigger}-->
      factor = 0
      NOT = { government = steppe_horde }
    }
    modifier = {
      <!--{PREV:trigger}-->
      factor = 2
      is_year = 1470
    }
  }

  # Government Form
  republic = yes
  boost_income = no
  duration = 5
  republican_name = no

  # Nation Designer
  valid_for_nation_designer = yes
  nation_designer_cost = 20
  nation_designer_trigger = {
    <!--{PREV:trigger}-->
    primary_culture = mongol
    NOT = { num_of_cities = 10 }
  }

  # General Options
  allow_convert = no
  color = { 220 200 100 }
  max_states = 3
  royal_marriage = no
  min_autonomy = 10

  # Government Rank
  rank = {
    1 = {
      <!--{PREV:modifier}-->
      tolerance_own = 1
      land_forcelimits_modifier = 0.10
      national_tax_modifier = 0.10
    }
    2 = {
      <!--{PREV:modifier}-->
      tolerance_own = 1
      tolerance_heretic = 1
      land_forcelimits_modifier = 0.15
      national_tax_modifier = 0.15
    }
    3 = {
      <!--{PREV:modifier}-->
      tolerance_own = 1
      tolerance_heretic = 1
      tolerance_heathen = 1
      land_forcelimits_modifier = 0.20
      national_tax_modifier = 0.20
    }
  }
}
```
___
## Government Type Localisation
The text presented in the game's User Interface (UI) can be presented in an unlimited number of languages using the YAML markup language. The base game is translated in four languages:

1. English
2. French
3. Spanish
4. German

`Note:` The game engine requires YAML files to be saved with a specific encoding: `UTF-8 with BOM`

`Note:` The game engine requires YAML files to use single-space indentation.

### Localisation Mod Files
All localisation for your mod must be placed in the following directory:
```
$MODROOT/localisation/
```
<sup>*Note: $MODROOT is the root directory for your mod.*</sup>

A good convention for organizing your localisation files is to make one file per category of modification, per language, using the *MODPREFIX*. For example:

![img_localisation-grouping]

### Government Type Localisation
Each new government type should have at least one language of localisation defined (usually English). There are two required strings for a new government type:

| Purpose | Key | Example Key |
| ------- | --- | ----------- |
| name | government_id | sam_nomad_khangate_republic |
| description | government_id_desc | sam_nomad_khangate_republic_desc |

### English Example
```
File: $MODROOT/localisation/sam_governments_l_english.yml
```
```yml
l_english:
 sam_nomad_khangate_republic: "Khangate Republic"
 sam_nomad_khangate_republic_desc: "In order to prevent a succession war upon the death of the last Borjigin the noble clans of the horde chose to found a republic."
```
### Translation
If your mod becomes popular, you will probably want to ensure that it is translated into other languages, with the assistance of the EU4 Modding Community.

[img_localisation-grouping]: https://github.com/modcap/Documentation-EU4/blob/master/wiki/images/localisation_grouping.png?raw=true

[faction_id]: [SR-Types]-faction_id
[government_id]: [SR-Types]-government_id
[scopes]: [SR-Overview]-Scopes

[unique_government]: [SR-Statement]-unique_government
[valid_for_new_country]: [SR-Statement]-valid_for_new_country
[ai_importance]: [SR-Statement]-ai_importance
[ai_will_do]: [SR-ScopeFunction]-ai_will_do

[dictatorship]: [SR-Statement]-dictatorship
[monarchy]: [SR-Statement]-monarchy
[religion]: [SR-Statement]-religion
[republic]: [SR-Statement]-republic

[boost_income]: [SR-Statement]-boost_income
[duration]: [SR-Statement]-duration
[republican_name]: [SR-Statement]-republican_name

[nomad]: [SR-Statement]-nomad
[tribal]: [SR-Statement]-tribal

[is_elected]: [SR-Statement]-is_elected

[monastic]: [SR-Statement]-monastic
[papacy]: [SR-Statement]-papacy

[has_devotion]: [SR-Statement]-has_devotion

[dutch_mechanics]: [SR-Statement]-dutch_mechanics

[valid_for_nation_designer]: [SR-Statement]-valid_for_nation_designer
[nation_designer_cost]: [SR-Statement]-nation_designer_cost
[nation_designer_trigger]: [SR-ScopeFunction]-nation_designer_trigger

[allow_convert]: [SR-Statement]-allow_convert
[color]: [SR-Statement]-color
[max_states]: [SR-Statement]-max_states
[rank]: [SR-Statement]-rank#government-type-definition
[royal_marriage]: [SR-Statement]-royal_marriage

[allow_migration]: [SR-Statement]-allow_migration
[allow_vassal_alliance]: [SR-Statement]-allow_vassal_alliance
[allow_vassal_war]: [SR-Statement]-allow_vassal_war
[allow_westernize]: [SR-Statement]-westernize
[can_form_trade_league]: [SR-Statement]-can_form_trade_league
[can_use_trade_post]: [SR-Statement]-can_use_trade_post
[faction]: [SR-Statement]-faction
[fixed_rank]: [SR-Statement]-fixed_rank
[free_city]: [SR-Statement]-free_city
[has_parliament]: [SR-Statement]-has_parliament
[min_autonomy]: [SR-Statement]-min_autonomy
[native_mechanic]: [SR-Statement]-native_mechanic
[rulers_can_be_generals]: [SR-Statement]-rulers_can_be_generals
