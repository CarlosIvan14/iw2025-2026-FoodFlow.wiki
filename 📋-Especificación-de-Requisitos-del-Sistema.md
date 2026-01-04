# 📋 02 Especificación de Requisitos del Sistema - FoodFlow POS

## 1. Introducción

### 1.1 Propósito del Documento

El propósito de este documento es describir de forma detallada los requisitos funcionales y no funcionales del **FoodFlow POS** (Sistema de Punto de Venta e Inventario para Restaurantes). Estos requisitos servirán como base para el diseño, desarrollo y validación del software, asegurando que se cumplan los lineamientos técnicos definidos por el proyecto.

### 1.2 Alcance del Sistema

FoodFlow POS es un sistema integral de gestión para restaurantes de comida rápida que permite automatizar operaciones diarias incluyendo:

- Gestión de ventas y caja
- Control de inventario y productos
- Administración de pedidos locales y a domicilio
- Menú digital consultable
- Gestión de mesas y sesiones de servicio
- Reportes y análisis de negocio

El sistema está desarrollado con:
- **Frontend**: Vaadin 24+ (Server-Side Rendering)
- **Backend**: Spring Boot 6
- **Base de Datos**: PostgreSQL/MySQL
- **Java**: 17+

**Actores principales**: Administrador, Mesero, Cocinero, Cajero, Repartidor, Cliente

### 1.3 Definiciones y Siglas

| Término/Sigla | Definición |
|---|---|
| POS | Punto de Venta |
| UI/UX | Interfaz de Usuario / Experiencia de Usuario |
| DBMS | Sistema de Gestión de Base de Datos |
| CRUD | Create, Read, Update, Delete |
| RF | Requisito Funcional |
| RNF | Requisito No Funcional |
| RN | Regla de Negocio |
| SSR | Server-Side Rendering |
| JWT | JSON Web Token |
| REST | Transferencia de Estado Representacional |

---

## 2. Descripción General

### 2.1 Perspectiva del Producto

FoodFlow POS es un sistema open-source desarrollado como parte de un startup enfocado en soluciones de gestión para pequeños y medianos restaurantes. El sistema está compuesto por:

- **Backend**: Servicio REST en Spring Boot con autenticación JWT
- **Frontend**: Aplicación Vaadin con SSR para máxima compatibilidad
- **Base de Datos**: Relacional (PostgreSQL/MySQL) con ORM JPA/Hibernate
- **Arquitectura**: Capas (UI → Controllers → Services → Repositories → Domain)

### 2.2 Funcionalidades Principales

1. **Gestión de Usuarios y Roles** - Control de acceso basado en roles (ADMIN, MESERO, COCINERO, REPARTIDOR, CAJERO, CLIENTE)
2. **Gestión de Productos e Inventario** - CRUD de productos, categorías e ingredientes
3. **Registro y Seguimiento de Ventas** - Generación de ventas, tickets y reportes
4. **Gestión de Pedidos** - Pedidos locales y a domicilio con trazabilidad
5. **Control de Mesas** - Visualización y estado de mesas (LIBRE, OCUPADA, RESERVADA)
6. **Menú Digital** - Catálogo de productos consultable desde navegador/QR
7. **Control de Caja** - Apertura/cierre de caja y reconciliación
8. **Análisis del Negocio** - Dashboard con reportes de ventas, utilidades y tendencias
9. **Gestión de Pagos** - Soporte para múltiples métodos de pago (EFECTIVO, TARJETA, TRANSFERENCIA, VOUCHER)

### 2.3 Restricciones Técnicas

- Sistema debe ejecutarse en Java 17 o superior
- Base de datos PostgreSQL 12+ o MySQL 8+
- Navegadores modernos: Chrome, Edge, Firefox (versiones recientes)
- Autenticación mediante Spring Security + JWT
- Control de acceso basado en roles (RBAC)
- Conexión a internet estable requerida

---

## 3. Requisitos Funcionales (RF)

