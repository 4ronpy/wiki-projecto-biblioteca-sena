# Modelos

Documentación de los modelos Eloquent del **SENA Sistema Biblioteca**, sus atributos, relaciones y métodos.

## Listado de modelos

| Modelo | Tabla | Descripción |
|--------|-------|-------------|
| [`User`](#user) | `users` | Usuario del sistema (aprendiz, instructor, admin) |
| [`IngresoBiblioteca`](#ingresobiblioteca) | `ingresos_biblioteca` | Registro de ingreso a la biblioteca |
| [`IngresoTaller`](#ingresotaller) | `ingresos_talleres` | Registro de participación en taller |
| [`Producto`](#producto) | `productos` | Producto (implementación futura) |

---

## User

**Archivo:** `app/Models/User.php`  
**Tabla:** `users`  
**Hereda de:** `Illuminate\Foundation\Auth\User` (Authenticatable)

### Traits utilizados

| Trait | Propósito |
|-------|----------|
| `HasFactory` | Fábricas para testing |
| `Notifiable` | Envío de notificaciones (email, etc.) |
| `HasRoles` | Roles y permisos con Spatie Permission |

### Atributos asignables en masa (`$fillable`)

```php
protected $fillable = [
    'name',
    'email',
    'password',
    'tipo_usuario',
    'tipo_documento',
    'cedula',
    'numero_celular',
    'nivel_formacion',
    'nombre_programa_formacion',
    'numero_ficha',
    'area_ensenanza',
];
```

### Atributos ocultos (`$hidden`)

```php
protected $hidden = [
    'password',
    'remember_token',
];
```

Estos atributos no se incluyen al serializar el modelo (ej: `$user->toArray()`).

### Casts de atributos

```php
protected function casts(): array
{
    return [
        'email_verified_at' => 'datetime',
        'password' => 'hashed',      // Se hashea automáticamente al asignar
    ];
}
```

### Relaciones

#### `ingresosBiblioteca()`

```php
public function ingresosBiblioteca(): HasMany
```

Retorna todos los registros de ingreso a biblioteca del usuario.

```php
// Uso
$user = User::find(1);
$ingresos = $user->ingresosBiblioteca()->orderBy('fecha_hora_ingreso', 'desc')->get();

// Con eager loading
$user = User::with('ingresosBiblioteca')->find(1);
```

#### `ingresosTalleres()`

```php
public function ingresosTalleres(): HasMany
```

Retorna todos los registros de participación en talleres del usuario.

```php
// Uso
$user = User::find(1);
$talleres = $user->ingresosTalleres;
```

### Métodos de rol (Spatie)

El trait `HasRoles` agrega estos métodos:

```php
// Verificar si el usuario tiene un rol
$user->hasRole('Admin');
$user->hasRole('biblioteca');

// Asignar un rol
$user->assignRole('Usuario');

// Asignar múltiples roles
$user->syncRoles(['Admin', 'Usuario']);

// Verificar permiso
$user->can('user-list');
$user->hasPermissionTo('user-create');

// Obtener roles del usuario
$user->getRoleNames();  // Collection con nombres de roles
```

### Ejemplos de consultas frecuentes

```php
// Buscar usuario por cédula (para el terminal)
$usuario = User::where('cedula', $cedula)->first();

// Buscar usuarios con rol Admin
$admins = User::role('Admin')->get();

// Usuario con sus últimos ingresos
$user = User::with([
    'ingresosBiblioteca' => fn($q) => $q->latest()->take(5),
    'ingresosTalleres'   => fn($q) => $q->latest()->take(5),
])->find($id);
```

---

## IngresoBiblioteca

**Archivo:** `app/Models/IngresoBiblioteca.php`  
**Tabla:** `ingresos_biblioteca`  
**Hereda de:** `Illuminate\Database\Eloquent\Model`

### Atributos asignables en masa (`$fillable`)

```php
protected $fillable = [
    'user_id',
    'motivo',
    'ingresa_portatil',
    'marca_portatil',
    'observaciones',
    'fecha_hora_ingreso',
    'fecha_hora_salida',
];
```

### Casts de atributos

```php
protected $casts = [
    'ingresa_portatil'   => 'boolean',
    'fecha_hora_ingreso' => 'datetime',
    'fecha_hora_salida'  => 'datetime',
];
```

### Relaciones

#### `user()`

```php
public function user(): BelongsTo
```

Retorna el usuario asociado al ingreso.

```php
$ingreso = IngresoBiblioteca::find(1);
$nombre = $ingreso->user->name;
```

### Accessors (atributos calculados)

#### `getMotivoFormateadoAttribute()`

Retorna el motivo de ingreso en formato legible para mostrar en la UI.

```php
// Valores:
// 'sala_consulta' → 'Sala de Consulta'
// 'sala_computo'  → 'Sala de Cómputo'
// 'asesoria_sbs'  → 'Asesoría Personalizada SBS'

$ingreso->motivo_formateado;
```

### Ejemplos de consultas frecuentes

```php
// Ingresos de hoy
$hoy = IngresoBiblioteca::whereDate('fecha_hora_ingreso', today())->get();

// Ingresos por motivo
$sala = IngresoBiblioteca::where('motivo', 'sala_consulta')->count();

// Ingresos con el usuario (eager loading)
$ingresos = IngresoBiblioteca::with('user')
    ->orderBy('fecha_hora_ingreso', 'desc')
    ->paginate(20);

// Ingresos de un usuario específico
$mis_ingresos = IngresoBiblioteca::where('user_id', auth()->id())
    ->latest('fecha_hora_ingreso')
    ->get();
```

---

## IngresoTaller

**Archivo:** `app/Models/IngresoTaller.php`  
**Tabla:** `ingresos_talleres`  
**Hereda de:** `Illuminate\Database\Eloquent\Model`

### Atributos asignables en masa (`$fillable`)

```php
protected $fillable = [
    'user_id',
    'taller_seleccionado',
    'nombre_taller',
    'perfil',
    'centro',
    'condicion_especial',
    'grupo_etnico',
    'sugerencia_taller',
    'recomendaciones',
    'comentarios_taller',
    'grado_satisfaccion',
    'atencion_equipo',
    'fecha_hora_ingreso',
    'fecha_hora_salida',
];
```

### Casts de atributos

```php
protected $casts = [
    'grado_satisfaccion' => 'integer',
    'fecha_hora_ingreso' => 'datetime',
    'fecha_hora_salida'  => 'datetime',
];
```

### Relaciones

#### `user()`

```php
public function user(): BelongsTo
```

Retorna el usuario asociado al ingreso de taller.

### Accessors (atributos calculados)

#### `getCentroFormateadoAttribute()`

Retorna el nombre del centro en formato legible.

```php
$ingreso->centro_formateado;  // 'CIES', 'CEDRUM' o 'Externo'
```

#### `getCondicionEspecialFormateadaAttribute()`

Retorna la condición especial con acentos correctos.

```php
$ingreso->condicion_especial_formateada;
// Ejemplo: 'Fisica' → 'Física', 'Multiple' → 'Múltiple'
```

#### `getGrupoEtnicoFormateadoAttribute()`

Retorna el grupo étnico en formato legible.

```php
$ingreso->grupo_etnico_formateado;
// Ejemplo: 'Comunidad Indigena' → 'Comunidad Indígena'
```

### Ejemplos de consultas frecuentes

```php
// Promedio de satisfacción
$promedio = IngresoTaller::avg('grado_satisfaccion');

// Participaciones por centro
$porCentro = IngresoTaller::selectRaw('centro, count(*) as total')
    ->groupBy('centro')
    ->get();

// Talleres con feedback
$conFeedback = IngresoTaller::whereNotNull('sugerencia_taller')
    ->orWhereNotNull('comentarios_taller')
    ->with('user')
    ->get();
```

---

## Producto

**Archivo:** `app/Models/Producto.php`  
**Tabla:** `productos`  
**Hereda de:** `Illuminate\Database\Eloquent\Model`

> **Nota:** Este modelo tiene una implementación mínima actualmente. Está previsto para una expansión futura del sistema.

### Estructura actual

El modelo `Producto` extiende `Model` sin atributos adicionales definidos, utilizando las configuraciones por defecto de Eloquent.

---

## Convenciones de modelos en el proyecto

| Convención | Descripción |
|-----------|-------------|
| Nombres de tabla | snake_case plural (ej: `ingresos_biblioteca`) |
| Claves foráneas | `{modelo}_id` (ej: `user_id`) |
| Timestamps | Habilitados por defecto (`created_at`, `updated_at`) |
| Soft deletes | No utilizados en este proyecto |
| Casts de fechas | Siempre castear `fecha_hora_*` como `datetime` |
| Casts booleanos | Siempre castear campos `ingresa_*` como `boolean` |