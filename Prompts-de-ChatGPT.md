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

### a 