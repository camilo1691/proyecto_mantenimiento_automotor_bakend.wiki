### **HUF-021: Filtrar historial por rango de fechas**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-021 |
| **Título** | Filtrar historial por rango de fechas |
| **Descripción** | Como dueño de taxi, quiero filtrar el historial de mantenimientos por rango de fechas, para consultar períodos específicos de interés. |
| **Tipo** | Funcional |
| **Módulo** | Portal Dueños de Taxi |
| **Estimación** | 3 puntos |
| **Prioridad** | Could |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-017 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que consulto el historial de mi vehículo<br>Cuando selecciono fecha inicio "01/01/2024" y fecha fin "31/03/2024"<br>Entonces veo solo mantenimientos de ese período<br><br>Dado que aplico filtro de fechas<br>Cuando no hay mantenimientos en el rango<br>Entonces muestra mensaje "No hay registros para el período seleccionado"<br><br>Dado que filtro por fechas<br>Cuando el rango es mayor a 1 año<br>Entonces muestra advertencia "Considere descargar reporte para mejor rendimiento"</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de consulta de historial |
| **N** - Negotiable | Sí | Validaciones de rango negociables |
| **V** - Valuable | Sí | Usabilidad del portal |
| **E** - Estimable | Sí | Filtro de fechas simple |
| **S** - Small | Sí | 3 puntos |
| **T** - Testable | Sí | Resultados filtrados |