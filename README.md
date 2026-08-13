# DistriMás

**Sistema de gestión y toma de pedidos desarrollado como proyecto personal para una distribuidora.**

El proyecto, busca hacer más eficiente el funcionamiento de la distribuidora. En campos como en la toma de pedidos, acortando los tiempos para el preventista, con la app mobile. Y en cuanto a administración y
supervisión de la distribuidora con el ERP web. Con estas 2 soluciones, se hace más eficaz el funcionamiento empresarial, y se transforman mejor los datos en información con mejor alcance para el gerente. 

---

## Soluciones

### DistriMás ERP

Aplicación web orientada a la gestión interna y supervisión de la distribuidora.

**Principales funcionalidades**

* Gestión de productos e inventario
* Gestión de clientes
* Ingreso y control de stock
* Gestión de pedidos
* Gestión de cobranzas y cuentas corrientes
* Paneles y métricas para seguimiento de operaciones

### DistriMás App

Aplicación para dispositivos móviles orientada a que los vendedores puedan agilizar la toma de pedidos en campo.

**Principales funcionalidades**

* Búsqueda de clientes y productos
* Creación de pedidos
* Selección de productos y cantidades
* Envío de pedidos
* Consulta de pedidos realizados

---

## Tecnologías y herramientas

| ERP          | App móvil | Datos e integraciones |
| ------------ | --------- | --------------------- |
| Next.js      | Flutter   | PostgreSQL            |
| React        | Dart      | Neon                  |
| TypeScript   |           | n8n                   |
| Tailwind CSS |           | Webhooks              |
| Prisma       |           | APIs                  |

### Infraestructura

 `VPS Vultr` · `Nginx` · `PM2` · `Cloudflare`

### Desarrollo

`Git / GitHub` · `Visual Studio Code` · `Antigravity` · `Kilo Code` · `Herramientas de desarrollo asistido por IA`

---

## Arquitectura

DistriMás está compuesto por una aplicación web de gestión, una aplicación móvil para vendedores, servicios de integración y una base de datos PostgreSQL centralizada.

```mermaid
flowchart TB

    Internet["Usuarios"]

    Cloudflare["Cloudflare<br/>DNS · Proxy · Seguridad"]

    subgraph VPS["VPS - Vultr"]
        direction TB

        ERP["DistriMás ERP<br/>Next.js · React · TypeScript"]

        App["DistriMás App<br/>Flutter"]

        N8N["n8n<br/>Workflows · Webhooks · Integraciones"]
    end

    DB[("PostgreSQL<br/>Neon Cloud")]

    Internet --> Cloudflare
    Cloudflare --> ERP
    Cloudflare --> App

    App -->|"API / Webhooks"| N8N
    N8N -->|"Lectura / escritura"| DB

    ERP -->|"Acceso a datos"| DB

    N8N <-->|"Integraciones / automatizaciones"| ERP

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
```

Para conocer el funcionamiento general de los componentes:

**[Ver arquitectura detallada](arquitectura.md)**

---


## Estado

**MVP funcional actualmente desplegado y operativo.**
