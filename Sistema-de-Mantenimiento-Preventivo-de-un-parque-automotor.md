# 1. INTRODUCCIÓN

## 1.1 Presentación del Proyecto

El presente proyecto desarrolla el **Sistema de Mantenimiento Preventivo Automotor (SMPA)**, una solución de software integral diseñada para transformar la gestión de flotas vehiculares en empresas de transporte público, específicamente en el sector de servicios de taxi.

### ¿Qué es el SMPA?

El SMPA es un **sistema de información web y móvil** que automatiza, centraliza y optimiza todas las actividades relacionadas con el mantenimiento preventivo de vehículos. Su objetivo principal es **anticipar las fallas mecánicas antes de que ocurran**, programando intervenciones basadas en datos técnicos (kilometraje, tiempo, condiciones de operación) en lugar de esperar a que el vehículo falle.

### Componentes del Sistema

┌─────────────────────────────────────────────────────────┐
│                  SMPA - ARQUITECTURA GENERAL            │
├─────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────┐  │
│  │   WEB APP    │    │  APP MÓVIL   │    │ SENSORES │  │
│  │  (React.js)  │    │(React Native)│    │   OBD    │  │
│  │              │    │              │    │  (IoT)   │  │
│  │  • Gerentes  │    │ • Conductores│    │          │  │
│  │  • Supervisores    │ • Mecánicos  │    │ • Motor  │  │
│  │  • Administradores │              │    │ • Frenos │  │
│  └──────┬───────┘    └──────┬───────┘    └────┬─────┘  │
│         │                   │                   │        │
│         └───────────────────┼───────────────────┘        │
│                             │                           │
│                    ┌────────┴────────┐                  │
│                    │   API REST      │                  │
│                    │  (Node.js/Java) │                  │
│                    │                 │                  │
│                    │  • Autenticación│                  │
│                    │  • Lógica de    │                  │
│                    │    negocio      │                  │
│                    │  • Integraciones│                  │
│                    └────────┬────────┘                  │
│                             │                           │
│                    ┌────────┴────────┐                  │
│                    │   BASE DE DATOS │                  │
│                    │  (PostgreSQL)   │                  │
│                    │                 │                  │
│                    │  • Vehículos    │                  │
│                    │  • Mantenimientos │                │
│                    │  • Historial      │                │
│                    │  • Alertas        │                │
│                    └─────────────────┘                  │
└─────────────────────────────────────────────────────────┘