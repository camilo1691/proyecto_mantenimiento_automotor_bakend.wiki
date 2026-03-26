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