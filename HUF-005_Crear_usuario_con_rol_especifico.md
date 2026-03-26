### **HUF-005: Crear usuario con rol específico**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-005 |
| **Título** | Crear usuario con rol específico |
| **Descripción** | Como administrador, quiero crear usuarios con roles diferenciados, para controlar el acceso al sistema según responsabilidades. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota / Administración |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUT-002 (JWT implementado) |
| **Criterios de Validación (Gherkin)** | <pre>Dado que ingreso email, nombre y selecciono rol<br>Cuando guardo el usuario<br>Entonces recibe email con credenciales temporales<br><br>Dado que creo un usuario "Supervisor"<br>Cuando inicia sesión<br>Entonces ve solo menú de flota y taller<br><br>Dado que creo un usuario "Mecánico"<br>Cuando inicia sesión<br>Entonces ve solo órdenes de trabajo asignadas</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de autenticación JWT |
| **N** - Negotiable | Sí | Roles y permisos negociables |
| **V** - Valuable | Sí | Seguridad y control de acceso |
| **E** - Estimable | Sí | RBAC estándar |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Login con diferentes roles |