| Código | Requisito | Descripción | Actor Principal |
|---|---|---|---|
| **RF-01** | **Gestión de Usuarios** | Crear, editar, visualizar y eliminar usuarios con roles asignados (ADMIN, MESERO, COCINERO, REPARTIDOR, CAJERO, CLIENTE) | Administrador |
| **RF-02** | **Inicio de Sesión** | Autenticación mediante correo/usuario y contraseña con soporte para múltiples roles | Todos |
| **RF-03** | **Recuperación de Contraseña** | Envío de enlace de recuperación por correo electrónico | Todos |
| **RF-04** | **Gestión de Productos** | CRUD completo: crear, editar, eliminar y visualizar productos con nombre, descripción, precio (BigDecimal), stock e imagen | Administrador |
| **RF-05** | **Gestión de Categorías** | Crear categorías de productos y asignar productos a categorías | Administrador |
| **RF-06** | **Control de Inventario** | Actualización automática de stock al registrar ventas o pedidos; validación de stock insuficiente | Administrador / Mesero |
| **RF-07** | **Gestión de Ingredientes** | CRUD de ingredientes con costo unitario, unidad de medida y stock actual | Administrador |
| **RF-08** | **Registro de Ventas** | Crear ventas (Sales) calculando totales, aplicando descuentos, con generación de ticket único | Mesero / Cajero |
| **RF-09** | **Detalle de Venta** | Registrar líneas de venta (Sales Items) con producto, precio unitario (snapshot), cantidad y comentarios | Sistema |
| **RF-10** | **Gestión de Pedidos** | Crear, modificar y actualizar pedidos con estados (PENDIENTE, EN_PREPARACIÓN, LISTO, EN_CAMINO, ENTREGADO, CANCELADO, PAGADO) | Mesero / Cocinero |
| **RF-11** | **Líneas de Pedido** | Agregar productos a pedidos con cantidad, precio unitario y comentarios especiales | Mesero |
| **RF-12** | **Gestión de Mesas** | Crear, visualizar y actualizar estado de mesas (LIBRE, OCUPADA, RESERVADA) con posición en plano (x, y) | Administrador / Mesero |
| **RF-13** | **Sesiones de Servicio** | Abrir y cerrar sesiones de servicio asociadas a mesas y meseros | Mesero |
| **RF-14** | **Menú Digital** | Catálogo consultable desde navegador/QR con productos activos, categorías e imágenes | Cliente |
| **RF-15** | **Pedidos a Domicilio** | Registrar dirección completa, contacto y seguimiento de entregas | Mesero / Repartidor |
| **RF-16** | **Gestión de Direcciones** | CRUD de direcciones de clientes (calle, número, complemento, ciudad, estado, CP, país) | Sistema |
| **RF-17** | **Procesamiento de Pagos** | Registrar pagos con método (EFECTIVO, TARJETA, TRANSFERENCIA, VOUCHER, OTRO) y estado (APROBADO, PENDIENTE, FALLIDO, REEMBOLSADO) | Cajero |
| **RF-18** | **Historial de Pedidos** | Visualizar historial completo de pedidos con filtros por fecha, cliente y estado | Cliente / Administrador |
| **RF-19** | **Reportes de Ventas** | Generar reportes diarios, semanales y mensuales de ventas totales, productos más vendidos y tendencias | Administrador |
| **RF-20** | **Reportes de Inventario** | Generar reportes de stock disponible, productos bajos de stock y rotación | Administrador |
| **RF-21** | **Control de Caja** | Apertura/cierre de caja con reconciliación de efectivo y movimientos | Administrador / Cajero |
| **RF-22** | **Cierre de Caja Diario** | Sistema requiere cierre de caja al finalizar operaciones del día | Administrador / Cajero |
| **RF-23** | **Dashboard de Análisis** | Visualización de gráficas de ventas, utilidades, productos más vendidos y KPIs del negocio | Administrador |
| **RF-24** | **Gestión de Roles y Permisos** | Asignar permisos granulares a roles según funcionalidades del sistema | Administrador |
| **RF-25** | **Auditoría de Cambios** | Registro de cambios en datos críticos (precios, stock, usuarios) con timestamp y usuario | Sistema |

---

## 4. Requisitos No Funcionales (RNF)

