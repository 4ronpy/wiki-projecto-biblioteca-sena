# Terminal de Acceso

Documentación completa del **Terminal de Registro Rápido** del SENA Sistema Biblioteca, incluyendo flujos, configuración y uso.

## ¿Qué es el Terminal de Acceso?

El Terminal de Acceso es un módulo independiente del sistema diseñado para funcionar como un **kiosco de autoservicio** en la entrada de la biblioteca o el área de talleres. Permite registrar el ingreso de aprendices y usuarios sin que ellos necesiten tener una cuenta de usuario activa en el panel principal.

**Características principales:**
- Interfaz simplificada optimizada para pantallas táctiles o monitores de autoservicio
- Búsqueda de usuarios por número de cédula
- Registro rápido de ingreso a biblioteca o participación en taller
- Sesión permanente para el operador de biblioteca
- Cierre de sesión protegido con contraseña

---

## Flujo completo del terminal

```
┌─────────────────────────────────────────────────────────┐
│  Operador inicia sesión en /terminal-login               │
│  (solo con rol "biblioteca")                             │
└────────────────────────────┬────────────────────────────┘
                             │ Autenticación exitosa
                             ▼
┌─────────────────────────────────────────────────────────┐
│  Terminal Principal: /terminal-acceso/                   │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Ingrese su número de cédula: [___________] [🔍] │    │
│  └─────────────────────────────────────────────────┘    │
└────────────────────────────┬────────────────────────────┘
                             │ POST /terminal-acceso/buscar
                             │ (cédula encontrada)
                             ▼
┌─────────────────────────────────────────────────────────┐
│  Opciones: /terminal-acceso/opciones                     │
│  ┌────────────────┐  ┌────────────────┐                 │
│  │   BIBLIOTECA   │  │    TALLERES    │                 │
│  └────────┬───────┘  └───────┬────────┘                 │
└───────────│──────────────────│─────────────────────────┘
            │                  │
            ▼                  ▼
┌──────────────────┐  ┌──────────────────┐
│ Formulario       │  │ Formulario       │
│ Biblioteca       │  │ Taller           │
│ /terminal-acceso │  │ /terminal-acceso │
│ /biblioteca      │  │ /taller          │
└────────┬─────────┘  └────────┬─────────┘
         │                     │
         └──────────┬──────────┘
                    │ Registro exitoso
                    ▼
         ┌──────────────────────┐
         │  ¡Éxito!             │
         │  /terminal-acceso    │
         │  /exito              │
         │  (vuelve al inicio   │
         │   automáticamente)   │
         └──────────────────────┘
```

---

## Rutas del terminal

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/terminal-login` | Formulario de login para operadores |
| `POST` | `/terminal-login` | Autenticar operador |
| `GET` | `/terminal-acceso/` | Inicio: búsqueda por cédula |
| `POST` | `/terminal-acceso/buscar` | Buscar usuario por cédula |
| `GET` | `/terminal-acceso/opciones` | Seleccionar tipo de ingreso |
| `GET` | `/terminal-acceso/biblioteca` | Formulario de ingreso a biblioteca |
| `POST` | `/terminal-acceso/biblioteca` | Registrar ingreso a biblioteca |
| `GET` | `/terminal-acceso/taller` | Formulario de participación en taller |
| `POST` | `/terminal-acceso/taller` | Registrar participación en taller |
| `GET` | `/terminal-acceso/exito` | Pantalla de confirmación |
| `POST` | `/terminal-acceso/cancelar` | Cancelar y volver al inicio |
| `POST` | `/terminal-acceso/logout` | Cerrar sesión (requiere contraseña) |

---

## Sesión del terminal

El terminal maneja dos tipos de sesión simultáneamente:

### 1. Sesión del operador (persistente)

El operador de biblioteca inicia sesión una sola vez. Su sesión persiste mientras el terminal esté en uso. Esta sesión se almacena como cualquier sesión de Laravel en la tabla `sessions`.

### 2. Sesión temporal del usuario (por operación)

Cuando se busca a un aprendiz, se crea una sesión temporal que almacena:

```php
session([
    'terminal_user_id'   => $usuario->id,      // ID del usuario en ingresos
    'terminal_user_name' => $usuario->name,    // Para mostrar "Bienvenido, ..."
    'terminal_user_tipo' => $usuario->tipo_usuario,
]);
```

Esta sesión temporal se **elimina automáticamente** después de:
- Registrar el ingreso exitosamente
- Cancelar la operación
- Tiempo de expiración de sesión

---

## Formulario de ingreso a biblioteca

Campos del formulario `/terminal-acceso/biblioteca`:

| Campo | Tipo | Requerido | Opciones |
|-------|------|-----------|---------|
| `motivo` | Radio/Select | Sí | Sala de Consulta, Sala de Cómputo, Asesoría Personalizada SBS |
| `ingresa_portatil` | Checkbox | No | true/false |
| `marca_portatil` | Text | No | (solo si trae portátil) |
| `observaciones` | Textarea | No | Máximo 500 caracteres |

---

## Formulario de ingreso a taller

Campos del formulario `/terminal-acceso/taller`:

| Campo | Tipo | Requerido | Opciones |
|-------|------|-----------|---------|
| `taller_seleccionado` | Text | Sí | Nombre del taller |
| `centro` | Select | Sí | CIES, CEDRUM, Externo |
| `condicion_especial` | Select | Sí | Ninguna, Salud, Auditiva, Física, Intelectual, Visual, Sordoceguera, Psicosocial, Múltiple |
| `grupo_etnico` | Select | Sí | Ninguno, Comunidad Indígena, Afrocolombianos, Raizales, Rrom o Gitano |
| `sugerencia_taller` | Textarea | No | Sugerencias |
| `recomendaciones` | Textarea | No | Recomendaciones |

---

## Configuración del terminal

### Variables de entorno

```env
TERMINAL_ALLOWED_IPS=127.0.0.1,192.168.1.100
TERMINAL_SESSION_TIMEOUT=300
```

| Variable | Descripción | Valor por defecto |
|---------|-------------|-------------------|
| `TERMINAL_ALLOWED_IPS` | IPs desde las que se puede acceder | `127.0.0.1` |
| `TERMINAL_SESSION_TIMEOUT` | Segundos de inactividad antes del timeout | `300` (5 minutos) |

### Archivo de configuración

`config/terminal.php`:

```php
return [
    'allowed_ips' => explode(',', env('TERMINAL_ALLOWED_IPS', '127.0.0.1')),
    'session_timeout' => env('TERMINAL_SESSION_TIMEOUT', 300),
];
```

### Archivo `.env.terminal.example`

El repositorio incluye un archivo de ejemplo específico para la configuración del terminal que puede copiarse:

```bash
cp .env.terminal.example .env.terminal
```

---

## Configuración para producción (kiosco)

Para desplegar el terminal como kiosco de autoservicio en la biblioteca:

### 1. Crear usuario operador de biblioteca

```bash
php artisan tinker

