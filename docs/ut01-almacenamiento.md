---
title: 1. Sistemas de almacenamiento
description: Introducción a las bases de datos, ficheros, SGBD y protección de datos.
---

# 1.- Sistemas de almacenamiento

!!! info "Propuesta didáctica"
    En esta unidad trabajaremos el **RA1**: *Reconoce los elementos de las bases de datos analizando sus funciones y valorando la utilidad de los sistemas gestores*.

    * **Criterios trabajados:** CE1a, CE1b, CE1c, CE1d, CE1e, CE1f, CE1i.

## 1. Dato, información y conocimiento

En el desarrollo web manejamos constantemente flujos de datos que deben transformarse en utilidad para el usuario:

* **Dato:** representación simbólica o hecho aislado sin contexto (ej. `404` o `25.5`).
* **Información:** conjunto de datos procesados y contextualizados que aportan significado (ej. *El servidor devolvió un error 404 en la ruta `/productos`*).
* **Conocimiento:** asimilación de la información para tomar decisiones (ej. *Detectar un enlace roto en la tienda y corregir el enrutamiento*).

## 2. Almacenamiento mediante ficheros

Antes de los sistemas gestores modernos, las aplicaciones guardaban su estado directamente en archivos del sistema operativo.

* **Estructura lógica:** un fichero se compone de **registros** (filas o entidades) y cada registro se divide en **campos** (atributos elementales).
* **Tipos de formato:**
  * *Texto plano:* legibles por humanos (`CSV`, `JSON`, `XML`, `INI`).
  * *Binarios:* optimizados para la máquina (`Parquet`, imágenes, ejecutables).

### Tipos de acceso

| Tipo de acceso | Funcionamiento | Caso de uso habitual |
| :--- | :--- | :--- |
| **Secuencial** | Lee los registros en orden desde el principio hasta encontrar el buscado. | Archivos de registro (*logs*) del servidor. |
| **Directo / Aleatorio** | Calcula la posición exacta del registro sin recorrer los anteriores. | Acceso rápido mediante identificadores o punteros. |
| **Indexado** | Combina una zona de datos con una tabla de índices clave-dirección. | Búsquedas ordenadas por clave primaria. |

!!! warning "Limitaciones en aplicaciones web"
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

Cualquier aplicación web que almacene datos de usuarios en España debe cumplir el **RGPD** (Reglamento Europeo) y la **LOPDGDD** (Ley Orgánica 3/2018), bajo la supervisión de la **AEPD**.

* **Principios clave:** consentimiento explícito, minimización de datos, limitación del plazo de conservación y deber de confidencialidad.
* **Derechos del usuario (ARSOPOL):** acceso, rectificación, supresión (derecho al olvido), oposición, portabilidad y limitación del tratamiento.
* **Categorías especiales (Art. 9 RGPD):** datos de salud, biometría, ideología, religión u orientación sexual requieren medidas de seguridad reforzadas y prohibición general de tratamiento salvo excepciones legales.

## 5. Actividades propuestas

??? example "Actividad 1: Análisis de almacenamiento"
    Imagina una tienda online desarrollada en DAW que guarda los pedidos en un archivo `pedidos.csv`.
    
    1. ¿Qué ocurre si dos clientes compran el último artículo en stock exactamente en el mismo milisegundo?
    2. ¿Qué ventajas aportaría migrar ese fichero a un SGBD relacional?
    dsfasdfsadf
