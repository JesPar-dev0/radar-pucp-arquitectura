# Radar PUCP: arquitectura de un sistema de gestión de aulas

Radar PUCP es un sistema que propusimos para encontrar aulas libres en el campus de la PUCP. Muestra la ocupación de cada aula en tiempo real sobre un mapa 2D del campus. Los estudiantes pueden reservar un aula por unos minutos y confirmar que la están usando, y la app los guía hasta ella. El aforo sale de las cámaras IP que ya tiene el campus: un servicio de visión artificial cuenta a las personas sin guardar imágenes.

Fue el proyecto del curso Arquitectura de Software (1INF31), PUCP, 2026-2, en un equipo de 6. Este repositorio tiene solo la arquitectura (vistas UML y decisiones de diseño). No hubo implementación.

## Mi rol

Fui el arquitecto de software del equipo: definí los componentes lógicos y sus interfaces y modelé la arquitectura en UML (contexto, bloques, ejecución y despliegue).

## Qué hace el sistema

- **Mapa de aforos en tiempo real**: cada aula tiene un semáforo según su ocupación, con filtros, favoritos y recomendaciones.
- **Reserva temporal**: el aula queda bloqueada por unos minutos. El estudiante tiene que confirmar que llegó; si no lo hace, la reserva se libera sola y recibe una penalización.
- **Conteo con visión artificial**: los fotogramas se procesan solo en memoria y se descartan apenas se obtiene el número de personas.
- **Geofencing**: valida que el estudiante esté dentro del campus y que haya llegado al aula para confirmar la reserva.
- **Navegación A\***: ruta paso a paso hasta el aula, que se recalcula si el estudiante se desvía.
- **Monitoreo técnico**: alertas cuando una cámara deja de transmitir y registro de incidencias.

Usuarios: estudiantes, personal de monitoreo y administradores de la plataforma.

## Componentes lógicos e interfaces

| Componente | Responsabilidad | Interfaces que ofrece |
|---|---|---|
| CL1 Usuarios y Seguridad SSO | Inicio de sesión con el SSO de la PUCP, vínculo institucional, sesión, roles y permisos | `INICIO_SESION_API`, `CIERRE_SESION_API`, `FUNCION_ROL_API` |
| CL2 Consulta de Aulas, Aforos y Filtros | Consultas y filtros, disponibilidad y aforo, mapa, favoritos, recomendaciones, privacidad del historial | `MAPA_AFOROS_API`, `DISPONIBILIDAD_Y_AFORO_API`, `FAVORITOS_API`, `RECOMENDACIONES_API`, `HISTORIAL_BUSQUEDA_API` |
| CL3 Visión Artificial y Procesamiento en RAM | Ingesta RTSP, procesamiento en memoria, cálculo de aforo y semáforo, detección de fallos de flujo | `VISION_VIDEO_API`, `ALERTA_FALLO_STREAMING_API` |
| CL4 Reservas Temporales y Penalizaciones | Solicitud y bloqueo, confirmación, uso efectivo, liberación automática, penalizaciones | `RESERVAS_API` |
| CL5 Ubicación, Geofencing y Navegación A\* | Perímetro del campus, llegada al aula, cálculo y recálculo de ruta, guía paso a paso | `NAVEGACION_GPS_API`, `CONFIRMACION_PRESENCIA_API` |
| CL6 Sincronización de Horarios Académicos | Conexión con la BD institucional, detección de solapamientos, publicación de disponibilidad | `HORARIOS_API`, `VALIDACION_HORARIOS_API` |
| CL7 Monitoreo Técnico y Alertas de Cámaras | Verificación de cámaras, detección de inactividad, alertas técnicas, panel de supervisión | `PANEL_MONITOREO_API` |
| CL8 Incidencias y Configuración | Registro, moderación y seguimiento de incidencias, configuración de infraestructura | `INCIDENCIAS_CONFIG_API` |
| CL9 Planificador de Tareas Periódicas | Dispara el análisis de video, la verificación de cámaras y la sincronización de horarios | `DISPARO_ANALISIS_API`, `DISPARO_VERIFICACION_API`, `SINCRONIZACION_HORARIOS_API` |
| CL10 Gestión de Notificaciones | Recibe eventos, arma la notificación, la envía por push y registra si se entregó | `NOTIFICACIONES_API`, `NOTIFICACION_RESERVA_API` |

