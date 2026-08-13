# Arquitectura de DistriMás

Este documento describe, a nivel general, cómo se relacionan los principales componentes de DistriMás: el ERP web, la aplicación móvil, los servicios de integración, la infraestructura y la base de datos.

## Diagrama general

![Arquitectura de DistriMás](architecture.png)

## Componentes

### 1. DistriMás App

Aplicación móvil utilizada por vendedores para realizar pedidos.

**Tecnología principal:**

* Flutter

La aplicación permite consultar información necesaria para la toma de pedidos y enviar las operaciones al sistema.

### 2. DistriMás ERP

Aplicación web utilizada para la gestión interna de la distribuidora.

Entre sus principales áreas se encuentran:

* Productos
* Clientes
* Stock
* Pedidos
* Cobranzas
* Gestión y seguimiento de operaciones

**Tecnologías utilizadas en el proyecto:**

* Next.js
* React
* TypeScript
* Tailwind CSS
* Prisma

### 3. n8n

n8n se utiliza como herramienta de automatización e integración entre distintos componentes del sistema.

Entre otras tareas, permite trabajar con:

* Webhooks
* Integración de servicios
* Automatización de procesos
* Intercambio de información entre sistemas

### 4. PostgreSQL / Neon

La información principal del sistema se almacena en una base de datos relacional PostgreSQL alojada en Neon.

Entre los datos gestionados se encuentran:

* Productos
* Clientes
* Stock
* Pedidos
* Información relacionada con cobranzas

### 5. VPS e infraestructura

Las aplicaciones y servicios del proyecto se despliegan en un servidor VPS con Linux.

Se utilizan:

* **Vultr** para alojar las soluciones.
* **Cloudfare** para la gestión del DNS y seguridad.
* **Nginx** como reverse proxy y para gestionar el tráfico HTTP/HTTPS.
* **Let's Encrypt / Certbot** para la configuración de certificados HTTPS.

## Flujo general

### Toma de pedidos

1. El vendedor utiliza DistriMás App.
2. La aplicación se comunica con los servicios del sistema mediante conexiones HTTP/HTTPS.
3. Los datos son procesados mediante los componentes de backend e integración.
4. La información se almacena en PostgreSQL.
5. El pedido queda disponible para su gestión desde DistriMás ERP.

### Gestión desde el ERP

1. El usuario accede a DistriMás ERP.
2. El sistema consulta y modifica la información almacenada en PostgreSQL.
3. Los procesos que requieren integración o automatización pueden utilizar n8n.
4. Los cambios quedan centralizados en la base de datos.

## Seguridad y configuración

Las credenciales, tokens y cadenas de conexión utilizadas por el sistema se mantienen fuera del código mediante variables de entorno.

El acceso a los servicios desplegados se realiza mediante HTTPS.


