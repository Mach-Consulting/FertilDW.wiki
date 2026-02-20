# 📖 Diccionario de datos de la base de Staging

En este apartado describiremos las tablas que conforman la base de datos de staging, su origen y en qué módulos interviene (Por ejemplo, Préstamos, Tarjetas, Ingresos, etc).
Primero armaremos un catálogo según el origen de la tabla.

## Origen Banka

| Tabla | Descripción | Módulos |
| :--- | :--- | :--- |
| [[Staging#table-dboajustes_saldos \| AJUSTES_SALDOS]] | Importes de ajuste detallados por liquidación del cliente. | Ingresos Clientes |
| [[Staging#table-dbodebcre_prestamos \| DEBCRE_PRESTAMOS]]  | Importes de débitos y créditos detallados por cliente. | Ingresos Clientes |
| [[Staging#table-dbocargos_prestamos_dvto \| CARGOS_PRESTAMOS_DVTO]] | Importes de débitos y créditos detallados por cliente. | Ingresos Clientes |