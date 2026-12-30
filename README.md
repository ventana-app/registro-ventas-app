# Ventana — Registro de Ventas e Inventario

Aplicación web para tiendas pequeñas y minimarkets. Permite vender, controlar inventario, clientes, fiados, compras, caja, gastos y reportes desde el celular o la computadora.

## Funciones

- Cuentas por negocio con correo/contraseña o Google.
- Inventario con código de barras/SKU, categorías, costo, precio, stock mínimo, vencimiento e imagen opcional.
- Escaneo de códigos con la cámara cuando el navegador lo permite, lector tipo teclado y búsqueda manual.
- Importación masiva de inventario desde CSV o Excel, con plantilla descargable. Actualiza productos por código o nombre sin borrar el inventario; el stock importado reemplaza el stock actual de cada producto.
- Alertas de poco stock, productos vencidos y productos que vencen en 7 días.
- Carrito de venta con varios productos, cantidades, descuento en porcentaje o monto, dinero recibido y vuelto.
- Venta rápida que agrega productos al carrito.
- Formas de pago: efectivo, transferencia, tarjeta y fiado.
- Recibo para imprimir, compartir o enviar por WhatsApp cuando hay teléfono del cliente. No es facturación electrónica.
- Clientes con teléfono, saldo total, abonos parciales de fiados y recordatorios por WhatsApp.
- Compras a proveedores: suma stock, actualiza el costo promedio ponderado, guarda historial y cuentas por pagar con abonos.
  - La compra **no se registra automáticamente como gasto**, para no contar dos veces la mercadería en el neto. Si se paga en efectivo, sí reduce el efectivo esperado de caja.
- Gastos diarios con forma de pago (efectivo, transferencia/app o tarjeta) y cálculo del neto (ventas − gastos).
- Caja del día con apertura, ingresos, retiros, efectivo esperado y arqueo con diferencia.
  - Efectivo esperado = apertura + ventas en efectivo + abonos de fiado en efectivo + ingresos − gastos pagados en efectivo − pagos a proveedores en efectivo − retiros. Los gastos por transferencia/app o tarjeta no reducen el efectivo físico; la caja muestra además el digital neto para cuadrar banco/app.
- Perfiles opcionales de dueño/cajero con PIN protegido con huella SHA-256 y sal. El cajero puede vender, cobrar fiados y usar caja, pero no ve ganancias/reportes ni edita inventario o borra registros. Es una protección básica de uso diario, no sustituye la contraseña de la cuenta.
- Panel con ventas, neto, unidades, stock bajo, fiados, vencimientos, caja e inventario.
- Gráfico de los últimos 7 días, reportes semanales y mensuales.
- Exportación a Excel, PDF e inventario CSV.
- Respaldo y restauración de datos en JSON, incluyendo clientes, compras, caja y empleados. Respaldos antiguos se normalizan con valores por defecto.
- Si falla el guardado por conexión, Ventana conserva una copia pendiente en el navegador y reintenta al volver internet. Esto ayuda en un dispositivo, pero no garantiza sincronización perfecta entre varias cajas al mismo tiempo.
- Cierre diario con resumen de caja e historial.
- Panel de administrador para revisar negocios y vencimientos de suscripción.
- Instalable como PWA.

## Uso

1. Crea la cuenta del negocio.
2. Agrega o importa productos con código, stock, precio, costo y vencimiento si aplica.
3. Abre la caja con el dinero inicial.
4. Escanea o toca productos para armar el carrito y cobra.
5. Registra clientes, abonos, compras a proveedores y gastos.
6. Haz el arqueo y cierra el día para guardar el reporte en el historial.

La aplicación publicada está en GitHub Pages y usa Firebase Authentication y Cloud Firestore para las cuentas y los datos de cada negocio. Los datos nuevos se guardan como campos adicionales del documento existente de cada negocio para mantener compatibilidad.

## Suscripción mensual

- **Plan Tienda:** USD 9.99/mes, pensado para tiendas pequeñas con una caja principal.
- **Plan Minimarket:** USD 14.99/mes, pensado para minimarkets con más productos y movimiento diario.
- Las cuentas nuevas inician con `plan: 'prueba'` y 30 días de acceso. Los negocios antiguos sin campo `plan` se tratan como prueba hasta que el administrador confirme otro plan.
- El dueño ve su plan, vencimiento y estado en **Mi suscripción**. El modo cajero no ve esa sección.
- Elegir un plan abre WhatsApp con el negocio, plan, precio y vencimiento actual. No hay pago automático ni datos bancarios en la app: el cliente paga por el medio acordado, envía el comprobante por WhatsApp y el administrador confirma/activa el plan.
- La renovación suma desde la fecha posterior entre hoy y el vencimiento actual. Por ejemplo, si hoy es 2026-12-10 y vence el 2026-12-15, renovar 30 días deja el vencimiento el 2027-01-14; si ya venció, suma desde hoy.
- Después del vencimiento hay **3 días de gracia**. Por ejemplo, si vence el 2026-12-15, la app sigue usable el 16, 17 y 18 con aviso urgente, y se pausa el 2026-12-19.
- El panel de administrador distingue negocios activos, por vencer, en gracia y bloqueados; permite cambiar el plan y renovar 30, 90 o 365 días con la misma regla de no perder días.
