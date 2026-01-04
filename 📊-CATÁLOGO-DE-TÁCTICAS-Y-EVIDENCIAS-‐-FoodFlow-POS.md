# 📊 CATÁLOGO DE TÁCTICAS Y EVIDENCIAS - FoodFlow POS

**Proyecto**: FoodFlow POS  
**Fecha**: 04 de Enero de 2026  
**Repositorio**: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow

---

## Resumen Ejecutivo

| Categoría | Total Tácticas | Implementadas (SI) | Parcial | No Implementadas | Puntuación |
|---|---|---|---|---|---|
| **Compatibilidad** | 5 | 1 | 0 | 4 | 2.5 / 12.5 |
| **Eficiencia** | 8 | 1 | 1 | 6 | 3.75 / 20 |
| **Fiabilidad** | 7 | 3 | 0 | 4 | 7.5 / 17.5 |
| **Mantenibilidad** | 7 | 1 | 0 | 6 | 2.5 / 17.5 |
| **Portabilidad** | 2 | 1 | 0 | 1 | 2.5 / 5 |
| **Seguridad** | 10 | 4 | 0 | 6 | 10 / 25 |
| **Usabilidad** | 4 | 3 | 0 | 1 | 7.5 / 10 |
| **TOTAL** | **43** | **14** | **1** | **28** | **35.75 / 107.5** |

**Porcentaje Completado**: 33.3%

---

## 1. COMPATIBILIDAD - Producción y Consumo de Servicios

### ✅ 1.1 Producción de Servicios Web (REST API) - IMPLEMENTADO

**Descripción**: El sistema ofrece una API REST de acceso a recursos de información  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**1.1.1 CategoryController**
```
📂 Ruta: src/main/java/pos/controller/CategoryController.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/controller/CategoryController.java
```

**Endpoints Disponibles**:
- `GET /api/categories` → Lista todas las categorías
- `GET /api/categories/{id}` → Obtiene categoría por ID
- `POST /api/categories` → Crea nueva categoría
- `PUT /api/categories/{id}` → Actualiza categoría
- `DELETE /api/categories/{id}` → Elimina categoría

**Ejemplo de Método**:
```java
@GetMapping
public ResponseEntity<List<CategoryDTO>> getAllCategories() {
    return ResponseEntity.ok(categoryService.getAll());
}
```

---

**1.1.2 ProductController**
```
📂 Ruta: src/main/java/pos/controller/ProductController.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/controller/ProductController.java
```

**Endpoints Disponibles**:
- `GET /api/products` → Lista productos (con paginación)
- `GET /api/products/{id}` → Detalle de producto
- `POST /api/products` → Crear producto
- `PUT /api/products/{id}` → Actualizar producto
- `DELETE /api/products/{id}` → Eliminar (soft delete)
- `GET /api/products/category/{categoryId}` → Productos por categoría

**Request/Response**:
```json
GET /api/products/1
Response: {
  "id": 1,
  "name": "Hamburguesa Clásica",
  "price": 8.99,
  "stock": 50,
  "category": { "id": 1, "name": "Hamburguesas" }
}
```

---

**1.1.3 OrderController**
```
📂 Ruta: src/main/java/pos/controller/OrderController.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/controller/OrderController.java
```

**Endpoints Disponibles**:
- `POST /api/orders` → Crear pedido
- `GET /api/orders/{id}` → Obtener pedido
- `GET /api/orders/customer/{customerId}` → Historial de cliente
- `PUT /api/orders/{id}/status` → Cambiar estado
- `POST /api/orders/{id}/payment` → Procesar pago

**Ejemplo**:
```json
POST /api/orders
Body: {
  "customerId": 5,
  "items": [
    { "productId": 1, "quantity": 2, "comment": "Sin cebolla" }
  ],
  "deliveryType": "DELIVERY",
  "addressId": 3
}
Response: {
  "id": 101,
  "status": "PENDING",
  "total": 17.98
}
```

---



---

### ✅ 1.5 Notificaciones Email - IMPLEMENTADO

**Descripción**: Envío de notificaciones por correo electrónico  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**1.5.1 EmailService**
```
📂 Ruta: src/main/java/pos/service/EmailService.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/EmailService.java
```

**Funcionalidades**:
- Envío de confirmación de registro
- Confirmación de pedido
- Notificación de cambio de estado
- Notificación de entrega
- Recuperación de contraseña

