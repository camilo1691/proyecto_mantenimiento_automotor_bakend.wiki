### **HUT-001: Configurar proyecto Quarkus con PostgreSQL local**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUT-001 |
| **Título** | Configurar proyecto Quarkus con PostgreSQL local |
| **Descripción** | Como desarrollador, quiero configurar el proyecto Quarkus con conexión a PostgreSQL local, para establecer la base técnica del backend. |
| **Tipo** | Técnica - Infraestructura |
| **Módulo** | Fundación Técnica |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | Ninguna |
| **Criterios de Validación (Gherkin)** | <pre>Dado que tengo Docker instalado<br>Cuando ejecuto docker-compose up postgresql<br>Entonces la base de datos está accesible en localhost:5432<br><br>Dado que el proyecto Quarkus está configurado<br>Cuando ejecuto ./mvnw quarkus:dev<br>Entonces la aplicación inicia sin errores de conexión a BD</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | Sí | No depende de otras historias |
| **N** - Negotiable | No | Configuración técnica estándar |
| **V** - Valuable | Sí | Habilita todo el desarrollo posterior |
| **E** - Estimable | Sí | Tarea técnica bien definida |
| **S** - Small | Sí | 8 puntos, completable en 1 sprint |
| **T** - Testable | Sí | Verificación por conexión exitosa |

---