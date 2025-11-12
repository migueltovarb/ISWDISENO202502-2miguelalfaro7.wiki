# Página 3: Especificación de Requisitos

## 3. Introducción
En esta sección se describen los **requisitos funcionales y no funcionales** del *Sistema de Gestión de Reservas Vista Horizonte (SGRVH)*, una plataforma web destinada a administrar el ciclo completo de reservas hoteleras, desde la búsqueda y selección de habitaciones hasta el check-out y la generación de reportes.  
Estos requisitos garantizan el correcto funcionamiento del sistema, la calidad del servicio al usuario y la alineación con los objetivos de negocio del Hotel Vista Horizonte.

---

## 3.1 Requisitos Funcionales (RF)

| **ID** | **Nombre** | **Descripción** | **Prioridad** |
|---------|-------------|------------------|----------------|
| RF001 | Registro de usuarios | Permitir registrar nuevos usuarios (clientes) con datos personales y credenciales seguras. | Alta |
| RF002 | Autenticación de usuarios | Permitir el inicio de sesión mediante correo y contraseña, diferenciando tipos de usuario (cliente, recepcionista, administrador). | Alta |
| RF003 | Recuperación de contraseña | Enviar enlace de recuperación de contraseña mediante correo electrónico. | Alta |
| RF004 | Consulta de disponibilidad | Consultar habitaciones según fechas, tipo y número de huéspedes. | Alta |
| RF005 | Filtrado de habitaciones | Filtrar resultados por precio, amenidades, capacidad o piso. | Media |
| RF006 | Creación de reservas | Permitir crear una reserva con datos de cliente, habitación y fechas seleccionadas. | Alta |
| RF007 | Confirmación de reserva | Generar código único y enviar correo de confirmación con los detalles. | Alta |
| RF008 | Pagos en línea | Procesar pagos de forma segura mediante pasarelas certificadas (tarjeta, PayPal, transferencia). | Alta |
| RF009 | Reembolsos y cancelaciones | Permitir cancelar reservas y procesar reembolsos según las políticas del hotel. | Media |
| RF010 | Check-in | Permitir al recepcionista o al cliente realizar check-in presencial o en línea. | Alta |
| RF011 | Check-out | Procesar salida del cliente, calcular cargos y generar factura. | Alta |
| RF012 | Gestión de habitaciones | Permitir al administrador crear, editar o eliminar habitaciones, y cambiar su estado. | Alta |
| RF013 | Reportes y estadísticas | Generar reportes de ocupación, ingresos y reservas. | Media |
| RF014 | Notificaciones automáticas | Enviar correos y SMS con confirmaciones, recordatorios y encuestas post-estadía. | Media |

---

## 3.2 Requisitos No Funcionales (RNF)

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|---------|------------------|----------------|----------------|
| RNF001 | El sistema debe soportar al menos 500 usuarios simultáneos sin degradación del servicio. | Rendimiento | Alta |
| RNF002 | El tiempo de respuesta para consultas no debe exceder 2 segundos. | Rendimiento | Alta |
| RNF003 | Debe implementarse HTTPS en todas las comunicaciones. | Seguridad | Alta |
| RNF004 | Las contraseñas deben almacenarse cifradas con algoritmos seguros. | Seguridad | Alta |
| RNF005 | La interfaz debe ser responsive y adaptable a cualquier dispositivo. | Usabilidad | Alta |
| RNF006 | El sistema debe estar disponible el 99.5% del tiempo mensual. | Disponibilidad | Alta |
| RNF007 | Debe realizar copias de seguridad diarias de la base de datos. | Fiabilidad | Media |
| RNF008 | La arquitectura debe permitir escalabilidad horizontal. | Escalabilidad | Media |
| RNF009 | El sistema debe integrarse con sistemas externos (CRM, PMS, pasarelas de pago). | Compatibilidad | Media |
| RNF010 | Debe cumplir con estándares de accesibilidad web (WCAG 2.1 AA). | Usabilidad | Baja |

---

## 3.3 Escenarios de Calidad

| **Escenario** | **Descripción** |
|----------------|----------------|
| **Usabilidad** | El usuario debe poder completar una reserva en menos de 3 minutos, con navegación intuitiva y mínima capacitación. |
| **Rendimiento** | Las consultas de disponibilidad deben ejecutarse en menos de 2 segundos con 500 usuarios concurrentes. |
| **Seguridad** | Las credenciales y datos de pago deben cifrarse y transmitirse bajo protocolo HTTPS. |
| **Disponibilidad** | El sistema debe mantener una disponibilidad del 99.5% mensual con respaldo automático diario. |
| **Escalabilidad** | La arquitectura debe permitir agregar nuevos módulos (promociones, fidelización, CRM) sin rediseño estructural. |
| **Mantenibilidad** | El código debe estar documentado, versionado en Git y modularizado para facilitar actualizaciones futuras. |

---

## 3.4 Matriz de Trazabilidad de Requerimientos

| **Objetivo Específico** | **Requerimientos Asociados** |
|---------------------------|-------------------------------|
| Gestionar el ciclo completo de reservas. | RF004, RF006, RF007, RF010, RF011 |
| Procesar pagos en línea y reembolsos. | RF008, RF009 |
| Administrar usuarios y roles. | RF001, RF002, RF003, RF012 |
| Generar reportes y métricas de gestión. | RF013 |
| Mejorar la experiencia del cliente mediante notificaciones. | RF014 |
| Mantener seguridad, disponibilidad y rendimiento óptimo. | RNF001, RNF002, RNF003, RNF006 |

---

## 3.5 Conclusión
Esta especificación técnica establece los fundamentos funcionales y no funcionales del *Sistema de Gestión de Reservas Vista Horizonte (SGRVH)*, garantizando su desarrollo coherente, seguro y escalable.  
A partir de estos requerimientos, se derivan las **Historias de Usuario (Página 4)** y los **diagramas UML (Página 5)**, que describen el comportamiento dinámico y estructural del sistema desde la perspectiva de los usuarios y administradores.
