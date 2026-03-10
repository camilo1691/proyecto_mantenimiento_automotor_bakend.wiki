# 2. DESCRIPCIÓN DEL PROBLEMA

## 2.1 Planteamiento de la Situación Actual

Una empresa de servicios de taxi opera una flota de **2,000 vehículos** en el mercado de transporte público urbano. Actualmente, la gestión del mantenimiento preventivo y correctivo se realiza mediante **procesos manuales desconectados**: libretas de registro físicas y hojas de cálculo Excel que operan de forma aislada sin integración entre áreas.

Esta fragmentación impide que exista una **aplicación centralizada** que gestione todo el ciclo de vida del mantenimiento vehicular, desde la programación de servicios preventivos hasta el control de repuestos y la trazabilidad histórica por vehículo.

---

## 2.2 Brechas Tecnológicas y Funcionales Identificadas

### A. Ausencia de un Módulo de Gestión de Vehículos Centralizado

| Funcionalidad Requerida | Situación Actual | Impacto Operativo |
|------------------------|------------------|-------------------|
| **Ficha técnica digital por vehículo** (placa, marca, modelo, año, kilometraje actual) | Datos dispersos en múltiples archivos Excel | No existe consulta rápida del estado completo de una unidad |
| **Historial de mantenimiento unificado** | Cada taller conserva sus propios registros en papel | Al cambiar de taller, se pierde la continuidad del historial |
| **Asignación de conductores a vehículos** | Control manual sin actualización en tiempo real | Imposibilidad de saber quién operaba el vehículo ante una novedad |

&gt; **Contenido de la aplicación necesario**: Módulo de **Gestión de Flota** con ficha técnica digital, historial médico del vehículo, y trazabilidad de conductores asignados.

---

### B. Falta de Sistema de Alertas y Programación Preventiva Automatizada

Actualmente no existe una **aplicación con motor de reglas** que permita:

| Alerta Técnica Requerida | Parámetro de Disparo | Acción Automatizada en la App |
|-------------------------|----------------------|------------------------------|
| Cambio de aceite y filtros | Cada 5,000 km o 3 meses | Notificación push al conductor y supervisor |
| Revisión de frenos | Cada 10,000 km o inspección visual | Generación automática de orden de trabajo en taller |
| Revisión técnico-mecánica (RTM) | Fecha de vencimiento legal | Alerta 30, 15 y 7 días antes al área administrativa |
| Rotación de neumáticos | Cada 8,000 km | Programación en calendario de mantenimiento |
| Novedades críticas reportadas | Conductor reporta vibración, ruido o luz de tablero | Creación inmediata de caso de revisión prioritaria |

&gt; **Contenido de la aplicación necesario**: Módulo de **Alertas Inteligentes** con configurador de parámetros por tipo de vehículo, calendario de mantenimiento predictivo, y notificaciones multicanal (app móvil, email, dashboard).

---

### C. Desconexión entre Actores por Falta de Aplicación Integrada

Los **5 perfiles de usuario** operan sin una **plataforma unificada** que les permita interactuar en un mismo ecosistema digital:

| Perfil de Usuario | Funcionalidad que Requiere la App | Interacción con Otros Módulos |
|------------------|-----------------------------------|------------------------------|
| **Dueño de la empresa** | Dashboard ejecutivo con KPIs (costos, vehículos operativos, alertas críticas) | Visualiza reportes del módulo financiero y de flota |
| **Supervisor de flota** | Asignación de mantenimientos, aprobación de órdenes, seguimiento de conductores | Gestiona usuarios y conecta con módulo de taller |
| **Mecánico/Taller** | Recepción de órdenes de trabajo, registro de servicios realizados, carga de fotos y diagnósticos | Alimenta el historial del módulo de vehículos |
| **Conductor** | App móvil para reportar novedades, consultar próximos mantenimientos de su vehículo, validar kilometraje | Dispara alertas al módulo de supervisor |
| **Dueño del taxi** (arrendador) | Portal de consulta del estado de su vehículo arrendado y gastos de mantenimiento | Solo lectura del módulo de vehículos asignados |

&gt; **Contenido de la aplicación necesario**: Arquitectura **multi-tenant y multi-rol** con permisos diferenciados, app móvil para conductores (React Native/PWA), y portal web responsive para administración.

---

### D. Ausencia de Control de Repuestos e Inventario Digital

La empresa no cuenta con un **módulo de gestión de almacén** que permita:

