## Para lluvia de ideas
Usamos primero a Chat GPT como una fuente de ideas, pidiendole lo mismo que planteabamos durante la ideación del problema para así guiarnos. Le hicimos las siguientes prompts:
>Puedes crear tres entidades con tres atributos de pokemon para utilizar en base de datos con la cuarta y quinta generación.

> Añade la entidad pokedex, quita entidad entrenador y cambiarla por tipo de pokémon.

> Ahora escribe las mismas entidades sin límites de atributos

> Ahora dame las relaciones que tiene cada entidad

> Ahora dame una relación que sea 1:1

Todo esto fue al inicio del modelado del problema, donde buscabamos acercamientos a que entidades podriamos tener acerca del mundo pokemon y como las relaciones nos podrían llevar a modelar un problema adecuado.

## Para generar inserts

### ObjectPk
Para la entidad **ObjectPk** se le pidió lo siguiente:
> I have a entity called 'ObjectPk' that represents only the objects that the pokemon can get equipped not used, generate 50 inserts in sql language, for that table where its attribute are name and description, the name its the name of the object of max 15 characters and the desctiption is the description of the object effect on the pokemon, do it without use apostrophe, if a word have apostrophe skip it

Como el limite de caracteres le impidio terminar los 50 inserts le dijimos:
> Finish the remainig inserts for complete 50, remember avoid use apostrophe into the name and description

Termino los 50 inserts que se pidieron e hizo más hasta que nuevamente no pudo continuar por caracteres, en total obtuvimos 53 inserts para esta tabla.

### Type
Para type como únicamente existen 18 tipos de los que puede ser un pokemon se le pidió que los hiciera con:
> I have an entity called 'Type', generate 18 inserts in sql language, for the table type where its attribute is name and this are the types from pokemon
Esto generó adecuadamente los 18 tipos.

### Trainer
Se le escribió:
> I have a entity called 'Trainer', generate 50 inserts in sql language, for that table where its attribute is name and this are the names of the trainer
Aquí a pesar de que se le pidieron 50 omitio 2 por lo que le dijimos:
> Generate 2 more trainer inserts
Así termino de generar las 50 entradas necesitadas para entrenadores.

### Region
> I have a table named 'Region' generate 8 inserts for the table region, where its attribute is name, and this is taken from the regions in pokemon
Solo se le pidieron 8 porque son las regiones existentes en juegos de pokemon hasta el año 2021 que es hasta donde llega la información que dispone ChatGPT.

### Weaknesses and Strenghts
Primeramente, se le recuerda a ChatGPT cuales son los atributos de la tabla _Type_, con base en esto se le pidió que hiciera los inserts de la tabla *Weaknesses and Strengths* con el tipo del pokemon del que parte, todos los otros tipos de pokemones, con cual hace crítico y cual le hace crítico.
>Sure, here are the 324 inserts for the "Weaknesses_and_strengths" table with "type_main" and "type_related" varied among the 18 types:
>
>Here are the inserts for the remaining relations based on the given type order:
>
>Sure! Here are the inserts for the Weaknesses_and_Strengths table with type 2 as the main type:

Estos datos se repitieron para completar los *inserts* con los 18 tipos de pokemon.


### Move
Se le repitio el orden en que se recibieron los tipos para que supiera que los ID eran consecutivos y cuales era cada tipo y se pidio:
>I have a table Move that represents the move of the pokemons, the attributes of Move are:
>
>-name, the name of the move
>
>-power, an integer between 0 and 200, get it from the real pokemon moves
>
>-accuracy, an integer between 0 and 100, get it from the real pokemon moves
>
>-type, a foreign key, here you put the ID of the type of the move
>
>Generate 50 Inserts in SQL language for Move table

### Pokedex

>Also I have a table called 'Pokedex' its attributes are:
>
>-ID, is the pokedex number of the pokemon, get it from real pokedex data
>
>-name, the name of the pokemon, get it from real pokedex data
>
>-region, the ID of the region where the pokemon live, get it from real pokedex data
>
>Code inserts for Pokedex aleatory, not necesary consecutive pokemons  

Dos veces se le dijo que continuara para tener una variedad de pokemon amplia, al final se obtuvieron 80 Inserts


### Have type
Para estos inserts se le mostró como estaban acomodados los tipos en la tabla con sus ID y se le puso:
>I have a table called 'HaveType' each HaveType have the next attributes:
>-pokemon_pokedex_no, that is the ID of the pokemon in the Pokedex table, foreign key 
>-type, the ID of the type related with the pokemon, foreign key
>A HaveType row can be readed as, the pokemon of ID 'X' is type ID 'Y'
>You will use the types ID that I give you before and you are going to generate Inserts in SQL for the pokemons that I give you like Inserts

Luego se le pasaron los inserts usados en Pokedex y obtuvimos los inserts para cada entrada de la Pokedex

### Pokemon
Se le recordo la lista entre los que estan los valores de ID de la tabla Pokedex
> Remember this list of numbers as PokedexID:3, 45, 53, 69, 84, 97, 111, 120, 133, 148, 161, 178, 183, 194, 208, 221, 234, 249, 262, 277, 292, 304, 318, 332, 345, 359, 376, 389, 397, 411, 425, 440, 460, 390, 421, 441, 443, 444, 445, 403, 404, 405, 406, 407, 424, 408, 409, 417, 416, 413, 414,387, 388, 391, 392, 393, 394, 395, 396, 398, 399, 494, 518, 551, 641, 650, 678, 701, 719, 722, 748, 765, 789, 803, 821, 839, 863

Luego se le pidio:
>I have a table called 'Pokemon' this table have the next attributes:
>-nickname, a short nickname for the pokemon not a pokemon name
>-trainer, an integer between 1 and 50
>-pokedex_entry, an integer into the list PokedexID that I give you before
>Generate 50 Inserts in SQL for Pokemon table

### Battle set
Se le mostró a ChatGPT como debían ser los *inserts* de la tabla _BattleSet_ para que luego los realizara, estos fueron los atributos y como se define cada atributo.
>Aquí te proporciono los inserts de SQL para la tabla BattleSet con los datos que solicitaste:
>
>Por supuesto, aquí te dejo otra combinación de inserts con datos distintos para la tabla BattleSet:

Este proceso se repitió hasta que ChatGPT nos diera los 50 inserts que se necesitan para la tabla _BattleSet_.

https://docs.google.com/document/d/15-h6bzwicpl3fa1WZCeq9N0sDEsCrJGUE10fA0NUuEk/edit?usp=sharing