| Código | Requisito | Descripción | Tipo |
|---|---|---|---|
| **RNF-01** | **Rendimiento** | Las respuestas del sistema no deben exceder 2 segundos en operaciones normales (lectura/escritura) | Rendimiento |
| **RNF-02** | **Disponibilidad** | Sistema disponible 99% del tiempo durante horario de operación (excluyendo mantenimiento) | Disponibilidad |
| **RNF-03** | **Seguridad Autenticación** | Autenticación mediante Spring Security + JWT con tokens de corta duración | Seguridad |
| **RNF-04** | **Seguridad Autorización** | Control de acceso basado en roles (RBAC) con validación en cada endpoint | Seguridad |
| **RNF-05** | **Encriptación de Contraseñas** | Contraseñas almacenadas con algoritmo BCrypt o similar | Seguridad |
| **RNF-06** | **HTTPS** | Comunicación cifrada mediante HTTPS/TLS en producción | Seguridad |
| **RNF-07** | **Validación de Datos** | Validación de entrada en cliente y servidor para prevenir inyecciones SQL, XSS y CSRF | Seguridad |
| **RNF-08** | **Escalabilidad Horizontal** | Arquitectura preparada para escalado horizontal (sin estado en servidores de aplicación) | Arquitectura |
| **RNF-09** | **Extensibilidad** | Arquitectura modular permitiendo agregar nuevos módulos (facturación, reservas, etc.) | Arquitectura |
| **RNF-10** | **Mantenibilidad** | Código bien documentado con estándares de codificación consistentes | Mantenimiento |
| **RNF-11** | **Usabilidad UI** | Interfaz clara, intuitiva, responsive y accesible (WCAG 2.1 AA) | Usabilidad |
| **RNF-12** | **Compatibilidad Navegadores** | Compatible con Chrome, Edge, Firefox y Safari versiones recientes | Compatibilidad |
| **RNF-13** | **Compatibilidad Dispositivos** | Responsive design funcional en desktop, tablet y mobile | Compatibilidad |
| **RNF-14** | **Recuperación de Fallos** | Sistema capaz de recuperarse de fallos de BD con reintentos automáticos | Confiabilidad |
| **RNF-15** | **Respaldo de Datos** | Backups automáticos diarios de la base de datos | Respaldo |
| **RNF-16** | **Tiempo de Carga** | Carga inicial de vistas < 1.5 segundos en conexión estándar | Rendimiento |

---

## 5. Reglas de Negocio

| Código | Regla | Descripción | Impacto |
|---|---|---|---|
| **RN-01** | Stock no negativo | No se permitirá registrar ventas o pedidos si el stock disponible es insuficiente | Critical |
| **RN-02** | Ticket obligatorio | Cada venta deberá generar automáticamente un ticket con folio único y fecha/hora | Critical |
| **RN-03** | Pedido con dirección | Los pedidos a domicilio deben incluir obligatoriamente dirección completa y teléfono | High |
| **RN-04** | Cierre de caja diario | El sistema requerirá cerrar caja al finalizar el día (antes de las 23:59) | High |
| **RN-05** | Una sesión por usuario | No se permitirá iniciar sesión con el mismo usuario en múltiples navegadores simultáneamente | Medium |
| **RN-06** | Precio snapshot en venta | El precio unitario en líneas de venta debe ser fijo (snapshot) aunque el producto cambie de precio | Critical |
| **RN-07** | Estados de pedido secuenciales | Los estados de pedido deben seguir un orden: PENDIENTE → EN_PREPARACIÓN → LISTO → (EN_CAMINO) → ENTREGADO | High |
| **RN-08** | Cancelación de pedido | Solo se pueden cancelar pedidos en estado PENDIENTE o EN_PREPARACIÓN | High |
| **RN-09** | Reembolso de efectivo | Los reembolsos solo pueden registrarse de pagos completados (APROBADO) | High |
| **RN-10** | Rol único por usuario | Un usuario puede tener solo un rol activo a la vez | Medium |
| **RN-11** | Mesero en sesión | Solo un mesero puede estar asignado a una mesa en una sesión activa | Medium |
| **RN-12** | Producto activo en venta | Solo productos marcados como activos pueden ser vendidos o incluidos en pedidos | Medium |
| **RN-13** | Inventario de ingredientes | Ingredientes se utilizan para ingredientes de productos (en funcionalidad futura) | Low |

---

## 6. Entidades del Sistema

### 6.1 Diagrama de Entidades Principales

