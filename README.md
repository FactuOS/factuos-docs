# FactuOS

Sistema de gestión y facturación electrónica para empresas en Perú.

## 📌 Descripción

FactuOS es una plataforma web diseñada para ayudar a pequeñas y medianas empresas a gestionar sus operaciones comerciales desde un solo lugar.

El objetivo inicial del proyecto es facilitar la emisión de comprobantes electrónicos (boletas, facturas y guías de remisión), reduciendo la dependencia del uso manual de plataformas externas y brindando una experiencia simple para los usuarios.

El sistema busca evolucionar progresivamente hacia una plataforma integral de gestión empresarial.

---

# 🎯 Objetivos del proyecto

## Objetivo principal

Crear una plataforma moderna, escalable y mantenible que permita a las empresas administrar sus procesos comerciales y cumplir con los requerimientos de facturación electrónica en Perú.

## Objetivos específicos

- Emitir boletas electrónicas.
- Emitir facturas electrónicas.
- Gestionar clientes.
- Gestionar servicios y productos.
- Generar documentos electrónicos.
- Integrarse con SUNAT.
- Generar reportes de negocio.
- Construir una arquitectura preparada para crecimiento futuro.

---

# 🚀 Alcance inicial (MVP)

La primera versión del sistema estará enfocada en:

- Gestión de usuarios.
- Configuración de empresa.
- Gestión de clientes.
- Gestión de servicios.
- Emisión de boletas.
- Emisión de facturas.
- Generación de documentos PDF.
- Historial de comprobantes.

Funcionalidades futuras:

- Guías de remisión.
- Inventario.
- Punto de venta (POS).
- Compras.
- Reportes avanzados.
- Aplicación móvil.
- API pública.
- Multiempresa.

---

# 🏗️ Arquitectura general

FactuOS estará construido bajo una arquitectura desacoplada:

```
Frontend
(Vue 3)

        ↓

Backend API
(Laravel)

        ↓

Base de datos
(PostgreSQL)

        ↓

Servicios externos
(SUNAT)
```

---

# 🛠️ Stack tecnológico

## Frontend

- Vue 3
- TypeScript
- Vite
- PrimeVue
- Pinia
- Axios

## Backend

- Laravel 12
- PHP 8.4+
- Laravel Sanctum
- Greenter (Facturación electrónica)

## Base de datos

- PostgreSQL

## Infraestructura

- Docker
- Nginx
- Ubuntu Server

---

# 📂 Repositorios

El proyecto está organizado en diferentes repositorios:

| Repositorio | Descripción |
|---|---|
| factuos-docs | Documentación, arquitectura y planificación |
| factuos-api | Backend desarrollado con Laravel |
| factuos-web | Aplicación frontend desarrollada con Vue |

---

# 📚 Documentación

La documentación completa del proyecto se encuentra organizada en:

```
docs/

├── 00-vision.md
├── 01-roadmap.md
├── 02-stack.md
├── 03-arquitectura.md
├── 04-modulos.md
├── 05-base-datos.md
├── 06-api.md
├── 07-sunat.md
├── 08-ui.md
├── 09-deployment.md
└── 10-backlog.md
```

---

# 📍 Estado del proyecto

Actualmente el proyecto se encuentra en fase de planificación y diseño.

## Estado:

🟡 Diseño de arquitectura

Próximas etapas:

- Definición del producto.
- Diseño de módulos.
- Diseño de base de datos.
- Desarrollo del backend.
- Desarrollo del frontend.
- Integración con SUNAT.

---

# 📅 Roadmap general

```
Planificación
      ↓
Arquitectura
      ↓
Diseño de base de datos
      ↓
Backend API
      ↓
Frontend Web
      ↓
Integración SUNAT
      ↓
Producción
```

---

# 📄 Licencia

Proyecto privado.

---

# 👨‍💻 Autor

FactuOS Team