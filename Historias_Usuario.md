# Listado de Historias de Usuario - SMPA

## Historias Técnicas (HUT)

| ID | Título |
|----|--------|
| [https://github.com/camilo1691/proyecto_mantenimiento_automotor/wiki/HUT-001_Configurar_proyecto_Quarkus_con_PostgreSQL_local] | Configurar proyecto Quarkus con PostgreSQL local |
| HUT-002 | Implementar autenticación JWT con Quarkus Security |
| HUT-003 | Crear estructura base de datos con Flyway |
| HUT-004 | Configurar entorno de desarrollo compartido |

## Historias Funcionales (HUF)

### Módulo: Gestión de Flota

| ID | Título |
|----|--------|
| HUF-001 | Registrar vehículo en el sistema |
| HUF-002 | Registrar conductor en el sistema |
| HUF-003 | Asignar conductor a vehículo |
| HUF-004 | Consultar historial médico del vehículo |
| HUF-005 | Crear usuario con rol específico |
| HUF-006 | Consultar auditoría de acciones del sistema |

### Módulo: Gestión de Taller

| ID | Título |
|----|--------|
| HUF-007 | Crear orden de trabajo |
| HUF-008 | Registrar servicio en orden de trabajo |
| HUF-009 | Firmar digitalmente entrega de vehículo |
| HUF-010 | Consultar órdenes de trabajo asignadas |

### Módulo: Alertas y Notificaciones

| ID | Título |
|----|--------|
| HUF-011 | Configurar parámetros de alerta preventiva |
| HUF-012 | Recibir alerta de mantenimiento próximo |
| HUF-013 | Escalar alerta no atendida |

### Módulo: Control de Inventario

| ID | Título |
|----|--------|
| HUF-014 | Registrar entrada de repuestos al inventario |
| HUF-015 | Asignar repuestos a orden de trabajo |
| HUF-016 | Generar alerta de stock bajo |

### Módulo: Portal Dueños de Taxi

| ID | Título |
|----|--------|
| HUF-017 | Consultar estado de vehículo arrendado |
| HUF-020 | Descargar comprobante de mantenimiento |
| HUF-021 | Filtrar historial por rango de fechas |

### Módulo: Reportes y BI

| ID | Título |
|----|--------|
| HUF-018 | Visualizar dashboard ejecutivo con KPIs |
| HUF-019 | Exportar reporte de costos a Excel |

---

## Resumen

| Tipo | Cantidad | IDs |
|------|----------|-----|
| Técnicas | 4 | HUT-001 a HUT-004 |
| Funcionales | 21 | HUF-001 a HUF-021 |
| **Total** | **25** | |