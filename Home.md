# 1. INTRODUCCIÓN

## 1.1 Presentación del Proyecto

El presente proyecto desarrolla el **Sistema de Mantenimiento Preventivo Automotor (SMPA)**, una solución de software integral diseñada para transformar la gestión de flotas vehiculares en empresas de transporte público, específicamente en el sector de servicios de taxi.

### ¿Qué es el SMPA?

El SMPA es un **sistema de información web** que automatiza, centraliza y optimiza todas las actividades relacionadas con el mantenimiento preventivo de vehículos. Su objetivo principal es **anticipar las fallas mecánicas antes de que ocurran**, programando intervenciones basadas en datos técnicos (kilometraje, tiempo, condiciones de operación) en lugar de esperar a que el vehículo falle.

### Integrantes:

| Integrantes | Correo | Rol |
|-------------|--------|-----|
| Cristian Camilo Ardila Gómez | cardilag6@ucentral.edu.co | Desarrollador |
| Andrés Sebastián Daza Grueso | adazag1@ucentral.edu.co | Desarrollador |
| Giovanny Alexander Briceño Riveros | gbricenor@ucentral.edu.co | Asesor |



1. INTRODUCCIÓN
1.1 Presentación del Proyecto
El presente proyecto desarrolla el Sistema de Mantenimiento Preventivo Automotor (SMPA), una solución de software integral diseñada para transformar la gestión de flotas vehiculares en empresas de transporte público, específicamente en el sector de servicios de taxi.
¿Qué es el SMPA?
El SMPA es una plataforma tecnológica web y móvil que automatiza, centraliza y optimiza todas las actividades relacionadas con el mantenimiento preventivo de vehículos. Su objetivo principal es anticipar las fallas mecánicas antes de que ocurran, programando intervenciones basadas en datos técnicos (kilometraje, tiempo de operación, condiciones de uso) en lugar de esperar a que el vehículo falle y genere costos mayores.
Contexto de la Empresa
La empresa objeto de este proyecto opera una flota de 2,000 vehículos tipo taxi, gestionando actualmente sus operaciones de mantenimiento mediante registros manuales en libretas y hojas de cálculo Excel desconectadas entre sí. Este método tradicional ha generado una fragmentación crítica de la información, dificultando la toma de decisiones basada en datos reales y permitiendo que vehículos operen sin los controles preventivos necesarios.
Los principales desafíos identificados son:
Falta de sincronización de información entre talleres, conductores y administración
Gastos impredecibles en mantenimientos correctivos y repuestos de emergencia
Ausencia de parámetros de control que permitan detectar a tiempo el desgaste de componentes críticos
Riesgo de pérdida total de vehículos por acumulación de fallas no atendidas
Dificultad para auditar el historial completo de mantenimiento de cada unidad
Alcance del Sistema
El SMPA integrará cinco perfiles de usuario: propietario de la empresa, supervisores de flota, mecánicos, conductores y dueños de taxi (en modelo de arrendamiento o administración). La solución estará disponible en equipos de cómputo para personal administrativo y técnico, mientras que los conductores interactuarán con la plataforma a través de sus dispositivos móviles personales, facilitando el registro de novedades y validación de información en tiempo real desde cualquier ubicación.
🛠️ Nota Técnica: Stack Tecnológico Propuesto
Para el desarrollo del SMPA, se propone la siguiente arquitectura tecnológica:
Backend
Opción A: Spring Boot (Recomendada)
Framework maduro y robusto del ecosistema Java
Amplia documentación y comunidad de soporte
Excelente para sistemas empresariales con alta transaccionalidad
Integración nativa con bases de datos relacionales (PostgreSQL/MySQL)
Seguridad JWT y OAuth2 implementadas de forma estándar
Opción B: Quarkus
Framework cloud-native con tiempos de arranque ultrarrápidos
Optimizado para contenedores y arquitecturas microservicios
Menor consumo de memoria RAM (ideal para escalabilidad futura)
Compatibilidad con programación reactiva
Frontend
Opción A: React (Recomendada)
Biblioteca flexible con gran ecosistema de componentes (Material-UI, Ant Design)
Ideal para interfaces dinámicas con muchos formularios y tablas de datos
React Native disponible para futura app móvil de conductores
Curva de aprendizaje moderada, ideal para equipos medianos
Opción B: Angular
Framework completo con arquitectura estructurada (MVC)
TypeScript nativo con tipado estricto
Ideal para equipos grandes que requieren estándares rígidos de código
Componentes empresariales robustos (Angular Material)