### **HUF-001: Registrar vehículo en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-001 |
| **Título** | Registrar vehículo en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo vehículo con sus datos técnicos y documentos, para darlo de alta en la flota. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUT-001, HUT-003 |
| **Criterios de Validación (Gherkin)** | <pre>Escenario 1: Registro exitoso<br>Dado que ingreso datos válidos del vehículo (placa, marca, modelo, año)<br>Cuando guardo el registro<br>Entonces el vehículo aparece en el listado con estado "Activo"<br><br>Escenario 2: Placa duplicada<br>Dado que intento registrar una placa ya existente<br>Cuando guardo el registro<br>Entonces recibo mensaje de error "Placa ya registrada"<br><br>Escenario 3: Adjuntar documentos<br>Dado que registro un vehículo<br>Cuando adjunto SOAT y RTM en PDF<br>Entonces los documentos se almacenan y aparecen en la ficha</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD (HUT-003) |
| **N** - Negotiable | Sí | Campos requeridos negociables |
| **V** - Valuable | Sí | Core del negocio |
| **E** - Estimable | Sí | CRUD estándar |
| **S** - Small | Sí | 8 puntos, 1 semana |
| **T** - Testable | Sí | Verificación en listado y BD |