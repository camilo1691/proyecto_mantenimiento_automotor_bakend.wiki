### **HUF-015: Asignar repuestos a orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-015 |
| **Título** | Asignar repuestos a orden de trabajo |
| **Descripción** | Como mecánico, quiero asignar repuestos del inventario a una orden de trabajo, para descontar del stock y costear el mantenimiento. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-014, HUF-008 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que tengo stock disponible de 5 filtros<br>Cuando asigno 1 filtro a orden de trabajo<br>Entonces stock baja a 4 y se suma al costo de la orden<br><br>Dado que no hay stock suficiente<br>Cuando intento asignar<br>Entonces recibo alerta "Stock insuficiente - Generar orden de compra"<br><br>Dado que consulto la orden finalizada<br>Cuando reviso repuestos utilizados<br>Entonces veo costo unitario y total de repuestos</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de inventario y órdenes |
| **N** - Negotiable | Sí | Lógica de stock negativo negociable |
| **V** - Valuable | Sí | Control de costos preciso |
| **E** - Estimable | Sí | Transacción de stock |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Descuento y costeo |