
# 🏗️ Diseño del Sistema

## 1. Arquitectura Física

FoodFlow POS se despliega como una aplicación web centralizada accesible desde navegadores web.

![Diagrama de Arquitectura Física](https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/docs/Diagrama%20arquitectura.png)

**Componentes principales:**
- Cliente web (PC / móvil)
- Servidor de aplicación (Spring Boot + Vaadin)
- Base de datos relacional (MySQL / PostgreSQL)
- Servicio de almacenamiento de imágenes
- Servicio de correo electrónico

La comunicación se realiza mediante HTTPS y JDBC/JPA.

---

## 2. Diagrama de Capas

El sistema sigue una arquitectura en capas bien definida.

![Diagrama de Capas](https://github.com/CarlosIvan14/iw2025-2026-FoodFlow/blob/main/docs/Diagrama%20capas.png)
**Capas del sistema:**
- Presentación (UI Vaadin)
- Controladores
- Servicios (lógica de negocio)
- Repositorios (JPA)
- Dominio (entidades)
- Infraestructura (seguridad, email, almacenamiento, base de datos)

Esta separación mejora la mantenibilidad y escalabilidad del sistema.

---