- **Catálogo de repuestos** con códigos, proveedores, precios históricos y stock mínimo
- **Ordenes de compra automatizadas** cuando el inventario baje del umbral
- **Asignación de repuestos** a órdenes de trabajo específicas con costeo preciso
- **Trazabilidad de repuestos** instalados por vehículo (garantías, lotes, fechas)

&gt; **Contenido de la aplicación necesario**: Módulo de **Inventario y Abastecimiento** integrado con el módulo de taller, permitiendo costear cada mantenimiento en tiempo real.

---

### E. Imposibilidad de Análisis de Datos por Falta de Reportería

Sin una **aplicación con Business Intelligence integrado**, no es posible generar:

| Reporte Requerido | Fuente de Datos en la App | Decisión que Habilita |
|------------------|---------------------------|----------------------|
| Costo de mantenimiento por vehículo, por línea o por conductor | Consolidación de módulos de taller + inventario | Renovar o dar de baja unidades |
| Comparativo de proveedores de repuestos (precio, calidad, tiempo) | Módulo de inventario + calificaciones de mecánicos | Negociación centralizada de contratos |
| Indicador de cumplimiento del plan preventivo vs. correctivo | Módulo de alertas + módulo de taller | Ajuste de parámetros de mantenimiento |
| Predicción de vida útil de componentes | Algoritmo de análisis sobre historial histórico | Presupuestación anual precisa |

&gt; **Contenido de la aplicación necesario**: Módulo de **Reportes y Analytics** con dashboards interactivos, exportación a Excel/PDF, y API para integraciones futuras con sistemas contables.

---

## 2.3 Resumen de Contenidos de la Aplicación SMPA Requeridos

Para resolver las brechas identificadas, el **Sistema de Mantenimiento Preventivo Automotor (SMPA)** debe contener obligatoriamente los siguientes **módulos funcionales**:

| Módulo | Descripción del Contenido | Usuarios Principales |
|--------|--------------------------|---------------------|
| **1. Gestión de Flota** | Fichas técnicas, historial médico, asignación de conductores, documentos (SOAT, RTM, tarjeta de operación) | Supervisor, Dueño empresa |
| **2. Alertas y Programación** | Motor de reglas para mantenimientos preventivos, calendario, notificaciones push/email | Todos los perfiles |
| **3. Gestión de Taller** | Órdenes de trabajo, diagnósticos técnicos, fotos, firmas digitales de recepción/entrega | Mecánico, Supervisor |
| **4. App Móvil Conductores** | Reporte de novedades, consulta de mantenimientos pendientes, validación de kilometraje | Conductores |
| **5. Control de Inventario** | Catálogo de repuestos, stock, órdenes de compra, asignación a órdenes de trabajo | Supervisor, Área compras |
| **6. Portal Dueños de Taxi** | Consulta de estado y gastos de su vehículo arrendado (solo lectura) | Dueños de taxi |
| **7. Reportes y BI** | Dashboards, KPIs, exportación de datos, análisis predictivo básico | Dueño empresa, Supervisor |
| **8. Administración del Sistema** | Gestión de usuarios, roles, permisos, configuración de parámetros de alerta | Administrador TI |

---

## 2.4 Consecuencias de No Contar con la Aplicación

| Indicador | Situación Actual | Impacto Anual Estimado |
|-----------|------------------|------------------------|
| Vehículos fuera de servicio por fallas imprevistas | 8-12% de la flota mensual | Pérdida de ~$720 millones COP en ingresos operativos |
| Costo promedio por mantenimiento | $11 millones COP/vehículo/año | 40% más alto que el benchmark del sector |
| Tiempo de resolución de averías | 3-10 días promedio | Descontento de conductores y clientes |
| Tasa de accidentes por fallas mecánicas | Dato no registrado sistemáticamente | Riesgo legal y reputacional no cuantificado |

---

## 2.5 Resumen del Problema

&gt; La empresa de taxi enfrenta una **crisis de gestión de mantenimiento** producto de operar una flota de 2,000 vehículos sin una **aplicación integrada** que gestione el ciclo completo de mantenimiento preventivo. La ausencia de módulos especializados para **gestión de flota, alertas automatizadas, control de taller, inventario de repuestos, app móvil para conductores y reportería analítica** genera costos excesivos, vehículos fuera de servicio imprevistos y riesgo de pérdida total de unidades. La implementación del **SMPA** se hace imperativa para digitalizar, integrar y optimizar todos los procesos de cuidado vehicular mediante una **plataforma web y móvil multi-usuario**.