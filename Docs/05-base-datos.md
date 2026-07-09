# Base de Datos - FactuOS

## Introducción

Este documento define el diseño completo de la base de datos de FactuOS.

El esquema está escrito en formato DBML y organizado por áreas funcionales: tablas del sistema (Laravel), seguridad y acceso, empresa y clientes, servicios/productos, comprobantes, guías de remisión y auditoría.

> **Motor:** PostgreSQL
> **ORM:** Eloquent (Laravel 12)

---

## Esquema DBML

```dbml
// ============================================
// TABLAS DEL SISTEMA (LARAVEL)
// ============================================

Table cache {
  key varchar [primary key]
  value text [not null]
  expiration integer [not null]
}

Table cache_locks {
  key varchar [primary key]
  owner varchar [not null]
  expiration integer [not null]
}

Table failed_jobs {
  id bigint [primary key, increment]
  uuid varchar [unique, not null]
  connection text [not null]
  queue text [not null]
  payload text [not null]
  exception text [not null]
}

Table jobs {
  id bigint [primary key, increment]
  queue varchar [not null]
  payload text [not null]
  attempts smallint [not null]
  reserved_at integer
  available_at integer [not null]
  created_at integer [not null]
}

Table job_batches {
  id varchar [primary key]
  name varchar [not null]
  total_jobs integer [not null]
  pending_jobs integer [not null]
  failed_jobs integer [not null]
  failed_job_ids text [not null]
  options text
  cancelled_at integer
  created_at integer [not null]
  finished_at integer
}

Table migrations {
  id integer [primary key, increment]
  migration varchar [not null]
  batch integer [not null]
}

Table password_reset_tokens {
  email varchar [primary key]
  token varchar [not null]
  created_at timestamp
}

Table personal_access_tokens {
  id bigint [primary key, increment]
  tokenable_type varchar [not null]
  tokenable_id bigint [not null]
  name text [not null]
  token varchar(64) [unique, not null]
  abilities text
  last_used_at timestamp
  expires_at timestamp
  created_at timestamp
  updated_at timestamp
}

Table sessions {
  id varchar [primary key]
  user_id bigint
  ip_address varchar(45)
  user_agent text
  payload text [not null]
  last_activity integer [not null]
}

Table settings {
  id bigint [primary key, increment]
  key varchar [unique, not null]
  value text
  label varchar [not null]
  group varchar [default: 'general']
  type varchar [default: 'text']
  order integer [default: 0]
  created_at timestamp
  updated_at timestamp
}

// ============================================
// TABLAS DE NEGOCIO - SEGURIDAD Y ACCESO
// ============================================

Table modules {
  id bigint [primary key, increment]
  nombre varchar [not null]
  icon varchar
  rute varchar
  orden integer [default: 0]
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
}

Table permisos {
  id bigint [primary key, increment]
  modulo_id bigint [not null]
  nombre varchar [not null]
  slug varchar [not null]
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
}

Table roles {
  id bigint [primary key, increment]
  nombre varchar [not null]
  jerarquia integer [default: 1]
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
}

Table role_modules {
  id bigint [primary key, increment]
  role_id bigint [not null]
  module_id bigint [not null]
}

Table role_permisos {
  id bigint [primary key, increment]
  role_id bigint [not null]
  permiso_id bigint [not null]
}

Table users {
  id bigint [primary key, increment]
  name varchar [not null]
  email varchar [unique, not null]
  password varchar [not null]
  empresa_id bigint
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp

  Note: '''
  empresa_id indica la empresa activa/principal del usuario.
  Para el MVP un usuario pertenece a una sola empresa.
  En v2.0 (multiempresa) se agregará la tabla pivot empresa_users
  para permitir que un usuario pertenezca a múltiples empresas.
  '''
}

Table user_roles {
  id bigint [primary key, increment]
  user_id bigint [not null]
  role_id bigint [not null]
}

// ============================================
// TABLAS DE NEGOCIO - EMPRESA Y CLIENTES
// ============================================

Table empresas {
  id bigint [primary key, increment]
  user_id bigint [not null]
  tipo_documento varchar [default: 'RUC']
  numero_documento varchar [unique, not null]
  razon_social varchar [not null]
  nombre_comercial varchar
  direccion varchar
  ubigeo varchar(6)
  departamento varchar
  provincia varchar
  distrito varchar
  email varchar
  telefono varchar
  logo varchar
  representante_legal varchar
  dni_representante varchar
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
}

// ── Credenciales SUNAT por empresa ──
// Almacena la configuración necesaria para que cada empresa
// pueda emitir comprobantes electrónicos ante SUNAT.
// Las credenciales sensibles (sol_pass, certificate_password)
// deben almacenarse encriptadas usando Laravel's Crypt facade.
Table empresa_sunat_configs {
  id bigint [primary key, increment]
  empresa_id bigint [unique, not null]
  sol_user varchar [not null]
  sol_pass varchar [not null]
  certificate_path varchar
  certificate_password varchar
  production boolean [default: false]
  created_at timestamp
  updated_at timestamp

  Note: '''
  sol_user: Usuario secundario SOL proporcionado por SUNAT.
  sol_pass: Clave del usuario SOL (almacenada encriptada).
  certificate_path: Ruta al archivo del certificado digital (.pfx o .pem).
  certificate_password: Contraseña del certificado digital (almacenada encriptada).
  production: false = entorno Beta de SUNAT, true = entorno de Producción.
  '''
}

Table clientes {
  id bigint [primary key, increment]
  empresa_id bigint
  tipo_documento varchar [not null]
  numero_documento varchar [not null]
  razon_social varchar [not null]
  nombre_comercial varchar
  email varchar
  telefono varchar
  direccion varchar
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  indexes {
    (tipo_documento, numero_documento, empresa_id) [unique]
  }
}

// ── Asignación de clientes a usuarios ──
// Permite que dentro de una empresa, ciertos clientes estén
// asignados a usuarios específicos (ej: vendedores, ejecutivos).
// Esto es útil cuando el dueño del sistema quiere que cada
// empleado solo vea y trabaje con sus propios clientes.
Table user_clientes {
  id bigint [primary key, increment]
  user_id bigint [not null]
  cliente_id bigint [not null]
  indexes {
    (user_id, cliente_id) [unique]
  }
}

// ============================================
// TABLAS DE NEGOCIO - ITEMS (SERVICIOS Y PRODUCTOS)
// ============================================

// ── Tabla unificada de items ──
// Reemplaza la tabla "servicios" original.
// Unifica productos y servicios en una sola tabla con un campo "tipo"
// para diferenciarlos. Esto simplifica la relación con comprobante_detalles
// (un solo FK en lugar de dos) y permite agregar el módulo de Productos
// sin cambios estructurales.
Table items {
  id bigint [primary key, increment]
  empresa_id bigint
  tipo varchar [not null, default: 'servicio', note: 'servicio | producto']
  codigo varchar [not null]
  nombre varchar [not null]
  descripcion text
  unidad_medida varchar [default: 'NIU']
  precio numeric(18,2) [default: 0]
  moneda varchar(3) [default: 'PEN']
  afectacion_igv varchar(2) [default: '10', note: '10=Gravado, 20=Exonerado, 30=Inafecto']
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  indexes {
    (empresa_id, codigo) [unique]
  }
}

// ============================================
// TABLAS DE NEGOCIO - COMPROBANTES
// ============================================

Table comprobante_tipos {
  id bigint [primary key, increment]
  codigo varchar(2) [unique, not null]
  nombre varchar [not null]
  abreviacion varchar
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp

  Note: '''
  Catálogo N° 01 de SUNAT - Tipo de Documento.
  Códigos principales:
    01 = Factura
    03 = Boleta de Venta
    07 = Nota de Crédito
    08 = Nota de Débito
    09 = Guía de Remisión Remitente
    31 = Guía de Remisión Transportista
  '''
}

Table series {
  id bigint [primary key, increment]
  empresa_id bigint
  comprobante_tipo_id bigint [not null]
  serie varchar(4) [not null]
  correlativo_actual bigint [default: 0]
  is_active boolean [default: true]
  created_at timestamp
  updated_at timestamp
  indexes {
    (empresa_id, comprobante_tipo_id, serie) [unique]
  }
}

Table comprobantes {
  id bigint [primary key, increment]
  empresa_id bigint
  user_id bigint
  comprobante_tipo_id bigint [not null]
  serie varchar(4) [not null]
  numero bigint [not null]
  fecha_emision date [not null]
  hora_emision time
  fecha_vencimiento date
  cliente_id bigint
  moneda varchar(3) [default: 'PEN']
  tipo_operacion varchar(4) [default: '0101']
  subtotal numeric(18,2) [default: 0]
  igv numeric(18,2) [default: 0]
  total numeric(18,2) [default: 0]
  porcentaje_igv numeric(5,2) [default: 18]
  descuento_total numeric(18,2) [default: 0]
  forma_pago varchar [default: 'CONTADO', note: 'CONTADO | CREDITO']
  estado varchar [default: 'borrador']

  // ── Campos para Notas de Crédito / Débito ──
  comprobante_id_referenciado bigint
  serie_referenciada varchar(4)
  numero_referenciado varchar
  motivo_codigo varchar(2) [note: 'Catálogo 09 (NC) o Catálogo 10 (ND) de SUNAT']
  motivo_descripcion varchar [note: 'Descripción del motivo de la nota']

  // ── Campos de respuesta SUNAT ──
  hash_cdr varchar
  hash_ubl varchar
  xml_path varchar
  cdr_xml_path varchar
  ticket varchar
  sunat_code varchar
  sunat_description text

  observacion text
  datos_extra jsonb
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  indexes {
    (empresa_id, serie, numero) [unique]
  }

  Note: '''
  motivo_codigo: Solo aplica cuando comprobante_tipo_id corresponde a
  Nota de Crédito (07) o Nota de Débito (08).

  Catálogo N° 09 - Motivos de Nota de Crédito:
    01 = Anulación de la operación
    02 = Anulación por error en el RUC
    03 = Corrección por error en la descripción
    04 = Descuento global
    05 = Descuento por ítem
    06 = Devolución total
    07 = Devolución por ítem
    10 = Otros

  Catálogo N° 10 - Motivos de Nota de Débito:
    01 = Intereses por mora
    02 = Aumento en el valor
    03 = Penalidades / otros conceptos
    11 = Ajustes de operaciones de exportación
    12 = Ajustes afectos al IVAP
  '''
}

Table comprobante_detalles {
  id bigint [primary key, increment]
  comprobante_id bigint [not null]
  item_id bigint [note: 'FK a items (antes servicio_id)']
  descripcion varchar [not null]
  cantidad numeric(12,3) [default: 1]
  unidad_medida varchar [default: 'NIU']
  valor_unitario numeric(18,2) [default: 0]
  precio_unitario numeric(18,2) [default: 0]
  descuento numeric(18,2) [default: 0]
  subtotal numeric(18,2) [default: 0]
  igv numeric(18,2) [default: 0]
  total numeric(18,2) [default: 0]
  afectacion_igv varchar(2) [default: '10', note: '10=Gravado, 20=Exonerado, 30=Inafecto']
  porcentaje_igv numeric(5,2) [default: 18]
  created_at timestamp
  updated_at timestamp

  Note: '''
  afectacion_igv y porcentaje_igv se copian del item al momento de crear el detalle.
  Esto es necesario porque:
  1. Cada línea del comprobante puede tener una afectación diferente.
  2. El XML que se envía a SUNAT requiere esta información por línea.
  3. Si el item cambia su afectación después, los comprobantes históricos
     deben mantener el valor que tenían al momento de la emisión.
  '''
}

// ── Cuotas de pago (crédito) ──
// Cuando forma_pago = 'CREDITO', SUNAT exige declarar las cuotas
// con su fecha de pago y monto. Sin estas cuotas, el XML será rechazado.
Table comprobante_cuotas {
  id bigint [primary key, increment]
  comprobante_id bigint [not null]
  numero integer [not null, note: 'Número secuencial: 1, 2, 3...']
  monto numeric(18,2) [not null]
  fecha_pago date [not null]
  created_at timestamp
  updated_at timestamp

  Note: '''
  La suma de los montos de todas las cuotas debe ser igual al total
  del comprobante. En el XML se representan como:
    Cuota001, Cuota002, Cuota003, etc.
  '''
}

// ============================================
// TABLAS DE NEGOCIO - GUÍAS DE REMISIÓN
// ============================================

// ── Guía de Remisión Electrónica (GRE) ──
// Las guías de remisión tienen una estructura completamente diferente
// a boletas/facturas. Requieren datos de transporte, puntos de
// partida/llegada, datos del conductor y vehículo.
// Se envían a SUNAT con el formato DespatchAdvice (UBL 2.1).
Table guias_remision {
  id bigint [primary key, increment]
  empresa_id bigint
  user_id bigint
  comprobante_tipo_id bigint [not null, note: '09=Remitente, 31=Transportista']
  serie varchar(4) [not null]
  numero bigint [not null]
  fecha_emision date [not null]
  hora_emision time

  // ── Motivo del traslado ──
  motivo_traslado varchar(2) [not null, note: 'Catálogo 20 SUNAT']
  motivo_descripcion varchar

  // ── Peso y bultos ──
  peso_bruto numeric(12,3) [not null]
  unidad_peso varchar [default: 'KGM']
  numero_bultos integer

  // ── Punto de partida ──
  partida_ubigeo varchar(6) [not null]
  partida_direccion varchar [not null]

  // ── Punto de llegada ──
  llegada_ubigeo varchar(6) [not null]
  llegada_direccion varchar [not null]

  // ── Destinatario ──
  destinatario_tipo_documento varchar [not null]
  destinatario_numero_documento varchar [not null]
  destinatario_razon_social varchar [not null]

  // ── Transportista (cuando aplica) ──
  modalidad_transporte varchar(2) [not null, note: '01=Público, 02=Privado']
  transportista_tipo_documento varchar
  transportista_numero_documento varchar
  transportista_razon_social varchar

  // ── Conductor (transporte privado) ──
  conductor_tipo_documento varchar
  conductor_numero_documento varchar
  conductor_nombres varchar
  conductor_apellidos varchar
  conductor_licencia varchar

  // ── Vehículo ──
  vehiculo_placa varchar

  // ── Documento relacionado ──
  comprobante_id_relacionado bigint
  documento_referencia varchar [note: 'Serie-Número del doc relacionado']

  // ── Respuesta SUNAT ──
  estado varchar [default: 'borrador']
  hash_cdr varchar
  xml_path varchar
  cdr_xml_path varchar
  ticket varchar
  sunat_code varchar
  sunat_description text

  observacion text
  datos_extra jsonb
  created_at timestamp
  updated_at timestamp
  deleted_at timestamp
  indexes {
    (empresa_id, serie, numero) [unique]
  }

  Note: '''
  Catálogo N° 20 - Motivos de Traslado:
    01 = Venta
    02 = Compra
    04 = Traslado entre establecimientos de la misma empresa
    08 = Importación
    09 = Exportación
    13 = Otros
    14 = Venta sujeta a confirmación del comprador
    18 = Traslado emisor itinerante CP
    19 = Traslado a zona primaria
  '''
}

// ── Detalle de ítems transportados en la guía ──
Table guia_remision_items {
  id bigint [primary key, increment]
  guia_remision_id bigint [not null]
  item_id bigint [note: 'FK opcional a items']
  descripcion varchar [not null]
  cantidad numeric(12,3) [not null, default: 1]
  unidad_medida varchar [default: 'NIU']
  codigo varchar [note: 'Código del producto/servicio']
  created_at timestamp
  updated_at timestamp
}

// ============================================
// TABLAS DE NEGOCIO - AUDITORÍA
// ============================================

// ── Log de estados de comprobantes ──
// Registra cada cambio de estado de un comprobante o guía,
// incluyendo quién realizó la acción y detalles como la respuesta
// de SUNAT. Útil para auditoría, soporte y trazabilidad.
Table comprobante_logs {
  id bigint [primary key, increment]
  comprobante_id bigint [not null]
  tipo_documento varchar [not null, note: 'comprobante | guia_remision']
  estado_anterior varchar
  estado_nuevo varchar [not null]
  user_id bigint
  detalle text [note: 'Respuesta SUNAT, motivo del cambio, etc.']
  created_at timestamp
}

// ============================================
// RELACIONES
// ============================================

// Seguridad y usuarios
Ref: users.empresa_id > empresas.id
Ref: user_roles.user_id > users.id
Ref: user_roles.role_id > roles.id

// Permisos y módulos
Ref: permisos.modulo_id > modules.id
Ref: role_modules.role_id > roles.id
Ref: role_modules.module_id > modules.id
Ref: role_permisos.role_id > roles.id
Ref: role_permisos.permiso_id > permisos.id

// Empresas, clientes y SUNAT
Ref: empresas.user_id > users.id
Ref: empresa_sunat_configs.empresa_id > empresas.id
Ref: clientes.empresa_id > empresas.id
Ref: user_clientes.user_id > users.id
Ref: user_clientes.cliente_id > clientes.id

// Items (servicios y productos)
Ref: items.empresa_id > empresas.id

// Comprobantes
Ref: comprobantes.empresa_id > empresas.id
Ref: comprobantes.user_id > users.id
Ref: comprobantes.comprobante_tipo_id > comprobante_tipos.id
Ref: comprobantes.cliente_id > clientes.id
Ref: comprobantes.comprobante_id_referenciado > comprobantes.id

// Series
Ref: series.empresa_id > empresas.id
Ref: series.comprobante_tipo_id > comprobante_tipos.id

// Detalles y cuotas de comprobantes
Ref: comprobante_detalles.comprobante_id > comprobantes.id
Ref: comprobante_detalles.item_id > items.id
Ref: comprobante_cuotas.comprobante_id > comprobantes.id

// Guías de remisión
Ref: guias_remision.empresa_id > empresas.id
Ref: guias_remision.user_id > users.id
Ref: guias_remision.comprobante_tipo_id > comprobante_tipos.id
Ref: guias_remision.comprobante_id_relacionado > comprobantes.id
Ref: guia_remision_items.guia_remision_id > guias_remision.id
Ref: guia_remision_items.item_id > items.id

// Auditoría
Ref: comprobante_logs.user_id > users.id

// Sistema
Ref: sessions.user_id > users.id
```

