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