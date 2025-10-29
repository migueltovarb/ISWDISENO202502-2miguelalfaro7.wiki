## 1. INTRODUCCIÓN

### 1.1 PROPÓSITO

Este documento establece los requerimientos funcionales y no funcionales del **Sistema de Reservas para Hotel Paraíso Andino**, una plataforma web integral que permite a los clientes realizar reservas en línea, gestionar pagos y procesos de check-in/check-out, mientras facilita al personal del hotel la administración eficiente de habitaciones, huéspedes y operaciones diarias.

El sistema está diseñado para digitalizar y optimizar todos los procesos de reserva y gestión hotelera, mejorando la experiencia del cliente y la eficiencia operativa del hotel.

---

### 1.2 CONVENCIONES

#### Prioridades de Requerimientos
- **Alta**: Funcionalidad crítica para el MVP, el sistema no puede operar sin ella
- **Media**: Funcionalidad importante que mejora significativamente la experiencia
- **Baja**: Funcionalidad deseable para versiones futuras

#### Identificadores
- **RF-XXX**: Requerimiento Funcional
- **RNF-XXX**: Requerimiento No Funcional
- **HU-XXX**: Historia de Usuario
- **RN-XXX**: Regla de Negocio

#### Roles de Usuario
- **Cliente/Huésped**: Usuario externo que realiza reservas
- **Recepcionista**: Personal que atiende en recepción y gestiona check-in/out
- **Administrador**: Usuario con permisos completos de configuración y reportes
- **Personal de Limpieza**: Personal que gestiona el estado de habitaciones
- **Departamento de Finanzas**: Personal que gestiona transacciones y reportes financieros

---

### 1.3 AUDIENCIA PREVISTA

Este documento está dirigido a:

- **Equipo de Desarrollo**: Desarrolladores frontend, backend y QA que construirán el sistema
- **Product Owner**: Para validación de requerimientos y priorización del backlog
- **Stakeholders del Hotel**: Gerencia general, jefes de departamento, personal operativo
- **Diseñadores UX/UI**: Para crear interfaces alineadas con los requerimientos funcionales
- **Equipo de Infraestructura**: Para dimensionar servidores, bases de datos y seguridad
- **Consultores externos**: Integradores de pasarelas de pago y sistemas PMS

---

### 1.4 ALCANCE

#### Nombre del Producto
**Sistema de Reservas Hotel Paraíso Andino v1.0**

#### Descripción General
Plataforma web responsive que permite la gestión completa del ciclo de vida de una reserva hotelera, desde la búsqueda de disponibilidad hasta el check-out, incluyendo procesamiento de pagos en línea y administración operativa del hotel.

#### Beneficios

**Para el Cliente:**
- Reservación 24/7 sin necesidad de llamar al hotel
- Visualización en tiempo real de disponibilidad y precios
- Proceso de check-in online para evitar filas en recepción
- Pago seguro con múltiples métodos (tarjetas, PayPal)
- Gestión autónoma de reservas (modificar, cancelar, extender)
- Historial completo de estadías y programa de lealtad
- Facturación electrónica inmediata

**Para el Hotel:**
- Reducción de carga operativa en recepción (menos llamadas telefónicas)
- Disminución de errores en reservas manuales
- Control en tiempo real de ocupación y disponibilidad
- Optimización de ingresos mediante gestión dinámica de precios
- Métricas y reportes automáticos para toma de decisiones
- Integración con sistemas PMS existentes
- Mejora en la experiencia del huésped (aumenta calificaciones online)
- Reducción de no-shows mediante confirmaciones automáticas
- Gestión eficiente de personal (limpieza, recepción, finanzas)

#### Objetivos y Metas

**Objetivos del Negocio:**
1. Aumentar reservas directas en 40% durante el primer año
2. Reducir tiempo de check-in/check-out en 60%
3. Disminuir errores en reservas en 80%
4. Mejorar satisfacción del cliente (NPS >8.5/10)
5. Optimizar ocupación mediante análisis de datos en tiempo real

**Metas Técnicas:**
1. Lanzar MVP con funcionalidades core en 4 meses
2. Tiempo de respuesta menor a 2 segundos en búsquedas
3. Disponibilidad del sistema de 99.5%
4. Procesar 100 usuarios concurrentes sin degradación
5. Cumplimiento PCI DSS para seguridad de pagos
6. Integración exitosa con pasarelas de pago (Stripe, PayPal, Mercado Pago)

**KPIs de Éxito:**
- 70% de reservas provenientes del sistema online
- Reducción del 50% en llamadas telefónicas para reservas
- Tasa de conversión de búsqueda a reserva >15%
- Tiempo promedio de reserva <5 minutos
- 90% de check-ins realizados online

#### Funcionalidades Principales