---

## Notas de diseño

### Multi-tenancy (Punto 3)

El modelo actual de multi-tenancy funciona así para el MVP:

```text
Empresa ←──── users.empresa_id ────→ Usuario
  │
  └── Un usuario pertenece a UNA empresa
```

**¿Cómo funciona?** El usuario que adquiere el software crea su empresa, y esa empresa tiene su `user_id` (dueño). Luego ese dueño puede crear más usuarios (empleados) que tendrán `empresa_id` apuntando a la misma empresa. Todos comparten la misma data: clientes, items, comprobantes, etc.

**¿Cuándo se complica?** En v2.0, si un usuario necesita acceder a múltiples empresas (ej: un contador que lleva la facturación de 3 negocios), `users.empresa_id` no alcanza. En ese momento se agregaría:

```text
Empresa ←──── empresa_users (pivot) ────→ Usuario
  │                                          │
  └── role: owner/admin/member               └── empresa_activa_id
```

**Para el MVP:** Mantener `users.empresa_id` es correcto y suficiente. Solo ten en cuenta que este campo eventualmente se convertirá en "empresa activa" y la relación real se moverá a la tabla pivot.

---

### Tabla user_clientes (Punto 4)

**Tu razonamiento es correcto.** La tabla `user_clientes` tiene sentido para el caso que describes:

```text
Empresa (dueño del software)
  │
  ├── Usuario A (vendedor) ──→ Cliente 1, Cliente 2, Cliente 3
  ├── Usuario B (vendedor) ──→ Cliente 4, Cliente 5
  └── Usuario C (admin)     ──→ ve todos los clientes
```

**Funcionalidad:** Permite que cada usuario (vendedor/ejecutivo) tenga asignados ciertos clientes. Así, cuando el Usuario A entra al sistema, solo ve los clientes que le corresponden. El admin o dueño puede ver todos.

**Se agregó:** Un índice `unique` en `(user_id, cliente_id)` para evitar asignaciones duplicadas.

**Recomendación para la implementación:** En el backend, usa un scope de Eloquent que filtre clientes por `user_clientes` cuando el usuario no es admin, y que muestre todos cuando sí lo es.

---

### Motivos de Notas de Crédito/Débito (Punto 5)

**Sí, SUNAT los exige obligatoriamente.** Cuando emites una Nota de Crédito o Nota de Débito electrónica, el XML debe incluir un nodo `cac:DiscrepancyResponse` con:

- `cbc:ReferenceID` → Serie-Número del comprobante que se modifica
- `cbc:ResponseCode` → **Código del motivo** (obligatorio)
- `cbc:Description` → Descripción del motivo

