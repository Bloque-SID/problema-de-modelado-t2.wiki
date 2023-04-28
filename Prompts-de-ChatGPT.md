## Para lluvia de ideas
**Se le pidió a chatGPT:** puedes crear tres entidades con tres atributos de pokemon para utilizar en base de datos con la cuarta y quinta generación.

**A lo cual nos respondió**
_¡Por supuesto! Aquí te presento tres entidades que podrías utilizar en una base de datos con tres atributos de Pokémon de la cuarta y quinta generación:_
1. _Entidad: Pokémon Atributos:_
> * _ID del Pokémon (numérico)_
> *  _Nombre del Pokémon (cadena de caracteres)_
> *  _Tipo del Pokémon (cadena de caracteres)_
2. _Entidad: Ataque Atributos:_
> * _ID del ataque (numérico)_
> * _Nombre del ataque (cadena de caracteres)_
> * _Tipo del ataque (cadena de caracteres)_
3. _Entidad: Entrenador Atributos:_
> * _ID del entrenador (numérico)_
> * _Nombre del entrenador (cadena de caracteres)_
> * _Número de medallas obtenidas (numérico)_

**Luego se le pidió a ChatGPT:**
Añade la entidad pokedes, quita entidad entrenador y cambiarla por tipo de pokémon.

**A lo cual nos respondió**
_¡Por supuesto! Aquí te presento las cuatro entidades con tres atributos de Pokémon de la cuarta y quinta generación, incluyendo la entidad Pokedes:_
1. _Entidad: Pokémon Atributos:_
> * _ID del Pokémon (numérico)_
> * _Nombre del Pokémon (cadena de caracteres)_
> * _Tipo del Pokémon (cadena de caracteres)_
2. _Entidad: Ataque Atributos:_
> * _ID del ataque (numérico)_
> * _Nombre del ataque (cadena de caracteres)_
> * _Tipo del ataque (cadena de caracteres)_
3. _Entidad: Tipo de Pokémon Atributos:_
> * _ID del tipo de Pokémon (numérico)_
> * _Nombre del tipo de Pokémon (cadena de caracteres)_
> * _Descripción del tipo de Pokémon (cadena de caracteres)_
4. _Entidad: Pokedes Atributos:_
> * _ID de Pokedes (numérico)_
> * _Nombre de Pokedes (cadena de caracteres)_
> * _Cantidad de Pokedes (numérico)_

**Luego se le pidió a ChatGPT:**
Ahora escribe las mismas entidades sin límites de atributos

**A lo cual respondió**
_¡Por supuesto! Aquí te presento las mismas cuatro entidades, pero sin límite de atributos:_
1. _Entidad: Pokémon Atributos:_
> * _ID del Pokémon (numérico)_
> * _Nombre del Pokémon (cadena de caracteres)_
> * _Tipo del Pokémon (cadena de caracteres)_
> * _Habilidades (lista de cadenas de caracteres)_
> * _Estadísticas (lista de numéricos)_
> * _Evoluciones (lista de cadenas de caracteres)_
2. _Entidad: Ataque Atributos:_
> * _ID del ataque (numérico)_
> * _Nombre del ataque (cadena de caracteres)_
> * _Tipo del ataque (cadena de caracteres)_
> * _Categoría (cadena de caracteres)_
> * _Potencia (numérico)_
> * _Precisión (numérico)_
> * _Descripción (cadena de caracteres)_
3. _Entidad: Tipo de Pokémon Atributos:_
> * _ID del tipo de Pokémon (numérico)_
> * _Nombre del tipo de Pokémon (cadena de caracteres)_
> * _Descripción del tipo de Pokémon (cadena de caracteres)_
> * _Fortalezas (lista de cadenas de caracteres)_
> * _Debilidades (lista de cadenas de caracteres)_
4. _Entidad: Pokedes Atributos:_
> * _ID de Pokedes (numérico)_
> * _Nombre de Pokedes (cadena de caracteres)_
> * _Cantidad de Pokedes (numérico)_
> * _Características (lista de cadenas de caracteres)_
> * _Ubicación (cadena de caracteres)_
> * _Descripción (cadena de caracteres)_

