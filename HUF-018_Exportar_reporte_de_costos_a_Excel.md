### **HUF-018: Exportar reporte de costos a Excel**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-018 |
| **Título** | Exportar reporte de costos a Excel |
| **Descripción** | Como supervisor, quiero exportar reportes de costos a formato Excel, para análisis externo y presentaciones. |
| **Tipo** | Funcional |
| **Módulo** | Reportes y BI |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-017 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que filtro reporte por fechas y vehículos<br>Cuando selecciono "Exportar a Excel"<br>Entonces descargo archivo .xlsx con datos formateados<br><br>Dado que abro el Excel exportado<br>Cuando reviso contenido<br>Entonces veo: columnas ordenadas, totales, formato de moneda<br><br>Dado que el reporte es grande<br>Cuando exporto más de 1000 registros<br>Entonces se genera sin error y con barra de progreso</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de datos de reportes |
| **N** - Negotiable | Sí | Formato y columnas negociables |
| **V** - Valuable | Sí | Integración con herramientas ofimáticas |
| **E** - Estimable | Sí | Librería Apache POI estándar |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Apertura en Excel |