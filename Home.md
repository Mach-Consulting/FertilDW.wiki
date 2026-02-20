# Fertil Data Warehouse - Documentación Técnica

Bienvenido a la documentación oficial de nuestra infraestructura de datos. Este portal contiene la arquitectura, el diccionario de datos y demás detalles para comprender el Data Warehouse resultante.

---

## 🗺️ Mapa de Arquitectura
El flujo de datos sigue una arquitectura **Básica con Staging** para asegurar la confiabilidad de los datos:

1.  **AyJStaging:** Datos crudos extraídos directamente de las fuentes de datos (Billetera, Banka, Excels, etc).
2.  **AyJDW** Tablas finales y dimensiones listas para el consumo de información. Esta base de datos utiliza un **esquema de estrella** (hechos y dimensiones).

---

## :information_source: Fuentes de datos
A continuación se listan las fuentes de datos de las cuáles se alimenta el Data Warehouse para construir la información de nuestro sistema.

1.  **Base de datos de Banka:** Software financiero de gestión para áreas financieras y tarjetas de crédito. Información almacenada en base de datos Postgresql.
2.  **Base de datos de Billetera (Fertil SUMA):** Aplicación móvil para la gestión de pagos, préstamos y transferencias. Información almacenada en base de datos Postgresql.
3.  **Excels:** Entidades adicionales propias del modelo de negocios de Fertil, comunes a las distintas fuentes de datos. Ejemplos de estas fuentes de datos son las fechas de cierre mensuales y la categorización de las distintas situaciones laborales.

---

## 📚 Secciones Principales

| Sección | Descripción | Enlace |
| :--- | :--- | :--- |
| **Diccionario de Datos de DW** | Definición de tablas, campos y tipos de datos para la capa de DW. | [Ver Diccionario de Datos de DW](sections/Data-Dictionary-DW.md) |
| **Diccionario de Datos de Staging** | Definición de origenes y listado de tablas con su propósito para la capa de Staging. | [Ver Diccionario de Datos de Staging](sections/Data-Dictionary-Staging.md) |
| **Procesos ETL/ELT** | Documentación de transformaciones para convertir los datos de la capa de Staging en la información provista por la capa de DW. | [Ver Procesos ETL/ELT](sections/ETL-Process.md) |

---

## 🛠️ Stack Tecnológico
* **Almacenamiento:** SQL Server (RDBMS)
* **Transformación:** SQL Server Integration Services (SSIS)
* **Desarrollo:** Microsoft Visual Studio

---

## 📑 Guías y Estándares
* [[guides/SQL-Style|Estilo SQL]]
* [[guides/Star-Style|Estilo Arquitectura]]
* [[FAQ|Preguntas Frecuentes]]
* [[docs/ToDo-list|ToDo List]]

---

> [!TIP]
> **Pro-tip:** Para buscar rápidamente cualquier página en esta wiki, presiona la tecla `t` mientras navegas en GitHub.