**Luego se le pidió a ChatGPT:**
Ahora dame las relaciones que tiene cada entidad

**A lo cual respondió**
_¡Claro! A continuación, te presento las relaciones que tiene cada entidad en la base de datos:_
1. _Entidad: Pokémon_
> * _Relación con Ataque: Un Pokémon puede conocer muchos Ataques y un Ataque puede ser aprendido por muchos Pokémon. Por lo tanto, la relación entre Pokémon y Ataque es de muchos a muchos (N:M)._
> * _Relación con Tipo de Pokémon: Un Pokémon puede tener un solo Tipo de Pokémon, pero un Tipo de Pokémon puede estar asociado con muchos Pokémon. Por lo tanto, la relación entre Pokémon y Tipo de Pokémon es de uno a muchos (1:N)._
> * _Relación con Pokedes: Un Pokémon puede ser parte de varios Pokedes, y un Pokedes puede contener varios Pokémon. Por lo tanto, la relación entre Pokémon y Pokedes es de muchos a muchos (N:M)._
2. _Entidad: Ataque_
> * _Relación con Pokémon: Un Ataque puede ser aprendido por muchos Pokémon, y un Pokémon puede conocer muchos Ataques. Por lo tanto, la relación entre Ataque y Pokémon es de muchos a muchos (N:M)._
> * _Relación con Tipo de Pokémon: Un Ataque puede tener un solo Tipo de Pokémon, pero un Tipo de Pokémon puede estar asociado con muchos Ataques. Por lo tanto, la relación entre Ataque y Tipo de Pokémon es de uno a muchos (1:N)._
3. _Entidad: Tipo de Pokémon_
> * _Relación con Pokémon: Un Tipo de Pokémon puede estar asociado con muchos Pokémon, pero un Pokémon solo puede tener un solo Tipo de Pokémon. Por lo tanto, la relación entre Tipo de Pokémon y Pokémon es de uno a muchos (1:N)._
> * _Relación con Ataque: Un Tipo de Pokémon puede estar asociado con muchos Ataques, y un Ataque puede tener un solo Tipo de Pokémon. Por lo tanto, la relación entre Tipo de Pokémon y Ataque es de uno a muchos (1:N)._
4. _Entidad: Pokedes_
> * _Relación con Pokémon: Un Pokedes puede contener varios Pokémon, y un Pokémon puede ser parte de varios Pokedes. Por lo tanto, la relación entre Pokedes y Pokémon es de muchos a muchos (N:M)._

**Luego se le pidió a ChatGPT:**
Ahora dame una relación que sea 1:1

**A lo cual nos respondió**
_Por supuesto, aquí te presento una posible relación 1:1 en la base de datos:_
5. _Entidad: Entrenador Atributos:_
> * _ID del entrenador (numérico)_
> * _Nombre del entrenador (cadena de caracteres)_
> * _Género (cadena de caracteres)_
> * _Edad (numérico)_
> * _Ubicación (cadena de caracteres)_
> * _Medallas (numérico)_

> _Relación con Pokémon: Un Entrenador puede tener muchos Pokémon, y un Pokémon puede pertenecer a un solo Entrenador. Por lo tanto, la relación entre Entrenador y Pokémon es de uno a muchos (1:N).
En este caso, la relación entre Entrenador y Pokémon es de uno a muchos (1:N), lo cual significa que un Entrenador puede tener muchos Pokémon, pero cada Pokémon solo pertenece a un solo Entrenador. Esta relación es 1:1 en el sentido de que cada Pokémon solo pertenece a un solo Entrenador, pero un Entrenador puede tener muchos Pokémon._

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

### Trainer
Se le escribió:
> I have a entity called 'Trainer', generate 50 inserts in sql language, for that table where its attribute is name and this are the names of the trainer