Sistemas externos y lo que exponen:

- Servicio SSO PUCP: `AUTENTICACION_INSTITUCIONAL_API`
- Cámaras IP del campus: `VIDEO_STREAMING_API`
- Servicio de geolocalización: `GEOPOSICIONAMIENTO_EXTERNO_API`
- Notificaciones push (FCM): `NOTIFICACION_PUSH_API`
- Base de datos institucional de horarios: `BD_INSTITUCIONAL_API`

## Despliegue

- **Clientes**: app móvil en Flutter (Android e iOS) y una web SPA. La web no tiene navegación A\* ni notificaciones push.
- **Nube**: WAF, NGINX como balanceador y API Gateway, y el backend replicado (2 o más instancias) con CL1, CL2 y CL4 a CL10. Se apoya en Redis, PostgreSQL + PostGIS y RabbitMQ.
- **Dentro del campus**: un servidor de visión artificial con GPU (OpenCV / YOLO) que corre CL3 junto a las cámaras, y un agente que consulta la base de datos institucional.

También hay una variante de nivel 2 en la que cada componente lógico se despliega como microservicio detrás del API Gateway.

## Decisiones de arquitectura

1. **Visión artificial en un servidor local, procesando en RAM.** La Ley 29733 de protección de datos personales no permite guardar rostros ni imágenes de los estudiantes. Procesar en el campus además baja la latencia y no satura el enlace a la nube. A cambio, hay que mantener hardware propio con GPU.
2. **Redis para el aforo y los temporizadores.** Los bloqueos de 5 minutos, el plazo de 15 minutos para confirmar y la penalización de 10 minutos se manejan con TTL. Así el mapa carga en 2 segundos o menos aun con 1500–1600 solicitudes simultáneas en el cambio de hora.
3. **SSO institucional obligatorio (OAuth2 / SAML).** Solo entran estudiantes matriculados y personal autorizado. El costo es depender de que el SSO esté disponible.
4. **RabbitMQ para desacoplar.** Visión, monitoreo, aforo y notificaciones se comunican por colas, así un pico o la caída de un módulo no bloquea al backend.

## Diagramas

Están en [`diagramas/`](diagramas/) en formato draw.io. Para verlos, abre [app.diagrams.net](https://app.diagrams.net) y usa *Archivo → Abrir desde → Dispositivo*, o usa draw.io de escritorio. Cada pestaña es un diagrama.

**[radar-pucp-vistas-uml.drawio](diagramas/radar-pucp-vistas-uml.drawio)**, con 22 páginas en UML 2.x:

- Índice de diagramas.
- VC-01: contexto del sistema.
- VB-N1-01: bloques de nivel 1.
- VB-N2-01 a VB-N2-10: el interior de cada componente CL1 a CL10.
- VE-AC-01 y VE-AC-02: actividades para consultar aulas y para reservar.
- VE-ES-01 a VE-ES-05: estados de la sesión de consulta, la reserva, el aula, el reporte de incidencia y la navegación guiada.
- VD-N1-01 y VD-N2-01: despliegue en dos niveles de infraestructura.

**[radar-pucp-contenedores-nivel1.drawio](diagramas/radar-pucp-contenedores-nivel1.drawio)**: vista de contenedores de nivel 1. Muestra la app móvil, la web, el backend, el servicio de visión y el agente on-premise, con sus interfaces hacia los sistemas externos.

## Herramientas

UML 2.x, draw.io y arc42 como plantilla del documento de arquitectura.
