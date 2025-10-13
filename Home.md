Welcome to the FertilDW wiki!

Construcción DW para Fertil Suma (aplicación billetera).
- Detalles técnicos de base de Billetera.
- Transformación resultante (CargaDimensionesSuma) - Ejecución
- Tablas básicas: Domicilios, Ciudades, Sucursales, Tipo de Pago, Movimientos, Tipo de movimiento, Estados de movimiento, Cuenta corriente, Transferencias, Cobros QR, Cobros Link, Account Activation, Usuarios Aprobacion, Telefonos, Verificación Telefonos y Cabal Tarjeta.
- Transformaciones:
  - Conversión de fechas (extensión tipo de datos por tener fechas anteriores a 1953 <datetime2>)
    - Usuarios - Fecha de nacimiento (FECHA_NAC)
    - Movimientos - Fecha
    - Cuenta corriente - Fecha
    - Cobros Link - Fecha y Fecha de Pago
- Luego de la carga completa (truncate e insert) a la base de Staging se ejecutan los procesos que crean las dimensiones.
- Sucursales de Usuarios: Se combinan Domicilios, ciudades, sucursales y usuarios para generar DimUsuarios y DimSucursales.