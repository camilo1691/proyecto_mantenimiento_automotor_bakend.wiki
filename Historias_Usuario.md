# 6. CATÁLOGO DE HISTORIAS DE USUARIO

## 6.1 Historias Técnicas (HUT) - Fundación del Sistema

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que tengo Docker instalado&lt;br&gt;Cuando ejecuto docker-compose up postgresql&lt;br&gt;Entonces la base de datos está accesible en localhost:5432&lt;br&gt;&lt;br&gt;Dado que el proyecto Quarkus está configurado&lt;br&gt;Cuando ejecuto ./mvnw quarkus:dev&lt;br&gt;Entonces la aplicación inicia sin errores de conexión a BD&lt;/pre&gt; |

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que un usuario existe en el sistema&lt;br&gt;Cuando envía credenciales correctas al endpoint /login&lt;br&gt;Entonces recibe un token JWT válido&lt;br&gt;&lt;br&gt;Dado que tengo un token JWT válido&lt;br&gt;Cuando accedo a un endpoint protegido&lt;br&gt;Entonces obtengo acceso autorizado&lt;br&gt;&lt;br&gt;Dado que tengo un token JWT expirado&lt;br&gt;Cuando accedo a un endpoint protegido&lt;br&gt;Entonces recibo error 401 Unauthorized&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 (usuarios en BD) |
| **N** - Negotiable | Sí | Detalles de expiración, claims negociables |
| **V** - Valuable | Sí | Seguridad esencial del sistema |
| **E** - Estimable | Sí | Patrón estándar, documentación Quarkus |
| **S** - Small | Sí | 13 puntos, máximo para 1 sprint |
| **T** - Testable | Sí | Pruebas con Postman/integración |

---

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que ejecuto la aplicación Quarkus&lt;br&gt;Cuando Flyway verifica el esquema&lt;br&gt;Entonces crea automáticamente las tablas si no existen&lt;br&gt;&lt;br&gt;Dado que modifico el esquema&lt;br&gt;Cuando agrego una nueva migración V2__&lt;br&gt;Entonces Flyway aplica el cambio al reiniciar&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 (BD configurada) |
| **N** - Negotiable | Sí | Estructura de tablas negociable |
| **V** - Valuable | Sí | Persistencia de datos garantizada |
| **E** - Estimable | Sí | Esquema inicial definido |
| **S** - Small | Sí | 8 puntos, tablas core iniciales |
| **T** - Testable | Sí | Verificación por consultas SQL |

---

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que clono el repositorio&lt;br&gt;Cuando ejecuto docker-compose up&lt;br&gt;Entonces levanta: PostgreSQL, backend Quarkus y frontend React&lt;br&gt;&lt;br&gt;Dado que otro desarrollador clona el proyecto&lt;br&gt;Cuando sigue el README.md&lt;br&gt;Entonces tiene el sistema funcionando en menos de 10 minutos&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUT-001 y HUT-003 |
| **N** - Negotiable | Sí | Herramientas y versión de Docker negociables |
| **V** - Valuable | Sí | Productividad del equipo |
| **E** - Estimable | Sí | Tarea estándar de DevOps |
| **S** - Small | Sí | 5 puntos, configuración simple |
| **T** - Testable | Sí | Verificación en máquina limpia |

---

## 6.2 Historias Funcionales (HUF) - Módulo: Gestión de Flota

### **HUF-001: Registrar vehículo en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-001 |
| **Título** | Registrar vehículo en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo vehículo con sus datos técnicos y documentos, para darlo de alta en la flota. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUT-001, HUT-003 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Escenario 1: Registro exitoso&lt;br&gt;Dado que ingreso datos válidos del vehículo (placa, marca, modelo, año)&lt;br&gt;Cuando guardo el registro&lt;br&gt;Entonces el vehículo aparece en el listado con estado "Activo"&lt;br&gt;&lt;br&gt;Escenario 2: Placa duplicada&lt;br&gt;Dado que intento registrar una placa ya existente&lt;br&gt;Cuando guardo el registro&lt;br&gt;Entonces recibo mensaje de error "Placa ya registrada"&lt;br&gt;&lt;br&gt;Escenario 3: Adjuntar documentos&lt;br&gt;Dado que registro un vehículo&lt;br&gt;Cuando adjunto SOAT y RTM en PDF&lt;br&gt;Entonces los documentos se almacenan y aparecen en la ficha&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD (HUT-003) |
| **N** - Negotiable | Sí | Campos requeridos negociables |
| **V** - Valuable | Sí | Core del negocio |
| **E** - Estimable | Sí | CRUD estándar |
| **S** - Small | Sí | 8 puntos, 1 semana |
| **T** - Testable | Sí | Verificación en listado y BD |

