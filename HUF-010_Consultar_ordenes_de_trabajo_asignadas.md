### **HUF-010: Consultar órdenes de trabajo asignadas**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-010 |
| **Título** | Consultar órdenes de trabajo asignadas |
| **Descripción** | Como mecánico, quiero ver mis órdenes de trabajo pendientes, para organizar mi trabajo diario. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-007, HUF-005 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que inicio sesión como mecánico<br>Cuando accedo a "Mis órdenes"<br>Entonces veo solo órdenes asignadas a mí<br><br>Dado que tengo órdenes pendientes<br>Cuando filtro por estado<br>Entonces puedo ver: Pendiente, En proceso, Pausada, Finalizada<br><br>Dado que ordeno por prioridad<br>Cuando aplico filtro<br>Entonces las de "Código rojo" aparecen primero</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes y usuarios |
| **N** - Negotiable | Sí | Filtros y ordenamiento negociables |
| **V** - Valuable | Sí | Productividad del mecánico |
| **E** - Estimable | Sí | Consulta simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Filtros y permisos |