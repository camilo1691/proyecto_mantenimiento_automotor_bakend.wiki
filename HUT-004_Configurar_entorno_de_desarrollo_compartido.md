### **HUT-004: Configurar entorno de desarrollo compartido**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUT-004 |
| **Título** | Configurar entorno de desarrollo compartido |
| **Descripción** | Como equipo de desarrollo, quiero configurar Docker Compose con todos los servicios, para que ambos desarrolladores trabajen con el mismo entorno. |
| **Tipo** | Técnica - Infraestructura |
| **Módulo** | Fundación Técnica |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUT-001, HUT-003 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que clono el repositorio<br>Cuando ejecuto docker-compose up<br>Entonces levanta: PostgreSQL, backend Quarkus y frontend React<br><br>Dado que otro desarrollador clona el proyecto<br>Cuando sigue el README.md<br>Entonces tiene el sistema funcionando en menos de 10 minutos</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 y HUT-003 |
| **N** - Negotiable | Sí | Herramientas y versión de Docker negociables |
| **V** - Valuable | Sí | Productividad del equipo |
| **E** - Estimable | Sí | Tarea estándar de DevOps |
| **S** - Small | Sí | 5 puntos, configuración simple |
| **T** - Testable | Sí | Verificación en máquina limpia |