---

### **HUF-002: Registrar conductor en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-002 |
| **Título** | Registrar conductor en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo conductor con datos básicos, para tener el listado de conductores disponibles. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUT-001, HUT-003 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que ingreso nombre, cédula, teléfono y licencia&lt;br&gt;Cuando guardo el conductor&lt;br&gt;Entonces aparece en el listado de conductores activos&lt;br&gt;&lt;br&gt;Dado que ingreso una cédula duplicada&lt;br&gt;Cuando intento guardar&lt;br&gt;Entonces recibo error "Conductor ya registrado"&lt;br&gt;&lt;br&gt;Dado que la licencia está próxima a vencer&lt;br&gt;Cuando consulto el conductor&lt;br&gt;Entonces veo alerta visual de vencimiento&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD |
| **N** - Negotiable | Sí | Campos opcionales negociables |
| **V** - Valuable | Sí | Necesario para asignación |
| **E** - Estimable | Sí | CRUD simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Listado y validaciones |

---

### **HUF-003: Asignar conductor a vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-003 |
| **Título** | Asignar conductor a vehículo |
| **Descripción** | Como supervisor, quiero asignar un conductor existente a un vehículo, para registrar quién opera cada taxi. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-001, HUF-002 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que selecciono un vehículo sin conductor asignado&lt;br&gt;Cuando asigno un conductor de la lista&lt;br&gt;Entonces el vehículo muestra "Conductor asignado: [Nombre]"&lt;br&gt;&lt;br&gt;Dado que un vehículo ya tiene conductor&lt;br&gt;Cuando intento asignar otro&lt;br&gt;Entonces pregunta si desea reemplazar y guarda historial&lt;br&gt;&lt;br&gt;Dado que consulto el historial del vehículo&lt;br&gt;Cuando reviso asignaciones pasadas&lt;br&gt;Entonces veo lista de conductores con fechas de asignación&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de HUF-001 y HUF-002 |
| **N** - Negotiable | Sí | Lógica de reemplazo negociable |
| **V** - Valuable | Sí | Control operativo esencial |
| **E** - Estimable | Sí | Relación simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Historial y validaciones |

---

### **HUF-004: Consultar historial médico del vehículo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-004 |
| **Título** | Consultar historial médico del vehículo |
| **Descripción** | Como supervisor, quiero consultar todo el historial de mantenimientos de un vehículo, para conocer su estado y anticipar futuras fallas. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001, HUF-007 (órdenes de trabajo) |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que busco un vehículo por placa&lt;br&gt;Cuando accedo a "Historial médico"&lt;br&gt;Entonces veo lista cronológica de todos los mantenimientos&lt;br&gt;&lt;br&gt;Dado que hay mantenimientos registrados&lt;br&gt;Cuando filtro por tipo (preventivo/correctivo)&lt;br&gt;Entonces veo solo los del tipo seleccionado&lt;br&gt;&lt;br&gt;Dado que consulto el historial&lt;br&gt;Cuando reviso un mantenimiento específico&lt;br&gt;Entonces veo: fecha, taller, servicios, repuestos, costo total, fotos&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes de trabajo |
| **N** - Negotiable | Sí | Filtros y campos mostrados negociables |
| **V** - Valuable | Sí | Trazabilidad esencial |
| **E** - Estimable | Sí | Consulta con joins |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Datos completos y filtros |

---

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que ingreso email, nombre y selecciono rol&lt;br&gt;Cuando guardo el usuario&lt;br&gt;Entonces recibe email con credenciales temporales&lt;br&gt;&lt;br&gt;Dado que creo un usuario "Supervisor"&lt;br&gt;Cuando inicia sesión&lt;br&gt;Entonces ve solo menú de flota y taller&lt;br&gt;&lt;br&gt;Dado que creo un usuario "Mecánico"&lt;br&gt;Cuando inicia sesión&lt;br&gt;Entonces ve solo órdenes de trabajo asignadas&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de autenticación JWT |
| **N** - Negotiable | Sí | Roles y permisos negociables |
| **V** - Valuable | Sí | Seguridad y control de acceso |
| **E** - Estimable | Sí | RBAC estándar |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Login con diferentes roles |

---

