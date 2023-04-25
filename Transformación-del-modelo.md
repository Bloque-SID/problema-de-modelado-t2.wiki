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

## Paso 4

## Paso 5 

## Paso 6