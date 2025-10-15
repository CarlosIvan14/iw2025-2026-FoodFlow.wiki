# Sistema de Gestión Integral para Locales de Comida Rápida  
**Proyecto de Prácticas · Ingeniería Web (2025-2026)**    
**Grado en Ingeniería Informática – Universidad de Cádiz**

---

##  1. Descripción General

Este proyecto forma parte de las prácticas de la asignatura **Ingeniería Web**, y tiene como objetivo el desarrollo de una aplicación web moderna que sirva como **sistema de gestión integral para locales de comida rápida**.  

El sistema busca **revolucionar el sector de la restauración** al proporcionar a pequeños negocios una solución digital **accesible, intuitiva y extensible**, permitiendo gestionar desde los pedidos hasta el análisis de ventas en un entorno web unificado.

---

##  2. Objetivos del Proyecto

### Objetivos de Negocio
- **Captación de clientes:** ofrecer una versión base gratuita (*modelo freemium*) que reduzca la barrera de entrada tecnológica.  
- **Monetización sostenible:** generar ingresos mediante módulos premium y servicios personalizados (soporte, formación, integraciones, etc.).  

### Objetivos Técnicos
- Desarrollar una **plataforma modular** basada en arquitectura extensible y mantenible.  
- Implementar un **front-office** centrado en la experiencia del cliente (pedidos, pagos, carta digital).  
- Crear un **back-office** potente para la gestión operativa (menús, pedidos, análisis de negocio).  
- Aplicar buenas prácticas de **ingeniería web**: seguridad, escalabilidad, documentación y testing.

---

##  3. Alcance

### Incluido 
- Módulo **Front-Office**:  
  - Carta digital interactiva  
  - Toma de pedidos en línea  
  - Pagos multi-método  

- Módulo **Back-Office**:  
  - Gestión de pedidos  
  - Control de estado  
  - Configuración dinámica de menús  
  - Panel de análisis de negocio  

### No incluido 
- Aplicación móvil nativa  
- Integraciones con plataformas externas (Uber Eats, Glovo, etc.) en la primera fase  
- Sistema de reservas o fidelización de clientes

---

##  4. Equipo y Roles

| Rol | Nombre | Responsabilidades |
|------|---------|-------------------|
|  **Líder de Proyecto** | German Avelino Del Rio Guzman | Coordinación técnica, diseño de arquitectura, despliegue |
|  **Desarrollador Back-End** | CArlos Armienta Naranjo| Implementación de lógica, API REST, persistencia y seguridad |
|  **Desarrollador Front-End (Vaadin)** | Cecilia Murao | Diseño de vistas, componentes interactivos y experiencia de usuario |
|  **Tester / QA** | Carlos Armienta Naranjo | Verificación de requisitos funcionales y pruebas de integración |

---

##  5. Stack Tecnológico

| Capa | Tecnología | Descripción |
|------|-------------|-------------|
| Lenguaje principal | **Java 17 / 21 (LTS)** | Base del sistema, compatibilidad con Spring 6 |
| Framework backend | **Spring Framework 6** | Inyección de dependencias, REST API, seguridad, acceso a datos |
| Framework frontend | **Vaadin 24+** | UI moderna y responsiva completamente en Java |
| Base de datos | **PostgreSQL / H2 (dev)** | Persistencia relacional con ORM de Spring Data |
| Control de versiones | **Git + GitHub** | Gestión de código, issues, PRs y documentación |
| Despliegue | **Docker / Tomcat / Vercel (según entorno)** | Entorno de ejecución y distribución |
| Testing | **JUnit, Mockito** | Pruebas unitarias e integración |

---

##  6. Cronograma / Roadmap

| Fase | Descripción | Entregables | Semana |
|------|--------------|-------------|--------|
| **Análisis y Diseño** | Definición de requisitos, casos de uso, diseño de modelo de datos | Documento de requisitos y diagrama UML | 1–2 |
| **Configuración del entorno** | Configuración de Spring, Vaadin y base de datos | Proyecto base funcional | 3 |
| **Desarrollo Back-Office** | CRUD de menús, pedidos y análisis | Módulo de gestión operativo | 4–6 |
| **Desarrollo Front-Office** | Interfaz de pedidos, carta y pagos | Módulo de interacción cliente | 7–8 |
| **Integración y Testing** | Pruebas unitarias y de sistema | Informe de validación y test coverage | 9 |
| **Despliegue y Documentación** | Publicación y Wiki en GitHub | Demo funcional y guía de usuario | 10 |

---

##  7. Metodología de Trabajo

- **Metodología:** Ágil (Scrum adaptado a prácticas académicas)  
- **Gestión de tareas:** GitHub Projects (Kanban → To Do / In Progress / Done)  
- **Control de versiones:** flujo Git estándar (`main` + `feature/*` branches)  
- **Revisiones:** code reviews por PR antes de merge  
- **Entregas parciales:** iterativas cada dos semanas  

---

## 8. Riesgos y Mitigación

| Riesgo | Impacto | Mitigación |
|--------|----------|------------|
| Retraso en el desarrollo por carga académica | Medio | Planificación semanal y reuniones de seguimiento |
| Problemas de compatibilidad con Vaadin o Spring | Alto | Uso de versiones LTS y testing continuo |
| Complejidad en la arquitectura modular | Medio | Documentar módulos y usar interfaces claras |
| Falta de experiencia en despliegue | Bajo | Utilizar Docker y entornos locales reproducibles |

---

## 9. Métricas de Éxito

- 100% de requisitos funcionales implementados  
- API REST documentada y probada (Swagger o Postman)  
- Interfaz Vaadin fluida y responsiva  
- Despliegue estable y reproducible  
- Documentación completa en la Wiki del repositorio  

---

##  10. Referencias y Recursos

- [Spring Framework 6 Documentation](https://spring.io/projects/spring-framework)  
- [Vaadin 24+ Documentation](https://vaadin.com/docs/latest)  
- [Java 17 Features](https://openjdk.org/projects/jdk/17/)  
- [GitHub Projects Guide](https://docs.github.com/en/issues/planning-and-tracking-with-projects)  
- [JUnit 5 Testing Framework](https://junit.org/junit5/)

---