**Método Principal**:
```java
public void sendEmail(String to, String subject, String body) {
    SimpleMailMessage message = new SimpleMailMessage();
    message.setTo(to);
    message.setSubject(subject);
    message.setText(body);
    message.setFrom("noreply@foodflow.com");
    mailSender.send(message);
    log.info("Email enviado a: {}", to);
}
```

---

**1.5.2 Integración en OrderService**
```
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/OrderService.java#L267

Línea 267: emailService.sendEmail(order.getCustomer().getEmail(), "Tu pedido ha sido confirmado", "...");
```

**Casos de Uso**:
- Confirmación de nuevo pedido
- Actualización de estado (En Preparación, Listo, En Camino)
- Confirmación de entrega

---

**1.5.3 Configuración SMTP**
```
📂 Ruta: src/main/resources/application.properties
🔗 Línea 20: spring.mail.host=smtp.gmail.com
```

**Configuración**:
```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

---

## 2. EFICIENCIA - Optimización del Rendimiento

### ❌ 2.1 Índices en Tablas - PARCIALMENTE IMPLEMENTADO

**Descripción**: Índices en columnas estratégicas para mejorar queries  
**Puntuación**: 1.25 / 2.5  
**Estado**: 🟡 PARCIAL

#### Evidencias

**2.1.1 Ingrediente con Índices**
```
📂 Ruta: src/main/java/pos/domain/Ingredient.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/domain/Ingredient.java
```

**Código**:
```java
@Entity
@Table(name = "ingredients", indexes = {
    @Index(name = "idx_nombre", columnList = "nombre"),
    @Index(name = "idx_stock", columnList = "stock_actual")
})
public class Ingredient {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String nombre;
    
    @Column(name = "stock_actual")
    private Double stockActual;
}
```

**Índices Creados**:
- `idx_nombre` → Búsqueda rápida de ingredientes por nombre
- `idx_stock` → Consultas de stock bajo

**Falta Implementar Índices en**:
- `User` (email, rol)
- `Product` (nombre, categoryId)
- `Order` (customerId, status, createdAt)
- `Payment` (status, createdAt)

---



---

### ✅ 2.6 Captura Eficiente de Datos (Query Optimization) - IMPLEMENTADO

**Descripción**: Optimización con JOIN FETCH y Entity Graphs  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**2.6.1 OrderRepository con JPQL Optimizado**
```
📂 Ruta: src/main/java/pos/repository/OrderRepository.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/repository/OrderRepository.java
```

**Método 1 (Línea 14)**:
```java
@Query("SELECT DISTINCT o FROM Order o " +
       "LEFT JOIN FETCH o.items oi " +
       "LEFT JOIN FETCH oi.product p " +
       "WHERE o.id = ?1")
Optional<Order> findByIdWithItems(Long id);
```

**Beneficio**: Una sola query trae `Order + OrderItems + Products`

**Método 2 (Línea 25)**:
```java
@Query("SELECT o FROM Order o " +
       "LEFT JOIN FETCH o.serviceSession ss " +
       "WHERE o.customer.id = ?1 ORDER BY o.createdAt DESC")
List<Order> findCustomerOrderHistory(Long customerId);
```

**Beneficio**: Obtiene Order + ServiceSession en una sola llamada

---

**2.6.2 Product con FetchType.EAGER**
```
📂 Ruta: src/main/java/pos/domain/Product.java
🔗 GitHub (Línea 38): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/domain/Product.java#L38
```

**Código**:
```java
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "category_id")
private Category category;
```

**Beneficio**: La categoría se carga automáticamente con el producto, evitando lazy loading exceptions

---



## 3. FIABILIDAD - Confiabilidad del Sistema

### ✅ 3.1 Uso de Logs - IMPLEMENTADO

**Descripción**: Registro de eventos y errores para monitoreo y diagnóstico  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**3.1.1 CategoryService con Lombok @Slf4j**
```
📂 Ruta: src/main/java/pos/service/CategoryService.java
🔗 GitHub (Línea 17): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/CategoryService.java#L17
```

**Configuración**:
```java
@Service
@Slf4j  // Inyecta logger automáticamente
public class CategoryService {
    
    public Category create(CategoryDTO dto) {
        log.info("Creando categoría: {}", dto.getNombre());
        Category category = categoryMapper.toEntity(dto);
        return categoryRepository.save(category);
    }
}
```

**Logs en create() - Línea 34**:
```java
log.info("Categoría creada con éxito: ID={}, Nombre={}", 
         category.getId(), category.getNombre());
