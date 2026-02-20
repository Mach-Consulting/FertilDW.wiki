@import "_Sidebar"
@import "Home"
@import "_Footer"





## Origen Billetera


Construcción DW para Fertil Suma (aplicación billetera).
- Transformación resultante (CargaDimensionesSuma) - Ejecución
- Tablas básicas: Domicilios, Ciudades, Sucursales, Tipo de Pago, Movimientos, Tipo de movimiento, Estados de movimiento, Cuenta corriente, Transferencias, Cobros QR, Cobros Link, Account Activation, Usuarios Aprobacion, Telefonos, Verificación Telefonos y Cabal Tarjeta.
- Transformaciones:
  - Conversión de fechas (extensión tipo de datos por tener fechas anteriores a 1953 <datetime2>)
    - Usuarios - Fecha de nacimiento (FECHA_NAC)
    - Movimientos - Fecha
    - Cuenta corriente - Fecha
    - Cobros Link - Fecha y Fecha de Pago
- Dimensiones sin cambios: Sucursales. Tipo de pago. Tipo de mov (truncate - redo porque no tiene clave), Estados de mov, Transferencias y Cta Cte, Telefonos, Usuarios Aprobación, Verificación Telefonos.
- Filtrados menores: Cobros QR y Cobros Link son filtrados para excluir cobros no confirmados.
- Carga de otras fuentes (script): Filtrado de movimientos. Debido a la exclusión de movimientos de prueba, la consulta para traer los movimientos que importan se trae desde un script .sql.
- Carga de otras fuentes (Excel): Descripcion de Tipo de Movimientos, Movimientos Manual y Estados de Activación Telefono (Activo Teléfono).
- Luego de la carga completa (truncate e insert) a la base de Staging se ejecutan los procesos que crean las dimensiones.
  - Sucursales de Usuarios: Se combinan Domicilios, Ciudades y Usuarios para generar DimUsuarios y determinar la sucursal del usuario.
  - Saldos acumulados por clientes.
  - Tipificacion del estado de validación de teléfonos según datos del usuario.
  - Vinculación de las tarjetas a los usuarios según el domicilio.