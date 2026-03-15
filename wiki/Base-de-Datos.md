# Base de Datos

Este documento describe el esquema completo de la base de datos del **SENA Sistema Biblioteca**, incluyendo todas las tablas, columnas, tipos de datos, relaciones e índices.

## Diagrama de relaciones

```
┌──────────────┐       ┌─────────────────────────┐
│    users     │──────▶│   ingresos_biblioteca    │
│              │  1:N  └─────────────────────────┘
│              │
│              │──────▶┌─────────────────────────┐
│              │  1:N  │    ingresos_talleres     │
└──────────────┘       └─────────────────────────┘
       │
       │ (Spatie Permission)
       ▼
┌─────────────────┐    ┌──────────────────────┐
│  model_has_roles│    │ model_has_permissions │
└────────┬────────┘    └──────────┬───────────┘
         │                        │
         ▼                        ▼
    ┌─────────┐          ┌─────────────┐
    │  roles  │          │ permissions │
    └────┬────┘          └──────┬──────┘
         │                      │
         └──────────┬───────────┘
                    ▼
         ┌──────────────────────┐
         │ role_has_permissions │
         └──────────────────────┘
```

---

## Tablas del sistema

### `users` — Usuarios del sistema

Tabla principal que almacena todos los usuarios (aprendices, funcionarios, administradores).

| Columna | Tipo | Nullable | Descripción |
|---------|------|----------|-------------|
| `id` | BIGINT UNSIGNED | No | Clave primaria auto-incremental |
| `name` | VARCHAR(255) | No | Nombre completo del usuario |
| `email` | VARCHAR(255) | No | Correo electrónico (único) |
| `email_verified_at` | TIMESTAMP | Sí | Fecha de verificación del correo |
| `password` | VARCHAR(255) | No | Contraseña hasheada (bcrypt) |
| `tipo_usuario` | VARCHAR(255) | Sí | Tipo: Aprendiz, Funcionario Administrativo, Instructor, etc. |
| `tipo_documento` | VARCHAR(255) | Sí | Tipo de documento: CC, TI, CE, Pasaporte, etc. |
| `cedula` | VARCHAR(255) | Sí | Número de documento de identidad (searchable para terminal) |
| `numero_celular` | VARCHAR(255) | Sí | Número de teléfono celular |
| `nivel_formacion` | VARCHAR(255) | Sí | Nivel: Técnico, Tecnólogo, Especialización, etc. |
| `nombre_programa_formacion` | VARCHAR(255) | Sí | Nombre del programa de formación |
| `numero_ficha` | VARCHAR(255) | Sí | Número de ficha del programa |
| `area_ensenanza` | VARCHAR(255) | Sí | Área de enseñanza |
| `qr_code` | TEXT | Sí | Código QR del usuario (almacenado como texto/base64) |
| `remember_token` | VARCHAR(100) | Sí | Token para "Recordarme" |
| `created_at` | TIMESTAMP | Sí | Fecha de creación |
| `updated_at` | TIMESTAMP | Sí | Fecha de última modificación |

**Índices:**
- PRIMARY KEY: `id`
- UNIQUE: `email`

---

### `ingresos_biblioteca` — Registro de ingresos a biblioteca

Registra cada vez que un usuario ingresa a la biblioteca.

| Columna | Tipo | Nullable | Descripción |
|---------|------|----------|-------------|
| `id` | BIGINT UNSIGNED | No | Clave primaria |
| `user_id` | BIGINT UNSIGNED | No | FK → `users.id` |
| `motivo` | ENUM | No | Motivo del ingreso (ver valores abajo) |
| `ingresa_portatil` | BOOLEAN | No | Si el usuario ingresa con portátil (default: false) |
| `marca_portatil` | VARCHAR(100) | Sí | Marca del portátil si aplica |
| `observaciones` | TEXT | Sí | Observaciones adicionales |
| `fecha_hora_ingreso` | TIMESTAMP | No | Fecha y hora de ingreso |
| `fecha_hora_salida` | TIMESTAMP | Sí | Fecha y hora de salida |
| `created_at` | TIMESTAMP | Sí | Fecha de creación del registro |
| `updated_at` | TIMESTAMP | Sí | Fecha de última modificación |

**Valores del campo `motivo` (ENUM):**

| Valor | Descripción |
|-------|-------------|
| `sala_consulta` | Sala de Consulta |
| `sala_computo` | Sala de Cómputo |
| `asesoria_sbs` | Asesoría Personalizada SBS |

