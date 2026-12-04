# Arquitectura objetivo – Plataforma de procesos

4 de diciembre de 2026

![Arquitectura objetivo](Arquitectura_objetivo.png)

## Mensaje clave

Proponemos una plataforma de procesos propia, desacoplada y construida con software libre, que reemplaza la operación actual en Bizagi sin tocar el AS400 de forma directa. La información principal sigue en el AS400; la nueva plataforma la consulta y la actualiza solo a través de una capa controlada.

La decisión que se pide a la VP es aprobar esta arquitectura como base del proyecto para pasar a diseño detallado y a un primer piloto.

## Problema actual y objetivos

Hoy los procesos de atención (incapacidades, asesorías, radicaciones) dependen de Bizagi. Cada ajuste depende del fabricante o de configuraciones complejas, y las correcciones de datos pasan por mesa de servicio con tiempos de 2 a 5 días.

| Objetivo | Cómo lo logra la arquitectura |
| --- | --- |
| Retirar la dependencia de Bizagi | Motor de procesos propio en NestJS, con flujos, tareas por rol, bandejas y tiempos de atención |
| Proteger el CORE (AS400) | Nadie accede directo: todo pasa por la capa de acceso a datos e integración |
| Reducir costos de licencias | Componentes de software libre mientras no haya presupuesto |
| Cambios rápidos y controlados | Lo publicado es siempre la rama main de GitHub, con revisión y aprobación por ambiente |
| Crecer sin rediseñar | Módulos independientes en Kubernetes que escalan horizontal y verticalmente |
| Seguridad corporativa | Inicio de sesión con la cuenta de Colfondos (Entra ID + MFA) y nada expuesto a internet |

## Cómo leer el diagrama

El diagrama se lee de izquierda a derecha: el usuario interno entra por la red de Colfondos, pasa por capas que lo identifican y controlan, y solo al final se llega a los datos. Los números en círculo del diagrama corresponden a los flujos.

1. **Usuario interno.** Entra desde su navegador, solo dentro de la red de Colfondos (firewall Fortinet). Nada está publicado en internet.
2. **Front (Angular).** La pantalla que ve el usuario. Se publica automáticamente desde la rama main de GitHub.
3. **BFF (NestJS).** Intermediario entre la pantalla y el sistema: maneja la sesión de forma segura y avisa en línea el avance de procesos largos.
4. **Inicio de sesión (flujo 1).** Keycloak, ya implementado, conectado con Entra ID: el usuario entra con su cuenta corporativa y MFA, y sus grupos definen qué puede hacer.
5. **API Gateway (desarrollo propio, flujo 2).** Puerta de control: valida la identidad, limita el uso, versiona los servicios y registra cada acceso.
6. **Servicios de negocio y motor de procesos (NestJS).** Casos y procesos, documentos, notificaciones, identidad y permisos, y el motor propio que lleva cada caso por sus etapas.
7. **Capa de acceso a datos e integración CORE (flujo 3).** Única puerta al AS400 y a PostgreSQL: permisos por aplicación, control de concurrencia, límites de volumen y registro del usuario en cada operación.
8. **Procesos pesados (flujo 4).** Se envían a una cola (RabbitMQ) y se ejecutan en segundo plano; el usuario ve el avance sin esperar en pantalla.
9. **Archivos por lotes (flujo 5).** Al AS400 a través de GoAnywhere, como hoy.
10. **Datos.** El AS400 sigue siendo la fuente principal. PostgreSQL solo guarda parametrización y permisos adicionales; Redis acelera consultas frecuentes.
11. **Consumidores futuros (flujo 6).** Tableros, bots, IA y procesos programados solo podrán leer datos por el API Gateway y la capa de acceso a datos.

## Decisiones de arquitectura

Cada decisión prioriza control propio, bajo costo de licencias y protección del CORE.

| Decisión | Tecnología | Beneficio para Colfondos |
| --- | --- | --- |
| Arquitectura desacoplada por capas | Front, BFF, Gateway, servicios y datos separados | Se cambia o escala una parte sin afectar las demás |
| Motor de procesos propio | NestJS | Sin licencias ni dependencia de un fabricante; flujos a la medida |
| Front corporativo | Angular | Mismo lenguaje (TypeScript) y conceptos que el backend; ideal para formularios |
| Gateway propio | NestJS | Reglas de acceso y registro bajo control de Colfondos |
| Identidad | Keycloak + Entra ID | Reutiliza lo ya implementado: cuenta corporativa, MFA y grupos |
| Capa de acceso a datos | NestJS, inspirada en buenas prácticas de gateways de datos | Protege el AS400 de sobrecarga y de accesos directos |
| Mensajería y caché | RabbitMQ y Redis | Procesos largos en segundo plano y respuestas más rápidas |
| Contenedores | Docker y Kubernetes (Rancher) on-premise | Alta disponibilidad y crecimiento sin cambiar la aplicación |
| Entrega continua | GitHub, GitHub Actions, Harbor y Argo CD | Publicación automática desde main, con revisiones de seguridad y vuelta atrás inmediata |
| Monitoreo | OpenTelemetry, Prometheus, Loki, Tempo y Grafana | Visibilidad completa del sistema sin costo de licencias |

