### **HUF-012: Recibir alerta de mantenimiento próximo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-012 |
| **Título** | Recibir alerta de mantenimiento próximo |
| **Descripción** | Como supervisor, quiero recibir alertas visuales en el dashboard cuando un vehículo esté próximo a mantenimiento, para programar la orden de trabajo. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-011 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que un vehículo alcanza umbral de alerta<br>Cuando el supervisor accede al dashboard<br>Entonces ve notificación visual (badge/color)<br><br>Dado que hay múltiples alertas<br>Cuando consulto el panel<br>Entonces veo priorizadas por urgencia (rojo/amarillo/verde)<br><br>Dado que hago clic en una alerta<br>Cuando selecciono "Crear orden"<br>Entonces redirige a formulario con datos prellenados</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de motor de alertas |
| **N** - Negotiable | Sí | Visualización negociable |
| **V** - Valuable | Sí | Prevención de fallas |
| **E** - Estimable | Sí | Consulta programada |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Colores y redirección |