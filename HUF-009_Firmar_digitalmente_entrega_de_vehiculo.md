### **HUF-009: Firmar digitalmente entrega de vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-009 |
| **Título** | Firmar digitalmente entrega de vehículo |
| **Descripción** | Como mecánico, quiero registrar la entrega del vehículo con firma digital del conductor, para cerrar la orden de trabajo formalmente. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-008 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que completé los servicios de la orden<br>Cuando solicito firma de entrega<br>Entonces el sistema genera acta digital<br><br>Dado que el conductor acepta el trabajo<br>Cuando ingresa PIN de 4 dígitos<br>Entonces la orden cambia a estado "Finalizada"<br><br>Dado que consulto la orden finalizada<br>Cuando reviso detalle<br>Entonces veo: fecha entrega, firmante, kilometraje de salida</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de orden completada |
| **N** - Negotiable | Sí | Método de firma negociable (PIN/firma/código) |
| **V** - Valuable | Sí | Trazabilidad legal del servicio |
| **E** - Estimable | Sí | Flujo simple de cierre |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Cambio de estado y registro |

### **HUF-009: Firmar digitalmente entrega de vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-009 |
| **Título** | Firmar digitalmente entrega de vehículo |
| **Descripción** | Como mecánico, quiero registrar la entrega del vehículo con firma digital del conductor, para cerrar la orden de trabajo formalmente. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-008 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que completé los servicios de la orden<br>Cuando solicito firma de entrega<br>Entonces el sistema genera acta digital<br><br>Dado que el conductor acepta el trabajo<br>Cuando ingresa PIN de 4 dígitos<br>Entonces la orden cambia a estado "Finalizada"<br><br>Dado que consulto la orden finalizada<br>Cuando reviso detalle<br>Entonces veo: fecha entrega, firmante, kilometraje de salida</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de orden completada |
| **N** - Negotiable | Sí | Método de firma negociable (PIN/firma/código) |
| **V** - Valuable | Sí | Trazabilidad legal del servicio |
| **E** - Estimable | Sí | Flujo simple de cierre |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Cambio de estado y registro |