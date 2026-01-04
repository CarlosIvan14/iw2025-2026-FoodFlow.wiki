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

## 7. Casos de Uso Principales

### 7.1 Cliente - Menú Digital

1. Cliente accede al menú digital mediante navegador o QR
2. Visualiza categorías y productos disponibles
3. Agrega productos al carrito
4. Realiza pedido con opción local o a domicilio
5. Proporciona dirección y contacto (si es a domicilio)
6. Realiza pago
7. Recibe confirmación y puede rastrear pedido

### 7.2 Mesero - Creación de Pedido

1. Mesero abre sesión de mesa
2. Toma pedido del cliente
3. Crea orden en sistema
4. Agrega líneas de pedido (productos)
5. Envía a cocina
6. Recibe confirmación de preparación
7. Entrega al cliente
8. Procesa pago
9. Cierra sesión

### 7.3 Cocinero - Preparación de Pedidos

1. Cocinero visualiza pedidos pendientes
2. Marca orden como "EN_PREPARACIÓN"
3. Prepara productos
4. Marca como "LISTO"
5. Notifica a mesero de disponibilidad

### 7.4 Administrador - Gestión Completa

1. Accede a dashboard de análisis
2. Visualiza reportes de ventas y utilidades
3. Gestiona productos y categorías
4. Gestiona usuarios y roles
5. Controla caja y realiza cierre diario
6. Exporta reportes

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
