### **HUF-006: Consultar auditoría de acciones del sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-006 |
| **Título** | Consultar auditoría de acciones del sistema |
| **Descripción** | Como administrador, quiero consultar el registro de acciones de los usuarios, para trazabilidad y seguridad. |
| **Tipo** | Funcional |
| **Módulo** | Administración |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-005 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que accedo a "Auditoría"<br>Cuando consulto por fecha y usuario<br>Entonces veo: usuario, acción, tabla afectada, fecha/hora, IP<br><br>Dado que filtro por tipo de acción (crear/modificar/eliminar)<br>Cuando aplico el filtro<br>Entonces veo solo acciones de ese tipo<br><br>Dado que selecciono un registro de auditoría<br>Cuando consulto detalle<br>Entonces veo valores antes y después del cambio</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de usuarios y acciones |
| **N** - Negotiable | Sí | Campos auditados negociables |
| **V** - Valuable | Sí | Cumplimiento y seguridad |
| **E** - Estimable | Sí | Patrón de auditoría común |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Logs de acciones |


### Sprint Backlog - HUF-006

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar modelo de auditoría (usuario, acción, tabla, fecha, IP) | Backend / BD | Equipo | 3h | Alta | Pendiente |
| SB-002 | Diseñar estructura para almacenar valores antes y después (old_value, new_value) | Backend / BD | Equipo | 4h | Alta | Pendiente |
| SB-003 | Crear tabla auditoría en base de datos | BD | Equipo | 3h | Alta | Pendiente |
| SB-004 | Implementar entidad Auditoria | Backend | Equipo | 3h | Alta | Pendiente |
| SB-005 | Implementar interceptor o lógica para registrar acciones automáticamente (CRUD) | Backend | Equipo | 6h | Alta | Pendiente |
| SB-006 | Capturar IP del usuario en cada acción | Backend | Equipo | 2h | Media | Pendiente |
| SB-007 | Registrar tipo de acción (crear, actualizar, eliminar) | Backend | Equipo | 2h | Alta | Pendiente |
| SB-008 | Crear endpoint API para consultar auditoría | Backend | Equipo | 4h | Alta | Pendiente |
| SB-009 | Implementar filtros por usuario, fecha y tipo de acción | Backend | Equipo | 4h | Media | Pendiente |
| SB-010 | Implementar consulta de detalle (valores antes y después) | Backend | Equipo | 4h | Alta | Pendiente |
| SB-011 | Crear interfaz de consulta de auditoría | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-012 | Implementar filtros en frontend (usuario, fecha, tipo acción) | Frontend | Equipo | 3h | Media | Pendiente |
| SB-013 | Crear vista de detalle de registro de auditoría | Frontend | Equipo | 4h | Alta | Pendiente |
| SB-014 | Pruebas unitarias backend (registro y consulta) | QA | Equipo | 4h | Alta | Pendiente |
| SB-015 | Pruebas funcionales (filtros y trazabilidad) | QA | Equipo | 4h | Alta | Pendiente |
| SB-016 | Ajustes y corrección de bugs | General | Equipo | 4h | Alta | Pendiente |