### **HUF-008: Registrar servicio en orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-008 |
| **Título** | Registrar servicio en orden de trabajo |
| **Descripción** | Como mecánico, quiero registrar los servicios realizados y repuestos utilizados en una orden de trabajo, para documentar el mantenimiento. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-007, HUF-015 (inventario) |
| **Criterios de Validación (Gherkin)** | <pre>Dado que tengo una orden de trabajo asignada<br>Cuando agrego servicio "Cambio de aceite" con 1 hora de mano de obra<br>Entonces se calcula costo de mano de obra automáticamente<br><br>Dado que agrego repuestos del inventario<br>Cuando selecciono "Filtro de aceite"<br>Entonces descuenta del stock y suma al costo total<br><br>Dado que adjunto fotos del servicio<br>Cuando subo imágenes<br>Entonces se almacenan vinculadas a la orden</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes e inventario |
| **N** - Negotiable | Sí | Campos de servicio negociables |
| **V** - Valuable | Sí | Registro operativo esencial |
| **E** - Estimable | Sí | Complejidad conocida |
| **S** - Small | Sí | 13 puntos, máximo permitido |
| **T** - Testable | Sí | Cálculos y descuentos de stock |


### Sprint Backlog - HUF-008

| ID Tarea | Descripción | Tipo | Responsable | Estimación | Prioridad | Estado |
|----------|------------|------|-------------|------------|-----------|--------|
| SB-001 | Diseñar modelo de detalle de orden de trabajo (servicios, repuestos, costos) | Backend / BD | Equipo | 5h | Alta | Pendiente |
| SB-002 | Diseñar estructura de servicios (nombre, tiempo, costo por hora) | Backend / BD | Equipo | 4h | Alta | Pendiente |
| SB-003 | Diseñar estructura de repuestos vinculados a inventario | Backend / BD | Equipo | 5h | Alta | Pendiente |
| SB-004 | Crear tablas: detalle_orden, servicios, detalle_repuestos | BD | Equipo | 6h | Alta | Pendiente |
| SB-005 | Implementar entidades (DetalleOrden, Servicio, RepuestoDetalle) | Backend | Equipo | 5h | Alta | Pendiente |
| SB-006 | Crear endpoint para agregar servicios a la orden de trabajo | Backend | Equipo | 4h | Alta | Pendiente |
| SB-007 | Implementar cálculo automático de mano de obra (tiempo * tarifa) | Backend | Equipo | 4h | Alta | Pendiente |
| SB-008 | Crear endpoint para agregar repuestos desde inventario | Backend | Equipo | 4h | Alta | Pendiente |
| SB-009 | Integrar con inventario para descontar stock | Backend | Equipo | 6h | Alta | Pendiente |
| SB-010 | Validar disponibilidad de stock antes de agregar repuesto | Backend | Equipo | 3h | Alta | Pendiente |
| SB-011 | Calcular costo total de la orden (servicios + repuestos) | Backend | Equipo | 4h | Alta | Pendiente |
| SB-012 | Implementar carga de imágenes asociadas al servicio | Backend | Equipo | 5h | Media | Pendiente |
| SB-013 | Validar formato y tamaño de imágenes | Backend | Equipo | 3h | Media | Pendiente |
| SB-014 | Crear interfaz para registrar servicios | Frontend | Equipo | 6h | Alta | Pendiente |
| SB-015 | Crear interfaz para seleccionar repuestos desde inventario | Frontend | Equipo | 5h | Alta | Pendiente |
| SB-016 | Mostrar cálculo dinámico de costos en frontend | Frontend | Equipo | 4h | Media | Pendiente |
| SB-017 | Implementar carga de imágenes en frontend | Frontend | Equipo | 4h | Media | Pendiente |
| SB-018 | Pruebas unitarias backend (cálculos, stock, validaciones) | QA | Equipo | 5h | Alta | Pendiente |
| SB-019 | Pruebas funcionales (registro completo de servicio) | QA | Equipo | 6h | Alta | Pendiente |
| SB-020 | Ajustes y corrección de bugs | General | Equipo | 6h | Alta | Pendiente |