### **HUT-003: Crear estructura base de datos con Flyway**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUT-003 |
| **Título** | Crear estructura base de datos con Flyway |
| **Descripción** | Como desarrollador, quiero crear las tablas iniciales y migraciones con Flyway, para versionar el esquema de base de datos. |
| **Tipo** | Técnica - Infraestructura |
| **Módulo** | Fundación Técnica |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUT-001 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que ejecuto la aplicación Quarkus<br>Cuando Flyway verifica el esquema<br>Entonces crea automáticamente las tablas si no existen<br><br>Dado que modifico el esquema<br>Cuando agrego una nueva migración V2__<br>Entonces Flyway aplica el cambio al reiniciar</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 (BD configurada) |
| **N** - Negotiable | Sí | Estructura de tablas negociable |
| **V** - Valuable | Sí | Persistencia de datos garantizada |
| **E** - Estimable | Sí | Esquema inicial definido |
| **S** - Small | Sí | 8 puntos, tablas core iniciales |
| **T** - Testable | Sí | Verificación por consultas SQL |