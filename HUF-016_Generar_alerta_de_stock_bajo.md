### **HUF-016: Generar alerta de stock bajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-016 |
| **Título** | Generar alerta de stock bajo |
| **Descripción** | Como supervisor, quiero recibir alertas cuando el stock de un repuesto esté por debajo del mínimo, para programar compras. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-014 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que configuro stock mínimo de 5 filtros<br>Cuando el inventario baja a 4<br>Entonces genera alerta "Stock bajo - Filtro de aceite"<br><br>Dado que hay múltiples repuestos con stock bajo<br>Cuando consulto alertas<br>Entonces veo sugerencia de cantidad a ordenar<br><br>Dado que genero orden de compra desde alerta<br>Cuando selecciono proveedor<br>Entonces crea borrador con repuestos y cantidades sugeridas</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de inventario |
| **N** - Negotiable | Sí | Cálculo de cantidad sugerida negociable |
| **V** - Valuable | Sí | Evita quedarse sin repuestos |
| **E** - Estimable | Sí | Comparación simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Disparo por umbral |