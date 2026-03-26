### **HUT-002: Implementar autenticación JWT con Quarkus Security**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUT-002 |
| **Título** | Implementar autenticación JWT con Quarkus Security |
| **Descripción** | Como desarrollador, quiero implementar autenticación JWT desde cero, para permitir el control de acceso de usuarios sin servicios externos. |
| **Tipo** | Técnica - Arquitectura |
| **Módulo** | Fundación Técnica |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Alto |
| **Dependencias** | HUT-001 |
| **Criterios de Validación (Gherkin)** | <pre>Dado que un usuario existe en el sistema<br>Cuando envía credenciales correctas al endpoint /login<br>Entonces recibe un token JWT válido<br><br>Dado que tengo un token JWT válido<br>Cuando accedo a un endpoint protegido<br>Entonces obtengo acceso autorizado<br><br>Dado que tengo un token JWT expirado<br>Cuando accedo a un endpoint protegido<br>Entonces recibo error 401 Unauthorized</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 (usuarios en BD) |
| **N** - Negotiable | Sí | Detalles de expiración, claims negociables |
| **V** - Valuable | Sí | Seguridad esencial del sistema |
| **E** - Estimable | Sí | Patrón estándar, documentación Quarkus |
| **S** - Small | Sí | 13 puntos, máximo para 1 sprint |
| **T** - Testable | Sí | Pruebas con Postman/integración |