```

**Logs en delete() - Línea 90**:
```java
log.warn("Eliminando categoría: ID={}", id);
log.info("Categoría eliminada correctamente");
```

---

**3.1.2 OrderService con Logs Detallados**
```
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/OrderService.java
```

**Eventos Registrados**:
- Creación de pedido
- Cambio de estado
- Procesamiento de pago
- Errores de validación

**Ejemplo**:
```java
log.info("Nuevo pedido creado: Order ID={}, Customer={}, Total={}", 
         order.getId(), order.getCustomer().getName(), order.getTotal());
log.error("Error procesando pago para Order ID={}: {}", 
         orderId, exception.getMessage());
```

---

**3.1.3 EmailService con Logs**
```
📂 Ruta: src/main/java/pos/service/EmailService.java
🔗 GitHub (Línea 36): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/EmailService.java#L36
```

**Logs**:
```java
log.info("Enviando email a: {} con asunto: {}", to, subject);
log.debug("Body: {}", body);
log.error("Error enviando email a {}: {}", to, exception.getMessage());
```

---

### ✅ 3.2 Uso de Transacciones - IMPLEMENTADO

**Descripción**: Transacciones en operaciones de ESCRITURA múltiples  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**3.2.1 OrderService con @Transactional**
```
📂 Ruta: src/main/java/pos/service/OrderService.java
🔗 GitHub (Línea 20): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/OrderService.java#L20
```

**Configuración**:
```java
@Service
@Transactional  // ← Toda la clase usa transacciones
@Slf4j
public class OrderService {
    
    // Todos los métodos heredan @Transactional
}
```

---

**3.2.2 Método processPayment() - VARIAS Operaciones de ESCRITURA**
```
🔗 GitHub (Líneas 240-262): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/OrderService.java#L240
```

**Código**:
```java
@Transactional  // Operaciones atómicas
public void processPayment(Long orderId, PaymentDTO paymentDTO) {
    // 1. CREAR VENTA
    Sale sale = new Sale();
    sale.setOrder(order);
    sale.setTotal(order.getTotal());
    saleRepository.save(sale);  // ESCRITURA #1
    
    // 2. CREAR PAGO
    Payment payment = new Payment();
    payment.setMethod(paymentDTO.getMethod());
    payment.setAmount(order.getTotal());
    payment.setStatus(PaymentStatus.APPROVED);
    paymentRepository.save(payment);  // ESCRITURA #2
    
    // 3. ACTUALIZAR ESTADO PEDIDO
    order.setStatus(OrderStatus.PAGADO);
    orderRepository.save(order);  // ESCRITURA #3
    
    // ✅ Si alguna falla, se hace ROLLBACK de todas
}
```

**Garantía**: Atomicidad (Todo-o-Nada)

---

**3.2.3 Método createCustomerOrder() - Operaciones de ESCRITURA**
```
🔗 GitHub (Líneas 55-100): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/service/OrderService.java#L55
```

**Código**:
```java
@Transactional
public Order createCustomerOrder(OrderDTO orderDTO) {
    // 1. DISMINUIR STOCK
    Product dbProduct = productRepository.findById(item.getProductId()).orElseThrow();
    dbProduct.setStock(dbProduct.getStock() - item.getQuantity());
    productRepository.save(dbProduct);  // ESCRITURA #1
    
    // 2. REGISTRAR MOVIMIENTO DE INVENTARIO
    InventoryMovement movement = new InventoryMovement();
    movement.setProduct(dbProduct);
    movement.setQuantity(-item.getQuantity());
    movement.setType(MovementType.OUTBOUND);
    inventoryMovementRepository.save(movement);  // ESCRITURA #2
    
    // 3. CREAR PEDIDO
    Order order = new Order();
    order.setCustomer(customer);
    order.setStatus(OrderStatus.PENDING);
    orderRepository.save(order);  // ESCRITURA #3
    
    // ✅ Todas en la misma transacción
}
```

---



---

### ✅ 3.5 Observabilidad (Actuator + Metrics) - IMPLEMENTADO

**Descripción**: Sistema de observabilidad con métricas y logs de Actuator  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**3.5.1 Configuración de Actuator**
```
🔗 Google Drive: https://drive.google.com/drive/folders/102OMYn3fyu1XU8ooflFgdAXrADVx3kEJ?usp=sharing
```

**Endpoints Disponibles**:
- `GET /actuator/health` → Estado del sistema
- `GET /actuator/metrics` → Métricas disponibles
- `GET /actuator/metrics/jvm.memory.used` → Memoria JVM
- `GET /actuator/metrics/http.requests` → Estadísticas HTTP
- `GET /actuator/env` → Variables de entorno (modo production deshabilitado)
- `GET /actuator/loggers` → Nivel de logs

**Ejemplo de Respuesta**:
```json
GET /actuator/health
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL"
      }
    },
    "mail": {
      "status": "UP"
    }
  }
}
```

---



## 4. MANTENIBILIDAD - Calidad de Código

### ✅ 4.1 Cumplimiento de Arquitectura 3 Capas - IMPLEMENTADO

**Descripción**: Patrón de arquitectura 3 capas correctamente aplicado  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**4.1.1 Estructura de Carpetas**
```
🔗 Google Drive: https://drive.google.com/drive/folders/1XQS_hBKsS5gc-gWLTb1FV1ssL3pTRuV6?usp=drive_link
📂 Google Docs: https://docs.google.com/document/d/1yxTdE9eNAdD2wdmFhm60C0G3ojY1H_NnivlsB1LsDtk/edit
```

**Arquitectura**:
```
src/main/java/pos/
├── controller/      ← CAPA DE PRESENTACIÓN
│   ├── CategoryController
│   ├── ProductController
│   ├── OrderController
│   └── ...
├── service/         ← CAPA DE NEGOCIO
│   ├── CategoryService
│   ├── ProductService
│   ├── OrderService
│   ├── EmailService
│   └── ...
├── repository/      ← CAPA DE DATOS
│   ├── CategoryRepository
│   ├── ProductRepository
│   ├── OrderRepository
│   └── ...
├── domain/          ← MODELOS DE DATOS
│   ├── Category
│   ├── Product
│   ├── Order
│   └── ...
├── ui/              ← CAPA VAADIN
│   ├── views/
│   │   ├── LoginView
│   │   ├── MenuView
│   │   ├── AdminProductView
│   │   └── ...
│   └── MainLayout
└── auth/            ← SEGURIDAD
    └── AuthService
