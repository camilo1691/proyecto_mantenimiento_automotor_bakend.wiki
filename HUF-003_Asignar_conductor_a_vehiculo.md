### **HUF-003: Asignar conductor a vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-003 |
| **Título** | Asignar conductor a vehículo |
| **Descripción** | Como supervisor, quiero asignar un conductor existente a un vehículo, para registrar quién opera cada taxi. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-001, HUF-002 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que selecciono un vehículo sin conductor asignado<br>Cuando asigno un conductor de la lista<br>Entonces el vehículo muestra "Conductor asignado: [Nombre]"<br><br>Dado que un vehículo ya tiene conductor<br>Cuando intento asignar otro<br>Entonces pregunta si desea reemplazar y guarda historial<br><br>Dado que consulto el historial del vehículo<br>Cuando reviso asignaciones pasadas<br>Entonces veo lista de conductores con fechas de asignación</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUF-001 y HUF-002 |
| **N** - Negotiable | Sí | Lógica de reemplazo negociable |
| **V** - Valuable | Sí | Control operativo esencial |
| **E** - Estimable | Sí | Relación simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Historial y validaciones |