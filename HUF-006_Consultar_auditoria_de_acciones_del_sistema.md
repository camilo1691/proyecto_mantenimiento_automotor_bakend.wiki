### **HUF-006: Consultar auditoría de acciones del sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-006 |
| **Título** | Consultar auditoría de acciones del sistema |
| **Descripción** | Como administrador, quiero consultar el registro de acciones de los usuarios, para trazabilidad y seguridad. |
| **Tipo** | Funcional |
| **Módulo** | Administración |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-005 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que accedo a "Auditoría"<br>Cuando consulto por fecha y usuario<br>Entonces veo: usuario, acción, tabla afectada, fecha/hora, IP<br><br>Dado que filtro por tipo de acción (crear/modificar/eliminar)<br>Cuando aplico el filtro<br>Entonces veo solo acciones de ese tipo<br><br>Dado que selecciono un registro de auditoría<br>Cuando consulto detalle<br>Entonces veo valores antes y después del cambio</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de usuarios y acciones |
| **N** - Negotiable | Sí | Campos auditados negociables |
| **V** - Valuable | Sí | Cumplimiento y seguridad |
| **E** - Estimable | Sí | Patrón de auditoría común |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Logs de acciones |