### **HUF-006: Consultar auditoría de acciones del sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-006 |
| **Título** | Consultar auditoría de acciones del sistema |
| **Descripción** | Como administrador, quiero consultar el registro de acciones de los usuarios, para trazabilidad y seguridad. |
| **Tipo** | Funcional |
| **Módulo** | Administración |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-005 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que accedo a "Auditoría"&lt;br&gt;Cuando consulto por fecha y usuario&lt;br&gt;Entonces veo: usuario, acción, tabla afectada, fecha/hora, IP&lt;br&gt;&lt;br&gt;Dado que filtro por tipo de acción (crear/modificar/eliminar)&lt;br&gt;Cuando aplico el filtro&lt;br&gt;Entonces veo solo acciones de ese tipo&lt;br&gt;&lt;br&gt;Dado que selecciono un registro de auditoría&lt;br&gt;Cuando consulto detalle&lt;br&gt;Entonces veo valores antes y después del cambio&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de usuarios y acciones |
| **N** - Negotiable | Sí | Campos auditados negociables |
| **V** - Valuable | Sí | Cumplimiento y seguridad |
| **E** - Estimable | Sí | Patrón de auditoría común |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Logs de acciones |

---

## 6.3 Historias Funcionales (HUF) - Módulo: Gestión de Taller

### **HUF-007: Crear orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-007 |
| **Título** | Crear orden de trabajo |
| **Descripción** | Como supervisor, quiero crear una orden de trabajo para un vehículo, para iniciar un mantenimiento preventivo o correctivo. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001, HUF-003 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que selecciono un vehículo activo&lt;br&gt;Cuando creo orden de trabajo con tipo y descripción&lt;br&gt;Entonces se genera número único correlativo (OT-2024-XXXX)&lt;br&gt;&lt;br&gt;Dado que la orden es "Correctiva"&lt;br&gt;Cuando la guardo&lt;br&gt;Entonces tiene prioridad "Alta" por defecto&lt;br&gt;&lt;br&gt;Dado que la orden es "Preventiva"&lt;br&gt;Cuando la guardo&lt;br&gt;Entonces calcula fecha sugerida basada en último mantenimiento&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de vehículos y conductores |
| **N** - Negotiable | Sí | Flujo de creación negociable |
| **V** - Valuable | Sí | Core del proceso de mantenimiento |
| **E** - Estimable | Sí | Flujo de negocio definido |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Generación de número único |

---

### **HUF-008: Registrar servicio en orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-008 |
| **Título** | Registrar servicio en orden de trabajo |
| **Descripción** | Como mecánico, quiero registrar los servicios realizados y repuestos utilizados en una orden de trabajo, para documentar el mantenimiento. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Taller |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-007, HUF-015 (inventario) |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que tengo una orden de trabajo asignada&lt;br&gt;Cuando agrego servicio "Cambio de aceite" con 1 hora de mano de obra&lt;br&gt;Entonces se calcula costo de mano de obra automáticamente&lt;br&gt;&lt;br&gt;Dado que agrego repuestos del inventario&lt;br&gt;Cuando selecciono "Filtro de aceite"&lt;br&gt;Entonces descuenta del stock y suma al costo total&lt;br&gt;&lt;br&gt;Dado que adjunto fotos del servicio&lt;br&gt;Cuando subo imágenes&lt;br&gt;Entonces se almacenan vinculadas a la orden&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes e inventario |
| **N** - Negotiable | Sí | Campos de servicio negociables |
| **V** - Valuable | Sí | Registro operativo esencial |
| **E** - Estimable | Sí | Complejidad conocida |
| **S** - Small | Sí | 13 puntos, máximo permitido |
| **T** - Testable | Sí | Cálculos y descuentos de stock |

---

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que completé los servicios de la orden&lt;br&gt;Cuando solicito firma de entrega&lt;br&gt;Entonces el sistema genera acta digital&lt;br&gt;&lt;br&gt;Dado que el conductor acepta el trabajo&lt;br&gt;Cuando ingresa PIN de 4 dígitos&lt;br&gt;Entonces la orden cambia a estado "Finalizada"&lt;br&gt;&lt;br&gt;Dado que consulto la orden finalizada&lt;br&gt;Cuando reviso detalle&lt;br&gt;Entonces veo: fecha entrega, firmante, kilometraje de salida&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de orden completada |
| **N** - Negotiable | Sí | Método de firma negociable (PIN/firma/código) |
| **V** - Valuable | Sí | Trazabilidad legal del servicio |
| **E** - Estimable | Sí | Flujo simple de cierre |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Cambio de estado y registro |

