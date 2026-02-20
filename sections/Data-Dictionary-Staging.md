# 📖 Diccionario de datos de la base de Staging

En este apartado describiremos las tablas que conforman la base de datos de staging, su origen y en qué módulos interviene (Por ejemplo, Préstamos, Tarjetas, Ingresos, etc).
Primero armaremos un catálogo según el origen de la tabla.

## Origen Banka

| Tabla | Descripción | Módulos |
| :--- | :--- | :--- |
| [AJUSTES_SALDOS](../tables/Staging#table-dboajustes_saldos)  | Importes de ajuste detallados por liquidación del cliente. | Ingresos Clientes |
| [DEBCRE_PRESTAMOS](../tables/Staging#table-dbodebcre_prestamos)  | Importes de débitos y créditos detallados por cliente. | Ingresos Clientes |
| [CARGOS_PRESTAMOS_DVTO](../tables/Staging#table-dbocargos_prestamos_dvto)  | Importes de débitos y créditos detallados por cliente. | Ingresos Clientes |