**Módulo Cliente:**
- Búsqueda y consulta de habitaciones disponibles
- Creación y gestión de reservas online
- Procesamiento de pagos seguros
- Check-in y check-out digital
- Gestión de cuenta y programa de lealtad

**Módulo Personal:**
- Gestión de reservas presenciales (Recepcionista)
- Tablero de control de ocupación en tiempo real (Recepcionista)
- Configuración de habitaciones, precios y políticas (Administrador)
- Reportes y dashboard analítico (Administrador)
- Control de limpieza y mantenimiento (Personal de Limpieza)
- Gestión financiera y reembolsos (Finanzas)

#### Limitaciones y Exclusiones

**Fuera del Alcance (v1.0):**
- Aplicación móvil nativa (solo web responsive)
- Integración con OTAs (Booking.com, Expedia) - v2.0
- Sistema de punto de venta para restaurante/bar
- Reconocimiento facial o biométrico
- Llaves digitales Bluetooth
- Pagos con criptomonedas
- Tours virtuales 360° de habitaciones
- Sistema de gestión de inventarios de amenidades
- CRM avanzado con marketing automation

**Restricciones:**
- Debe integrarse con sistema PMS existente del hotel
- Cumplimiento con GDPR y Ley de Protección de Datos de Colombia
- Debe funcionar con infraestructura en la nube (AWS o Azure)
- Soporte inicial solo en español e inglés

---

### 1.5 REFERENCIAS

#### Documentación Técnica
- **User Story Map**: Ver mapa completo de historias de usuario
- **Historias de Usuario Detalladas**: 55 historias de usuario documentadas
- **Levantamiento de Requerimientos**: Requerimientos funcionales y no funcionales completos

#### Estándares y Normativas
- **PCI DSS v3.2.1**: Payment Card Industry Data Security Standard
- **ISO/IEC 27001**: Gestión de Seguridad de la Información
- **WCAG 2.1 Level AA**: Accesibilidad Web
- **GDPR**: General Data Protection Regulation (EU)
- **Ley 1581 de 2012**: Protección de Datos Personales (Colombia)

#### Tecnologías y Frameworks de Referencia
- **Pasarelas de Pago**: Stripe API v2023-10, PayPal REST API, Mercado Pago SDK
- **Notificaciones**: SendGrid API (email), Twilio API (SMS)
- **Mapas**: Google Maps API
- **Facturación Electrónica**: API DIAN (Colombia)

#### Documentos Relacionados
- **Plan de Proyecto**: Cronograma y recursos
- **Arquitectura del Sistema**: Diseño técnico detallado
- **Manual de Usuario**: Guías para clientes y personal
- **Plan de Pruebas**: Casos de prueba y estrategia QA
- **Plan de Despliegue**: Estrategia de implementación y rollout

#### Sitios Web de Referencia
- **Booking.com**: Flujo de búsqueda y reserva
- **Airbnb**: Experiencia de usuario y diseño
- **Marriott.com**: Check-in online y gestión de cuenta
- **Hotels.com**: Filtros de búsqueda y comparación

#### Contactos del Proyecto
- **Product Owner**: [Nombre] - Gerente General Hotel Paraíso Andino
- **Scrum Master**: [Nombre] - Líder del proyecto
- **Arquitecto de Software**: [Nombre]
- **Stakeholder Clave**: [Nombre] - Jefe de Operaciones del Hotel

---

## 2. INFORMACIÓN DEL PROYECTO

### 2.1 Información del Hotel

**Nombre**: Hotel Paraíso Andino  
**Ubicación**: Ipiales, Nariño, Colombia  
**Categoría**: Hotel Boutique 4 estrellas  
**Capacidad**: 120 habitaciones

**Descripción**:  
Hotel Paraíso Andino es un exclusivo hotel boutique ubicado en el corazón de los Andes colombianos. Fusionando la calidez de la hospitalidad colombiana con la comodidad moderna, ofrece una experiencia única para viajeros de negocios y turistas que exploran las maravillas naturales y culturales de la región fronteriza.

**Slogan**: *"Donde los Andes abrazan tu descanso"*

### 2.2 Tipos de Habitaciones

| Tipo | Capacidad | Tamaño | Precio Base |
|------|-----------|--------|-------------|
| Standard | 2 personas | 25 m² | $150.000 COP |
| Superior | 2-3 personas | 32 m² | $220.000 COP |
| Suite Junior | 2-3 personas | 45 m² | $350.000 COP |
| Suite Ejecutiva | 2-4 personas | 60 m² | $500.000 COP |
| Suite Presidencial | 4-6 personas | 120 m² | $1.200.000 COP |

---

## Información del Documento

**Versión**: 1.0  
**Fecha**: 29 de Octubre, 2025  
**Estado**: Aprobado para desarrollo  
**Próxima Revisión**: Al finalizar Sprint 2  
**Autor**: Equipo de Desarrollo Hotel Paraíso Andino

---
