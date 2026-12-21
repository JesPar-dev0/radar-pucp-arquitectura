# Radar PUCP: arquitectura de software

Proyecto del curso Arquitectura de Software (1INF31), PUCP 2026-2. Equipo de 6. La fuente es el informe final del grupo (Laboratorio 7), escrito con la plantilla arc42.

## El problema

Los alumnos de pregrado de la PUCP (31 516 en 2025-2) no tienen cómo saber qué aulas regulares están vacías entre clases. Terminan recorriendo pabellones o estudiando en lugares con ruido.

## Qué hace Radar PUCP

- Mapa 2D del campus con un semáforo de ocupación por aula: verde (menos de 50 %), ámbar (50 a 75 %), rojo (más de 75 %) y gris (en mantenimiento).
- Calcula el aforo cada 3 minutos contando personas con visión artificial sobre las cámaras de seguridad que ya existen. Las imágenes se descartan apenas se procesan y no se guardan rostros.
- Cruza la ocupación con los horarios académicos para no mostrar aulas con clase.
- Filtros por equipamiento, accesibilidad y pabellón.
- Reservas temporales de 15 minutos, solo dentro del campus (geofencing).
- Ruta más corta hasta el aula con A* sobre el mapa.
- App móvil y web multirol (estudiante, personal de monitoreo, administrador). La navegación con GPS y las notificaciones push son solo de la app.

## Mi rol

Arquitecto de software: definí los componentes lógicos y sus interfaces y modelé la arquitectura en UML (diagramas de esta carpeta).

## Metas de calidad

| Meta | Escenario |
|---|---|
| Rendimiento | El mapa y la lista cargan en 2 s o menos con 1 500 a 1 600 consultas simultáneas en el cambio de hora. |
| Privacidad | Ninguna imagen se guarda después de contar personas (Ley N.° 29733). |
| Tolerancia a fallos | Si una cámara deja de enviar datos, se alerta al personal en 1 minuto y no se muestra un aforo vencido. |
| Autenticación | Solo entran usuarios con vínculo activo, por el SSO de la PUCP. |
| Extensibilidad | Se agregan pabellones, aulas o cámaras sin tocar el código. |
| Modularidad | Cambiar una regla de negocio afecta a un solo módulo del backend. |

## Estilos de arquitectura

Arquitectura híbrida con tres contenedores de negocio:

- **Backend (monolito modular):** reúne los módulos de negocio (CL1, CL2, CL4 a CL10). Se escala con réplicas detrás de NGINX y los límites entre módulos se verifican con Spring Modulith.
- **Servicio de visión (tuberías y filtros):** captura, detección, conteo, validación y publicación. Corre en el campus, junto a las cámaras, con GPU.
- **Ejecutor de consultas institucionales (tuberías y filtros):** única vía de solo lectura hacia los horarios y aulas de la base de la PUCP.
- **Eventos con broker (RabbitMQ)** entre visión y backend para los conteos, fallas de cámara, alertas y notificaciones.

Infraestructura de apoyo: NGINX, Redis, RabbitMQ, PostgreSQL y monitoreo.

## Componentes lógicos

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

## Tecnología

- Backend y ejecutor: Java 21, Spring Boot 3.5, Spring Modulith 1.4, Spring Security 6.5 (OIDC o SAML con el SSO), Resilience4j.
- Visión: Python 3.12, OpenCV 4.11, YOLO11 y TensorRT 10 sobre GPU NVIDIA.
- Clientes: Flutter 3.32 (móvil y web) con OpenStreetMap y flutter_map; notificaciones con Firebase Cloud Messaging.
- Datos: PostgreSQL 16 y Redis (temporizadores de reservas y penalizaciones).
- Guía A* y geofencing: JGraphT y JTS.
- Despliegue: Docker, AWS EC2 en sa-east-1, VPN Site-to-Site con el campus, GitHub Actions y Amazon ECR. Observabilidad con Prometheus, Grafana y Loki.

## Decisiones de arquitectura

El informe documenta 26 ADR. Las principales:

1. Visión artificial en un servidor local del campus, con procesamiento solo en RAM (privacidad).
2. Redis para los temporizadores de reservas y penalizaciones.
3. Integración obligatoria con el SSO de la PUCP.
4. RabbitMQ para desacoplar visión y backend.
5. Monolito modular con la visión como servicio aparte.
6. Despliegue híbrido (nube y campus) con escalamiento horizontal.
7. Persistencia de reservas con consistencia transaccional.
8. NGINX como servidor web, proxy reverso y balanceador.
9. El ejecutor de consultas como única vía hacia la base de la PUCP.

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
