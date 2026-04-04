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
| **Criterios de Validación (Gherkin)** | <pre>

Feature: Registro de vehículos en el sistema

  Scenario: Registro exitoso completo con todos los documentos vigentes
    Given que ingreso todos los datos obligatorios válidos
      | Placa | ABC-123 |
      | Marca | Chevrolet |
      | Modelo | Spark GT |
      | Año | 2020 |
      | Color | Rojo |
      | Número de motor | MOT123456 |
      | Número de chasis-VIN | 3HGBH41JXMN109186 |
      | Tipo de combustible | Gasolina |
      | Capacidad | 4 pasajeros |
      | Tipo de servicio | Individual |
    And adjunto documentos en PDF (máx 50MB cada uno):
      | Tarjeta de propiedad |
      | SOAT vigente (vence en 6 meses) |
      | Revisión técnico-mecánica vigente (vence en 3 meses) |
      | Seguro contractual |
      | Tarjeta de operación |
    And adjunto 4 fotos del vehículo (frontal, izquierda, derecha, trasera)
    When guardo el registro
    Then el vehículo se crea con estado "Activo"
    And veo mensaje "Vehículo ABC-123 registrado exitosamente"
    And los documentos se almacenan vinculados al vehículo

  Scenario: Placa duplicada con sugerencia de búsqueda
    Given que ingreso placa "ABC-123" ya existente en otro vehículo
    When intento guardar
    Then recibo error "La placa ABC-123 ya está registrada"
    And el sistema muestra sugerencia "¿Desea consultar el vehículo existente?"
    And al aceptar, redirige a ficha del vehículo duplicado

  Scenario: Chasis o motor duplicado
    Given que ingreso número de chasis "3HGBH41JXMN109186" ya existente
    When intento guardar
    Then recibo error "El número de chasis ya está registrado en vehículo placa XYZ-789"
    And no permite guardar hasta corregir

  Scenario: Pre-registro sin documentos completos
    Given que ingreso todos los datos del vehículo
    But no adjunto tarjeta de operación (documento obligatorio para taxis)
    When selecciono "Guardar como pre-registro"
    Then el vehículo se crea con estado "Pre-registro - Documentos pendientes"
    And genera alerta para completar documentación antes de activar

  Scenario: Documento vencido - Estado inactivo
    Given que el SOAT adjunto venció hace 10 días
    When intento guardar como "Activo"
    Then el sistema bloquea y muestra error "No se puede activar vehículo con SOAT vencido"
    And sugiere "Guarde como Pre-registro o actualice el SOAT"
    When guardo como "Pre-registro"
    Then el vehículo se crea con estado "Inactivo - SOAT vencido"
    And genera alerta crítica para actualizar SOAT

  Scenario: Validaciones de campos y archivos
    Given que dejo vacío el campo "Número de motor"
    Or ingreso año "1800" (fuera de rango 1990-2026)
    Or adjunto archivo de 60MB
    Or adjunto formato .jpg en lugar de PDF para SOAT
    When intento guardar
    Then veo mensajes de error específicos por campo
    And el cursor se posiciona en el primer error
    And no permite guardar hasta corregir todos

</pre> |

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