```
User (Usuario)
├── Role: ADMIN, MESERO, COCINERO, REPARTIDOR, CAJERO, CLIENTE
├── 1:N → Address (Direcciones)
├── 1:N → Order (Pedidos)
├── 1:N → ServiceSession (Sesiones)
└── 1:N → Sale (Ventas)

Order (Pedido)
├── Status: PENDING, IN_PREPARATION, LISTO, ON_THE_WAY, DELIVERED, CANCELED, PAGADO
├── 1:N → OrderItem (Líneas)
├── M:1 → User (Cliente)
├── M:1 → Address (Dirección)
└── M:1 → ServiceSession (Sesión)

Product (Producto)
├── M:1 → Category (Categoría)
└── M:N → Ingredient (Ingredientes)

Payment (Pago)
├── Method: CASH, CARD, TRANSFER, VOUCHER, OTHER
├── Status: APPROVED, PENDING, FAILED, REFUNDED
└── M:1 → Sale (Venta)

TableSpot (Mesa)
└── State: FREE, OCCUPIED, RESERVED

ServiceSession (Sesión)
├── State: OPEN, CLOSED
├── M:1 → User (Mesero)
└── M:1 → TableSpot (Mesa)
```

---

## 7. Casos de Uso Detallados

### 7.1 CLIENTE

#### UC-C001: Registrarse
- **Descripción**: Cliente crea una cuenta en el sistema
- **Precondiciones**: Usuario no autenticado
- **Pasos**:
  1. Accede a formulario de registro
  2. Ingresa email, nombre, teléfono y contraseña
  3. Sistema valida datos
  4. Crea cuenta y envía confirmación por email
  5. Redirige a login
- **Postcondiciones**: Cuenta creada, usuario puede iniciar sesión

#### UC-C002: Ver Menú Digital
- **Descripción**: Cliente visualiza catálogo de productos
- **Precondiciones**: Usuario autenticado o anónimo
- **Pasos**:
  1. Accede a MenuView
  2. Visualiza categorías de productos
  3. Filtra por categoría
  4. Ve descripción, precio e imagen de cada producto
- **Postcondiciones**: Cliente visualiza menú disponible

#### UC-C003: Buscar/Filtrar Productos
- **Descripción**: Cliente busca productos específicos
- **Precondiciones**: Menú digital visible
- **Pasos**:
  1. Ingresa criterio de búsqueda (nombre, categoría, precio)
  2. Sistema filtra productos en tiempo real
  3. Muestra resultados coincidentes
- **Postcondiciones**: Productos filtrados mostrados

#### UC-C004: Ver Detalles de Producto
- **Descripción**: Cliente revisa información detallada de un producto
- **Precondiciones**: Producto visible en menú
- **Pasos**:
  1. Selecciona un producto
  2. Sistema muestra: nombre, descripción completa, precio, disponibilidad, imagen grande
  3. Cliente puede agregar al carrito
- **Postcondiciones**: Detalles visualizados

#### UC-C005: Gestionar Carrito
- **Descripción**: Cliente agrega/modifica productos en carrito
- **Precondiciones**: Productos disponibles
- **Pasos**:
  1. Agrega producto al carrito (cantidad)
  2. Visualiza carrito con total
  3. Puede modificar cantidades o eliminar productos
  4. Ve subtotal, impuestos y total final
- **Postcondiciones**: Carrito actualizado

#### UC-C006: Crear Pedido Online
- **Descripción**: Cliente realiza un pedido desde el menú digital
- **Precondiciones**: Carrito con productos, usuario autenticado
- **Pasos**:
  1. Selecciona tipo: "Local" o "Delivery"
  2. Si delivery → elige dirección de entrega
  3. Ingresa comentarios especiales
  4. Confirma pedido
  5. Sistema genera Order con estado PENDING
- **Postcondiciones**: Pedido creado, Order en BD
- **Flujos alternativos**: Stock insuficiente → Aviso al cliente

#### UC-C007: Seleccionar Método de Pago
- **Descripción**: Cliente elige cómo pagar
- **Precondiciones**: Pedido creado
- **Pasos**:
  1. Visualiza opciones: CASH, CARD, TRANSFER, VOUCHER
  2. Si CARD/TRANSFER: datos de pago
  3. Confirma método
- **Postcondiciones**: Método de pago seleccionado (solo delivery)

#### UC-C008: Elegir Dirección de Entrega
- **Descripción**: Cliente selecciona o crea dirección para delivery
- **Precondiciones**: Pedido tipo delivery
- **Pasos**:
  1. Visualiza direcciones guardadas
  2. Selecciona existente o crea nueva
  3. Ingresa: calle, número, complemento, ciudad, estado, CP, referencia
  4. Confirma
- **Postcondiciones**: Dirección asignada a Order

