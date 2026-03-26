### **HUF-008: Registrar servicio en orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-008 |
| **Título** | Registrar servicio en orden de trabajo |
| **Descripción** | Como mecánico, quiero registrar los servicios realizados y repuestos utilizados en una orden de trabajo, para documentar el mantenimiento. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-007, HUF-015 (inventario) |
| **Criterios de Validación (Gherkin)** | <pre>Dado que tengo una orden de trabajo asignada<br>Cuando agrego servicio "Cambio de aceite" con 1 hora de mano de obra<br>Entonces se calcula costo de mano de obra automáticamente<br><br>Dado que agrego repuestos del inventario<br>Cuando selecciono "Filtro de aceite"<br>Entonces descuenta del stock y suma al costo total<br><br>Dado que adjunto fotos del servicio<br>Cuando subo imágenes<br>Entonces se almacenan vinculadas a la orden</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes e inventario |
| **N** - Negotiable | Sí | Campos de servicio negociables |
| **V** - Valuable | Sí | Registro operativo esencial |
| **E** - Estimable | Sí | Complejidad conocida |
| **S** - Small | Sí | 13 puntos, máximo permitido |
| **T** - Testable | Sí | Cálculos y descuentos de stock |