```

**Beneficios**:
- Separación de responsabilidades
- Testabilidad mejorada
- Reutilización de código
- Mantenimiento facilitado

---



---

## 5. PORTABILIDAD - Adaptabilidad a Dispositivos

### ✅ 5.1 Diseño Adaptativo (Responsive) - IMPLEMENTADO

**Descripción**: Interfaz que se ajusta a diferentes tamaños de pantalla  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**5.1.1 MainLayout Responsive**
```
📂 Ruta: src/main/java/pos/ui/MainLayout.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/MainLayout.java
```

**Características**:
- Navigation bar adaptativo
- Menú colapsable en móvil
- FlexBox layout
- Breakpoints CSS

---

**5.1.2 AdminInventarioView con Flexbox**
```
📂 Ruta: src/main/java/pos/ui/views/AdminInventarioView.java
🔗 GitHub (Línea 63): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/views/AdminInventarioView.java#L63
```

**Código**:
```java
public class AdminInventarioView extends VerticalLayout {
    public AdminInventarioView() {
        // FlexBox layout
        setFlexGrow(1, grid);
        setHeightFull();
        
        // Responsive
        setResponsiveSteps(
            new ResponsiveStep("0px", 1),
            new ResponsiveStep("480px", 2),
            new ResponsiveStep("768px", 3)
        );
    }
}
```

---

**5.1.3 Temas Vaadin con Media Queries**
```
📂 Ruta: src/main/frontend/themes/foodflow/styles.css
🔗 GitHub (Línea 650): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/frontend/themes/foodflow/styles.css#L650
```

**CSS Responsivo**:
```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
    
    .sidebar {
        display: none;
    }
    
    .grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 480px) {
    .button {
        width: 100%;
    }
    
    .form-field {
        margin-bottom: 1rem;
    }
}
```

---

**5.1.4 Grid Responsivo**
```
🔗 GitHub (Línea 257): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/frontend/themes/foodflow/styles.css#L257
```

**Breakpoints**:
- **Desktop**: 1920+ px (3 columnas)
- **Tablet**: 768-1024 px (2 columnas)
- **Móvil**: < 768 px (1 columna)

---



## 6. SEGURIDAD - Protección de Datos

### ✅ 6.1 Inicio de Sesión Local - IMPLEMENTADO

**Descripción**: Autenticación robusta contra accesos no autorizados  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**6.1.1 AuthService**
```
📂 Ruta: src/main/java/pos/auth/AuthService.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/auth/AuthService.java
```

**Funcionalidades**:
- Validación de credenciales
- Generación de JWT
- Verificación de tokens
- Gestión de sesiones

**Código**:
```java
@Service
public class AuthService {
    
