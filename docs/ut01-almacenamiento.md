---
title: 1. Sistemas de almacenamiento
description: Introducción a las bases de datos, ficheros, SGBD y protección de datos.
---

# 1.- Sistemas de almacenamiento

!!! info "Propuesta didáctica"
    En esta unidad trabajaremos el **RA1**: *Reconoce los elementos de las bases de datos analizando sus funciones y valorando la utilidad de los sistemas gestores*.

    * **Criterios trabajados:** CE1a, CE1b, CE1c, CE1d, CE1e, CE1f, CE1i.

## 1. Introducción

La necesidad de registrar y gestionar grandes volúmenes de datos acompaña a la humanidad desde la antigüedad. Mucho antes de la existencia de los ordenadores, las sociedades ya manejaban información a gran escala:

* **Censos romanos** para controlar la población y reclutar ejércitos.
* **Bancos medievales** con sus libros contables de préstamos y depósitos.
* **Información fiscal** de cada Estado para la recaudación de impuestos.
* **Empresas de todo tipo**, que necesitaban controlar su capital, personal, clientes e inventario.

Tradicionalmente, toda esta gestión se realizaba de forma manual utilizando **fichas de cartón, informes en papel, expedientes, carpetas y archivadores metálicos**. Este proceso era lento, ocupaba mucho espacio y dificultaba cruzar datos. La informática nació precisamente para automatizar estas tareas, heredando incluso su vocabulario cotidiano (ficheros, carpetas, formularios o directorios).

Hoy vivimos en la era de la explosión digital, donde suele decirse que *"los datos son el petróleo del siglo XXI"*. Cada compra, búsqueda en internet o lectura de un sensor genera registros de forma masiva. Sin embargo, para que esa materia prima tenga valor real, es fundamental distinguir entre tres conceptos clave:

* **Dato:** es un hecho aislado, una propiedad en crudo sin contexto ni significado por sí misma (por ejemplo, el texto `Sánchez` o el número `22`).
* **Información:** es el resultado de procesar, organizar y dar contexto a los datos mediante **metadatos** (datos que describen a otros datos) para que un ser humano pueda interpretarlos. Si indicamos que `Sánchez` es el apellido de un cliente y que `22 ºC` es la temperatura registrada en Zaragoza el 15 de julio, los datos se transforman en información útil.
* **Conocimiento:** surge cuando asimilamos esa información y la aplicamos para tomar decisiones (por ejemplo, detectar una anomalía térmica o lanzar una campaña comercial).

```mermaid
flowchart LR
    A[Dato<br/><i>Hecho en crudo: 22, Sánchez</i>] -->|Contexto + Metadatos| B[Información<br/><i>Significado interpretable</i>]
    B -->|Asimilación y análisis| C[Conocimiento<br/><i>Toma de decisiones</i>]
```

!!! info "El papel de las Bases de Datos en la actualidad"
    Toda organización funciona como un **sistema de información** compuesto por recursos humanos, materiales y servicios. En la sociedad moderna, las **Bases de Datos (BD)** y los **Sistemas Gestores de Bases de Datos (SGBD)** se han vuelto imprescindibles: sostienen desde una aplicación móvil o un comercio electrónico hasta la sanidad, la banca o la administración pública, permitiendo almacenar y consultar millones de registros en milisegundos.

## 2. Almacenamiento mediante ficheros

Antes de los sistemas gestores modernos, las aplicaciones guardaban su estado directamente en archivos del sistema operativo.

* **Estructura lógica:** un fichero se compone de **registros** (filas o entidades) y cada registro se divide en **campos** (atributos elementales).
* **Tipos de formato:**
  * *Texto plano:* legibles por humanos (`CSV`, `JSON`, `XML`, `INI`).
  * *Binarios:* optimizados para la máquina (`Parquet`, imágenes, ejecutables).

### Tipos de acceso

* **Secuencial:** lee los registros en orden desde el principio hasta encontrar el buscado (habitual en archivos de registro o *logs*).
* **Directo o aleatorio:** calcula la posición exacta del registro sin recorrer los anteriores mediante identificadores o punteros.
* **Indexado:** combina una zona de datos con una tabla de índices clave-dirección para agilizar búsquedas ordenadas.

!!! warning "Limitaciones en aplicaciones multiusuario"
    Los ficheros presentan **dependencia físico-lógica** (si cambia el formato del archivo, hay que reescribir el código de la aplicación), alta **redundancia** y problemas graves ante el **acceso concurrente** de múltiples usuarios simultáneos.

## 3. Bases de Datos y SGBD

Una **Base de Datos (BD)** es una colección estructurada de datos interrelacionados con redundancia mínima e integridad garantizada. Para interactuar con ella utilizamos un **Sistema Gestor de Bases de Datos (SGBD)** como *PostgreSQL*, *MariaDB*, *MySQL* o *MongoDB*.

### Clasificación según el modelo de datos

* **Relacionales (SQL):** organizan la información en tablas con filas y columnas relacionadas mediante claves.
* **NoSQL:** orientadas a escalabilidad y flexibilidad:
  * *Documentales:* almacenan documentos tipo JSON (ej. MongoDB).
  * *Clave-Valor:* diccionarios ultrarrápidos en memoria (ej. Redis).
  * *Columnar / Grafos / Vectorial:* especializadas en analítica masiva, redes o búsqueda semántica para IA.

### Arquitectura de 3 niveles (ANSI/SPARC)

Para lograr la **independencia física y lógica** de los datos, los SGBD separan la visión del sistema en tres capas:

1. **Nivel Interno (Físico):** cómo y dónde se almacenan los bytes en disco.
2. **Nivel Conceptual:** qué datos se guardan y cómo se relacionan (tablas, restricciones).
3. **Nivel Externo:** vistas personalizadas para cada perfil de usuario o aplicación cliente.

## 4. Legislación sobre protección de datos

Cualquier aplicación que almacene datos de usuarios en España debe cumplir el **RGPD** (Reglamento Europeo) y la **LOPDGDD** (Ley Orgánica 3/2018), bajo la supervisión de la **AEPD**.

* **Principios clave:** consentimiento explícito, minimización de datos, limitación del plazo de conservación y deber de confidencialidad.
* **Derechos del usuario (ARSOPOL):** acceso, rectificación, supresión (derecho al olvido), oposición, portabilidad y limitación del tratamiento.
* **Categorías especiales (Art. 9 RGPD):** datos de salud, biometría, ideología, religión u orientación sexual requieren medidas de seguridad reforzadas y prohibición general de tratamiento salvo excepciones legales.

## 5. Actividades propuestas

??? example "Actividad 1: Análisis de almacenamiento"
    Imagina una aplicación de gestión de pedidos que guarda las compras en un archivo `pedidos.csv`.
    
    1. ¿Qué ocurre si dos clientes compran el último artículo en stock exactamente en el mismo milisegundo?
    2. ¿Qué ventajas aportaría migrar ese fichero a un SGBD relacional?
