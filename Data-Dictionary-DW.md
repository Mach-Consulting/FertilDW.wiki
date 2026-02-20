# 📖 Diccionario de Datos de DW

Este catálogo detalla la estructura, tipos de datos y reglas de negocio aplicadas en nuestras tablas de la capa **DW**.
Siguiendo el esquema de estrella, para cada tabla, se presentan las columnas, con su descripción y su origen (según corresponda). También se acompaña la descripción con un diagrama de Entidad-Relación.

---
## DIMENSIONES (Dim)

---

## HECHOS (Facts)
---

### Tabla: `FactIngresosClientes`
_Procesa las distintas tablas de importes que afectan los ingresos del cliente. Acumula los totales por origen de los importes._

![img](diagrams/FactIngresosClientes.svg)

| Columna | Tipo | Fuente/Tabla origen | Comentario |
| :--- | :--- | :--- | :--- |
| `Cod_Cliente` | float  | CLIENTE | <small>Clave extranjera</small> |
| `Cod_Sucursal` | float  | SUCURSALES | <small>Clave extranjera</small> |
| `Cod_Empresa` | float  | EMPRESAS | <small>Clave extranjera</small> |
| `Fecha` | date  | | <small>Proviene de la tabla de importes que corresponde al total.</small> |
| `Total_Tarjetas_Ingresos` | float  | TARJETAS_INGRESOS | <small>Suma de campos de importes.</small> |
| `Total_Prestamos_Intereses` | float  | PRESTAMOS_INTERESES | <small>Resto de interés cuota menos bonificación.</small> |
| `Total_Cargos_Prestamos_Punit` | float  | CARGOS_PRESTAMOS_PUNIT | <small>Campo punitorios.</small>|
| `Total_Cargos_Prestamos_Otorgamiento` | float  | CARGOS_PRESTAMOS_OTORGAMIENTO | <small>Campo cargo otorgamiento.</small>|
| `Total_Cargos_Prestamos_Dvto` | float  | [[Staging#table-dbocargos_prestamos_dvto \| CARGOS_PRESTAMOS_DVTO]] | <small>Suma de campos de importes.</small> |
| `Total_Debcre_Prestamos` | float  | [[Staging#table-dbodebcre_prestamos \| DEBCRE_PRESTAMOS]] | <small>Suma de campos de importes.</small> |
| `Total_Cargos_Refinanciacion` | float  | CARGOS_REFINANCIACION | <small>Suma de campos de importes.</small> |
| `Total_Cargos_Refinanciacion2` | float  | CARGOS_REFINANCIACION2 | <small>Suma de campos de importes.</small> |
| `Total_Ajustes_Saldos` | numeric(11,2)  | [[Staging#table-dboajustes_saldos \| AJUSTES_SALDOS]] | <small>Suma de importe e iva pero marcado como debe (signo negativo). Restringido a ID_DEBITOS_CREDITOS distintos de (150, 302, 361, 382).</small> |
| `Tipo` | varchar(29) | | <small>Tipificación según origen del total.</small> |

---
🛠️ Calidad de Datos
Podríamos listar las validaciones (de existir) que aplican a todas las tablas de dimensiones.