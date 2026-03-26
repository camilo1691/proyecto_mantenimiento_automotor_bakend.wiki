### **HUF-014: Registrar entrada de repuestos al inventario**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-014 |
| **Título** | Registrar entrada de repuestos al inventario |
| **Descripción** | Como supervisor, quiero registrar la entrada de repuestos al inventario, para mantener el stock actualizado. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUT-003 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que recibo una factura de proveedor<br>Cuando registro entrada de 10 filtros de aceite<br>Entonces el stock aumenta y se vincula a factura<br><br>Dado que el repuesto no existe en catálogo<br>Cuando registro entrada<br>Entonces puedo crearlo rápidamente con código OEM<br><br>Dado que consulto el repuesto<br>Cuando reviso historial<br>Entonces veo todas las entradas con fechas y proveedores</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD |
| **N** - Negotiable | Sí | Campos de entrada negociables |
| **V** - Valuable | Sí | Control de inventario esencial |
| **E** - Estimable | Sí | CRUD con relaciones |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Stock y kardex |