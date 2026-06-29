# Stack Tecnológico - FactuOS

## Introducción

Este documento define las tecnologías principales utilizadas para el desarrollo de FactuOS.

La selección del stack busca cumplir con los siguientes objetivos:

* Arquitectura moderna y mantenible.
* Separación entre frontend y backend.
* Escalabilidad para crecimiento futuro.
* Facilidad de desarrollo y mantenimiento.
* Buen soporte de comunidad.
* Preparación para integraciones externas como SUNAT.

---

# Arquitectura general

FactuOS utilizará una arquitectura desacoplada basada en una aplicación frontend independiente comunicándose con un backend mediante API REST.

```text
Usuario

   ↓

Frontend Web
(Vue 3)

   ↓ API REST

Backend
(Laravel)

   ↓

Base de Datos
(PostgreSQL)

   ↓

Servicios externos
(SUNAT)
```

---

# Frontend

## Vue 3

Tecnología principal para la construcción de la interfaz web.

### Motivos de elección:

* Framework moderno y ligero.
* Excelente experiencia de desarrollo.
* Componentización de interfaces.
* Gran comunidad.
* Buen rendimiento.
* Fácil integración con APIs REST.

---

## TypeScript

Lenguaje utilizado para el desarrollo frontend.

### Motivos de elección:

* Mayor seguridad mediante tipado estático.
* Reduce errores durante el desarrollo.
* Facilita mantenimiento a largo plazo.
* Mejor experiencia en proyectos grandes.

---

## Herramientas frontend

### Vite

Utilizado como herramienta de construcción y desarrollo.

Beneficios:

* Inicio rápido del entorno.
* Mejor rendimiento durante desarrollo.
* Configuración moderna.

---

### Pinia

Gestión del estado global de la aplicación.

Uso:

* Usuario autenticado.
* Información de empresa.
* Configuraciones generales.

---

### Axios

Cliente HTTP para comunicación con el backend.

Uso:

* Consumo de API REST.
* Envío de información.
* Gestión de respuestas.

---

### PrimeVue

Biblioteca de componentes UI.

Uso:

* Formularios.
* Tablas.
* Modales.
* Componentes administrativos.

---

# Backend

## Laravel

Framework principal para el desarrollo del backend.

Versión objetivo:

```text
Laravel 12
```

### Motivos de elección:

* Framework robusto y maduro.
* Excelente productividad.
* Arquitectura organizada.
* Buen manejo de APIs.
* Amplio ecosistema.
* Facilidad para mantenimiento.

---

## PHP

Lenguaje del backend.

Versión objetivo:

```text
PHP 8.4+
```

Beneficios:

* Buen rendimiento.
* Tipado mejorado.
* Amplia compatibilidad con Laravel.
* Gran comunidad.

---

## Laravel Sanctum

Sistema de autenticación para APIs.

Uso:

* Inicio de sesión.
* Tokens de acceso.
* Seguridad de endpoints.

---

## Integración SUNAT

Para la generación de comprobantes electrónicos se evaluará el uso de:

```text
Greenter
```

Motivos:

* Librería especializada en facturación electrónica peruana.
* Generación de XML UBL.
* Manejo de comprobantes electrónicos.
* Integración con SUNAT.

---

# Base de datos

## PostgreSQL

Motor principal de base de datos.

Motivos:

* Base de datos robusta.
* Código abierto.
* Excelente rendimiento.
* Soporte para crecimiento de información.
* Buen manejo de relaciones complejas.

---

# Infraestructura

## Docker

Utilizado para contenerizar los servicios del sistema.

Servicios principales:

```text
Frontend

Backend

Base de datos

Servidor web
```

Beneficios:

* Entornos reproducibles.
* Fácil despliegue.
* Menos problemas entre ambientes.

---

## Nginx

Servidor web utilizado como proxy inverso.

Responsabilidades:

* Servir frontend.
* Administrar solicitudes HTTP.
* Comunicación con Laravel.

---

## Ubuntu Server

Sistema operativo recomendado para producción.

Motivos:

* Estabilidad.
* Amplio soporte.
* Compatibilidad con herramientas utilizadas.

---

# Control de versiones

## Git + GitHub

Utilizado para:

* Control de código fuente.
* Historial de cambios.
* Trabajo colaborativo.
* Gestión del proyecto.

Organización:

```text
FactuOS Organization

├── factuos-docs
├── factuos-api
└── factuos-web
```

---

# Ambientes del proyecto

## Desarrollo

Uso local para programación:

* Vue.
* Laravel.
* PostgreSQL.
* Docker.

---

## Pruebas

Ambiente separado para validar:

* Nuevas funcionalidades.
* Integraciones.
* Cambios antes de producción.

---

## Producción

Ambiente donde los usuarios utilizarán FactuOS.

Componentes:

* Servidor Linux.
* Nginx.
* Backend Laravel.
* Frontend Vue.
* PostgreSQL.
* Certificado SSL.

---

# Resumen del stack

| Área                 | Tecnología           |
| -------------------- | -------------------- |
| Frontend             | Vue 3 + TypeScript   |
| Backend              | Laravel 12 + PHP 8.4 |
| API                  | REST                 |
| Base de datos        | PostgreSQL           |
| UI                   | PrimeVue             |
| Estado frontend      | Pinia                |
| HTTP Client          | Axios                |
| Facturación SUNAT    | Greenter             |
| Contenedores         | Docker               |
| Servidor web         | Nginx                |
| Sistema operativo    | Ubuntu Server        |
| Control de versiones | Git + GitHub         |
