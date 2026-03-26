### **HUF-002: Registrar conductor en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-002 |
| **Título** | Registrar conductor en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo conductor con datos básicos, para tener el listado de conductores disponibles. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUT-001, HUT-003 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que ingreso nombre, cédula, teléfono y licencia<br>Cuando guardo el conductor<br>Entonces aparece en el listado de conductores activos<br><br>Dado que ingreso una cédula duplicada<br>Cuando intento guardar<br>Entonces recibo error "Conductor ya registrado"<br><br>Dado que la licencia está próxima a vencer<br>Cuando consulto el conductor<br>Entonces veo alerta visual de vencimiento</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD |
| **N** - Negotiable | Sí | Campos opcionales negociables |
| **V** - Valuable | Sí | Necesario para asignación |
| **E** - Estimable | Sí | CRUD simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Listado y validaciones |