#### UC-C009: Ver Historial de Pedidos
- **Descripción**: Cliente consulta pedidos anteriores
- **Precondiciones**: Usuario autenticado con pedidos registrados
- **Pasos**:
  1. Accede a HistorialPedidosView
  2. Visualiza lista de pedidos (fecha, estado, total)
  3. Filtra por fecha o estado
  4. Selecciona pedido para ver detalles
- **Postcondiciones**: Historial mostrado

#### UC-C010: Ver Estado/Rastreo del Pedido
- **Descripción**: Cliente monitorea progreso de pedido
- **Precondiciones**: Pedido en estado ON_THE_WAY o DELIVERED
- **Pasos**:
  1. Selecciona pedido del historial
  2. Visualiza estado actual (PENDING, IN_PREPARATION, LISTO, ON_THE_WAY, DELIVERED)
  3. Ve fecha estimada de entrega
  4. Para delivery: visualiza ubicación del repartidor (si disponible)
- **Postcondiciones**: Estado actualizado en tiempo real

#### UC-C011: Ver Analytics/Reportes
- **Descripción**: Cliente consulta resumen de gastos
- **Precondiciones**: Usuario autenticado (Cliente)
- **Pasos**:
  1. Accede a AnalyticsView personal
  2. Visualiza: total gastado, número de pedidos, categoría favorita
  3. Filtra por período
- **Postcondiciones**: Datos personales mostrados

---

### 7.2 MESERO

#### UC-M001: Iniciar Sesión
- **Descripción**: Mesero accede al sistema
- **Precondiciones**: Usuario con rol MESERO registrado
- **Pasos**:
  1. Accede a LoginView
  2. Ingresa email y contraseña
  3. Sistema autentica y valida rol
  4. Redirige a menú principal
- **Postcondiciones**: Sesión abierta, acceso a vistas de mesero

#### UC-M002: Ver Mapa de Mesas
- **Descripción**: Mesero visualiza estado de todas las mesas
- **Precondiciones**: Mesero autenticado
- **Pasos**:
  1. Accede a DashboardMesasView
  2. Visualiza plano con mesas (posición x, y)
  3. Cada mesa muestra: código, capacidad, estado (LIBRE, OCUPADA, RESERVADA)
  4. Código de color según estado
- **Postcondiciones**: Mapa de mesas mostrado en tiempo real

#### UC-M003: Abrir Sesión de Mesa
- **Descripción**: Mesero inicia sesión de servicio para una mesa
- **Precondiciones**: Mesa en estado LIBRE
- **Pasos**:
  1. Selecciona mesa en DashboardMesasView
  2. Sistema crea ServiceSession (estado OPEN)
  3. Asigna mesero a la sesión
  4. Cambia estado de mesa a OCUPADA
  5. Abre orden vacía asociada
- **Postcondiciones**: ServiceSession creada, mesa OCUPADA

#### UC-M004: Crear Orden Manual
- **Descripción**: Mesero crea pedido de cliente presencial
- **Precondiciones**: Sesión de mesa abierta
- **Pasos**:
  1. Toma pedido verbal del cliente
  2. Accede a CrearOrdenView
  3. Selecciona mesa/sesión
  4. Agrega líneas de pedido (productos, cantidad, comentarios)
  5. Calcula total
  6. Confirma orden → estado PENDING
- **Postcondiciones**: Order creada con OrderItems

#### UC-M005: Agregar Nota al Pedido
- **Descripción**: Mesero agrega comentarios especiales
- **Precondiciones**: Orden creada
- **Pasos**:
  1. En CrearOrdenView, selecciona línea de pedido
  2. Ingresa comentario (ej: "Sin cebolla", "Extra picante")
  3. Sistema guarda en OrderItem.comment
- **Postcondiciones**: Comentario registrado

#### UC-M006: Enviar Pedido a Cocina
- **Descripción**: Mesero envía orden a preparación
- **Precondiciones**: Orden con líneas de pedido
- **Pasos**:
  1. En CrearOrdenView, selecciona "Enviar a Cocina"
  2. Sistema cambia Order.status → IN_PREPARATION
  3. Notifica a CocinaView
  4. Marca pedido en cocina como pendiente
- **Postcondiciones**: Orden en preparación, visible en cocina

