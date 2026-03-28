### **HUF-017: Visualizar dashboard ejecutivo con KPIs**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-017 |
| **Título** | Visualizar dashboard ejecutivo con KPIs |
| **Descripción** | Como gerente, quiero visualizar indicadores clave de desempeño en un dashboard, para tomar decisiones basadas en datos. |
| **Tipo** | Funcional |
| **Módulo** | Reportes y BI |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Alto |
| **Dependencias** | HUF-004, HUF-007, HUF-014 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que accedo al dashboard<br>Cuando cargo la página<br>Entonces veo: vehículos operativos, en mantenimiento, costo mensual, alertas pendientes<br><br>Dado que selecciono período<br>Cuando cambio a "Últimos 3 meses"<br>Entonces todos los KPIs se actualizan<br><br>Dado que comparo vehículos<br>Cuando selecciono dos unidades<br>Entonces veo comparativo de costos por kilómetro</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de múltiples módulos |
| **N** - Negotiable | Sí | KPIs y visualizaciones negociables |
| **V** - Valuable | Sí | Toma de decisiones estratégica |
| **E** - Estimable | Sí | Agregaciones conocidas |
| **S** - Small | Sí | 13 puntos, máximo permitido |
| **T** - Testable | Sí | Cálculos y gráficos |

---