**Índices:**
- PRIMARY KEY: `id`
- INDEX: `[user_id, fecha_hora_ingreso]`
- FOREIGN KEY: `user_id` → `users(id)`

---

### `ingresos_talleres` — Registro de participación en talleres

Registra la participación de usuarios en talleres con datos de satisfacción y caracterización.

| Columna | Tipo | Nullable | Descripción |
|---------|------|----------|-------------|
| `id` | BIGINT UNSIGNED | No | Clave primaria |
| `user_id` | BIGINT UNSIGNED | No | FK → `users.id` |
| `taller_seleccionado` | VARCHAR(200) | No | Nombre/código del taller |
| `nombre_taller` | VARCHAR(255) | Sí | Título descriptivo del taller |
| `perfil` | VARCHAR(255) | Sí | Perfil del participante |
| `centro` | ENUM | No | Centro de formación (ver valores abajo) |
| `condicion_especial` | ENUM | No | Condición especial del participante |
| `grupo_etnico` | ENUM | No | Grupo étnico del participante |
| `sugerencia_taller` | TEXT | Sí | Sugerencias sobre el taller |
| `recomendaciones` | TEXT | Sí | Recomendaciones del participante |
| `comentarios_taller` | TEXT | Sí | Comentarios generales |
| `grado_satisfaccion` | INTEGER | Sí | Calificación de satisfacción (1-5) |
| `atencion_equipo` | VARCHAR(255) | Sí | Evaluación de la atención del equipo |
| `fecha_hora_ingreso` | TIMESTAMP | No | Fecha y hora de inicio del taller |
| `fecha_hora_salida` | TIMESTAMP | Sí | Fecha y hora de finalización |
| `created_at` | TIMESTAMP | Sí | Fecha de creación |
| `updated_at` | TIMESTAMP | Sí | Fecha de última modificación |

**Valores del campo `centro` (ENUM):**

| Valor | Descripción |
|-------|-------------|
| `CIES` | Centro de Innovación y Desarrollo Empresarial del SENA |
| `CEDRUM` | Centro de Desarrollo Rural y Minero |
| `Externo` | Centro externo / visitante |

**Valores del campo `condicion_especial` (ENUM):**

| Valor | Descripción |
|-------|-------------|
| `Ninguna` | Sin condición especial |
| `Salud` | Enfermedad o condición de salud |
| `Auditiva` | Discapacidad auditiva |
| `Fisica` | Discapacidad física |
| `Intelectual` | Discapacidad intelectual |
| `Visual` | Discapacidad visual |
| `Sordoceguera` | Sordoceguera |
| `Psicosocial` | Discapacidad psicosocial |
| `Multiple` | Discapacidad múltiple |

**Valores del campo `grupo_etnico` (ENUM):**

| Valor | Descripción |
|-------|-------------|
| `Ninguno` | Sin pertenencia étnica especial |
| `Comunidad Indigena` | Comunidad Indígena |
| `Afrocolombianos` | Afrocolombianos |
| `Raizales` | Raizales |
| `Rrom o Gitano` | Rrom o Gitano |

**Índices:**
- PRIMARY KEY: `id`
- INDEX: `[user_id, fecha_hora_ingreso]`
- FOREIGN KEY: `user_id` → `users(id)`

---

### Tablas de Spatie Laravel Permission

Estas tablas gestionan el sistema de roles y permisos.

#### `permissions`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT UNSIGNED | Clave primaria |
| `name` | VARCHAR(255) | Nombre del permiso (ej: `user-list`) |
| `guard_name` | VARCHAR(255) | Guard (por defecto: `web`) |
| `created_at` | TIMESTAMP | – |
| `updated_at` | TIMESTAMP | – |

#### `roles`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT UNSIGNED | Clave primaria |
| `name` | VARCHAR(255) | Nombre del rol (ej: `Admin`) |
| `guard_name` | VARCHAR(255) | Guard (por defecto: `web`) |
| `created_at` | TIMESTAMP | – |
| `updated_at` | TIMESTAMP | – |

#### `model_has_roles`

Pivote entre usuarios y roles.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `role_id` | BIGINT UNSIGNED | FK → `roles.id` |
| `model_type` | VARCHAR(255) | Clase del modelo (ej: `App\Models\User`) |
| `model_id` | BIGINT UNSIGNED | ID del usuario |

