Clinic‑Veterinary
==================

Epic raíz: ENAE‑1 – Arquitectura y lineamientos del proyecto.

Este repositorio alberga la implementación técnica del sistema **Clinic‑Veterinary**, una solución modular para la gestión integral de una clínica veterinaria (clientes, mascotas, historias clínicas, citas, facturación) y un asistente conversacional basado en IA para soporte a clientes y al equipo interno.

## 1. Visión general

- **Objetivo principal**: centralizar en una única plataforma la operativa diaria de la clínica veterinaria, desde la gestión de citas y pacientes hasta la facturación y el soporte mediante chatbot.
- **Enfoque**: arquitectura modular orientada a servicios, con capas bien separadas (presentación, API, datos, IA/chatbot e infraestructura).

## 2. Arquitectura de alto nivel

La solución se  organiza en las siguientes capas lógicas:

- **Capa de presentación (Front‑end)**  
  Aplicación web para el personal de la clínica (recepción, veterinarios, administración) y, en el futuro, portales para clientes. Se encargará de la experiencia de usuario y se comunicará exclusivamente con la API.

- **Capa de servicios (Back‑end / API)**  
  API REST centralizada que expone la lógica de negocio: gestión de clientes, mascotas, historias clínicas, citas, inventario y facturación. También actuará como punto de integración con servicios de IA/chatbot.

- **Capa de datos**  
  Base de datos relacional (preferentemente PostgreSQL) para la información transaccional y un almacenamiento de objetos (p.ej. S3/Blob Storage) para adjuntos como imágenes, resultados de laboratorio o documentos escaneados.

- **Capa de IA / Chatbot (Clinic‑Veterinary Assistant)**  
  Servicio independiente, basado en Python + LangChain, responsable de:
  - Orquestar conversaciones con clientes y personal interno.
  - Realizar triage inicial (sin diagnóstico definitivo) y responder FAQs.
  - Consultar, de forma controlada, datos internos a través del back‑end.
  - Aplicar estrictamente las reglas de seguridad: no diagnosticar ni prescribir dosis; escalar emergencias a atención telefónica / presencial.

- **Capa de infraestructura y DevOps**  
  Contenedores Docker para front‑end, back‑end y servicios de IA, orquestados inicialmente con Docker Compose (con posible evolución a Kubernetes). Pipelines CI/CD (GitHub Actions) para build, tests y despliegues, y observabilidad progresiva (logging estructurado, métricas, dashboards).

## 3. Tecnologías de referencia

> Cualquier cambio relevante en este stack debe gestionarse vía nuevos tickets en Jira y revisión del equipo técnico.

- **Front‑end**
  - Framework: React (o Next.js si se requiere SSR/SSG).
  - Estilos: Tailwind CSS u otra librería utilitaria para UI moderna y responsive.
  - Estado y datos: React Query / Zustand o similar para sincronización con la API.

- **Back‑end / API**
  - Lenguaje: Python.
  - Framework web: FastAPI (endpoints tipados, validación con Pydantic).
  - Autenticación/autorización: OAuth2/JWT con roles (administrador, veterinario, recepción, etc.).

- **IA / Chatbot**
  - Stack: Python + LangChain para orquestación de LLMs, herramientas y RAG.
  - RAG sobre documentación interna de la clínica (protocolos, FAQs, instrucciones post‑operatorias, etc.).
  - Manejo de sesión conversacional para mantener contexto por cliente/mascota durante la reserva (sin exponer datos sensibles en logs).
  - Canal conversacional (web chat y/o mensajería integrada) como punto de entrada del cliente; el chatbot delega confirmaciones en el back‑end.
  - Logging y auditoría de conversaciones para trazabilidad y cumplimiento.

- **Datos**
  - Base de datos principal: PostgreSQL.
  - Acceso a datos: SQLAlchemy (u ORM equivalente) con migraciones gestionadas por Alembic.

- **Infraestructura / DevOps**
  - Contenedores: Docker.
  - Orquestación inicial: Docker Compose.
  - CI/CD: GitHub Actions (build, tests, análisis estático, despliegue).
  - Observabilidad: integración progresiva con stack de métricas (p.ej. Prometheus/Grafana) y logging centralizado.

## 4. Flujo de trabajo con Jira (ENAE)

El proyecto utiliza Jira (proyecto `ENAE`) como herramienta principal de planificación:

- **Niveles de planificación**
  - **Epic (ENAE‑1)**: define la arquitectura y lineamientos del proyecto.
  - **Historias de usuario**: descomponen el Epic en áreas funcionales (front‑end, back‑end, datos, IA/chatbot, DevOps, seguridad, etc.).
  - **Sub‑tareas técnicas**: detallan el trabajo concreto (p.ej. definir esquema base de BD, crear endpoints de citas, configurar pipeline CI, etc.).

- **Flujo de estados propuesto**
  - `Backlog` → `Selected for Development` → `In Progress` → `In Review` → `Ready for QA` → `In QA` → `Done`.

- **Criterios generales**
  - Cada issue debe tener criterios de aceptación claros.
  - Las historias de implementación se consideran **Done** cuando:
    - El código se ha revisado por PR.
    - Las pruebas automáticas básicas pasan en CI.
    - El código relevante está mergeado en la rama `main` y desplegado, al menos, en entorno de desarrollo.