## Seguridad y cumplimiento

La plataforma no tiene exposición a internet y cada acceso queda identificado con el usuario corporativo.

- **Red:** solo red interna, con reglas de firewall Fortinet.
- **Identidad:** cuenta corporativa con MFA y tiempo de sesión definido; los permisos salen de los grupos de Entra ID.
- **Cifrado:** TLS en todas las conexiones, mTLS entre servicios y cifrado de datos en reposo.
- **Acceso a datos:** ninguna aplicación llega directo al AS400; cada operación queda registrada con el usuario que la originó.
- **Desarrollo seguro:** cada cambio pasa por revisión y por análisis automático de código, dependencias, secretos e imágenes antes de publicarse; además, pruebas de seguridad (pentest).
- **Secretos:** se guardarán en una bóveda de secretos, a definir con Ciberseguridad.
- **Trazabilidad:** logs, métricas y alertas centralizados y enviados al SIEM.

## Continuidad y operación

El objetivo de disponibilidad es que el servicio se recupere en máximo 10 minutos ante una falla.

- **Aplicación:** Kubernetes reinicia automáticamente lo que falle, y Argo CD vuelve a publicar desde GitHub lo que esté en la rama main.
- **Base de datos:** PostgreSQL en alta disponibilidad (primario y réplica), con respaldos automáticos en Amazon S3.
- **Ambientes:** Desarrollo, Pruebas y Producción; nada llega a Producción sin pasar por los anteriores y sin aprobación.
- **Vuelta atrás:** si una versión falla, se revierte el cambio en GitHub y el sistema vuelve solo a la versión anterior.
- **Monitoreo:** tableros y alertas en Grafana para detectar problemas antes de que los reporten los usuarios.

## Riesgos y mitigaciones

El principal riesgo es que el desarrollo propio exige un equipo con capacidad sostenida para construir y mantener.

| Riesgo | Mitigación |
| --- | --- |
| Motor de procesos y gateway propios requieren más desarrollo y mantenimiento | Construir por fases, empezando por un proceso piloto; estándares de código y pruebas automáticas |
| Dependencia del conocimiento de pocas personas | Documentación, revisión obligatoria de código y transferencia de conocimiento |
| Sobrecarga del AS400 | Capa de acceso a datos con límites de concurrencia y de volumen; procesos pesados en segundo plano |
| Operar Kubernetes on-premise | Capacitación del equipo de infraestructura y monitoreo desde el inicio |
| Software libre sin soporte de fabricante | Herramientas maduras y con comunidad amplia; evaluar soporte pagado si hay presupuesto |
| Convivencia con Bizagi durante la transición | Migración por procesos, definiendo qué pasa con los casos abiertos y el histórico |

## Pendientes y próximos pasos

Con la aprobación de la VP, el siguiente paso es el diseño detallado y un piloto con un proceso.

Pendientes de definir:

- Bóveda de secretos, con Ciberseguridad.
- Versión y forma de despliegue de Keycloak.
- Cuenta de servicio del AS400 y sus permisos.
- Retención de datos y pérdida máxima de datos aceptable.
- Distribución final entre on-premise y AWS.

Próximos pasos propuestos:

1. Aprobar la arquitectura objetivo.
2. Elegir el proceso piloto y el orden de migración de los procesos de Bizagi.
3. Diseño detallado: flujos de inicio de sesión y permisos, contratos de las APIs y capa de acceso a datos.
4. Preparar ambientes (Kubernetes, GitHub, pipeline) y construir el piloto.
5. Medir el piloto y ajustar el plan de migración.

## Guion sugerido para la presentación (10 minutos)

1. **Contexto (1 min):** dependencia de Bizagi, tiempos de mesa de servicio y costos.
2. **Qué proponemos (1 min):** plataforma propia, desacoplada y con software libre, sin tocar el AS400 directamente.
3. **Recorrido del diagrama (4 min):** usuario → front → BFF → inicio de sesión corporativo → gateway → servicios y motor de procesos → capa de acceso a datos → AS400. Apoyarse en los números de los flujos.
4. **Seguridad y continuidad (2 min):** sin internet, MFA, cifrado, trazabilidad, recuperación en 10 minutos y publicación controlada desde GitHub.
5. **Riesgos y cómo los manejamos (1 min).**
6. **Decisión que se pide (1 min):** aprobar la arquitectura y el piloto.
