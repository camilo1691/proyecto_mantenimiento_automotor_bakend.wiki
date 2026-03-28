### **HUF-019: Consultar estado de vehículo arrendado**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-019 |
| **Título** | Consultar estado de vehículo arrendado |
| **Descripción** | Como dueño de taxi, quiero consultar el estado y mantenimientos de mi vehículo arrendado, para tener transparencia de la gestión. |
| **Tipo** | Funcional |
| **Módulo** | Portal Dueños de Taxi |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-004, HUF-005 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que me registro con código de autorización<br>Cuando accedo al portal<br>Entonces veo solo mis vehículos asociados<br><br>Dado que consulto un vehículo<br>Cuando reviso historial<br>Entonces veo: mantenimientos realizados, costos, próximos servicios<br><br>Dado que reviso costos<br>Cuando filtro por período<br>Entonces veo total gastado en mantenimiento</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de historial y usuarios |
| **N** - Negotiable | Sí | Datos mostrados negociables |
| **V** - Valuable | Sí | Transparencia con arrendadores |
| **E** - Estimable | Sí | Consulta con restricción de acceso |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Aislamiento de datos |