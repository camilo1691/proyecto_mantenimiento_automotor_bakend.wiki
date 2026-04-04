### **HUF-001: Registrar vehículo en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-001 |
| **Título** | Registrar vehículo en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo vehículo con datos obligatorios (placa, marca, modelo, año, color, número de motor, número de chasis-VIN, tipo de combustible, capacidad de pasajeros, tipo de servicio) y documentos (tarjeta de propiedad, SOAT con fecha de vencimiento, revisión técnico-mecánica con fecha de vencimiento, seguro contractual/extracontractual, tarjeta de operación, fotos del vehículo), para darlo de alta en la flota con estado "Activo", "Inactivo" o "Pre-registro" según vigencia de documentos. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Criterios de Validación (Gherkin)** | <pre>
</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD (HUT-003) |
| **N** - Negotiable | Sí | Campos requeridos negociables |
| **V** - Valuable | Sí | Core del negocio |
| **E** - Estimable | Sí | CRUD estándar |
| **S** - Small | Sí | 8 puntos, 1 semana |
| **T** - Testable | Sí | Verificación en listado y BD |