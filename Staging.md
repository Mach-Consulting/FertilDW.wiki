# Listado de tablas Staging

## Esquema dbo (BANKA)

### Tabla AJUSTES_SALDOS
<small> 

|Name |Data Type |Related Table |Related Key |
|---|---|---|---|
| FECHA| datetime2  | | |
| ID\_CLIENTE| numeric(10,0)  | [CLIENTE](#table-dbocliente) | ID |
| NOMBRE\_CLIENTE| nvarchar(80) | | |
| ID\_LIQUIDACION| numeric(10,0)  | [TARJETAS_LIQUIDA_CLI](#tabla-tarjeta-liquida-cli) | ID_LIQUIDACION_CLI|
| NOMBRE| nvarchar(80) | | |
| ID\_DEBITOS\_CREDITOS| numeric(10,0)  | [DEBITOS_CREDITO](#tabla-debitos-credito) | ID|
| IMPORTE| numeric(10,2)  | | |
| IVA| numeric(10,2)  | | |
| TASA\_IVA| numeric(10,2)  | | |
| ID\_EMPRESA| numeric(10,0)  | [EMPRESA](#tabla-empresa)| ID|
| ID\_SUCURSAL| numeric(10,0)  | [SUCURSALES](#tabla-sucursal)| ID|
| NOMBRE\_SUCURSAL| nvarchar(60) | | |
| CODOP| numeric(10,0)  | | |
| NUMOP| numeric(10,0)  | | |

</small>

### Table dbo.CLIENTE 
<small>

|Name |Data Type |Related Table |Related Key |
|---|---|---|---|
| ID| numeric(10,0)  | | |
| NOMBRE| nvarchar(40) | | |
| FIGURA| nvarchar(10) | | |
| ID\_EMPRESA| numeric(10,0)  | [EMPRESA](#tabla-empresa)| ID|
| ID\_SUCURSAL| numeric(10,0)  | [SUCURSALES](#tabla-sucursal)| ID|
| FECHA\_ING| datetime2 | | |
| APELLIDO| nvarchar(40)| | |
| SEXO| nvarchar(1) | | |
| ID\_TIPODOC| numeric(10,0) | | |
| DOCUMENTO| nvarchar(15) | | |
| EMAIL| nvarchar(120)| | |
| RAZONSOCIAL| nvarchar(60) | | |
| FANTASIA| nvarchar(60)| | |
| ID\_TIPO\_INSC| numeric(10,0)  |
| ID\_TIPO\_CUIT| numeric(10,0)  |
| CUIT| nvarchar(15)| | |
| IIBB| nvarchar(20)| | |
| FECHA\_NAC| datetime2  |
| ID\_LUGARNAC| numeric(10,0)  |
| ID\_ESTADO\_CIVIL| numeric(10,0)  |
| FECHA\_UNION| datetime2  |
| ID\_NACIONALIDAD| numeric(10,0)  |
| ID\_ESTUDIOS| numeric(10,0)  |
| ID\_SITU\_LAB| numeric(10,0)  |
| ID\_EMPRESA\_LAB| numeric(10,0)  |
| ID\_SECTOR\_LAB| numeric(10,0)  |
| ID\_CARGO\_LAB| numeric(10,0)  |
| ID\_OCUPACION\_LAB| numeric(10,0)  |
| FECHA\_ING\_LAB| datetime2  |
| HORARIO\_LAB| nvarchar(30)|
| CALLE\_LAB| nvarchar(60)|
| NUMERO| nvarchar(10)|
| PISO| nvarchar(10) |
| DEPTO| nvarchar(10)|
| ID\_LOCALIDAD\_LAB| numeric(10,0)  |
| TELEFONO\_LAB| nvarchar(50) |
| JUBILACION| numeric(15,2)  |
| DESCUENTOS| numeric(15,2)  |
| SALARIO| numeric(15,2)  |
| FECHA\_COB| datetime2  |
| OTROS\_ING| numeric(15,2)  |
| MOTIVO| nvarchar(60) |
| FIRMA\_DIGITAL| nvarchar(80) |
| HUELLA| nvarchar(max) |
| FOTO| nvarchar(20) |
| ID\_CATEGORIA| numeric(10,0)  |
| ID\_ESTADO| numeric(10,0)  |
| PA\_NIVEL| numeric(10,0)  |
| PA\_NUMERO| numeric(10,0)  |
| LEGAJO| nvarchar(15) |

</small>

### Table dbo.CARGOS_PRESTAMOS_DVTO 
<small>

|Name |Data Type |Related Table |Related Key |
|---|---|---|---|
| ID\_CLIENTE | numeric(10,0)  | [CLIENTE](#tabla-cliente) | ID |
| FECHA| datetime  |
| ID\_SUCURSAL| numeric(10,0)  | [SUCURSALES](#tabla-sucursal)| ID|
| NOMBRE\_CLIENTE| varchar(81) | | |
| NOMBRE\_SUCURSAL| varchar(60)| | | 
| MANTENIMIENTO\_CUENTA| float  | | |
| COMISION\_CANCELACION| float  | | |
| CARGO\_MORA| float  | | |
| COMISION\_CANCELACION\_RENO| float  | | |
| PTOVEN| float  | | |
| FACTURA| float  | | |
| NUM\_DEVENGAMIENTO| numeric(10,0)  | | |
| VENCIMIENTO| datetime  | | |
| TIPO| varchar(10) | | |
| TIPO\_CAN| varchar(20) | | |
| ID\_EMPRESA| numeric(10,0)  | [EMPRESA](#tabla-empresa)| ID| | |
| CODOP| numeric(10,0)  | | |
| NUMOP| numeric(10,0)  | | |

</small>

### Table dbo.DEBCRE_PRESTAMOS 
<small>

|Name |Data Type |Related Table |Related Key |
|---|---|---|---|
| ID\_CLIENTE | numeric(10,0)  | [CLIENTE](#tabla-cliente) | ID |
| FECHA | datetime  | | |
| ID\_SUCURSAL| numeric(10,0)  | [SUCURSALES](#tabla-sucursal)| ID|
| ID\_EMPRESA| numeric(10,0)  | [EMPRESA](#tabla-empresa)| ID|
| NOMBRE\_CLIENTE| varchar(81)| | |
| NOMBRE\_SUCURSAL| varchar(60)| | |
| C\_MANT\_CUENTA| float  | | |
| D\_INT\_CUOTA\_PNC| float  | | |
| C\_CAP\_CUO\_NO\_CORRESP| float  | | |
| C\_INT\_CUOTA\_PNC| float  | | |
| C\_PROMO\_AMIGO| float  | | |
| C\_DTO\_PROMO| float  | | |
| D\_INT\_CUOTA| float  | | |
| C\_INT\_MORATORIO| float  | | |
| C\_CARGO\_MORA| float  | | |
| C\_INT\_CUO\_NO\_CORRESP| float | | |
| D\_CARGO\_MORA| float  | | |
| C\_INT\_CUOTA| float  | | | 
| C\_CARGO\_PRE\_PNC| float  | | |
| C\_INT\_MORA\_PNC| float  | | |
| PTOVEN| float  | | |
| FACTURA| float  | | |
| CODOP| numeric(10,0)  | | |
| NUMOP| numeric(10,0)  | | |

</small>








### Table dbo.CARGOS_PRESTAMOS_OTORGAMIENTO 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_CLIENTE| numeric(10,0)  |
|  | FECHA| datetime  |
|  | ID\_SUCURSAL| numeric(10,0)  |
|  | ID\_EMPRESA| numeric(10,0)  |
|  | NOMBRE\_CLIENTE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | NOMBRE\_SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | PLANPAGO| varchar(40) COLLATE Latin1\_General\_CI\_AS |
|  | ID\_AUTORIZACION| numeric(10,0)  |
|  | CARGO\_OTORGAMIENTO| float  |
|  | ARANCEL\_PRESTAMO| float  |
|  | PTOVEN| float  |
|  | FACTURA| float  |




### Table dbo.CARGOS_PRESTAMOS_PUNIT 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_CLIENTE| float  |
|  | FECHA| datetime  |
|  | ID\_SUCURSAL| numeric(10,0)  |
|  | ID\_EMPRESA| numeric(10,0)  |
|  | NOMBRE\_CLIENTE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | NOMBRE\_SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | PUNITORIOS| float  |
|  | PTOVEN| numeric(10,0)  |
|  | FACTURA| numeric(10,0)  |
|  | NUM\_RECIBO| numeric(10,0)  |




### Table dbo.CARGOS_REFINANCIACION 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_CLIENTE| float  |
|  | FECHA| datetime  |
|  | ID\_SUCURSAL| float  |
|  | ID\_EMPRESA| float  |
|  | NOMBRE\_CLIENTE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | NOMBRE\_SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | PLANPAGO| varchar(40) COLLATE Latin1\_General\_CI\_AS |
|  | ID\_AUTORIZACION| float  |
|  | CARGO\_REFINANCIACION| float  |
|  | CARGO\_OTORGAMIENTO| float  |
|  | PUNITORIOS\_REFINANCIACION| float  |
|  | PTOVEN| float  |
|  | FACTURA| float  |
|  | CODOP| float  |
|  | NUMOP| float  |




### Table dbo.CARGOS_REFINANCIACION2 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_CLIENTE| float  |
|  | FECHA| datetime  |
|  | ID\_SUCURSAL| float  |
|  | ID\_EMPRESA| float  |
|  | NOMBRE\_CLIENTE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | NOMBRE\_SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | PLANPAGO| varchar(40) COLLATE Latin1\_General\_CI\_AS |
|  | ID\_AUTORIZACION| float  |
|  | CARGO\_REFINANCIACION| float  |
|  | CARGO\_OTORGAMIENTO| float  |
|  | PUNITORIOS\_REFINANCIACION| float  |
|  | PTOVEN| float  |
|  | FACTURA| float  |
|  | CODOP| float  |
|  | NUMOP| float  |














### Table dbo.PRESTAMOS_INTERESES 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_CLIENTE| numeric(10,0)  |
|  | FECHA| datetime  |
|  | ID\_SUCURSAL| numeric(10,0)  |
|  | ID\_EMPRESA| numeric(10,0)  |
|  | NOMBRE\_CLIENTE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | NOMBRE\_SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | INTERES\_CUOTA| float  |
|  | BONIFICACION| float  |
|  | PRESTAMO| numeric(10,0)  |
|  | NRO\_CUOTA| numeric(10,0)  |
|  | PLANPAGO| varchar(40) COLLATE Latin1\_General\_CI\_AS |
|  | PTOVEN| float  |
|  | FACTURA| float  |
|  | NUM\_DEVENGAMIENTO| numeric(10,0)  |
|  | VENCIMIENTO| datetime  |
|  | TIPO| varchar(10) COLLATE Latin1\_General\_CI\_AS |
|  | TIPO\_CAN| varchar(20) COLLATE Latin1\_General\_CI\_AS |
|  | CODOP| numeric(10,0)  |
|  | NUMOP| numeric(10,0)  |




### Table dbo.TARJETAS_INGRESOS 
|Idx |Name |Data Type |
|---|---|---|
|  | ID\_LIQUIDACION\_CLI| numeric(10,0)  |
|  | FECHA\_GENERACION| datetime  |
|  | FECHA\_CIERRE| datetime  |
|  | NOMBRE| varchar(81) COLLATE Latin1\_General\_CI\_AS |
|  | ID\_CLIENTE| float  |
|  | SUCURSAL| varchar(60) COLLATE Latin1\_General\_CI\_AS |
|  | ID\_SUCURSAL| float  |
|  | ID\_EMPRESA| float  |
|  | INTERES| float  |
|  | INTERES\_PUNITORIO| float  |
|  | INTERES\_COMPENSATORIO| float  |
|  | MANTENIMIENTO| float  |
|  | RENOVACION| float  |
|  | SEGURO\_VIDA| float  |
|  | GESTION\_COBRANZA| float  |
|  | CARGA\_TELEFONO| float  |
|  | C\_CARGO\_EMISION| float  |
|  | C\_CARGO\_RENOVACION| float  |
|  | C\_CARGO\_TARJ\_PNC| float  |
|  | C\_AJUSTE\_SALDO| float  |
|  | C\_GESTION\_COBRANZA| float  |
|  | C\_IMPUESTO\_SELLOS| float  |
|  | C\_COMPRA\_DUPLICADA| float  |
|  | C\_SEGURO\_SALDO| float  |
|  | C\_PUNITORIOS| float  |
|  | C\_COMPENSATORIOS| float  |
|  | C\_PROMO\_AMIGO| float  |
|  | C\_INT\_PUN\_TAR\_PNC| float  |
|  | C\_COMI\_MANT\_CTA\_TAR| float  |
|  | C\_CAP\_TAR\_PNC| float  |
|  | C\_DTO\_PROMO| float  |
|  | C\_INT\_CUO\_TAR| float  |
|  | C\_COMPRA\_MAL\_LIQ| float  |
|  | D\_COMPRA\_MAL\_LIQ| float  |
|  | D\_DTO\_PROMO| float  |
|  | CODOP| float  |
|  | NUMOP| float  |





