# Arquitectura del Sistema - FactuOS

## Introducción

Este documento describe la arquitectura general de FactuOS, definiendo la comunicación entre los diferentes componentes del sistema, responsabilidades de cada capa y principios utilizados para el desarrollo.

La arquitectura estará basada en una separación entre frontend, backend y base de datos, permitiendo un sistema más mantenible, escalable y preparado para futuras integraciones.

---

# Arquitectura general

FactuOS utilizará una arquitectura cliente-servidor basada en una aplicación web desacoplada.

```text
                         Usuario

                            │

                            ▼

                    Frontend Web
                    Vue 3 + TypeScript

                            │

                            │ HTTP / JSON
                            │ API REST

                            ▼

                    Backend API
                    Laravel

                            │

                            ▼

                    PostgreSQL
                    Base de datos

                            │

                            ▼

                    Servicios externos

                    └── SUNAT
```

---

# Componentes del sistema

> Para el detalle completo y justificación del stack tecnológico, consultar [02-stack.md](file:///Users/ti04/Documents/Jesus/ProjectGitHUb/Factura/factuos-docs/Docs/02-stack.md).

## 1. Frontend Web

El frontend será la interfaz desacoplada (SPA) utilizada por los usuarios para interactuar con FactuOS.

Funciones principales:

* Mostrar información e interfaz interactiva.
* Capturar datos ingresados por usuarios.
* Gestionar navegación del cliente.
* Consumir la API REST del backend.
* Mostrar estados y respuestas del sistema.

El frontend no contiene lógica crítica de negocio.

---

## 2. Backend API

El backend será el núcleo del sistema y proveedor de la API REST.

Se encargará de:

* Lógica del negocio y validaciones.
* Autenticación y autorización (tokens).
* Gestión de usuarios y empresas.
* Procesamiento de comprobantes y firma XML.
* Comunicación con SUNAT.
* Generación de documentos PDF.

---

## 3. Base de datos

Responsabilidad:

Almacenar de forma relacional y persistente la información del sistema (usuarios, empresas, clientes, servicios, productos, comprobantes y configuraciones).

---

# Comunicación entre componentes

## Flujo general

Ejemplo: creación de una factura.

```text
1. Usuario ingresa datos en Vue.

        ↓

2. Vue envía solicitud HTTP al API Laravel.

        ↓

3. Laravel valida información.

        ↓

4. Laravel procesa la lógica del negocio.

        ↓

5. Laravel guarda información en PostgreSQL.

        ↓

6. Laravel genera respuesta.

        ↓

7. Vue muestra resultado al usuario.
```

---

# Integración con SUNAT

FactuOS tendrá una comunicación directa con los servicios de SUNAT para el envío y validación de comprobantes electrónicos.

Flujo:

```text
Usuario

 ↓

Frontend Vue

 ↓

Laravel API

 ↓

Generación XML UBL

 ↓

SUNAT

 ↓

Respuesta SUNAT

 ↓

Almacenamiento del resultado

 ↓

Usuario
```

---

# Capas del Backend

La aplicación Laravel seguirá una arquitectura organizada por responsabilidades.

Estructura conceptual:

```text
Backend Laravel

app/

├── Http/
│
│   Controllers
│
├── Services/
│
├── Models/
│
├── Repositories/
│
├── Jobs/
│
└── Integrations/
```

---

## Controllers

Responsabilidad:

* Recibir solicitudes HTTP.
* Validar entradas básicas.
* Enviar respuestas.

No deben contener lógica compleja.

---

## Services

Responsabilidad:

Contener la lógica principal del negocio.

Ejemplos:

* Generación de comprobantes.
* Cálculo de totales.
* Procesamiento SUNAT.

---

## Models

Responsabilidad:

Representar entidades de la base de datos.

Ejemplos:

* User.
* Empresa.
* Cliente.
* Comprobante.

---

## Repositories

Responsabilidad:

Separar la lógica de acceso a datos.

Beneficios:

* Código más organizado.
* Facilidad de mantenimiento.
* Posibilidad de cambiar implementaciones futuras.

---

## Jobs

Responsabilidad:

Ejecutar procesos en segundo plano.

Ejemplos:

* Envío masivo de comprobantes.
* Generación de reportes.
* Procesos pesados.

---

# Seguridad

FactuOS tendrá diferentes mecanismos de seguridad:

## Autenticación

Control de acceso mediante usuarios registrados.

Tecnología:

* Laravel Sanctum.

---

## Autorización

Control de permisos según tipo de usuario.

Ejemplos:

* Administrador.
* Empleado.
* Contador.

---

## Protección de información

Medidas:

* Validación de datos.
* Protección contra accesos no autorizados.
* Uso de HTTPS.
* Manejo seguro de credenciales.

---

# Principios de arquitectura

## Separación de responsabilidades

Cada componente debe cumplir una función específica.

---

## Escalabilidad

La arquitectura permitirá agregar nuevos módulos sin afectar funcionalidades existentes.

---

## Mantenibilidad

El código debe ser organizado para facilitar cambios futuros.

---

## Seguridad

La información empresarial y tributaria debe estar protegida.

---

# Futuras extensiones

La arquitectura desacoplada está diseñada modularmente para escalar e incorporar en versiones posteriores módulos de inventario, POS, compras, app móvil, API pública y multiempresa (consultar detalles en [01-roadmap.md](file:///Users/ti04/Documents/Jesus/ProjectGitHUb/Factura/factuos-docs/Docs/01-roadmap.md)).