## 5. Flujo de reserva quirúrgica (ENAE‑2)

Este flujo describe cómo el asistente conversacional coordina una cita de esterilización sin sustituir el criterio clínico de un veterinario.

1. **Inicio de conversación y clasificación**
   - El cliente solicita una reserva por canal conversacional.
   - El asistente recopila especie y datos mínimos del servicio para calcular duración (tabla maestra de `docs/business-rules.md`).
   - El asistente no realiza diagnóstico ni prescripción; ante señales de urgencia redirige a atención veterinaria inmediata.

2. **Selección de fecha (no de hora quirúrgica)**
   - El cliente elige únicamente el **día**.
   - El sistema no expone ni permite seleccionar una hora concreta de cirugía.

3. **Validación de disponibilidad (reglas obligatorias)**
   - **Cuota diaria**: `(minutos ocupados + minutos del nuevo servicio) <= 240`.
   - **Límite de perros**: máximo **2 perros por día**; si ya hay 2, solo pueden entrar gatos (si hay minutos disponibles).
   - **Ventanas de entrega por especie**:
     - Gatos: **08:00-09:00** (estricto).
     - Perros: **09:00-10:30** (estricto).

4. **Confirmación y mensaje final al cliente**
   - Si las validaciones pasan, se confirma la fecha y se envía la ventana de entrega correspondiente por especie.
   - El mensaje final incluye instrucciones logísticas de entrega y el protocolo de ayuno operativo (desde medianoche de la noche anterior), junto con la referencia a indicaciones preoperatorias del equipo clínico cuando apliquen.

## 6. Uso de documentación operativa

- `docs/business-rules.md`
  - Fuente normativa para el algoritmo de agenda del asistente: cuota de 240 minutos, tiempos por servicio, límite de perros, ventanas de entrega y protocolo de comunicación de reserva/entrega.
  - Se usa al implementar o validar lógica de decisión, disponibilidad y confirmación de citas.

- `docs/considerations.md`
  - Material clínico-operativo del caso de estudio: contexto de la clínica, preparación preoperatoria, indicaciones del día de la intervención, recuperación y señales de alerta.
  - Se usa para contenido educativo/comunicacional hacia clientes y para alinear mensajes de soporte, sin modificar las reglas de agenda.

- `docs/event-storming-workflow.md`
  - Flujo operativo acordado en Event Storming para la reserva quirúrgica, expresado como diagrama Mermaid con comandos, eventos, políticas y aggregate de agenda.
  - Se usa como referencia de secuencia end-to-end para implementar y validar la orquestación conversacional y la lógica de disponibilidad.

## 7. Glosario de documentación (DOC‑01 … DOC‑09)

El Epic ENAE‑1 define un conjunto mínimo de documentos, que se mantendrán en Confluence y/o en la carpeta `docs/` de este repositorio:

1. **DOC‑01 – Visión general de la solución**  
   Objetivos, stakeholders y casos de uso principales.
2. **DOC‑02 – Arquitectura lógica y de componentes**  
   Diagramas de módulos (front, back, IA, BD).
3. **DOC‑03 – Arquitectura física / despliegue**  
   Entornos, topología de red, contenedores y dependencias externas.
4. **DOC‑04 – Especificación de APIs**  
   Endpoints clave (p.ej. `/patients`, `/appointments`, `/billing`, `/chatbot/*`), contratos y códigos de error.
5. **DOC‑05 – Modelo de datos**  
   Diagrama entidad‑relación y descripción de tablas principales.
6. **DOC‑06 – Arquitectura del chatbot / IA**  
   Flujo de conversación, fuentes de conocimiento, límites de responsabilidad del chatbot y logging.
7. **DOC‑07 – DevOps y CI/CD**  
   Pipelines, estrategia de releases y política de PRs.
8. **DOC‑08 – Seguridad y cumplimiento**  
   Autenticación, autorización, gestión de secretos, backups y tratamiento de datos sensibles.
9. **DOC‑09 – Guía de uso de Jira para el proyecto**  
   Estructura de Epics/Stories/Sub‑tasks, convención de nombres y linqueo de commits y PRs a issues.

El estado de cada documento (pendiente, en progreso, completado) debe gestionarse y enlazarse desde Jira/Confluence, manteniendo la trazabilidad con el Epic ENAE‑1.

## 8. Alcance y exclusiones

Queda explícitamente **fuera del alcance** de este proyecto:

- Modificar las **business rules internas de Cursor** (cómo Cursor gestiona proyectos, agentes o reglas globales).
- Cualquier cambio que altere el comportamiento base de Cursor más allá de la configuración necesaria para integrar este proyecto (reglas, skills o prompts se pueden usar, pero no se re‑diseñan sus reglas de negocio internas).

## 9. Próximos pasos

- Crear y mantener los documentos DOC‑01 a DOC‑09 enlazados al Epic `ENAE‑1`.
- Abrir historias y sub‑tareas en Jira que descompongan esta arquitectura en entregables de código (front‑end, back‑end, IA/chatbot, datos, DevOps).
- Consolidar en este repositorio la implementación de los módulos descritos, siguiendo siempre las decisiones de arquitectura y el flujo de trabajo definidos en `ENAE‑1`.

