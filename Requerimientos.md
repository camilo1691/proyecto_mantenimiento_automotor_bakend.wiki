# 📋 Requerimientos del Sistema — Plataforma de Gestión de Mantenimiento de Flota

## Descripción General
Plataforma tecnológica para la gestión de mantenimiento preventivo y correctivo de una flota de 2,000 taxis urbanos, que centralice información, automatice alertas y conecte a todos los actores del proceso.

---

## ✅ Requerimientos Funcionales

### RF-01 | Gestión Centralizada de la Flota
**Módulo:** Gestión de Flota  
**Prioridad:** 🔴 Alta

El sistema debe permitir registrar y centralizar la información completa de cada vehículo de la flota: placa, modelo, año, kilometraje actual, propietario, conductor asignado y estado operativo.

- Registro completo: placa, VIN, marca, modelo, año, color, propietario, conductor asignado.
- Estado operativo en tiempo real: activo, en mantenimiento, fuera de servicio, dado de baja.
- Kilometraje actualizable por conductor o por integración con telemetría.

---

### RF-02 | Alertas Automáticas de Mantenimiento Preventivo
**Módulo:** Mantenimiento Preventivo  
**Prioridad:** 🔴 Alta

El sistema debe generar alertas automáticas de mantenimiento preventivo basadas en parámetros configurables: kilometraje acumulado (ej. cada 3,000 km), tiempo de operación (ej. cada 4 meses) y fechas de vencimiento de revisiones técnicas.

- Parámetros configurables: intervalo de km, tiempo de operación, fecha calendario.
- Notificaciones multicanal: en plataforma, email y app móvil.
- Panel de próximos mantenimientos con vista de 7, 15 y 30 días.

---

### RF-03 | Historial Completo e Inalterable por Vehículo
**Módulo:** Historial de Vehículos  
**Prioridad:** 🔴 Alta

El sistema debe mantener un historial completo e inalterable de todas las intervenciones realizadas a cada vehículo (mantenimientos, reparaciones, repuestos utilizados, costos y responsables), accesible desde cualquier punto de la organización.

---

### RF-04 | Canal Digital de Novedades para Conductores
**Módulo:** Reporte de Novedades  
**Prioridad:** 🔴 Alta

El sistema debe proveer un canal digital para que los conductores reporten novedades mecánicas (ruidos, vibraciones, luces de tablero) desde un dispositivo móvil, generando trazabilidad y asignación automática al área de mantenimiento.

---

### RF-05 | Control de Gastos y Órdenes de Trabajo
**Módulo:** Control de Gastos  
**Prioridad:** 🔴 Alta

El sistema debe registrar y controlar todos los gastos de mantenimiento y compra de repuestos, incluyendo flujos de aprobación jerárquica por montos, comparación de proveedores y generación de órdenes de trabajo.

- Órdenes de trabajo con estado, costo estimado vs. real y responsable.
- Flujo de aprobación configurable por monto (ej. >$500,000 requiere gerencia).
- Comparativa de proveedores para compra de repuestos.

---

### RF-06 | Gestión de Inventario de Repuestos
**Módulo:** Inventario de Repuestos  
**Prioridad:** 🔴 Alta

El sistema debe gestionar el inventario de repuestos con alertas de stock mínimo, registro de entradas y salidas, trazabilidad de uso por vehículo y prevención de compras duplicadas o innecesarias.

---

### RF-07 | Portal de Consulta para Propietarios
**Módulo:** Portal de Propietarios  
**Prioridad:** 🟡 Media

El sistema debe ofrecer un módulo de consulta para los propietarios de los taxis arrendados, donde puedan visualizar el historial de mantenimiento, costos asociados y estado actual de su(s) vehículo(s) en tiempo real.

---

### RF-08 | Reportes Analíticos y Dashboards
**Módulo:** Reportes y Analítica  
**Prioridad:** 🔴 Alta

El sistema debe generar reportes analíticos configurables: costo total por vehículo, indicadores de flota fuera de servicio, comparativas de gasto vs. benchmark del sector, y tendencias de fallas por marca/modelo.

- KPIs: % flota operativa, costo promedio/vehículo/año, ratio preventivo vs. correctivo.
- Reportes exportables en PDF y Excel.
- Gráficos de tendencias por período, marca y taller.

---

### RF-09 | Gestión de Roles y Permisos
**Módulo:** Gestión de Usuarios  
**Prioridad:** 🔴 Alta

El sistema debe gestionar roles y permisos diferenciados para: administradores, mecánicos de taller, conductores y propietarios; garantizando que cada actor solo acceda a la información y funciones pertinentes a su rol.

---

### RF-10 | Ciclo Completo de Mantenimiento Correctivo
**Módulo:** Mantenimiento Correctivo  
**Prioridad:** 🔴 Alta

El sistema debe registrar y gestionar el ciclo completo de mantenimientos correctivos: apertura de orden de trabajo, diagnóstico, asignación de mecánico, repuestos utilizados, tiempo de reparación, costo final y cierre con aprobación.

---

## ⚙️ Requerimientos No Funcionales

### RNF-01 | Rendimiento y Escalabilidad
**Módulo:** Rendimiento  
**Prioridad:** 🔴 Alta

El sistema debe soportar la operación concurrente de al menos 500 usuarios simultáneos sin degradación del tiempo de respuesta, el cual no debe superar los 3 segundos para consultas estándar sobre la flota de 2,000 vehículos.

---

### RNF-02 | Disponibilidad y Continuidad del Negocio
**Módulo:** Disponibilidad  
**Prioridad:** 🔴 Alta

El sistema debe garantizar una disponibilidad mínima del 99.5% (uptime), con ventanas de mantenimiento programadas fuera de horario operativo (00:00 - 05:00 h) y un plan de recuperación ante desastres con RTO máximo de 4 horas.

---

### RNF-03 | Seguridad y Protección de Datos
**Módulo:** Seguridad  
**Prioridad:** 🔴 Alta

El sistema debe implementar cifrado de datos en tránsito (TLS 1.2+) y en reposo, autenticación multifactor para roles administrativos, registro de auditoría de accesos y cumplimiento con la normativa de protección de datos vigente en Colombia (Ley 1581).

---

### RNF-04 | Usabilidad para Usuarios No Técnicos
**Módulo:** Usabilidad  
**Prioridad:** 🟡 Media

La interfaz del sistema debe ser intuitiva y responsiva (web y móvil), permitiendo que un conductor o mecánico sin formación técnica avanzada pueda registrar una novedad o actualizar un estado en no más de 5 pasos y en menos de 2 minutos.

---

### RNF-05 | Integración y Extensibilidad
**Módulo:** Integración  
**Prioridad:** 🟡 Media

El si