---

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
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que inicio sesión como mecánico&lt;br&gt;Cuando accedo a "Mis órdenes"&lt;br&gt;Entonces veo solo órdenes asignadas a mí&lt;br&gt;&lt;br&gt;Dado que tengo órdenes pendientes&lt;br&gt;Cuando filtro por estado&lt;br&gt;Entonces puedo ver: Pendiente, En proceso, Pausada, Finalizada&lt;br&gt;&lt;br&gt;Dado que ordeno por prioridad&lt;br&gt;Cuando aplico filtro&lt;br&gt;Entonces las de "Código rojo" aparecen primero&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de órdenes y usuarios |
| **N** - Negotiable | Sí | Filtros y ordenamiento negociables |
| **V** - Valuable | Sí | Productividad del mecánico |
| **E** - Estimable | Sí | Consulta simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Filtros y permisos |

---

## 6.4 Historias Funcionales (HUF) - Módulo: Alertas y Notificaciones

### **HUF-011: Configurar parámetros de alerta preventiva**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-011 |
| **Título** | Configurar parámetros de alerta preventiva |
| **Descripción** | Como administrador, quiero configurar los umbrales de alerta por tipo de vehículo, para automatizar el mantenimiento preventivo. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-001 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que configuro tipo de vehículo "Sedán"&lt;br&gt;Cuando establezco cambio de aceite cada 5.000 km&lt;br&gt;Entonces el sistema guarda la regla&lt;br&gt;&lt;br&gt;Dado que un vehículo alcanza 4.800 km&lt;br&gt;Cuando el sistema evalúa alertas&lt;br&gt;Entonces genera notificación "Próximo cambio de aceite"&lt;br&gt;&lt;br&gt;Dado que configuro alerta de RTM&lt;br&gt;Cuando establezco 30, 15 y 7 días antes&lt;br&gt;Entonces el sistema programa alertas escalonadas&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de tipos de vehículo |
| **N** - Negotiable | Sí | Parámetros y umbrales negociables |
| **V** - Valuable | Sí | Automatización core del sistema |
| **E** - Estimable | Sí | Motor de reglas definido |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Disparo de alertas |

---

### **HUF-012: Recibir alerta de mantenimiento próximo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-012 |
| **Título** | Recibir alerta de mantenimiento próximo |
| **Descripción** | Como supervisor, quiero recibir alertas visuales en el dashboard cuando un vehículo esté próximo a mantenimiento, para programar la orden de trabajo. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 5 puntos |
| **Prioridad** | Must |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-011 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que un vehículo alcanza umbral de alerta&lt;br&gt;Cuando el supervisor accede al dashboard&lt;br&gt;Entonces ve notificación visual (badge/color)&lt;br&gt;&lt;br&gt;Dado que hay múltiples alertas&lt;br&gt;Cuando consulto el panel&lt;br&gt;Entonces veo priorizadas por urgencia (rojo/amarillo/verde)&lt;br&gt;&lt;br&gt;Dado que hago clic en una alerta&lt;br&gt;Cuando selecciono "Crear orden"&lt;br&gt;Entonces redirige a formulario con datos prellenados&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de motor de alertas |
| **N** - Negotiable | Sí | Visualización negociable |
| **V** - Valuable | Sí | Prevención de fallas |
| **E** - Estimable | Sí | Consulta programada |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Colores y redirección |

---

### **HUF-013: Escalar alerta no atendida**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-013 |
| **Título** | Escalar alerta no atendida |
| **Descripción** | Como supervisor, quiero que las alertas no atendidas se escalen visualmente a nivel gerencial, para garantizar atención de mantenimientos críticos. |
| **Tipo** | Funcional |
| **Módulo** | Alertas y Notificaciones |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-012 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que una alerta tiene 3 días sin atenderse&lt;br&gt;Cuando el gerente accede al sistema&lt;br&gt;Entonces ve alerta marcada como "Escalada - Atención requerida"&lt;br&gt;&lt;br&gt;Dado que una alerta de "Código rojo" no se atiende en 24h&lt;br&gt;Cuando pasa el tiempo&lt;br&gt;Entonces cambia a estado crítico con notificación a dirección&lt;br&gt;&lt;br&gt;Dado que consulto alertas escaladas&lt;br&gt;Cuando filtro por tiempo de retraso&lt;br&gt;Entonces veo métrica de cumplimiento del área&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de sistema de alertas |
| **N** - Negotiable | Sí | Tiempos de escalamiento negociables |
| **V** - Valuable | Sí | Control gerencial |
| **E** - Estimable | Sí | Lógica de temporizador |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Cambios de estado por tiempo |