#### Catálogo N° 09 — Motivos de Nota de Crédito

| Código | Motivo |
|--------|--------|
| 01 | Anulación de la operación |
| 02 | Anulación por error en el RUC |
| 03 | Corrección por error en la descripción |
| 04 | Descuento global |
| 05 | Descuento por ítem |
| 06 | Devolución total |
| 07 | Devolución por ítem |
| 10 | Otros |

#### Catálogo N° 10 — Motivos de Nota de Débito

| Código | Motivo |
|--------|--------|
| 01 | Intereses por mora |
| 02 | Aumento en el valor |
| 03 | Penalidades / otros conceptos |
| 11 | Ajustes de operaciones de exportación |
| 12 | Ajustes afectos al IVAP |

**¿Dónde se guardan en la DB?** Se agregaron dos campos directamente en la tabla `comprobantes`:
- `motivo_codigo` → El código (01, 02, 03, etc.)
- `motivo_descripcion` → La descripción personalizada

No se creó una tabla catálogo separada porque estos códigos son fijos de SUNAT y rara vez cambian. Se pueden manejar como constantes/enums en el código PHP.

---

## Resumen de cambios realizados

| # | Cambio | Tipo |
|---|--------|------|
| 1 | `empresa_sunat_configs` | Nueva tabla |
| 2 | `guias_remision` + `guia_remision_items` | Nuevas tablas |
| 3 | Explicación de multi-tenancy | Documentación |
| 4 | `user_clientes` con índice unique | Mejora + documentación |
| 5 | `motivo_codigo` + `motivo_descripcion` en `comprobantes` | Nuevos campos |
| 6 | `comprobante_cuotas` | Nueva tabla |
| 7 | `servicios` → `items` con campo `tipo` | Tabla renombrada |
| 8 | `afectacion_igv` + `porcentaje_igv` en `comprobante_detalles` | Nuevos campos |
| 9 | `comprobante_logs` | Nueva tabla |
