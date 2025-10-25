# **Persistencia de Datos en Contenedores PostgreSQL con Docker**

## **1. Título**

**Contenedores PostgreSQL con y sin volúmenes en Docker**

## **2. Tiempo de duración**

**Tiempo estimado:** 2 horas (120 minutos)

## **3. Fundamentos**

### **¿Qué es PostgreSQL?**

PostgreSQL, comúnmente pronunciado "Post-GRES", es una base de datos de código abierto que tiene una sólida reputación por su fiabilidad, flexibilidad y soporte de estándares técnicos abiertos. A diferencia de otros RDMBS (sistemas de gestión de bases de datos relacionales), PostgreSQL (enlace externo a ibm.com) soporta tipos de datos relacionales y no relacionales. Esto la convierte en una de las bases de datos relacionales más compatibles, estables y maduras disponibles actualmente

### **¿Qué son los volúmenes en Docker?**

Los volúmenes son almacenes de datos persistentes para contenedores, creados y administrados por Docker. Puedes crear un volumen explícitamente con el docker volume create comando, o Docker puede crearlo durante la creación del contenedor o servicio.

 ### **Datos persistentes del contenedor**

Los volúmenes son un mecanismo de almacenamiento que permite conservar datos más allá del ciclo de vida de un contenedor individual. Es como proporcionar un acceso directo o un enlace simbólico desde el interior del contenedor hacia el exterior.
<p align="center">
  <img src="images/figura1.png" alt="Figura 1-1. Contenedores con volumen" width="400px">
</p>


## **4. Conocimientos previos**

Para realizar esta práctica, el estudiante debe conocer los siguientes temas:

* Comandos básicos de **Linux y Docker** (`docker run`, `docker ps`, `docker rm`, `docker volume`, etc.)
* Conceptos generales de **bases de datos relacionales**
* Uso de herramientas cliente como **DataGrip, DBeaver o TablePlus**
* Comprensión del funcionamiento de **contenedores y persistencia de datos**
* Manejo de la **terminal o línea de comandos**


## **5. Objetivos a alcanzar**

* Implementar contenedores con PostgreSQL en Docker.
* Comprender el comportamiento de los datos al eliminar contenedores.
* Configurar volúmenes para lograr persistencia en bases de datos.
* Verificar la conservación de datos al recrear contenedores con volúmenes.

## **6. Equipo necesario**

* Computador con sistema operativo **Windows, Linux o macOS**
* **Docker Desktop** instalado (versión 24.x o superior).
* Cliente de base de datos (como **DataGrip, DBeaver o TablePlus**)
* Conexión a Internet estable

## **7. Material de apoyo**

* Documentación oficial de Docker
* Documentación oficial de PostgreSQL
* Guía de la asignatura
* Cheat Sheet de comandos Docker y Linux

## **8. Procedimiento**

### **Parte 1: Base de datos sin volumen**

#### **Paso 1: Creación del contenedor PostgreSQL**

Se crea un contenedor llamado `server_db1` con la imagen oficial de PostgreSQL:

```bash
docker run -d --name server_db1 -e POSTGRES_PASSWORD=1234 postgres
```

<p align="left">
  <img src="images/figura2.png" alt="Figura 1-2. Creación del contenedor server_db1" width="800px">
</p>

#### **Paso 2: Conexión desde el cliente de base de datos**

Abrir el programa DataGrip, DBeaver o TablePlus y conectarse al contenedor mediante los datos:

* Host: localhost
* Puerto: 5432
* Usuario: postgres
* Contraseña: 12345

<p align="left">
  <img src="images/figura3.png" alt="Figura 1-3. Conexión al contenedor PostgreSQL" width="800px">
</p>

#### **Paso 3: Creación de la base de datos y tabla**

En el cliente, ejecutar los siguientes comandos SQL:

```sql
CREATE DATABASE test;
\c test

CREATE TABLE customer (
  id SERIAL PRIMARY KEY,
  fullname VARCHAR(100),
  status VARCHAR(20)
);

INSERT INTO customer (fullname, status)
VALUES ('Juan Pérez', 'Activo');
```

