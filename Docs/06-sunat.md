# Integración con SUNAT - FactuOS

## Introducción

Este documento reúne la información necesaria para integrar FactuOS con los servicios de SUNAT.

Su objetivo es servir como guía durante el desarrollo del backend encargado de la emisión de comprobantes electrónicos.

> **Nota:** Este documento se actualizará conforme avance la investigación y se realicen pruebas en el entorno de SUNAT.

---

# Objetivos

La integración con SUNAT permitirá que FactuOS pueda:

* Emitir comprobantes electrónicos.
* Enviar comprobantes para su validación.
* Consultar el estado de los documentos enviados.
* Almacenar las respuestas recibidas.
* Mantener un historial de los comprobantes emitidos.

---

# Comprobantes que soportará FactuOS

## Primera versión (MVP)

* Boleta electrónica.
* Factura electrónica.
* Nota de crédito.
* Nota de débito.
* Guía de remisión.

---

# Información que deberá configurar el usuario

Esta sección será completada conforme se investigue la documentación oficial de SUNAT.

Posibles datos requeridos:

* RUC de la empresa.
* Razón social.
* Dirección fiscal.
* Usuario de SUNAT.
* Credenciales necesarias para emitir comprobantes.
* Series y numeración de los comprobantes.

---

# Flujo general de emisión

```text
Usuario

↓

Completa el comprobante

↓

FactuOS valida la información

↓

FactuOS genera el documento electrónico

↓

FactuOS envía el comprobante a SUNAT

↓

SUNAT procesa la solicitud

↓

FactuOS recibe la respuesta

↓

Se actualiza el estado del comprobante
```

---

# Estados del comprobante

Pendiente de investigación.

Ejemplos:

* Pendiente.
* Enviado.
* Aceptado.
* Observado.
* Rechazado.
* Anulado.

---

# Documentos generados

Pendiente de investigación.

Posibles documentos:

* XML.
* PDF.
* CDR (Constancia de Recepción).

---

# Respuestas de SUNAT

Pendiente de investigación.

Se documentarán:

* Respuesta exitosa.
* Respuesta con observaciones.
* Respuesta con rechazo.
* Errores de comunicación.

---

# Validaciones

Pendiente de investigación.

Ejemplos:

* RUC válido.
* DNI válido.
* Totales correctos.
* Impuestos.
* Numeración.
* Series.

---

# Librerías y herramientas

Se evaluará el uso de librerías compatibles con Laravel para facilitar la integración con SUNAT.

La decisión final se tomará durante la fase de desarrollo.

---

# Referencias

En esta sección se agregarán:

* Documentación oficial de SUNAT.
* Manuales técnicos.
* Casos de prueba.
* Recursos utilizados durante el desarrollo.

---

# Estado del documento

**Estado actual:** Investigación inicial.

Este documento evolucionará conforme se estudien los servicios de SUNAT y se implementen las pruebas de integración.