#### UC-M007: Ver Pedidos Pendientes
- **Descripción**: Mesero visualiza órdenes activas de su mesa
- **Precondiciones**: Sesión de mesa activa
- **Pasos**:
  1. Visualiza lista de órdenes abiertas en mesa
  2. Muestra: productos, cantidad, estado (PENDING, IN_PREPARATION, LISTO)
  3. Actualización en tiempo real
- **Postcondiciones**: Pedidos mostrados

#### UC-M008: Cerrar Sesión de Mesa
- **Descripción**: Mesero finaliza servicio en mesa
- **Precondiciones**: Sesión activa, todas las órdenes pagadas
- **Pasos**:
  1. Selecciona mesa en DashboardMesasView
  2. Sistema valida que no haya órdenes PENDING
  3. Cierra ServiceSession (estado CLOSED)
  4. Cambia mesa a estado LIBRE
  5. Calcula total de sesión
- **Postcondiciones**: Sesión cerrada, mesa disponible

---

### 7.3 COCINERO

#### UC-K001: Ver Pedidos Pendientes
- **Descripción**: Cocinero visualiza órdenes a preparar
- **Precondiciones**: Cocinero autenticado
- **Pasos**:
  1. Accede a CocinaView
  2. Visualiza lista de órdenes con estado IN_PREPARATION
  3. Ve: número de orden, cliente, productos (cantidad, comentarios)
  4. Ordena por prioridad (tiempo)
- **Postcondiciones**: Órdenes mostradas

#### UC-K002: Marcar en Preparación
- **Descripción**: Cocinero indica que comienza a preparar
- **Precondiciones**: Orden en estado PENDING desde cocina
- **Pasos**:
  1. Selecciona orden de la lista
  2. Hace clic "Marcar en Preparación"
  3. Sistema actualiza Order.status → IN_PREPARATION
  4. Orden desaparece de "Nuevas" y aparece en "En Preparación"
- **Postcondiciones**: Orden marcada como en preparación

#### UC-K003: Marcar Pedido Listo
- **Descripción**: Cocinero indica que orden está lista
- **Precondiciones**: Orden en IN_PREPARATION
- **Pasos**:
  1. Termina de preparar productos
  2. Selecciona orden
  3. Hace clic "Marcar Listo"
  4. Sistema actualiza Order.status → LISTO
  5. Notifica al mesero (AlertNotification)
  6. Orden aparece en "Listas para servir"
- **Postcondiciones**: Orden lista para entregar

---

### 7.4 CAJERO

#### UC-CA001: Procesar Cobro
- **Descripción**: Cajero registra pago de orden
- **Precondiciones**: Orden lista (LISTO o ON_THE_WAY) o completada, cliente solicita pago
- **Pasos**:
  1. Accede a DashboardCajaView
  2. Selecciona orden a cobrar
  3. Visualiza total
  4. Selecciona método de pago: CASH, CARD, TRANSFER, VOUCHER, OTHER
  5. Si CARD: procesa transacción
  6. Confirma pago → crea Payment con status APPROVED
  7. Sistema actualiza Order.status → PAGADO
- **Postcondiciones**: Payment registrado, orden pagada
- **Flujos alternativos**: Pago fallido → status FAILED, reintenta

#### UC-CA002: Emitir Recibo PDF
- **Descripción**: Genera ticket de compra
- **Precondiciones**: Pago completado (extends UC-CA001)
- **Pasos**:
  1. Sistema genera PDF con:
     - Folio único (transactionId)
     - Fecha/Hora
     - Items de orden con precios
     - Subtotal, impuestos, total
     - Método de pago
  2. Imprime o envía al cliente
- **Postcondiciones**: Recibo generado

#### UC-CA003: Registrar Propina
- **Descripción**: Registra propina del cliente
- **Precondiciones**: Pago completado (extends UC-CA001)
- **Pasos**:
  1. Cajero pregunta propina
  2. Ingresa monto en DashboardCajaView
  3. Sistema actualiza Payment.tip
  4. Añade al total
- **Postcondiciones**: Propina registrada

#### UC-CA004: Cierre de Caja
- **Descripción**: Cajero cierra caja diaria
- **Precondiciones**: Final de turno, todas las órdenes procesadas
- **Pasos**:
  1. Accede a DashboardCajaView
  2. Visualiza resumen: total en caja, pagos registrados, propinas
  3. Realiza conteo físico de efectivo
  4. Compara con total registrado
  5. Registra diferencias (si las hay)
  6. Genera reporte de cierre
  7. Sistema bloquea nuevas transacciones hasta próximo día
