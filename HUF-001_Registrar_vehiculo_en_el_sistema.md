### **HUF-001: Registrar vehículo en el sistema**

| Campo | Contenido |
|-------|-----------|
| **ID** | HUF-001 |
| **Título** | Registrar vehículo en el sistema |
| **Descripción** | Como supervisor, quiero registrar un nuevo vehículo con datos obligatorios (placa, marca, modelo, año, color, número de motor, número de chasis-VIN, tipo de combustible, capacidad de pasajeros, tipo de servicio) y documentos (tarjeta de propiedad, SOAT con fecha de vencimiento, revisión técnico-mecánica con fecha de vencimiento, seguro contractual/extracontractual, tarjeta de operación, fotos del vehículo), para darlo de alta en la flota con estado "Activo", "Inactivo" o "Pre-registro" según vigencia de documentos. |
| **Tipo** | Funcional |
| **Módulo** | Gestión de Flota |
| **Estimación** | 13 puntos |
| **Prioridad** | Must |
| **Riesgo** | Medio |
| **Criterios de Validación (Gherkin)** | <pre>Escenario 1: Registro exitoso completo con todos los documentos vigentes
Dado que ingreso todos los datos obligatorios válidos
  | Placa: ABC-123
  | Marca: Chevrolet (seleccionada de lista)
  | Modelo: Spark GT (seleccionada de lista)
  | Año: 2020
  | Color: Rojo
  | Número de motor: MOT123456
  | Número de chasis-VIN: 3HGBH41JXMN109186
  | Tipo de combustible: Gasolina
  | Capacidad: 4 pasajeros
  | Tipo de servicio: Individual
Y adjunto documentos en PDF (máx 50MB cada uno):
  | Tarjeta de propiedad
  | SOAT vigente (vence en 6 meses)
  | Revisión técnico-mecánica vigente (vence en 3 meses)
  | Seguro contractual
  | Tarjeta de operación
Y adjunto 4 fotos del vehículo (frontal, izquierda, derecha, trasera)
Cuando guardo el registro
Entonces el vehículo se crea con estado "Activo"
Y veo mensaje "Vehículo ABC-123 registrado exitosamente"
Y los documentos se almacenan vinculados al vehículo"<br><br>Escenario 2: Placa duplicada<br>Dado que intento registrar una placa ya existente<br>Cuando guardo el registro<br>Entonces recibo mensaje de error "Placa ya registrada"<br><br>Escenario 3: Adjuntar documentos<br>Dado que registro un vehículo<br>Cuando adjunto SOAT y RTM en PDF<br>Entonces los documentos se almacenan y aparecen en la ficha</pre> |

**Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD (HUT-003) |
| **N** - Negotiable | Sí | Campos requeridos negociables |
| **V** - Valuable | Sí | Core del negocio |
| **E** - Estimable | Sí | CRUD estándar |
| **S** - Small | Sí | 8 puntos, 1 semana |
| **T** - Testable | Sí | Verificación en listado y BD |