$user = App\Models\User::create([
    'name'     => 'Terminal Biblioteca Central',
    'email'    => 'terminal.central@sena.edu.co',
    'password' => bcrypt('contraseña_segura'),
    'cedula'   => '0000000001',
]);
$user->assignRole('biblioteca');
```

### 2. Configurar IP del kiosco

Agregar la IP fija del kiosco a `TERMINAL_ALLOWED_IPS` en el `.env` del servidor.

### 3. Configurar el navegador del kiosco

Se recomienda:
- Usar Chrome o Firefox en modo quiosco (`--kiosk` flag)
- Configurar la URL de inicio como `http://tu-servidor/terminal-login`
- Deshabilitar el cierre del navegador sin contraseña del OS

Ejemplo para Chrome en Linux:

```bash
google-chrome --kiosk http://localhost/terminal-login --disable-session-crashed-bubble
```

### 4. Ajustar timeout de sesión

Para sesiones de kiosco, se recomienda reducir el timeout:

```env
TERMINAL_SESSION_TIMEOUT=180   # 3 minutos
```

---

## Seguridad del terminal

### Logout protegido

El terminal requiere que el operador ingrese su contraseña para cerrar sesión. Esto evita que un usuario malintencionado cierre la sesión del operador.

```php
// TerminalAccesoController@logoutProtected
if (!Hash::check($request->password, $user->password)) {
    return back()->with('error', 'Contraseña incorrecta.');
}
Auth::logout();
session()->flush();
```

### Verificación de rol en cada solicitud

El middleware `CheckTerminalAccess` verifica en cada solicitud que:
1. El usuario esté autenticado
2. Tenga el rol `biblioteca`

### Separación de sesiones

La sesión temporal del aprendiz buscado es independiente de la sesión del operador. Al registrar el ingreso, solo se limpia la sesión temporal, permitiendo que el operador continúe sin necesidad de volver a autenticarse.

### Prevención de historial del navegador

El middleware `PreventBackHistory` aplica a las rutas de login del terminal, evitando que se pueda volver a la pantalla de login con el botón "Atrás" después de autenticarse.

---

## Vistas del terminal

| Vista | Descripción |
|-------|-------------|
| `terminal/login.blade.php` | Formulario de login para operadores |
| `terminal/index.blade.php` | Pantalla principal (campo de cédula) |
| `terminal/opciones.blade.php` | Selección: Biblioteca o Taller |
| `terminal/biblioteca.blade.php` | Formulario de ingreso a biblioteca |
| `terminal/taller.blade.php` | Formulario de participación en taller |
| `terminal/exito.blade.php` | Pantalla de confirmación |

Todas las vistas del terminal heredan el layout principal de la aplicación pero están diseñadas con una interfaz simplificada y tamaños de fuente más grandes, pensada para uso en pantallas táctiles.