- **Postcondiciones**: Caja cerrada, reporte generado

---

### 7.5 REPARTIDOR

#### UC-R001: Tomar Pedido Delivery
- **Descripción**: Repartidor selecciona pedido a entregar
- **Precondiciones**: Pedidos en estado LISTO asignados a delivery
- **Pasos**:
  1. Accede a vista de repartidor
  2. Visualiza lista de pedidos listos (LISTO, estado delivery)
  3. Selecciona pedido
  4. Confirma que recibió paquete
  5. Sistema actualiza Order.status → ON_THE_WAY
- **Postcondiciones**: Pedido asignado a repartidor

#### UC-R002: Marcar en Camino
- **Descripción**: Repartidor inicia entrega
- **Precondiciones**: Pedido tomado (ON_THE_WAY)
- **Pasos**:
  1. Confirma salida del restaurante
  2. Sistema registra timestamp de partida
  3. Inicia rastreo de ubicación (GPS si disponible)
  4. Notifica al cliente
- **Postcondiciones**: Rastreo activo

#### UC-R003: Marcar Entregado
- **Descripción**: Repartidor confirma entrega completada
- **Precondiciones**: Pedido en ON_THE_WAY
- **Pasos**:
  1. Llega a dirección de cliente
  2. Entrega paquete
  3. Obtiene firma/confirmación (si aplica)
  4. En sistema: hace clic "Marcar Entregado"
  5. Sistema actualiza Order.status → DELIVERED
  6. Registra timestamp de entrega
- **Postcondiciones**: Pedido entregado, finalizado

---

### 7.6 ADMINISTRADOR

#### UC-A001: Iniciar Sesión
- **Descripción**: Admin accede al sistema con credenciales
- **Precondiciones**: Usuario rol ADMIN registrado
- **Pasos**:
  1. LoginView
  2. Autentica con JWT
  3. Redirige a panel principal
- **Postcondiciones**: Sesión admin abierta

#### UC-A002: Gestionar Usuarios
- **Descripción**: Admin crea, edita, elimina usuarios
- **Precondiciones**: Admin autenticado
- **Pasos**:
  1. Accede a AdminUserView
  2. Ve lista de usuarios con roles (ADMIN, MESERO, COCINERO, CAJERO, REPARTIDOR, CLIENTE)
  3. CRUD: Crear usuario → asigna email, nombre, rol, contraseña
  4. Editar: modifica datos
  5. Eliminar: desactiva usuario
  6. Sistema registra auditoría
- **Postcondiciones**: Usuarios gestionados

#### UC-A003: Gestionar Categorías
- **Descripción**: Admin crea y modifica categorías de productos
- **Precondiciones**: Admin autenticado
- **Pasos**:
  1. Accede a AdminCategoryView
  2. CRUD: Crear, editar, eliminar categorías
  3. Cada categoría: nombre, descripción
- **Postcondiciones**: Categorías actualizadas

#### UC-A004: Gestionar Productos
- **Descripción**: Admin administra catálogo de productos
- **Precondiciones**: Admin autenticado
- **Pasos**:
  1. Accede a AdminProductView
  2. CRUD completo de Product:
     - Crear: nombre, descripción, precio (BigDecimal), stock, categoría, imagen
     - Editar: actualiza datos
     - Eliminar: marca como inactivo (soft delete)
  3. Carga imágenes a S3
- **Postcondiciones**: Productos en catálogo

#### UC-A005: Gestionar Inventario
- **Descripción**: Admin visualiza y ajusta niveles de stock
- **Precondiciones**: Admin autenticado
- **Pasos**:
  1. Accede a AdminInventarioView
  2. Ve todos los productos con stock actual
  3. Filtros: bajo stock, agotado, categoría
  4. Ajusta stock manualmente
  5. Sistema registra auditoría
- **Postcondiciones**: Stock actualizado

#### UC-A006: Ver Analytics/Reportes
- **Descripción**: Admin visualiza dashboards de negocio
- **Precondiciones**: Admin autenticado
- **Pasos**:
  1. Accede a AnalyticsAdminView
  2. Visualiza gráficas:
     - Ventas por día/mes
     - Productos más vendidos
     - Utilidades/ganancia
     - Comparativa períodos
  3. Filtra por fecha, categoría, tipo de pago
- **Postcondiciones**: Reportes generados

