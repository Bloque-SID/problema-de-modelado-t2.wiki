## Paso 1
Se escriben las entidades principales que son:
* Trainer
<pre><code>CREATE SEQUENCE ID_type_seq START WITH 1;
CREATE TABLE Type(
    ID INTEGER DEFAULT ID_type_seq.NEXTVAL NOT NULL,
    name VARCHAR(15) NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* Region
<pre><code>CREATE SEQUENCE ID_region_seq START WITH 1;
CREATE TABLE Region(
    ID INTEGER DEFAULT ID_region_seq.NEXTVAL NOT NULL,
    name VARCHAR(20) NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* Type
<pre><code>CREATE SEQUENCE ID_type_seq START WITH 1;
CREATE TABLE Type(
    ID INTEGER DEFAULT ID_type_seq.NEXTVAL NOT NULL,
    name VARCHAR(15) NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* ObjectPk


## Paso 2
Pasamos todas las entidades secundarias:
* Weaknesses and Strengths
<pre><code>CREATE SEQUENCE ID_wekandstr_seq START WITH 1;
CREATE TABLE Weaknesses_and_strengths(
    ID INTEGER DEFAULT ID_wekandstr_seq.NEXTVAL NOT NULL,
    type_main INTEGER NOT NULL,
    type_related INTEGER NOT NULL,
    damage_mult_to FLOAT(2) NOT NULL,
    damage_mult_from FLOAT(2) NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* Pokedex
<pre><code>CREATE TABLE Pokedex(
    ID INTEGER NOT NULL,
    name VARCHAR(15) NOT NULL,
    region INTEGER NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* Pokemon
<pre><code>CREATE SEQUENCE ID_pokemon_seq START WITH 1;
CREATE TABLE Pokemon(
    ID INTEGER DEFAULT ID_pokemon_seq.NEXTVAL NOT NULL,
    nickname VARCHAR(15) NOT NULL,
    trainer INTEGER NOT NULL,
    pokedex_entry INTEGER NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
* Move
<pre><code>CREATE SEQUENCE ID_move_seq START WITH 1;
CREATE TABLE Move(
    ID INTEGER DEFAULT ID_move_seq.NEXTVAL NOT NULL,
    name VARCHAR(25) NOT NULL,
    power INTEGER NOT NULL,
    accuracy INTEGER,
    type INTEGER NOT NULL,
    PRIMARY KEY(ID)
);</code></pre>
## Paso 3
No hay relaciones 1...1
## Paso 4
Las relaciones todas las relaciones 1...N fueron agregadas como llaves foraneas:
* Tipos relacionados en una fila de Debilidades y fortalezas
<pre><code>CREATE SEQUENCE ID_wekandstr_seq START WITH 1;
CREATE TABLE Weaknesses_and_strengths(
    ID INTEGER DEFAULT ID_wekandstr_seq.NEXTVAL NOT NULL,
    type_main INTEGER NOT NULL,
    type_related INTEGER NOT NULL,
    damage_mult_to FLOAT(2) NOT NULL,
    damage_mult_from FLOAT(2) NOT NULL,
    PRIMARY KEY(ID),
    FOREIGN KEY(type_main) REFERENCES Type(id),
    FOREIGN KEY(type_related) REFERENCES Type(id)
);</code></pre>
* Región a la que pertenece una especie de pokemon en su entrada de la pokedex
<pre><code>CREATE TABLE Pokedex(
    ID INTEGER NOT NULL,
    name VARCHAR(15) NOT NULL,
    region INTEGER NOT NULL,
    PRIMARY KEY(ID),
    FOREIGN KEY(region) REFERENCES Region(ID)
);</code></pre>
* Entrenador al que pertenece un pokemon
* Entrada de la pokedex de un pokemon
<pre><code>CREATE SEQUENCE ID_pokemon_seq START WITH 1;
CREATE TABLE Pokemon(
    ID INTEGER DEFAULT ID_pokemon_seq.NEXTVAL NOT NULL,
    nickname VARCHAR(15) NOT NULL,
    trainer INTEGER NOT NULL,
    pokedex_entry INTEGER NOT NULL,
    PRIMARY KEY(ID),
    FOREIGN KEY(trainer) REFERENCES Trainer(ID),
    FOREIGN KEY(pokedex_entry) REFERENCES Pokedex(ID)
);</code></pre>
* Tipo al que pertenece un movimiento
<pre><code>CREATE SEQUENCE ID_move_seq START WITH 1;
CREATE TABLE Move(
    ID INTEGER DEFAULT ID_move_seq.NEXTVAL NOT NULL,
    name VARCHAR(25) NOT NULL,
    power INTEGER NOT NULL,
    accuracy INTEGER,
    type INTEGER NOT NULL,
    PRIMARY KEY(ID),
    FOREIGN KEY(type) REFERENCES Type(ID)
);</code></pre>
## Paso 5 
Las relaciones binarias N...N reconocidas fueron:
* Tipos que tiene una especie de pokemon
<pre><code>CREATE TABLE Have_type(
    pokemon_pokedex_no INTEGER NOT NULL,
    type INTEGER NOT NULL,
    FOREIGN KEY(pokemon_pokedex_no) REFERENCES Pokedex(ID),
    FOREIGN KEY(type) REFERENCES Type(ID)
);</code></pre>
* Movimientos que conoce y usa un pokemon
<pre><code>CREATE TABLE Uses(
    pokemon INTEGER NOT NULL,
    move INTEGER NOT NULL,
    FOREIGN KEY(pokemon) REFERENCES Pokemon(ID),
    FOREIGN KEY(move) REFERENCES Move(ID)
);</code></pre>
## Paso 6
No hay relaciones enearias