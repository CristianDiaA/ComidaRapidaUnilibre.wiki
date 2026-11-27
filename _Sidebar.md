# Requisitos

## Funcionales
|Código|Descripción|
|-|-|
|RF-01|El sistema debe permitir registrar, listar y consultar los productos disponibles en el menú con su precio base y descripción.|
|RF-02|El sistema debe permitir añadir una o varias adiciones opcionales a un plato o bebida, recalculando automáticamente el precio total del ítem.|
|RF-03|El sistema debe permitir armar un combo paso a paso seleccionando sus componentes, calculando el precio final del combo|
|RF-04|El sistema debe permitir crear un pedido asociando uno o más productos individuales, productos personalizados y/o combos, mostrando el subtotal por ítem y el total general.|
|RF-05|El sistema debe permitir actualizar el estado de un pedido a lo largo de su ciclo de vida.|
|RF-06|Cuando un pedido cambie de estado, el sistema debe notificar automáticamente a cocina, caja y mesero con el mensaje correspondiente a su rol.|
|RF-07|El sistema debe permitir visualizar la lista de pedidos registrados, su detalle de productos y su estado actual.|


## No funcionales
|Código|Descripción|
|-|-|
|RNF-01|El sistema debe desarrollarse en Java y organizarse en paquetes con responsabilidades claras|
|RNF-02|El diseño debe permitir agregar nuevas adiciones, nuevos componentes de combo o nuevos observadores modificando la menor cantidad posible de código existente|
|RNF-03|El código fuente debe gestionarse en un repositorio Git con historial de commits verificables de todos los integrantes del grupo y un archivo "README" con instrucciones de compilación y ejecución.|