#### UC-A007: Control de Caja
- **Descripción**: Admin realiza cierre de caja diario
- **Precondiciones**: Admin autenticado, final del día
- **Pasos**:
  1. Accede a DashboardCajaView (vista admin)
  2. Ve resumen de todas las transacciones
  3. Valida cuadratura con pagos
  4. Registra cierre diario
  5. Sistema bloquea nuevas transacciones
- **Postcondiciones**: Caja cerrada, reporte guardado

---

## 8. Supuestos

- Los usuarios tienen acceso a conexión a internet estable
- Los restaurantes operan con al menos un punto de venta principal
- Los administradores tienen conocimientos básicos de informática
- Los usuarios disponen de dispositivos con navegadores modernos
- La base de datos está disponible en red interna o en la nube
- Se mantiene sincronización de reloj en servidores para JWT
- Los clientes pueden acceder a menú digital desde sus dispositivos móviles

---

## 9. Criterios de Aceptación

### 9.1 Criterios Técnicos

- ✅ Sistema registra una venta completa en < 30 segundos
- ✅ Menú digital accesible desde navegador móvil mediante QR
- ✅ Reportes de ventas muestran datos precisos con varianza < 0.1%
- ✅ Dashboard de análisis actualiza datos en < 5 segundos
- ✅ Tiempo de respuesta en login < 2 segundos
- ✅ Interfaz responsive en resoluciones 320px - 2560px
- ✅ Carga de vistas principales < 1.5 segundos

### 9.2 Criterios Funcionales

- ✅ Sistema permite realizar pedidos a domicilio con dirección y teléfono
- ✅ Sistema impide ventas sin stock disponible
- ✅ Cierre de caja reconcilia con pagos registrados
- ✅ Historial de pedidos muestra trazabilidad completa
- ✅ Reportes exportables a PDF/CSV
- ✅ Roles y permisos se aplican correctamente según RF-24
- ✅ JWT token expira correctamente sin afectar operaciones en curso

### 9.3 Criterios de Seguridad

- ✅ Contraseñas nunca se transmiten en texto plano
- ✅ SQL Injection imposible mediante validación de entrada
- ✅ XSS prevenido en todas las vistas
- ✅ CSRF tokens en formularios
- ✅ Auditoría registra cambios críticos

---

## 10. Requisitos Pendientes o en Evaluación

| Requisito | Estado | Prioridad | Notas |
|---|---|---|---|
| Integración Stripe/PayPal | Evaluación | Medium | Dependerá de versión 2.0 |
| Facturación Electrónica | Evaluación | High | Varía por país |
| IA para Inventario Inteligente | Evaluación | Low | Análisis predictivo de stock |
| App Móvil Nativa | Evaluación | Medium | Alternativa a web responsive |
| Multi-sucursal | Evaluación | High | Centralizar datos de varias mesas |
| Sistema de Reservas | Evaluación | Low | Integración con menú digital |
| Integraciones Externas (Uber Eats, etc.) | Evaluación | Medium | APIs de terceros |
| Notificaciones SMS | Evaluación | Low | Estado de pedidos |

---

## 11. Matriz de Trazabilidad

| RF | RNF | RN | Entidad | Vista | Actor |
|---|---|---|---|---|---|
| RF-01 | RNF-03,04 | RN-10 | User | AdminUserView | Admin |
| RF-04 | RNF-01 | RN-12 | Product | AdminProductView | Admin |
| RF-08 | RNF-01,02 | RN-01,02,06 | Sale | DashboardCajaView | Cajero |
| RF-10 | RNF-01 | RN-01,07,08 | Order | CrearOrdenView, CocinaView | Mesero, Cocinero |
| RF-14 | RNF-11,16 | RN-12 | Product | MenuView | Cliente |
| RF-23 | RNF-01,02 | N/A | Sale, Order | AnalyticsAdminView | Admin |

---

## 12. Validación de Requisitos

**Próximas Fases:**
1. Revisión y aprobación de requisitos con stakeholders
2. Refinamiento de RF/RNF basado en feedback
3. Prototipado de vistas críticas (MenuView, CocinaView)
4. Validación de performance en base de datos con datos de prueba
5. Testing de seguridad y penetración

---

**Versión**: 1.0  
**Fecha**: 04 de Enero de 2026  
**Proyecto**: FoodFlow POS  
**Autor**: Equipo de Desarrollo
