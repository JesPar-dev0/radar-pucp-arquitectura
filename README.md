# Radar PUCP: arquitectura de software

Diseño de la arquitectura de una app que muestra qué aulas del campus están libres en este momento, contando personas con las cámaras que ya existen.

Proyecto universitario en equipo (PUCP, 2026). Yo fui el arquitecto de software.

![Vista de contenedores de Radar PUCP](diagramas/contenedores.png)

## El problema

Los alumnos de pregrado de la PUCP (31 516 en 2025-2) no tienen cómo saber qué aulas están vacías entre clases. Terminan recorriendo pabellones o estudiando en lugares con ruido.

## La solución

- Un mapa del campus con un semáforo por aula: verde, ámbar, rojo o gris si está en mantenimiento.
- El aforo se calcula cada 3 minutos con visión artificial sobre las cámaras de seguridad. Las imágenes se procesan en memoria y se descartan; no se guardan rostros.
- La ocupación se cruza con los horarios para no mostrar aulas con clase.
- Reservas de 15 minutos dentro del campus y ruta más corta hasta el aula (A\*).

## Mi parte

Definí los 10 componentes lógicos del sistema y sus interfaces, y modelé la arquitectura en UML: 22 diagramas de contexto, bloques, actividades, estados y despliegue. La decisión central fue separar la visión artificial en un servidor del campus, para que ninguna imagen salga de la red de la universidad, y dejar el resto como un monolito modular en la nube.

![Vista de despliegue](diagramas/despliegue.png)

## Cómo verlo

Las imágenes de arriba salen de los archivos draw.io de [`diagramas/`](diagramas/). Para ver las 22 páginas, abre [radar-pucp-vistas-uml.drawio](diagramas/radar-pucp-vistas-uml.drawio) en [app.diagrams.net](https://app.diagrams.net) (*Archivo → Abrir desde → Dispositivo*) o en draw.io de escritorio.

## Detalle de la arquitectura

<details>
<summary>Metas de calidad</summary>

| Meta | Escenario |
|---|---|
| Rendimiento | El mapa y la lista cargan en 2 s o menos con 1 500 a 1 600 consultas simultáneas en el cambio de hora. |
| Privacidad | Ninguna imagen se guarda después de contar personas (Ley N.° 29733). |
| Tolerancia a fallos | Si una cámara deja de enviar datos, se alerta al personal en 1 minuto y no se muestra un aforo vencido. |
| Autenticación | Solo entran usuarios con vínculo activo, por el SSO de la PUCP. |
| Extensibilidad | Se agregan pabellones, aulas o cámaras sin tocar el código. |
| Modularidad | Cambiar una regla de negocio afecta a un solo módulo del backend. |

</details>

<details>
<summary>Estilos de arquitectura</summary>

Arquitectura híbrida con tres contenedores de negocio:

- **Backend (monolito modular):** reúne los módulos de negocio (CL1, CL2, CL4 a CL10). Se escala con réplicas detrás de NGINX y los límites entre módulos se verifican con Spring Modulith.
- **Servicio de visión (tuberías y filtros):** captura, detección, conteo, validación y publicación. Corre en el campus, junto a las cámaras, con GPU.
- **Ejecutor de consultas institucionales (tuberías y filtros):** única vía de solo lectura hacia los horarios y aulas de la base de la PUCP.
- **Eventos con broker (RabbitMQ)** entre visión y backend para los conteos, fallas de cámara, alertas y notificaciones.

Infraestructura de apoyo: NGINX, Redis, RabbitMQ, PostgreSQL y monitoreo.

</details>

<details>
<summary>Componentes lógicos</summary>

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

</details>

<details>
<summary>Tecnología</summary>

- Backend y ejecutor: Java 21, Spring Boot 3.5, Spring Modulith 1.4, Spring Security 6.5 (OIDC o SAML con el SSO), Resilience4j.
- Visión: Python 3.12, OpenCV 4.11, YOLO11 y TensorRT 10 sobre GPU NVIDIA.
- Clientes: Flutter 3.32 (móvil y web) con OpenStreetMap y flutter_map; notificaciones con Firebase Cloud Messaging.
- Datos: PostgreSQL 16 y Redis (temporizadores de reservas y penalizaciones).
- Guía A* y geofencing: JGraphT y JTS.
- Despliegue: Docker, AWS EC2 en sa-east-1, VPN Site-to-Site con el campus, GitHub Actions y Amazon ECR. Observabilidad con Prometheus, Grafana y Loki.

</details>

<details>
<summary>Decisiones de arquitectura</summary>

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

</details>

<details>
<summary>Lista de diagramas</summary>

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

</details>
