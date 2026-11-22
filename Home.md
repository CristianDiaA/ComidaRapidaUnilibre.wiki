# Sistema de pedidos para restaurante de comida rápida

Proyecto desarrollado en Java que implementa un sistema de pedidos para un restaurante de comida rápida con atención en mostrador, permitiendo al cajero tomar pedidos con productos en combos, aplicar promociones según el día, y mantener informadas a cocina, caja y entrega sobre el estado de cada pedido. El sistema carga el menú desde archivos de configuración, por lo que se pueden agregar productos, adiciones, combos y promociones sin modificar el código, y al finalizar la jornada genera el cierre de caja diario con su reporte de ventas.

## Componentes técnicos

* Lenguaje: Java
* Gestión del proyecto: Maven
* Pruebas unitarias: JUnit
* Paradigma: Programación Orientada a Objetos (POO)
* Encapsulamiento
* Herencia
* Polimorfismo
* Abstracción
* Aplicación de principios SOLID (en especial abierto/cerrado)
* Patrones de diseño:
  * Decorator: adiciones opcionales sobre los productos
  * Builder: armado de combos paso a paso
  * Factory Method: creación de productos a partir del menú configurable
  * Observer: avisos a cocina, caja y entrega al cambiar el estado del pedido
  * Strategy: promociones por horario o día

**Desarrollado por:** Cristian David Diaz Alarcon, Shara Liney Moreno Moreno, Jefferson Stiven Rios Castillo.
**Asesorado por:** Claudia Marcela Cifuentes Velásquez
**Versión:** 1.0
**Fecha:** Noviembre 2026
