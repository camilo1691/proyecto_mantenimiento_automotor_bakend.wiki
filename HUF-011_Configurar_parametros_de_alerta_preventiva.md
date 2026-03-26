### **HUF-011: Configurar parámetros de alerta preventiva**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-011 |
| **Título** | Configurar parámetros de alerta preventiva |
| **Descripción** | Como administrador, quiero configurar los umbrales de alerta por tipo de vehículo, para automatizar el mantenimiento preventivo. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que configuro tipo de vehículo "Sedán"<br>Cuando establezco cambio de aceite cada 5.000 km<br>Entonces el sistema guarda la regla<br><br>Dado que un vehículo alcanza 4.800 km<br>Cuando el sistema evalúa alertas<br>Entonces genera notificación "Próximo cambio de aceite"<br><br>Dado que configuro alerta de RTM<br>Cuando establezco 30, 15 y 7 días antes<br>Entonces el sistema programa alertas escalonadas</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de tipos de vehículo |
| **N** - Negotiable | Sí | Parámetros y umbrales negociables |
| **V** - Valuable | Sí | Automatización core del sistema |
| **E** - Estimable | Sí | Motor de reglas definido |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Disparo de alertas |