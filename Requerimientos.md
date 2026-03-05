## Requerimientos Funcionales

| Código | Descripción | Rol | Usuario Funcional |
|------|-------------|------|-------------------|
| RQ-01 | El sistema debe permitir al administrador crear eventos registrando nombre, fecha, hora, lugar, patrocinador y número de boletas disponibles por zona (A, B y C). Cada zona tendrá un precio definido: Zona A = 200, Zona B = 100 y Zona C = 50. | @StivenJimenez | Administrador |
| RQ-02 | El sistema debe permitir a los usuarios comprar boletas para un evento seleccionando la zona, la cantidad de entradas (máximo 10) y el método de pago (tarjeta de crédito, débito o PSE). El sistema deberá registrar el nombre y número de identificación del comprador. | @StivenJimenez| Usuario |
| RQ-03 | El sistema debe permitir a los usuarios reportar el pago de las boletas reservadas ingresando su número de identificación y el número de comprobante de pago. Si el valor coincide con el total de la compra, las boletas pasarán al estado de pagadas. | @StivenJimenez | Usuario |
| RQ-04 | El sistema debe permitir a los usuarios consultar el historial de sus compras mostrando información como nombre del evento, número de boletas, ubicaciones, valor total, estado de la compra (reservada, pagada o cancelada) y fecha del evento. | @StivenJimenez | Usuario |
| RQ-05 | El sistema debe permitir visualizar un listado de eventos disponibles mostrando nombre del evento, fecha y cantidad de boletas disponibles por zona para facilitar la reserva de entradas. | @StivenJimenez | Usuario |