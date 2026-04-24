### **HUF-004: Consultar historial médico del vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-004 |
| **Título** | Consultar historial médico del vehículo |
| **Descripción** | Como supervisor, quiero consultar todo el historial de mantenimientos de un vehículo, para conocer su estado y anticipar futuras fallas. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001, HUF-007 (órdenes de trabajo) |
| **Criterios de Validación (Gherkin)** | <pre>Dado que busco un vehículo por placa<br>Cuando accedo a "Historial médico"<br>Entonces veo lista cronológica de todos los mantenimientos<br><br>Dado que hay mantenimientos registrados<br>Cuando filtro por tipo (preventivo/correctivo)<br>Entonces veo solo los del tipo seleccionado<br><br>Dado que consulto el historial<br>Cuando reviso un mantenimiento específico<br>Entonces veo: fecha, taller, servicios, repuestos, costo total, fotos</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes de trabajo |
| **N** - Negotiable | Sí | Filtros y campos mostrados negociables |
| **V** - Valuable | Sí | Trazabilidad esencial |
| **E** - Estimable | Sí | Consulta con joins |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Datos completos y filtros |



### Sprint Backlog - HUF-004

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar modelo de consulta para historial de mantenimientos (relación con órdenes de trabajo) | Backend / BD | Equipo | 4h | Alta | Pendiente |
| SB-002 | Validar estructura de datos proveniente de órdenes de trabajo | Backend | Equipo | 3h | Alta | Pendiente |
| SB-003 | Crear consulta (query) para obtener historial por vehículo (orden cronológico) | Backend | Equipo | 5h | Alta | Pendiente |
| SB-004 | Implementar endpoint API para consultar historial médico por placa | Backend | Equipo | 4h | Alta | Pendiente |
| SB-005 | Implementar filtro por tipo de mantenimiento (preventivo / correctivo) | Backend | Equipo | 3h | Media | Pendiente |
| SB-006 | Implementar consulta detallada de mantenimiento (fecha, taller, servicios, repuestos, costo, fotos) | Backend | Equipo | 5h | Alta | Pendiente |
| SB-007 | Optimizar consultas (joins, índices básicos) | Backend / BD | Equipo | 4h | Media | Pendiente |
| SB-008 | Crear interfaz de búsqueda por placa | Frontend | Equipo | 4h | Alta | Pendiente |
| SB-009 | Crear vista de listado cronológico de mantenimientos | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-010 | Implementar filtro por tipo en frontend | Frontend | Equipo | 3h | Media | Pendiente |
| SB-011 | Crear vista de detalle de mantenimiento | Frontend | Equipo | 4h | Alta | Pendiente |
| SB-012 | Implementar visualización de fotos asociadas | Frontend | Equipo | 3h | Media | Pendiente |
| SB-013 | Pruebas unitarias backend (consultas y filtros) | QA | Equipo | 4h | Alta | Pendiente |
| SB-014 | Pruebas funcionales (búsqueda, filtros, detalle) | QA | Equipo | 5h | Alta | Pendiente |
| SB-015 | Ajustes y corrección de bugs | General | Equipo | 5h | Alta | Pendiente |