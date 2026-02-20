# Procesos ETL/ELT

Alguna descripción

## Tipos de recargas
En la descripción de cada tabla se indicará el tipo de recarga realizada por el proceso de obtención de datos:
* **Periodíca**: Se eliminan datos según un rango de fechas que establece el período a actualizar. Este rango contempla los últimos 2 meses y el próximo año, como fecha límite.
* **Completa**: Se eliminan todos los datos de la tabla para una recarga completa.

## Procesos

### CargaFacts.Stagging

| Tabla | Tipo de recarga | Transformaciones |
| :--- | :--- | :--- |
| [[Staging#table-dboajustes_saldos \| AJUSTES_SALDOS]]  | Periodíca sobre campo _FECHA_. | Conversiones por incompatibilidad entre tipos: <small> <br> - NOMBRE_CLIENTE: Unicode string [DT_WSTR] <br> - NOMBRE:Unicode string [DT_WSTR]<br> - NOMBRE_SUCURSAL: Unicode string [DT_WSTR] </small> |
| [[Staging#table-dbodebcre_prestamos \| DEBCRE_PRESTAMOS]] | Completa | Conversiones por incompatibilidad entre tipos: <small> <br> - NOTA: Unicode string [DT_WSTR(100)] |