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
| **Criterios de Validación (Gherkin)** | Característica: Registro de vehículos en el sistema<br><br>
Escenario 1: Registro exitoso completo con todos los documentos vigentes<br>
Dado que ingreso todos los datos obligatorios válidos<br>
- Placa: ABC-123<br>
- Marca: Chevrolet<br>
- Modelo: Spark GT<br>
- Año: 2020<br>
- Color: Rojo<br>
- Número de motor: MOT123456<br>
- Número de chasis-VIN: 3HGBH41JXMN109186<br>
- Tipo de combustible: Gasolina<br>
- Capacidad: 4 pasajeros<br>
- Tipo de servicio: Individual<br>
Y adjunto documentos en PDF (máx 50MB cada uno):<br>
- Tarjeta de propiedad<br>
- SOAT vigente (vence en 6 meses)<br>
- Revisión técnico-mecánica vigente (vence en 3 meses)<br>
- Seguro contractual<br>
- Tarjeta de operación<br>
Y adjunto 4 fotos del vehículo (frontal, izquierda, derecha, trasera)<br>
Cuando guardo el registro<br>
Entonces el vehículo se crea con estado "Activo"<br>
Y veo mensaje "Vehículo ABC-123 registrado exitosamente"<br>
Y los documentos se almacenan vinculados al vehículo<br><br>

Escenario 2: Placa duplicada con sugerencia de búsqueda<br>
Dado que ingreso placa "ABC-123" ya existente en otro vehículo<br>
Cuando intento guardar<br>
Entonces recibo error "La placa ABC-123 ya está registrada"<br>
Y el sistema muestra sugerencia "¿Desea consultar el vehículo existente?"<br>
Y al aceptar, redirige a ficha del vehículo duplicado<br><br>

Escenario 3: Chasis o motor duplicado<br>
Dado que ingreso número de chasis "3HGBH41JXMN109186" ya existente<br>
Cuando intento guardar<br>
Entonces recibo error "El número de chasis ya está registrado en vehículo placa XYZ-789"<br>
Y no permite guardar hasta corregir<br><br>

Escenario 4: Pre-registro sin documentos completos<br>
Dado que ingreso todos los datos del vehículo<br>
Pero no adjunto tarjeta de operación (documento obligatorio para taxis)<br>
Cuando selecciono "Guardar como pre-registro"<br>
Entonces el vehículo se crea con estado "Pre-registro - Documentos pendientes"<br>
Y genera alerta para completar documentación antes de activar<br><br>

Escenario 5: Documento vencido - Estado inactivo<br>
Dado que el SOAT adjunto venció hace 10 días<br>
Cuando intento guardar como "Activo"<br>
Entonces el sistema bloquea y muestra error "No se puede activar vehículo con SOAT vencido"<br>
Y sugiere "Guarde como Pre-registro o actualice el SOAT"<br>
Cuando guardo como "Pre-registro"<br>
Entonces el vehículo se crea con estado "Inactivo - SOAT vencido"<br>
Y genera alerta crítica para actualizar SOAT<br><br>

Escenario 6: Validaciones de campos y archivos<br>
Dado que dejo vacío el campo "Número de motor"<br>
O ingreso año "1800" (fuera de rango 1990-2026)<br>
O adjunto archivo de 60MB<br>
O adjunto formato .jpg en lugar de PDF para SOAT<br>
Cuando intento guardar<br>
Entonces veo mensajes de error específicos por campo<br>
Y el cursor se posiciona en el primer error<br>
Y no permite guardar hasta corregir todos |

---

### **Tabla INVEST:**

| Característica | ¿Cumple? | Justificación |
|----------------|----------|---------------|
| **I** - Independent | No | Depende de estructura BD (HUT-003) |
| **N** - Negotiable | Sí | Campos requeridos negociables |
| **V** - Valuable | Sí | Core del negocio |
| **E** - Estimable | Sí | CRUD estándar |
| **S** - Small | Sí | 13 puntos, 1 sprint |
| **T** - Testable | Sí | Validación mediante escenarios Gherkin y pruebas funcionales |