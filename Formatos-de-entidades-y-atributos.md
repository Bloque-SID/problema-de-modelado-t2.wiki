# **Documentación de entidades y variables base de datos de pokemon**

## **Entities**


| Name      | Definition                                                                  |   Type    |
|-----------|-----------------------------------------------------------------------------|-----------|
| Type      |a clasification that is asigned to a pokemon and a move based on elements or |Fundamental|

|Name       |Definition                                |Type        |
|-----------|------------------------------------------|------------|
|  Pokedex  | A collection of pokemon breeds that exist|  Dependent |

|Name  |Definition                                                                        |Type     |
|------|----------------------------------------------------------------------------------|---------|
|Region|This are places were pokemon live, each region has its own unique breed of pokemon|Secondary|

| Name | Definition | Type |
|--------|------------|------|
| Pokemon | Pokemons are creatures of all shapes and sizes that live in the wild or with humans | Fundamental |

| Name | Definition | Type |
|------|-----------|------|
| Weaknesses and strengths | These are the weaknesses and strengths that each pokemon has for each type | Secundary |

| Name | Definition | Type |
|------|-----------|------|
| Trainer | The trainer is the one who cares for and captures the pokemon | Fundamental |

| Name| Definition| Type|
|-|-|-|
|Move|The moves that can use the pokemon in combat|Dependent|


| Name| Definition| Type|
|-----------|-----------------------------------------------------------------------------|-----------|
| HaveType|Represents the relation between a Pokemon breed into the Pokedex and the type or types that its have |Associative |


|Name       |Definition                                |Type        |
|-----------|------------------------------------------|------------|
|  BattleSet  | Represent the association between a Pokemon, the four moves that it uses and the object that have |  Associative  |


|Name|Definition|Type|
|------|----------------------------------------------------------------------------------|---------|
|ObjectPk|This are items that the pokemon can carry to improve their combat performance|Fundamental|

## **Atributes**

| Entity | Type ||||
|---|---|---|----|---|
|Name|Definition|Domain|is primary?|is unique?|
| type_ID | Identifier of a type in the database | a value created between 1 and 18, which is the maximum number of types that exist in pokemon| X | X |
| type_name |Type for pokemon and moves| set of types|  |  |


| Entity | Pokedex ||||
|---|---|---|----|---|
|*Name*|*Definition*|*Domain*|*is primary?*|*is unique?*|
| pokedex_ID | Identifier of a pokemon in the pokedex database | a value created between 1 and 18, which are the maximum number of types that exist in pokemon| X | X |
| pokedex_name |Name of the pokemon breed that has been registered| pokemon names|  |  |
| region|region that the pokemon belongs to| region name set|  |  |


| Entity | Region ||||
|---|---|---|----|---|
|Name|Definition|Domain|is primary?|is unique?|
| region_ID | Identifier of a pokedex in the database | a value created between 1 and 9, which is the maximum number of region that exist in pokemon| X | X |
| region_name |Name that identifies the region| set of regions|  |  |

| Entity | Pokemon ||||
|---|---|---|---|---|
| Name | Definition | Domain | Is primary? | Is unique? |
| pokemon_ID | Pokémon identifier in the database | A value between 0 and 1008, which is the maximum number of pokemon that exist | **x** | **x** |
| pokemon_nickname | Name that identifies the Pokémon | set of pokemon | | |
| pokemon_move | movement that the pokemon has | set of move | | |

| Entity | Weaknesses and Strengths||||
|---|---|---|---|---|
| Name | Definition | Domain | Is primary? | Is unique? |
| ws_ID | Identifier of the strengths and weaknesses of the _type_ in the database | set of weaknesses and strengths | **x** | **x** |
| damage_multiplicator_to | Critical damage identifier of the pokemon's type against other types | set of types |  |  |
| damage_multiplicator_from | Critical damage identifier of other types against the pokemon type | set of types |  |  |

| Entity | Trainer||||
|---|---|---|---|---|
| Name | Definition | Domain | Is primary? | Is unique? |
| trainer_ID | Identifier of the trainer in the database | A value created with randomized generated | **x** | **x** |
| trainer_name | Name that identifies the trainer | A _String_ with a maximum value of 50 characters |  | **x** |
| trainer_pokemons | The pokemon that each trainer has | set of pokemon |  |  |

| Entity | Move ||||
|---|---|---|----|---|
|Name|Definition|Domain|is primary?|is unique?|
| ID | Identifier of a move in the database | A consecutive value into the interger numbers | X | X |
| name | The name of the move that the pokemons can use| Set of move|  |  |
| power | A number that represents the power of the move| A number between 0 and 250|  |  |
| accuracy | A number that represerns the chances that the pokemon has to hit | A number between 1 and 100|  |  |

| Entity | Move ||||
|---|---|---|----|---|
|Name|Definition|Domain|is primary?|is unique?|
| ID | Identifier of an object in the database | A consecutive value into the interger numbers | X | X |
| name | The name of the object that the pokemons can get equipped| Set of move|  |  |
| description | A short text that explain the effect of the object in the pokemon| A text with max 100 characters|  |  |