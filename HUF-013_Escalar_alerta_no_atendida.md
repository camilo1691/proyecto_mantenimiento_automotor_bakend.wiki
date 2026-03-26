### **HUF-013: Escalar alerta no atendida**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-013 |
| **Título** | Escalar alerta no atendida |
| **Descripción** | Como supervisor, quiero que las alertas no atendidas se escalen visualmente a nivel gerencial, para garantizar atención de mantenimientos críticos. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-012 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que una alerta tiene 3 días sin atenderse<br>Cuando el gerente accede al sistema<br>Entonces ve alerta marcada como "Escalada - Atención requerida"<br><br>Dado que una alerta de "Código rojo" no se atiende en 24h<br>Cuando pasa el tiempo<br>Entonces cambia a estado crítico con notificación a dirección<br><br>Dado que consulto alertas escaladas<br>Cuando filtro por tiempo de retraso<br>Entonces veo métrica de cumplimiento del área</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de sistema de alertas |
| **N** - Negotiable | Sí | Tiempos de escalamiento negociables |
| **V** - Valuable | Sí | Control gerencial |
| **E** - Estimable | Sí | Lógica de temporizador |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Cambios de estado por tiempo |