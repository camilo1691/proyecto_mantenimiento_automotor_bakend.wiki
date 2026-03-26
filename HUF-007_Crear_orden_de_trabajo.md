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