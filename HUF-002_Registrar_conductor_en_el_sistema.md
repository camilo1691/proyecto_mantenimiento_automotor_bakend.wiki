### **HUF-002: Registrar conductor en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-002 |
| **Título** | Registrar conductor en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo conductor con datos básicos, para tener el listado de conductores disponibles. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Criterios de Validación (Gherkin)** | <pre>Dado que ingreso nombre, cédula, teléfono y licencia<br>Cuando guardo el conductor<br>Entonces aparece en el listado de conductores activos<br><br>Dado que ingreso una cédula duplicada<br>Cuando intento guardar<br>Entonces recibo error "Conductor ya registrado"<br><br>Dado que la licencia está próxima a vencer<br>Cuando consulto el conductor<br>Entonces veo alerta visual de vencimiento</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD |
| **N** - Negotiable | Sí | Campos opcionales negociables |
| **V** - Valuable | Sí | Necesario para asignación |
| **E** - Estimable | Sí | CRUD simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Listado y validaciones |

### Sprint Backlog - HUF-002

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar modelo de datos para conductor (nombre, cédula, teléfono, licencia, fecha vencimiento) | Backend / BD | Equipo | 3h | Alta | Pendiente |
| SB-002 | Crear tabla conductor en base de datos | BD | Equipo | 3h | Alta | Pendiente |
| SB-003 | Implementar entidad Conductor | Backend | Equipo | 2h | Alta | Pendiente |
| SB-004 | Crear endpoint API para registrar conductor | Backend | Equipo | 4h | Alta | Pendiente |
| SB-005 | Implementar validación de cédula única | Backend | Equipo | 2h | Alta | Pendiente |
| SB-006 | Implementar validaciones de campos obligatorios | Backend | Equipo | 2h | Alta | Pendiente |
| SB-007 | Implementar lógica de alerta por vencimiento de licencia | Backend | Equipo | 3h | Media | Pendiente |
| SB-008 | Crear formulario de registro de conductor | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-009 | Implementar validaciones en frontend (campos requeridos, formatos) | Frontend | Equipo | 3h | Media | Pendiente |
| SB-010 | Implementar mensajes de error y éxito | Frontend | Equipo | 2h | Alta | Pendiente |
| SB-011 | Crear vista de listado de conductores | Frontend | Equipo | 4h | Alta | Pendiente |
| SB-012 | Implementar visualización de alerta de vencimiento (UI) | Frontend | Equipo | 3h | Media | Pendiente |
| SB-013 | Pruebas unitarias backend | QA | Equipo | 3h | Media | Pendiente |
| SB-014 | Pruebas funcionales (registro, duplicados, alertas) | QA | Equipo | 4h | Alta | Pendiente |
| SB-015 | Ajustes y corrección de bugs | General | Equipo | 4h | Alta | Pendiente |