---

## 6.5 Historias Funcionales (HUF) - Módulo: Control de Inventario

### **HUF-014: Registrar entrada de repuestos al inventario**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-014 |
| **Título** | Registrar entrada de repuestos al inventario |
| **Descripción** | Como supervisor, quiero registrar la entrada de repuestos al inventario, para mantener el stock actualizado. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUT-003 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que recibo una factura de proveedor&lt;br&gt;Cuando registro entrada de 10 filtros de aceite&lt;br&gt;Entonces el stock aumenta y se vincula a factura&lt;br&gt;&lt;br&gt;Dado que el repuesto no existe en catálogo&lt;br&gt;Cuando registro entrada&lt;br&gt;Entonces puedo crearlo rápidamente con código OEM&lt;br&gt;&lt;br&gt;Dado que consulto el repuesto&lt;br&gt;Cuando reviso historial&lt;br&gt;Entonces veo todas las entradas con fechas y proveedores&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD |
| **N** - Negotiable | Sí | Campos de entrada negociables |
| **V** - Valuable | Sí | Control de inventario esencial |
| **E** - Estimable | Sí | CRUD con relaciones |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Stock y kardex |

---

### **HUF-015: Asignar repuestos a orden de trabajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-015 |
| **Título** | Asignar repuestos a orden de trabajo |
| **Descripción** | Como mecánico, quiero asignar repuestos del inventario a una orden de trabajo, para descontar del stock y costear el mantenimiento. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-014, HUF-008 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que tengo stock disponible de 5 filtros&lt;br&gt;Cuando asigno 1 filtro a orden de trabajo&lt;br&gt;Entonces stock baja a 4 y se suma al costo de la orden&lt;br&gt;&lt;br&gt;Dado que no hay stock suficiente&lt;br&gt;Cuando intento asignar&lt;br&gt;Entonces recibo alerta "Stock insuficiente - Generar orden de compra"&lt;br&gt;&lt;br&gt;Dado que consulto la orden finalizada&lt;br&gt;Cuando reviso repuestos utilizados&lt;br&gt;Entonces veo costo unitario y total de repuestos&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de inventario y órdenes |
| **N** - Negotiable | Sí | Lógica de stock negativo negociable |
| **V** - Valuable | Sí | Control de costos preciso |
| **E** - Estimable | Sí | Transacción de stock |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Descuento y costeo |

---

### **HUF-016: Generar alerta de stock bajo**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-016 |
| **Título** | Generar alerta de stock bajo |
| **Descripción** | Como supervisor, quiero recibir alertas cuando el stock de un repuesto esté por debajo del mínimo, para programar compras. |
| **Tipo** | Funcional |
| **Módulo** | Control de Inventario |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-014 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que configuro stock mínimo de 5 filtros&lt;br&gt;Cuando el inventario baja a 4&lt;br&gt;Entonces genera alerta "Stock bajo - Filtro de aceite"&lt;br&gt;&lt;br&gt;Dado que hay múltiples repuestos con stock bajo&lt;br&gt;Cuando consulto alertas&lt;br&gt;Entonces veo sugerencia de cantidad a ordenar&lt;br&gt;&lt;br&gt;Dado que genero orden de compra desde alerta&lt;br&gt;Cuando selecciono proveedor&lt;br&gt;Entonces crea borrador con repuestos y cantidades sugeridas&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de inventario |
| **N** - Negotiable | Sí | Cálculo de cantidad sugerida negociable |
| **V** - Valuable | Sí | Evita quedarse sin repuestos |
| **E** - Estimable | Sí | Comparación simple |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Disparo por umbral |

---

## 6.6 Historias Funcionales (HUF) - Módulo: Portal Dueños de Taxi y Reportes

