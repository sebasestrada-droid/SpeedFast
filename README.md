# 🚚 SpeedFast — Sistema de Gestión de Entregas

Sistema de gestión de entregas desarrollado en **Java**, diseñado para administrar distintos tipos de pedidos y aplicar conceptos fundamentales de la **Programación Orientada a Objetos (POO)**.

El proyecto forma parte de una actividad académica enfocada en el uso de **abstracción, herencia, polimorfismo e interfaces**, buscando construir un sistema modular, reutilizable y fácil de mantener.

---

## 📋 Descripción del proyecto

**SpeedFast** permite gestionar diferentes tipos de pedidos dentro de un sistema de entregas. Cada pedido posee características y comportamientos propios según su categoría, manteniendo al mismo tiempo una estructura común.

El sistema contempla tres tipos de pedidos:

- 🍔 **Pedido de comida:** asociado a un restaurante y con reglas propias para calcular su tiempo de entrega.
- 📦 **Pedido de encomienda:** considera características como peso y fragilidad.
- ⚡ **Pedido Express:** utiliza reglas especiales para entregas prioritarias.

Además, el sistema permite realizar la reserva de pedidos, asignar repartidores de manera automática o manual, calcular tiempos estimados, despachar pedidos, cancelar envíos y consultar el historial de entregas.

---

## 🎯 Objetivo

El objetivo principal es desarrollar una solución que permita demostrar la aplicación práctica de los principios de **Programación Orientada a Objetos**, utilizando una estructura que facilite la reutilización del código y la separación de responsabilidades.

El diseño busca que cada tipo de pedido pueda implementar sus propias reglas sin modificar el funcionamiento general del sistema.

---

## 🧠 Principios de Programación Orientada a Objetos

### 🔹 Abstracción

La clase abstracta `Pedido` define los atributos y comportamientos comunes de todos los pedidos.

También establece métodos abstractos, como:

```java
calcularTiempoEntrega()
asignarRepartidor()