#### `model_has_permissions`

Pivote entre usuarios y permisos directos.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `permission_id` | BIGINT UNSIGNED | FK → `permissions.id` |
| `model_type` | VARCHAR(255) | Clase del modelo |
| `model_id` | BIGINT UNSIGNED | ID del usuario |

#### `role_has_permissions`

Pivote entre roles y permisos.

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `permission_id` | BIGINT UNSIGNED | FK → `permissions.id` |
| `role_id` | BIGINT UNSIGNED | FK → `roles.id` |

---

### Tablas del framework Laravel

#### `sessions`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | VARCHAR(255) | ID de sesión (PK) |
| `user_id` | BIGINT UNSIGNED | Usuario asociado (nullable) |
| `ip_address` | VARCHAR(45) | IP del cliente |
| `user_agent` | TEXT | Agente de usuario |
| `payload` | LONGTEXT | Datos de sesión serializados |
| `last_activity` | INTEGER | Timestamp de última actividad |

#### `cache`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `key` | VARCHAR(255) | Clave de caché (PK) |
| `value` | MEDIUMTEXT | Valor serializado |
| `expiration` | INTEGER | Timestamp de expiración |

#### `jobs`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT UNSIGNED | Clave primaria |
| `queue` | VARCHAR(255) | Nombre de la cola |
| `payload` | LONGTEXT | Datos del trabajo |
| `attempts` | TINYINT UNSIGNED | Intentos realizados |
| `reserved_at` | INTEGER | Timestamp de reserva |
| `available_at` | INTEGER | Timestamp disponible |
| `created_at` | INTEGER | Timestamp de creación |

#### `password_reset_tokens`

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `email` | VARCHAR(255) | Email del usuario (PK) |
| `token` | VARCHAR(255) | Token de reset |
| `created_at` | TIMESTAMP | Fecha de generación |

#### `productos`

Tabla para futura gestión de productos (actualmente con implementación mínima).

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT UNSIGNED | Clave primaria |
| `name` | VARCHAR(255) | Nombre del producto |
| `created_at` | TIMESTAMP | – |
| `updated_at` | TIMESTAMP | – |

---

## Migraciones

El proyecto cuenta con **17 migraciones** que se ejecutan en orden cronológico:

| Archivo de migración | Acción |
|---------------------|--------|
| `0001_01_01_000000_create_users_table` | Crea tablas `users`, `password_reset_tokens`, `sessions` |
| `0001_01_01_000001_create_cache_table` | Crea tabla `cache` y `cache_locks` |
| `0001_01_01_000002_create_jobs_table` | Crea tablas `jobs`, `job_batches`, `failed_jobs` |
| `2025_08_25_200757_add_activo_to_users_table` | Agrega columna `activo` a users (después removida) |
| `2025_09_22_200707_create_permission_tables` | Crea todas las tablas de Spatie Permission |
| `2025_10_20_201935_create_productos_table` | Crea tabla `productos` |
| `2025_11_12_192145_add_cedula_and_numero_ficha_to_users` | Agrega `cedula` y `numero_ficha` |
| `2025_11_12_203913_add_tipo_usuario_reorder_users` | Agrega `tipo_usuario` |
| `2025_11_12_210128_remove_activo_from_users_table` | Elimina columna `activo` (paso 1) |
| `2025_11_12_210131_remove_activo_from_users_table_2` | Elimina columna `activo` (paso 2) |
| `2025_11_12_221103_add_numero_celular_to_users` | Agrega `numero_celular` |
| `2025_11_19_205817_create_ingresos_biblioteca_table` | Crea tabla `ingresos_biblioteca` |
| `2025_11_19_205834_create_ingresos_talleres_table` | Crea tabla `ingresos_talleres` (versión inicial) |
| `2025_11_19_214807_update_ingresos_talleres_table` | Amplía `ingresos_talleres` con campos adicionales |
| `2025_11_21_150952_add_tipo_documento_to_users` | Agrega `tipo_documento` |
| `2025_11_26_160803_add_qr_code_to_users` | Agrega `qr_code` |

### Ejecutar migraciones

```bash
# Ejecutar todas las migraciones pendientes
php artisan migrate

# Ver estado de migraciones
php artisan migrate:status

# Revertir última migración
php artisan migrate:rollback

# Revertir todas y re-ejecutar (⚠️ destruye datos)
php artisan migrate:fresh --seed
```