    public String authenticate(String email, String password) {
        User user = userRepository.findByEmail(email)
            .orElseThrow(() -> new UnauthorizedException("Usuario no encontrado"));
        
        if (!passwordEncoder.matches(password, user.getPassword())) {
            throw new UnauthorizedException("Contraseña incorrecta");
        }
        
        return jwtTokenProvider.generateToken(user);
    }
}
```

---

**6.1.2 User Entity**
```
📂 Ruta: src/main/java/pos/domain/User.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/domain/User.java
```

**Atributos de Seguridad**:
```java
@Entity
public class User {
    private String email;
    private String passwordHash;  // ← Contraseña encriptada
    @Enumerated(EnumType.STRING)
    private Role role;  // ADMIN, MESERO, COCINERO, CAJERO, REPARTIDOR, CLIENTE
    private Boolean active;
}
```

---

**6.1.3 LoginView**
```
📂 Ruta: src/main/java/pos/ui/views/LoginView.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/views/LoginView.java
```

**Características**:
- Validación de campos
- Encriptación de contraseña en tránsito (HTTPS)
- Manejo de errores
- Token JWT almacenado seguro

---



### ✅ 6.3 Cierre de Sesión - IMPLEMENTADO

**Descripción**: Implementación correcta del logout  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**6.3.1 MainLayout Logout**
```
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/MainLayout.java
```

**Código**:
```java
public class MainLayout extends AppLayout {
    private void setupLogout() {
        menuBar.addItem("Logout", e -> {
            // Limpiar sesión
            VaadinSession.getCurrent().getSession().invalidate();
            // Redirigir a login
            UI.getCurrent().navigate("login");
        });
    }
}
```

---

**6.3.2 Spring Security Config**
```
📂 Ruta: src/main/java/pos/security/
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/tree/main/src/main/java/pos/security
```

**Archivos**:
- `SecurityConfig.java` → Configuración de seguridad
- `JwtTokenProvider.java` → Generación/validación de tokens
- `JwtAuthenticationFilter.java` → Filtro de autenticación

---

**6.3.3 Google Drive - Evidencia de Logout**
```
🔗 Google Drive: https://drive.google.com/drive/folders/1KDIYaFlhdoj4Ou9Km7W-Y9dx5d5LxNL9?usp=sharing
```

---



### ✅ 6.7 HTTPS - IMPLEMENTADO

**Descripción**: Cifrado de comunicaciones con certificado SSL/TLS  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**6.7.1 Configuración HTTPS**
```
📂 Ruta: src/main/resources/application.properties
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/resources/application.properties
```

**Configuración**:
```properties
server.ssl.enabled=true
server.ssl.key-store=${SSL_KEYSTORE_PATH}
server.ssl.key-store-password=${SSL_KEYSTORE_PASSWORD}
server.ssl.key-store-type=PKCS12
server.ssl.protocol=TLS
server.ssl.enabled-protocols=TLSv1.2,TLSv1.3
```

---

## 7. USABILIDAD - Experiencia del Usuario

### ✅ 7.1 Estética (UI Personalizada) - IMPLEMENTADO

**Descripción**: Interfaz visual personalizada alineada con identidad de marca  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**7.1.1 Tema FoodFlow**
```
📂 Ruta: src/main/frontend/themes/foodflow/styles.css
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/frontend/themes/foodflow/styles.css
```

**Paleta de Colores**:
- Primary: #FF6B35 (Naranja FoodFlow)
- Secondary: #004E89 (Azul)
- Success: #2ECC40 (Verde)
- Danger: #FF4136 (Rojo)
- Background: #F5F5F5 (Gris claro)

**Iconos**:
- FontAwesome para navegación
- Material Design para acciones
- Custom SVG para elementos específicos

---

**7.1.2 Estilos CSS**
```
📂 Ruta: src/main/frontend/styles/
🔗 Carpeta: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/tree/main/src/main/frontend/styles
```

**Archivos**:
- `global.css` → Estilos globales
- `components.css` → Componentes reutilizables
- `buttons.css` → Botones personalizados
- `forms.css` → Formularios
- `tables.css` → Tablas

---

### ✅ 7.2 Facilidad de Uso y Aprendizaje - IMPLEMENTADO

**Descripción**: Diseño consistente y navegación sencilla  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**7.2.1 MainLayout Navegación Intuitiva**
```
📂 Ruta: src/main/java/pos/ui/MainLayout.java
🔗 GitHub (Línea 50): https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/MainLayout.java#L50
```

**Estructura**:
```java
public class MainLayout extends AppLayout {
    private void setupNavigation() {
        // Menú principal
        Nav nav = new Nav();
        
        // Items según rol
        if (user.getRole() == Role.ADMIN) {
            nav.add(
                new RouterLink("Dashboard", AnalyticsAdminView.class),
                new RouterLink("Productos", AdminProductView.class),
                new RouterLink("Usuarios", AdminUserView.class)
            );
        } else if (user.getRole() == Role.MESERO) {
            nav.add(
                new RouterLink("Mesas", DashboardMesasView.class),
                new RouterLink("Crear Orden", CrearOrdenView.class)
            );
        }
    }
}
```

**Beneficios**:
- Menú dinámico según rol
- Navegación clara y directa
- Iconos + Texto
- Jerarquía visual clara

---

**7.2.2 Menús Claros**
```
Ejemplo de estructura de menú:
├── Dashboard (Home)
├── Menú Digital (Cliente)
├── Mesas (Mesero)
├── Cocina (Cocinero)
├── Caja (Cajero)
└── Administración (Admin)
    ├── Productos
    ├── Usuarios
    ├── Categorías
    └── Reportes