<p align="left">
  <img src="images/figura4.png" alt="Figura 1-4. Creación de la base de datos y tabla customer" width="800px">
</p>

#### **Paso 4: Eliminación del contenedor**

Se detiene y elimina el contenedor:

```bash
docker stop server_db1
docker rm server_db1
```

#### **Paso 5: Recreación del contenedor**

Volvemos a crear el mismo contenedor con el mismo nombre:

```bash
docker run -d --name server_db1 -e POSTGRES_PASSWORD=1234 postgres
```
<p align="left">
  <img src="images/figura5.png" alt="Figura 1-5. Pérdida de datos tras eliminar el contenedor" width="800px">
</p>

#### **Paso 6: Verificación de datos**

Al reconectarse desde el cliente, se observa que la base de datos `test` ya **no existe**, confirmando que los datos no son persistentes sin volumen.



### **Parte 2: Base de datos con volumen**

#### **Paso 1: Creación del volumen**

Creamos un volumen llamado `pgdata`:

```bash
docker volume create pgdata
```

#### **Paso 2: Creación del contenedor con volumen**

Ejecutamos un contenedor nuevo llamado `server_db2`, asociándolo al volumen:

```bash
docker run -d --name server_db2 -e POSTGRES_PASSWORD=12345 -v pgdata:/var/lib/postgresql/data postgres
```

<p align="left">
  <img src="images/figura6.png" alt="Figura 1-6. Creación del contenedor server_db2 con volumen" width="800px">
</p>

#### **Paso 2: Conexión y creación de base de datos**

Se conecta nuevamente desde el cliente y se ejecutan los mismos comandos SQL para crear la base `test` y la tabla `customer`.

```sql
CREATE DATABASE test;
\c test

CREATE TABLE customer (
  id SERIAL PRIMARY KEY,
  fullname VARCHAR(100),
  status VARCHAR(20)
);

INSERT INTO customer (fullname, status)
VALUES ('Ana Gómez', 'Activo');
```

<p align="left">
  <img src="images/figura7.png" alt="Figura 1-7. Creación del contenedor server_db2 con volumen" width="800px">
</p>

#### **Paso 3: Eliminación del contenedor**

Se detiene y elimina el contenedor:

```bash
docker stop server_db2
docker rm server_db2
```

#### **Paso 4: Recreación del contenedor con el mismo volumen**

Volvemos a crear el contenedor, reutilizando el volumen `pgdata`:

```bash
docker run -d --name server_db2 -e POSTGRES_PASSWORD=12345 -v pgdata:/var/lib/postgresql/data postgres
```

#### **Paso 5: Verificación final**

Al reconectarse desde el cliente, se comprueba que la base de datos `test` y la tabla `customer` **persisten**, demostrando la funcionalidad del volumen.

<p align="left">
  <img src="images/figura8.png" alt="Figura 1-8. Persistencia de datos al usar un volumen" width="800px">
</p>

## **9. Resultados esperados**

Al finalizar la práctica, se comprueba lo siguiente:

* Los datos **no persisten** al eliminar el contenedor sin volumen.
* Al usar un volumen Docker, los datos **se conservan** incluso tras eliminar y recrear el contenedor.
* Se demuestra la utilidad de los volúmenes para entornos donde la persistencia de la información es esencial.

Esta práctica refuerza el entendimiento de cómo los contenedores manejan el almacenamiento y cómo Docker facilita la persistencia de datos en bases de datos como PostgreSQL.

## **10. Bibliografía**

* IBM. (2024). ¿Qué es PostgreSQL? https://www.ibm.com/mx-es/topics/postgresql
* Docker Inc. (2024). Volumes in Docker. https://docs.docker.com/storage/volumes/
* Docker Inc. (2024). Persisting container data. https://docs.docker.com/get-started/docker-concepts/running-containers/persisting-container-data/
* Video: PostgreSQL Volúmenes con Docker (2024). https://youtu.be/omEFZHHXVdc?si=GUD9mJK28gJeAFTW