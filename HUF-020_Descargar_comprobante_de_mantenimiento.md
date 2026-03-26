### **HUF-020: Descargar comprobante de mantenimiento**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-020 |
| **Título** | Descargar comprobante de mantenimiento |
| **Descripción** | Como dueño de taxi, quiero descargar el comprobante de un mantenimiento en PDF, para tener respaldo contable de los gastos. |
| **Tipo** | Funcional |
| **Módulo** | Portal Dueños de Taxi |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-017 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que consulto un mantenimiento específico<br>Cuando selecciono "Descargar comprobante"<br>Entonces genera PDF con datos del servicio y firma digital<br><br>Dado que abro el PDF descargado<br>Cuando reviso contenido<br>Entonces veo: datos del vehículo, taller, servicios, repuestos, costos, fecha</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de consulta de mantenimientos |
| **N** - Negotiable | Sí | Formato del PDF negociable |
| **V** - Valuable | Sí | Respaldo contable para dueños |
| **E** - Estimable | Sí | Generación de PDF estándar |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Descarga y apertura de PDF |