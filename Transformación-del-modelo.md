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

## Paso 3

## Paso 4

## Paso 5 

## Paso 6