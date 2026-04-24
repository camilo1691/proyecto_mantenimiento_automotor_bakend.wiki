### **HUF-007: Crear orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-007 |
| **Título** | Crear orden de trabajo |
| **Descripción** | Como supervisor, quiero crear una orden de trabajo para un vehículo, para iniciar un mantenimiento preventivo o correctivo. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001, HUF-003 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que selecciono un vehículo activo<br>Cuando creo orden de trabajo con tipo y descripción<br>Entonces se genera número único correlativo (OT-2024-XXXX)<br><br>Dado que la orden es "Correctiva"<br>Cuando la guardo<br>Entonces tiene prioridad "Alta" por defecto<br><br>Dado que la orden es "Preventiva"<br>Cuando la guardo<br>Entonces calcula fecha sugerida basada en último mantenimiento</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de vehículos y conductores |
| **N** - Negotiable | Sí | Flujo de creación negociable |
| **V** - Valuable | Sí | Core del proceso de mantenimiento |
| **E** - Estimable | Sí | Flujo de negocio definido |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Generación de número único |


### Sprint Backlog - HUF-007

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar modelo de Orden de Trabajo (vehículo, tipo, descripción, prioridad, estado, fecha) | Backend / BD | Equipo | 4h | Alta | Pendiente |
| SB-002 | Diseñar estructura para número único correlativo (formato OT-YYYY-XXXX) | Backend / BD | Equipo | 4h | Alta | Pendiente |
| SB-003 | Crear tabla orden_trabajo en base de datos | BD | Equipo | 4h | Alta | Pendiente |
| SB-004 | Implementar entidad OrdenTrabajo | Backend | Equipo | 3h | Alta | Pendiente |
| SB-005 | Implementar generación de número único correlativo | Backend | Equipo | 5h | Alta | Pendiente |
| SB-006 | Crear endpoint API para crear orden de trabajo | Backend | Equipo | 4h | Alta | Pendiente |
| SB-007 | Validar que el vehículo exista y esté activo | Backend | Equipo | 2h | Alta | Pendiente |
| SB-008 | Implementar lógica de prioridad automática (correctiva = alta) | Backend | Equipo | 2h | Alta | Pendiente |
| SB-009 | Implementar cálculo de fecha sugerida para mantenimiento preventivo | Backend | Equipo | 5h | Media | Pendiente |
| SB-010 | Consultar último mantenimiento del vehículo | Backend | Equipo | 4h | Media | Pendiente |
| SB-011 | Crear formulario de creación de orden de trabajo | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-012 | Implementar selección de vehículo y tipo de mantenimiento | Frontend | Equipo | 3h | Alta | Pendiente |
| SB-013 | Implementar visualización del número generado | Frontend | Equipo | 2h | Media | Pendiente |
| SB-014 | Implementar mensajes de éxito y error | Frontend | Equipo | 2h | Media | Pendiente |
| SB-015 | Pruebas unitarias backend (generación, validaciones) | QA | Equipo | 4h | Alta | Pendiente |
| SB-016 | Pruebas funcionales (creación, prioridad, fechas) | QA | Equipo | 5h | Alta | Pendiente |
| SB-017 | Ajustes y corrección de bugs | General | Equipo | 5h | Alta | Pendiente |