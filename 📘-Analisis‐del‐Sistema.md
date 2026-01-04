# 📘 Análisis del Sistema

## 1. Introducción

FoodFlow POS es un sistema de punto de venta (POS) para restaurantes que permite la gestión integral de pedidos, mesas, pagos e inventario.
El sistema está orientado principalmente a escenarios **dine-in** y **takeout**, permitiendo además que los clientes **reserven mesas** al momento de realizar un pedido.

El sistema soporta múltiples roles y controla el acceso a las funcionalidades mediante autenticación y autorización por rol.

---

## 2. Actores del Sistema

| Actor      | Descripción |
|-----------|------------|
| Cliente   | Consulta el menú, realiza pedidos y puede reservar mesa |
| Mesero   | Gestiona mesas, sesiones y crea órdenes manuales |
| Cocinero | Prepara pedidos y gestiona su estado |
| Cajero   | Procesa pagos, emite recibos y realiza el cierre de caja |
| Admin    | Administra usuarios, productos, categorías, inventario y reportes |

---

## 3. Diagramas de Casos de Uso

El siguiente diagrama representa las interacciones principales entre los actores y el sistema FoodFlow POS.

![Diagrama de Casos de Uso](https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/docs/DIagrama%20de%20casos%20de%20uso.png)

**Observaciones:**
- El cliente puede crear pedidos desde el menú digital.
- Durante el proceso de pedido, el cliente puede **reservar una mesa** de forma opcional.
- Los pedidos pasan por cocina y caja según el flujo operativo del restaurante.

---

## 4. Modelo de Clases del Dominio

El modelo de clases describe las entidades principales del dominio y sus relaciones.

![Modelo de Clases del Dominio](https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/docs/Diagrama%20clases%20de%20dominio.png)

**Aspectos clave:**
- Uso de `OrderItem` con **snapshots** para preservar históricos.
- Manejo de **ServiceSession** para pedidos en mesa.
- Separación entre `Order` y `Sale`.
- Uso extensivo de enumeraciones para estados y roles.

---

## 5. Modelo de Interfaz de Usuario

El sistema cuenta con una interfaz web desarrollada con Vaadin Flow.
El siguiente diagrama muestra las pantallas principales y su navegación.

```mermaid
flowchart TB
  Login["/login\nLoginView\n- LoginForm\n- Link Register"] --> Menu["/\nMenuView (Cliente)\n- Grid productos\n- Filtro/busqueda\n- Carrito"]
  Register["/register\nRegisterView"] --> Login

  Menu --> Detalle["Detalle producto"]
  Menu --> Carrito["Carrito"]
  Carrito --> Checkout["Checkout\nConfirmar pedido"]

  Checkout --> ClienteHist["/pedidos-cliente\nHistorial"]
  ClienteHist --> Track["Estado del pedido"]

  Mesas["/mesas\nDashboardMesasView"] --> CrearOrden["/crear-orden"]
  CrearOrden --> Cocina["/cocina"]
  Cocina --> Caja["/admin/caja"]

  MainLayout["MainLayout"] --- Menu
  MainLayout --- Mesas
