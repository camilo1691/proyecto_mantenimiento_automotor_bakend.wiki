### **HUF-010: Consultar órdenes de trabajo asignadas**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-010 |
| **Título** | Consultar órdenes de trabajo asignadas |
| **Descripción** | Como mecánico, quiero ver mis órdenes de trabajo pendientes, para organizar mi trabajo diario. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-007, HUF-005 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que inicio sesión como mecánico<br>Cuando accedo a "Mis órdenes"<br>Entonces veo solo órdenes asignadas a mí<br><br>Dado que tengo órdenes pendientes<br>Cuando filtro por estado<br>Entonces puedo ver: Pendiente, En proceso, Pausada, Finalizada<br><br>Dado que ordeno por prioridad<br>Cuando aplico filtro<br>Entonces las de "Código rojo" aparecen primero</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes y usuarios |
| **N** - Negotiable | Sí | Filtros y ordenamiento negociables |
| **V** - Valuable | Sí | Productividad del mecánico |
| **E** - Estimable | Sí | Consulta simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Filtros y permisos |


### Sprint Backlog - HUF-010

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar consulta de órdenes de trabajo por usuario (mecánico) | Backend | Equipo | 3h | Alta | Pendiente |
| SB-002 | Validar relación usuario-orden de trabajo (asignación) | Backend | Equipo | 3h | Alta | Pendiente |
| SB-003 | Crear endpoint API para obtener órdenes asignadas al usuario autenticado | Backend | Equipo | 4h | Alta | Pendiente |
| SB-004 | Implementar filtro por estado (Pendiente, En proceso, Pausada, Finalizada) | Backend | Equipo | 3h | Media | Pendiente |
| SB-005 | Implementar ordenamiento por prioridad | Backend | Equipo | 3h | Media | Pendiente |
| SB-006 | Implementar restricción por rol (solo ver sus propias órdenes) | Backend | Equipo | 3h | Alta | Pendiente |
| SB-007 | Crear interfaz "Mis órdenes" | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-008 | Mostrar listado de órdenes con información clave (vehículo, tipo, estado, prioridad) | Frontend | Equipo | 4h | Alta | Pendiente |
| SB-009 | Implementar filtros por estado en frontend | Frontend | Equipo | 3h | Media | Pendiente |
| SB-010 | Implementar ordenamiento por prioridad en frontend | Frontend | Equipo | 3h | Media | Pendiente |
| SB-011 | Resaltar visualmente órdenes de alta prioridad ("Código rojo") | Frontend | Equipo | 3h | Media | Pendiente |
| SB-012 | Pruebas unitarias backend (filtros y seguridad) | QA | Equipo | 3h | Alta | Pendiente |
| SB-013 | Pruebas funcionales (listado, filtros, ordenamiento) | QA | Equipo | 4h | Alta | Pendiente |
| SB-014 | Ajustes y corrección de bugs | General | Equipo | 4h | Alta | Pendiente |