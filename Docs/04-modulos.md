# Módulos del Sistema - FactuOS

## Introducción

Este documento describe los módulos funcionales que conformarán FactuOS.

Cada módulo representa un conjunto de funcionalidades relacionadas que permiten administrar un aspecto específico del negocio. La arquitectura modular facilitará el mantenimiento, la escalabilidad y la incorporación de nuevas funcionalidades en el futuro.

---

# Módulo de Autenticación

## Objetivo

Permitir el acceso seguro al sistema mediante autenticación y autorización de usuarios.

## Funcionalidades

* Inicio de sesión.
* Cierre de sesión.
* Recuperación de contraseña.
* Cambio de contraseña.
* Gestión de perfil.
* Gestión de sesiones.

---

# Módulo de Usuarios

## Objetivo

Administrar los usuarios que utilizarán el sistema.

## Funcionalidades

* Crear usuarios.
* Editar usuarios.
* Desactivar usuarios.
* Asignar roles.
* Asignar permisos.

---

# Módulo de Empresa

## Objetivo

Administrar la información de la empresa emisora.

## Funcionalidades

* Datos generales.
* Dirección fiscal.
* Configuración tributaria.
* Series de comprobantes.
* Configuración de impuestos.
* Datos requeridos para SUNAT.

---

# Módulo de Clientes

## Objetivo

Gestionar la información de clientes.

## Funcionalidades

* Registrar clientes.
* Editar clientes.
* Buscar clientes.
* Historial de comprobantes.
* Estado del cliente.

Información principal:

* Tipo de documento.
* Número de documento.
* Razón social o nombres.
* Dirección.
* Correo electrónico.
* Teléfono.

---

# Módulo de Servicios

## Objetivo

Administrar los servicios ofrecidos por la empresa.

## Funcionalidades

* Registrar servicios.
* Editar servicios.
* Eliminar servicios.
* Configurar precios.
* Estado del servicio.

---

# Módulo de Productos

## Objetivo

Administrar productos comercializados por la empresa.

## Funcionalidades

* Registro.
* Edición.
* Clasificación.
* Precio.
* Unidad de medida.
* Estado.

> **Nota:** Este módulo podrá quedar deshabilitado en la primera versión si el negocio solo ofrece servicios.

---

# Módulo de Comprobantes

## Objetivo

Gestionar la emisión y administración de documentos electrónicos.

## Funcionalidades

* Crear boletas.
* Crear facturas.
* Consultar historial.
* Buscar comprobantes.
* Reimprimir PDF.
* Descargar documentos.
* Anular comprobantes (según normativa aplicable).

---

# Módulo SUNAT

## Objetivo

Gestionar la comunicación entre FactuOS y SUNAT.

## Funcionalidades

* Envío de comprobantes.
* Consulta de estados.
* Recepción de respuestas.
* Almacenamiento de CDR.
* Gestión de errores.

---

# Módulo Dashboard

## Objetivo

Mostrar información resumida del negocio.

## Indicadores iniciales

* Ventas del día.
* Ventas del mes.
* Cantidad de comprobantes emitidos.
* Clientes registrados.
* Últimos documentos emitidos.

---

# Módulo Reportes

## Objetivo

Generar información para apoyar la toma de decisiones.

## Reportes iniciales

* Ventas por fecha.
* Ventas por cliente.
* Comprobantes emitidos.
* Servicios más vendidos.

---

# Módulo Configuración

## Objetivo

Centralizar la configuración general del sistema.

## Funcionalidades

* Parámetros generales.
* Configuración tributaria.
* Preferencias del sistema.
* Numeración de comprobantes.
* Datos de impresión.

---

# Módulos para futuras versiones

Las siguientes funcionalidades no forman parte del MVP, pero la arquitectura estará preparada para incorporarlas:

## Inventario

* Control de existencias.
* Kardex.
* Movimientos.

## Compras

* Registro de compras.
* Proveedores.
* Órdenes de compra.

## Punto de Venta (POS)

* Caja.
* Apertura y cierre.
* Ventas rápidas.

## Multiempresa

* Administración de múltiples empresas desde una sola plataforma.

## Aplicación móvil

* Consulta de información.
* Emisión rápida.
* Notificaciones.

## API Pública

* Integración con sistemas externos.
* Webhooks.
* Tokens de acceso.

---

# Prioridad de desarrollo

## MVP (Primera versión)

* Autenticación.
* Usuarios.
* Empresa.
* Clientes.
* Servicios.
* Comprobantes.
* SUNAT.
* Dashboard básico.

## Versiones posteriores

* Productos.
* Reportes avanzados.
* Inventario.
* Compras.
* POS.
* Multiempresa.
* API pública.
* Aplicación móvil.

---

# Relación entre módulos

```text
Autenticación
      │
      ▼
Usuarios
      │
      ▼
Empresa
      │
      ▼
Clientes ───── Servicios
      │             │
      └──────┬──────┘
             ▼
      Comprobantes
             │
             ▼
           SUNAT
             │
             ▼
      Dashboard / Reportes
```