### **HUF-017: Consultar estado de vehículo arrendado**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-017 |
| **Título** | Consultar estado de vehículo arrendado |
| **Descripción** | Como dueño de taxi, quiero consultar el estado y mantenimientos de mi vehículo arrendado, para tener transparencia de la gestión. |
| **Tipo** | Funcional |
| **Módulo** | Portal Dueños de Taxi |
| **Estimación** | 8 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Dependencias** | HUF-004, HUF-005 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que me registro con código de autorización&lt;br&gt;Cuando accedo al portal&lt;br&gt;Entonces veo solo mis vehículos asociados&lt;br&gt;&lt;br&gt;Dado que consulto un vehículo&lt;br&gt;Cuando reviso historial&lt;br&gt;Entonces veo: mantenimientos realizados, costos, próximos servicios&lt;br&gt;&lt;br&gt;Dado que reviso costos&lt;br&gt;Cuando filtro por período&lt;br&gt;Entonces veo total gastado en mantenimiento&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de historial y usuarios |
| **N** - Negotiable | Sí | Datos mostrados negociables |
| **V** - Valuable | Sí | Transparencia con arrendadores |
| **E** - Estimable | Sí | Consulta con restricción de acceso |
| **S** - Small | Sí | 8 puntos |
| **T** - Testable | Sí | Aislamiento de datos |

---

### **HUF-018: Visualizar dashboard ejecutivo con KPIs**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-018 |
| **Título** | Visualizar dashboard ejecutivo con KPIs |
| **Descripción** | Como gerente, quiero visualizar indicadores clave de desempeño en un dashboard, para tomar decisiones basadas en datos. |
| **Tipo** | Funcional |
| **Módulo** | Reportes y BI |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Alto |
| **Dependencias** | HUF-004, HUF-007, HUF-014 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que accedo al dashboard&lt;br&gt;Cuando cargo la página&lt;br&gt;Entonces veo: vehículos operativos, en mantenimiento, costo mensual, alertas pendientes&lt;br&gt;&lt;br&gt;Dado que selecciono período&lt;br&gt;Cuando cambio a "Últimos 3 meses"&lt;br&gt;Entonces todos los KPIs se actualizan&lt;br&gt;&lt;br&gt;Dado que comparo vehículos&lt;br&gt;Cuando selecciono dos unidades&lt;br&gt;Entonces veo comparativo de costos por kilómetro&lt;/pre&gt; |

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

### **HUF-019: Exportar reporte de costos a Excel**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-019 |
| **Título** | Exportar reporte de costos a Excel |
| **Descripción** | Como supervisor, quiero exportar reportes de costos a formato Excel, para análisis externo y presentaciones. |
| **Tipo** | Funcional |
| **Módulo** | Reportes y BI |
| **Estimación** | 5 puntos |
| **Prioridad** | Should |
| **Riesgo** | Bajo |
| **Dependencias** | HUF-018 |
| **Criterios de Validación (Gherkin)** | &lt;pre&gt;Dado que filtro reporte por fechas y vehículos&lt;br&gt;Cuando selecciono "Exportar a Excel"&lt;br&gt;Entonces descargo archivo .xlsx con datos formateados&lt;br&gt;&lt;br&gt;Dado que abro el Excel exportado&lt;br&gt;Cuando reviso contenido&lt;br&gt;Entonces veo: columnas ordenadas, totales, formato de moneda&lt;br&gt;&lt;br&gt;Dado que el reporte es grande&lt;br&gt;Cuando exporto más de 1000 registros&lt;br&gt;Entonces se genera sin error y con barra de progreso&lt;/pre&gt; |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de datos de reportes |
| **N** - Negotiable | Sí | Formato y columnas negociables |
| **V** - Valuable | Sí | Integración con herramientas ofimáticas |
| **E** - Estimable | Sí | Librería Apache POI estándar |
| **S** - Small | Sí | 5 puntos |
| **T** - Testable | Sí | Apertura en Excel |

---

## 6.7 Resumen del Catálogo de Historias

| Tipo | Prefijo | Cantidad | IDs |
|------|---------|----------|-----|
| **Técnicas** | HUT- | 4 | HUT-001 a HUT-004 |
| **Funcionales** | HUF- | 19 | HUF-001 a HUF-019 |
| **TOTAL** | | **23** | |

---

## 6.8 Distribución por Módulo

| Módulo | Historias | Estimación Total |
|--------|-----------|------------------|
| Fundación Técnica | HUT-001 a HUT-004 | 34 puntos |
| Gestión de Flota | HUF-001 a HUF-006 | 39 puntos |
| Gestión de Taller | HUF-007 a HUF-010 | 31 puntos |
| Alertas y Notificaciones | HUF-011 a HUF-013 | 18 puntos |
| Control de Inventario | HUF-014 a HUF-016 | 21 puntos |
| Portal Dueños y Reportes | HUF-017 a HUF-019 | 26 puntos |
| **TOTAL** | **23 historias** | **169 puntos** |
