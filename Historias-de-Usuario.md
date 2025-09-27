HU-1 : Como comerciante quiero publicar remates de comida cercanas a su fecha de vencimiento para evitar que se boten.
* CA1: Dado un comerciante que tiene alimentos por vencer, cuando presione el botón de "Agregar Producto", entonces lo direccionará a un formulario.
* CA2: Dado un comerciante que llenó el formulario del producto, cuando presione el botón "Subir Producto", entonces el sistema crea la publicación y muestra un mensaje de confirmación.

HU-2: Yo como consumidor quiero poder recibir una notificación sobre productos en oferta para poder comprarlos al mejor precio posible.
* CA1: Dado que el cliente ha activado las notificaciones del navegador, cuando haya un producto en oferta solamente por algunas horas del día, entonces recibirá una notificacion web o un correo electronico de alerta sobre el producto en cuestión.
* CA2: Dado que el cliente haya recibido la notificacion, cuando haga clic en la notificacion o enlace de la alerta, entonces debera redirigir al cliente a la pagina web y  a la pagina del producto señalado.

HU-3: Como consumidor quiero visualizar la cantidad de kg rescatados para tener una perspectiva más clara de mis compras.
* CA1: Dado un consumidor que esté comprando, cuando la compra haya finalizado, se le mostrará un resumen con los kg e información relevante de dicha compra.
* CA2: Dado un consumidor que haya hecho al menos una compra, cuando vaya a su perfil, entonces verá los kg totales que ha rescatado e información relevante.

HU-4: Como consumidor, quiero ver el estado en que se encuentra cada lote para saber si éste se encuentra disponible y cuanto tiempo tengo para reservarlo.
* CA1: Dado un consumidor que este en la seccion de "Detalles" de un lote o producto, cuando el estado del lote cambia, entonces el sistema debe actualizar automáticamente la etiqueta y mostrando la disponibilidad actual.
* CA2: Dado un lote que ha sido reservado temporalmente y tiene un plazo de pago, cuando otro cliente accede a la pagina de ese lote, entonces debe mostrar un estado de "No disponible".

HU-5: Como consumidor quiero reservar lotes/remates de comida para aprovechar las ofertas existentes.
* CA1: Dado un consumidor que esté visualizando ofertas, al presionar el botón "Añadir al Carrito" en el producto seleccionado, entonces se añadirá el lote/remate a su carrito.
* CA2: Dado un consumidor que haya agregado todo lo que necesita al carrito, cuando presione el botón "Confirmar" dentro del carrito, entonces procederá al método de pago.
* CA3: Dado un consumidor que esté realizando el pago, cuando haya finalizado con éxito el pago, entonces mostrará un mensaje de confirmación de la compra.

HU-6: Como consumidor, quiero retirar los lotes comprados, para disminuir la huella de carbono.
* CA1: Dado un consumidor haya comprado, cuando haya recibido la confirmación de compra, entonces se le mostrará la ubicación de retiro.
* CA2: Dado un consumidor haya comprado, cuando haya recibido la confirmación de compra, entonces recibirá un correo con la información y ubicación de retiro.

HU-7: Como consumidor, quiero poder buscar y filtrar productos, para encontrar rapidamente lo que necesito.
* CA1:  Dado un consumidor que se encuentra en la pagina de exploracion, cuando selecciono una cateforia y un rango de precio, entonces solo deben mostrar los productos que cumplen ambos criterios.
* CA2: Dado un consumidor que coloque un punto de referencia, cuando active el filtro de "Cercanía", entonces el sistema debe mostrar los lotes que se encuentren más cercanos al punto de referencia.

HU-8: Como comerciante quiero cambiar el estado de mis productos para mantener a mis clientes informados.
* CA1: Dado un comerciante que tenga productos subidos, cuando ingrese a sus detalles, entonces podrá seleccionar el estado en el que se encuentra.
* CA2: Dado un comerciante que haya seleccionado un estado, cuando confirme la modificación, entonces se actualizará el estado del producto.

HU-9: Como consumidor, quiero recibir recomendaciones de productos personalizadas en base a mis preferencias para encontrar ofertar de productos que sean de mis gustos.
* CA1: Dado un consumidor que tiene cierto tipo de preferencias, cuando vaya a la seccion de recomendaciones, entonces el sistema debe agregar todos los productos que coincidan con esas preferencias.
* CA2: Dado un consumidor que tiene cierto tipo de preferencias, cuando vaya a la seccion de recomendaciones, entonces el sistema debe mostrar de forma descendente los productos que tengan mayor coincidencia con las preferencias del  consumidor.

HU-10: Como consumidor, quiero retirar mi pedido confirmando a través de un PIN, para evitar fraudes.
* CA1: Dado un consumidor que haya comprado, cuando haya recibido la confirmación de compra, entonces se le mostrará un PIN con el que podrá retirar.
* CA2: Dado un consumidor que haya comprado, cuando haya recibido la confirmación de compra, entonces recibirá un correo con el PIN para retirar.

HU-11: Como consumidor, quiero pagar mediane mi tarjeta de credito/debito para hacer el proceso mucho mas agil y rapido.
* CA1: Dado un consumidor, cuando vaya a pagar, entonces le saldra la opción de poder pagar con tarjeta de credito/debito
* CA2: Dado un consumidor, cuando coloque la opción de pagar con tarjeta, entonces se le pedirán los datos de la tarjeta requeridos.

HU-12: Como consumidor, quiero cancelar un lote comprado, para tener oportunidad de arrepentirme.
* CA1: Dado un consumidor que haya comprado y aún no retira, cuando vaya al detalle de la compra, entonces aparecerá un botón de "Cancelar Pedido"
* CA2: Dado un consumidor que haya comprado y aún no retira, cuando presione el botón "Cancelar Pedido" y confirme esta acción, entonces se le devolverá el 60% de su dinero y el producto aparecerá como disponible nuevamente.
