# DistriMás

Sistema de gestión y toma de pedidos desarrollado como proyecto personal para una distribuidora.

El proyecto busca reemplazar procesos manuales basados en Excel y centralizar la gestión de productos, clientes, stock, pedidos y cobranzas.

## Soluciones

### DistriMás ERP

Aplicación web orientada a la gestión interna y supervisión de la distribuidora.

Entre sus principales funcionalidades se encuentran:

* Gestión de productos e inventario
* Gestión de clientes
* Ingreso y control de stock
* Gestión de pedidos
* Gestión de cobranzas y cuentas corrientes
* Paneles y métricas para seguimiento de operaciones

### DistriMás App

Aplicación para dispositivos móviles orientada a que los vendedores puedan agilizar la toma de pedidos en campo.

Entre sus principales funcionalidades se encuentran:

* Búsqueda de clientes y productos
* Creación de pedidos
* Selección de productos y cantidades
* Envío de pedidos
* Consulta de pedidos realizados

## Tecnologías y herramientas

### ERP

* Next.js
* React
* TypeScript
* Tailwind CSS
* Prisma

### App móvil

* Flutter
* Dart

### Datos e integraciones

* PostgreSQL
* Neon
* n8n
* Webhooks
* APIs

### Infraestructura

* Linux
* VPS
* Nginx
* PM2
* HTTPS / SSL

### Desarrollo

* Git / GitHub
* Visual Studio Code
* Antigravity
* Kilo Code
* Herramientas de desarrollo asistido por IA

## Arquitectura

DistriMás está compuesto por una aplicación web de gestión, una aplicación móvil para vendedores, servicios de integración y una base de datos PostgreSQL centralizada.

mermaid
flowchart TB

    Internet["Usuarios / Internet"]

    Cloudflare["Cloudflare<br/>DNS · Proxy · Seguridad"]

    subgraph VPS["VPS - Vultr"]

        direction TB

        ERP["DistriMás ERP<br/>Next.js · React · TypeScript"]

        App["DistriMás App<br/>Flutter"]

        N8N["n8n<br/>Workflows · Webhooks · Integraciones"]

    end

    DB[("PostgreSQL<br/>Neon Cloud")]


    %% Entrada del tráfico
    Internet --> Cloudflare

    Cloudflare --> ERP
    Cloudflare --> App

    %% Flujo de la App
    App -->|"API / Webhooks"| N8N
    N8N -->|"Lectura / escritura"| DB

    %% Flujo del ERP
    ERP -->|"Acceso a datos"| DB

    %% Integración entre sistemas
    N8N <-->|"Integraciones / automatizaciones"| ERP


    %% Estilos
    classDef cloud fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#111827
    classDef app fill:#e8f1ff,stroke:#2563eb,stroke-width:2px,color:#111827
    classDef service fill:#eaf7ee,stroke:#16a34a,stroke-width:2px,color:#111827
    classDef db fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#111827
    classDef infra fill:#f9fafb,stroke:#6b7280,stroke-width:2px,color:#111827

    class Cloudflare cloud
    class ERP,App app
    class N8N service
    class DB db
    class Internet,VPS infra

    end

Para conocer el funcionamiento general de los componentes:

[Ver arquitectura detallada](docs/arquitectura.md)

## Experiencia práctica

El desarrollo del proyecto permitió trabajar de forma práctica sobre:

* Análisis de un problema de negocio
* Diseño de una solución de software
* Bases de datos relacionales
* Automatización de procesos
* Integración entre aplicaciones
* APIs y webhooks
* Control de versiones con Git
* Despliegue y configuración en VPS
* Debugging y resolución de problemas
* Utilización de herramientas de IA como asistencia durante el desarrollo

## Estado

MVP funcional actualmente desplegado y operativo.
