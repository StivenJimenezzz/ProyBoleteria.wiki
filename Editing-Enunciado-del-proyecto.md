# Sistema de Boletería para Eventos

## Descripción del Proyecto

Stiven es un organizador de eventos muy dedicado que en los últimos años se ha encargado de planificar conciertos, conferencias y presentaciones teatrales en su ciudad. Con el crecimiento de su emprendimiento, ha empezado a notar un problema constante: el manejo manual de la venta de boletas se ha vuelto desordenado y poco práctico. Muchas veces pierde el control de cuántas entradas ha vendido, qué zonas todavía tienen disponibilidad y, en algunos eventos importantes, incluso ha ocurrido sobreventa de boletos. Esto ha generado molestias entre los asistentes y ha afectado la imagen de su negocio.

Para resolver esta situación, un amigo le sugirió crear un sistema digital que le permita automatizar y administrar de manera más eficiente todo el proceso de venta de entradas.

Stiven necesita una plataforma donde él y su equipo puedan crear y administrar eventos de forma sencilla. Para cada evento es necesario guardar información como el nombre, la fecha, la hora, el lugar donde se realizará y el patrocinador. También debe poder definir la cantidad de boletas disponibles por zonas, asignando precios específicos para cada una: zona A con un valor de 200 por boleta, zona B con un valor de 100 y zona C con un valor de 50.

El sistema debe permitir registrar nuevos eventos en cualquier momento, pero también debe ofrecer la posibilidad de modificar la información o cancelar un evento si se presenta alguna situación que lo requiera.

Cuando los usuarios ingresen al sistema, Stiven quiere que puedan visualizar un listado claro de los eventos disponibles, mostrando información actualizada sobre la cantidad de boletas restantes en cada zona (RF-05: Listar Eventos Disponibles). Desde esta sección, los usuarios podrán seleccionar un evento e iniciar el proceso de compra.

Durante la compra, el sistema deberá registrar datos como el nombre del comprador, su número de identificación, la zona elegida y la cantidad de boletas solicitadas, teniendo en cuenta que el máximo permitido será 10 boletas por compra. Además, los usuarios podrán adquirir entradas de diferentes zonas dentro de la misma transacción (RF-02: Comprar Boletas).

Una vez realizada la solicitud de compra, las boletas quedarán en estado “reservado” durante un período de 24 horas. Este tiempo deberá poder configurarse mediante un archivo de propiedades del sistema. Si el pago no se reporta dentro de ese plazo, el sistema liberará automáticamente las boletas para que puedan ser compradas nuevamente por otros usuarios (RF-02: Condiciones).

Stiven también necesita que los compradores puedan registrar sus pagos. Para esto, el sistema deberá permitir ingresar el número de identificación del comprador y el número del comprobante de pago. Luego, el sistema verificará que el usuario exista y que el valor pagado corresponda al total de las boletas reservadas. Si la información es correcta, el estado de las boletas cambiará a “pagadas” (RF-03: Reportar Pago).

Para mantener informados a los asistentes, Stiven quiere que cada usuario pueda consultar el historial de sus compras. En esta sección se deberán mostrar detalles como el nombre del evento, la cantidad de boletas adquiridas, las ubicaciones específicas, el valor total pagado, el estado de la compra (Reservada, Pagada o Cancelada por falta de pago) y la fecha del evento. Esta información debe aparecer ordenada desde la compra más reciente hasta la más antigua (RF-04: Consultar Compras Realizadas).

Con toda esta información, Stiven también desea que el sistema permita realizar diferentes búsquedas y consultas, entre ellas:

-Buscar eventos disponibles utilizando una parte del nombre del evento.

-Consultar la disponibilidad de boletas por zona para un evento específico.

-Buscar compras realizadas utilizando el nombre del comprador o su número de identificación.

-Visualizar reportes de ventas totales por evento y también por zona.