# Flujos Funcionales - FactuOS

## Introducción

Este documento describe los principales flujos funcionales de FactuOS.

El objetivo es comprender cómo interactúan los usuarios con el sistema antes de diseñar la base de datos, la API REST y la interfaz de usuario.

La primera versión del proyecto estará enfocada exclusivamente en la emisión de comprobantes electrónicos autorizados por SUNAT.

---

# Alcance del MVP

La primera versión de FactuOS permitirá realizar las siguientes operaciones:

* Inicio de sesión.
* Administración de la empresa emisora.
* Administración de clientes.
* Emisión de boletas electrónicas.
* Emisión de facturas electrónicas.
* Emisión de notas de crédito.
* Emisión de notas de débito.
* Emisión de guías de remisión.
* Consulta del historial de comprobantes.
* Descarga de PDF.
* Descarga de XML.
* Consulta del estado del comprobante enviado a SUNAT.

---

# Flujo 1 - Inicio de sesión

Objetivo:

Permitir que un usuario autorizado acceda al sistema.

Flujo:

```text
Usuario

↓

Ingresa correo y contraseña

↓

FactuOS valida credenciales

↓

Acceso concedido

↓

Dashboard principal
```

---

# Flujo 2 - Registrar un cliente

Objetivo:

Guardar la información del cliente antes de emitir un comprobante.

Flujo:

```text
Nuevo Cliente

↓

Tipo de documento

↓

Número de documento

↓

Razón social o nombres

↓

Dirección

↓

Correo (opcional)

↓

Guardar
```

Resultado:

El cliente queda disponible para futuras emisiones.

---

# Flujo 3 - Emitir una boleta electrónica

Objetivo:

Generar una boleta electrónica lista para ser enviada a SUNAT.

Flujo:

```text
Nueva Boleta

↓

Seleccionar cliente

↓

Agregar servicios o productos

↓

Calcular totales

↓

Vista previa

↓

Emitir boleta

↓

Enviar a SUNAT

↓

Guardar respuesta

↓

Generar PDF
```

---

# Flujo 4 - Emitir una factura electrónica

El flujo es similar al de la boleta, con los requisitos adicionales establecidos por SUNAT para este tipo de comprobante.

```text
Nueva Factura

↓

Seleccionar cliente

↓

Agregar servicios

↓

Calcular impuestos

↓

Emitir factura

↓

Enviar a SUNAT

↓

Guardar respuesta

↓

Generar PDF
```

---

# Flujo 5 - Emitir una nota de crédito

Objetivo:

Modificar o anular un comprobante previamente emitido cuando la normativa lo permita.

Flujo:

```text
Seleccionar comprobante

↓

Elegir motivo

↓

Generar nota

↓

Enviar a SUNAT

↓

Guardar respuesta
```

---

# Flujo 6 - Emitir una nota de débito

Objetivo:

Registrar incrementos o ajustes permitidos por la normativa.

Flujo:

```text
Seleccionar comprobante

↓

Elegir motivo

↓

Registrar importe

↓

Enviar a SUNAT

↓

Guardar respuesta
```

---

# Flujo 7 - Emitir una guía de remisión

Objetivo:

Generar el documento que acompaña el traslado de bienes.

Flujo:

```text
Nueva Guía

↓

Datos del remitente

↓

Datos del destinatario

↓

Datos del transporte

↓

Bienes transportados

↓

Generar guía

↓

Enviar a SUNAT

↓

Guardar respuesta
```

---

# Flujo 8 - Consultar comprobantes

Objetivo:

Permitir la búsqueda rápida de documentos emitidos.

Filtros:

* Fecha.
* Cliente.
* Tipo de comprobante.
* Serie.
* Número.
* Estado SUNAT.

Acciones disponibles:

* Ver detalle.
* Descargar PDF.
* Descargar XML.
* Consultar estado.
* Reenviar (cuando corresponda).

---

# Flujo 9 - Configuración inicial

Antes de emitir comprobantes, la empresa deberá configurar su información.

Incluye:

* Datos de la empresa.
* RUC.
* Dirección fiscal.
* Series de comprobantes.
* Configuración tributaria.
* Credenciales requeridas para la integración con SUNAT.

---

# Flujo general del sistema

```text
Inicio de sesión
        │
        ▼
Configuración de empresa
        │
        ▼
Registro de clientes
        │
        ▼
Emisión de comprobantes
        │
        ▼
Envío a SUNAT
        │
        ▼
Recepción de respuesta
        │
        ▼
Historial de comprobantes
        │
        ├── Descargar PDF
        ├── Descargar XML
        └── Consultar estado
```

---

# Observaciones

Este documento representa el comportamiento esperado del MVP de FactuOS.

Los flujos podrán ampliarse conforme se incorporen nuevas funcionalidades, como inventario, punto de venta (POS), compras, reportes, API pública y aplicación móvil.