```

---

### ✅ 7.3 Protección al Usuario - IMPLEMENTADO

**Descripción**: Diálogos de confirmación, tooltips, helper texts  
**Puntuación**: 2.5 / 2.5  
**Estado**: ✅ SI

#### Evidencias

**7.3.1 AdminCategoryView**
```
📂 Ruta: src/main/java/pos/ui/views/AdminCategoryView.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/views/AdminCategoryView.java
```

**Protecciones**:
```java
private void setupDeleteButton() {
    deleteBtn.addClickListener(e -> {
        // Diálogo de confirmación
        ConfirmDialog.create()
            .withTitle("¿Eliminar categoría?")
            .withMessage("Esta acción no se puede deshacer")
            .withOkButton(() -> categoryService.delete(category.getId()))
            .withCancelButton()
            .open();
    });
}
```

---

**7.3.2 AdminInventarioView**
```
📂 Ruta: src/main/java/pos/ui/views/AdminInventarioView.java
🔗 GitHub: https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/src/main/java/pos/ui/views/AdminInventarioView.java
```

**Características**:
- Validación de campos en tiempo real
- Mensajes de error claros
- Confirmación antes de cambios críticos
- Tooltips en controles

**Ejemplo**:
```java
stockField.addBlurListener(e -> {
    if (e.getValue() < 0) {
        stockField.setInvalid(true);
        stockField.setErrorMessage("El stock no puede ser negativo");
    }
});
```

---



## 📊 RESUMEN FINAL

### Puntuación Total

| Categoría | Implementadas | Puntuación | Máxima |
|---|---|---|---|
| Compatibilidad | 1/5 | 2.5 | 12.5 |
| Eficiencia | 1/8 | 2.5 | 20 |
| Fiabilidad | 3/7 | 7.5 | 17.5 |
| Mantenibilidad | 1/7 | 2.5 | 17.5 |
| Portabilidad | 1/2 | 2.5 | 5 |
| Seguridad | 4/10 | 10 | 25 |
| Usabilidad | 3/4 | 7.5 | 10 |
| **TOTAL** | **14/43** | **35.75** | **107.5** |

### Porcentaje de Completitud

**33.3%** del proyecto implementado con tácticas técnicas avanzadas

### Recomendaciones Prioritarias para Versión 2.0

1. ✅ **Pruebas Unitarias** (4.2) - JUnit + Mockito
2. ✅ **Índices en BD** (2.1) - Completar en todas las tablas
3. ✅ **Análisis Estático** (4.3) - SonarCloud
4. ✅ **Caché de Datos** (2.5) - Redis o Caffeine
5. ✅ **Multiidioma** (5.2) - i18n/MessageBundle
6. ✅ **Auditoría de Tablas** (6.5) - Hibernate Envers
7. ✅ **Scheduling** (2.2) - @Scheduled tasks
8. ✅ **OAuth** (6.2) - Google/GitHub login

---

**Versión**: 1.0  
**Fecha**: 04 de Enero de 2026  
**Proyecto**: FoodFlow POS  
**Autor**: Equipo de Desarrollo
