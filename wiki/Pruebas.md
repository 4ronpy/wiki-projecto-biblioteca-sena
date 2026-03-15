# Pruebas

Guía completa para ejecutar, escribir y entender las pruebas del **SENA Sistema Biblioteca**.

## Stack de pruebas

| Herramienta | Versión | Propósito |
|------------|---------|----------|
| PHPUnit | 11.5.3 | Framework de pruebas |
| Laravel Test Helpers | – | Helpers de integración con Laravel |
| SQLite in-memory | – | Base de datos para pruebas |
| Faker | 1.23 | Generación de datos falsos |

---

## Configuración (`phpunit.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit ...>
    <testsuites>
        <testsuite name="Unit">
            <directory suffix="Test.php">./tests/Unit</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory suffix="Test.php">./tests/Feature</directory>
        </testsuite>
    </testsuites>
    <php>
        <env name="APP_ENV" value="testing"/>
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value=":memory:"/>
    </php>
</phpunit>
```

**Puntos importantes:**
- Se usa **SQLite en memoria** (`:memory:`) para las pruebas: más rápido y aislado.
- El entorno se establece en `testing` automáticamente.
- No es necesario tener MariaDB corriendo para ejecutar las pruebas.

---

## Ejecutar pruebas

### Comando principal

```bash
composer run test
```

Equivalente a:

```bash
php artisan config:clear && php artisan test
```

### Ejecutar solo las pruebas unitarias

```bash
php artisan test --testsuite=Unit
```

### Ejecutar solo las pruebas de integración (Feature)

```bash
php artisan test --testsuite=Feature
```

### Ejecutar una prueba específica

```bash
php artisan test --filter NombreDeLaPrueba
```

### Ejecutar con cobertura de código

```bash
php artisan test --coverage
```

> Requiere la extensión PHP `xdebug` o `pcov` instalada.

### Ejecutar en modo verbose

```bash
php artisan test --verbose
```

---

## Estructura de pruebas

```
tests/
├── TestCase.php          # Clase base de todas las pruebas
├── Unit/
│   └── ExampleTest.php   # Prueba unitaria de ejemplo
└── Feature/
    └── ExampleTest.php   # Prueba de integración de ejemplo
```

### `TestCase.php`

```php
namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    //
}
```

Todas las pruebas del proyecto extienden esta clase base.

---

## Tipos de pruebas

### Pruebas Unitarias (`tests/Unit/`)

Prueban unidades de código aisladas (métodos, clases) sin interacción con la base de datos ni HTTP.

**Casos de uso:**
- Probar accessors de modelos
- Probar lógica de negocio en services
- Probar transformaciones de datos

```php
namespace Tests\Unit;

use PHPUnit\Framework\TestCase;
use App\Models\IngresoBiblioteca;

class IngresoBibliotecaTest extends TestCase
{
    public function test_motivo_formateado_sala_consulta(): void
    {
        $ingreso = new IngresoBiblioteca(['motivo' => 'sala_consulta']);
        $this->assertEquals('Sala de Consulta', $ingreso->motivo_formateado);
    }
}
```

### Pruebas de Integración / Feature (`tests/Feature/`)

Prueban flujos completos con base de datos, HTTP y autenticación.

**Casos de uso:**
- Probar endpoints HTTP (rutas, controladores)
- Probar flujos de autenticación
- Probar guardado de datos en base de datos

```php
namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;
use App\Models\User;

class LoginTest extends TestCase
{
    use RefreshDatabase;

    public function test_usuario_puede_iniciar_sesion(): void
    {
        $user = User::factory()->create([
            'email'    => 'test@sena.edu.co',
            'password' => bcrypt('password'),
        ]);

        $response = $this->post('/login', [
            'email'    => 'test@sena.edu.co',
            'password' => 'password',
        ]);

        $response->assertRedirect('/inicio');
        $this->assertAuthenticatedAs($user);
    }
}
```

---

## Traits útiles para pruebas

### `RefreshDatabase`

Recrea la base de datos (con migraciones) antes de cada prueba. Garantiza aislamiento.

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class MiPrueba extends TestCase
{
    use RefreshDatabase;
    // ...
}
```

### `WithFaker`

Provee acceso a Faker para generar datos de prueba.

```php
use Illuminate\Foundation\Testing\WithFaker;

class MiPrueba extends TestCase
{
    use WithFaker;
    
    public function test_algo(): void
    {
        $nombre = $this->faker->name();
        // ...
    }
}
```

---

## Factories

Laravel incluye factories para generar modelos de prueba. El proyecto usa `UserFactory` (incluido por defecto en Laravel):

```php
// Crear un usuario de prueba
$user = User::factory()->create();

// Con atributos específicos
$user = User::factory()->create([
    'email' => 'test@sena.edu.co',
    'cedula' => '1234567890',
]);

// Solo instanciar sin guardar
$user = User::factory()->make();
```

---

## Helpers de prueba de Laravel

### Autenticación en pruebas

```php
// Actuar como un usuario específico
$user = User::factory()->create();
$this->actingAs($user);

// Hacer una solicitud autenticada
$this->actingAs($user)->get('/inicio');
```

### Assertions de respuesta HTTP

```php
$response = $this->get('/login');
$response->assertStatus(200);        // Código HTTP
$response->assertViewIs('autenticacion.login');  // Vista renderizada
$response->assertSee('Iniciar sesión');          // Texto en la respuesta
$response->assertRedirect('/inicio');            // Redirección
$response->assertSessionHas('success');          // Variable de sesión
$response->assertSessionHasErrors('email');      // Error de validación
```

### Assertions de base de datos

```php
$this->assertDatabaseHas('ingresos_biblioteca', [
    'user_id' => $user->id,
    'motivo'  => 'sala_consulta',
]);

$this->assertDatabaseMissing('users', [
    'email' => 'eliminado@sena.edu.co',
]);

$this->assertDatabaseCount('ingresos_biblioteca', 5);
```

---

## Ejemplos de pruebas para este proyecto

### Prueba: Registro de ingreso a biblioteca

```php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;

class IngresosBibliotecaTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        // Crear roles necesarios
        Role::create(['name' => 'Usuario']);
    }

    public function test_usuario_puede_registrar_ingreso_biblioteca(): void
    {
        $user = User::factory()->create();
        $user->assignRole('Usuario');

        $response = $this->actingAs($user)->post('/ingreso-biblioteca', [
            'motivo' => 'sala_consulta',
        ]);

        $response->assertRedirect();
        $this->assertDatabaseHas('ingresos_biblioteca', [
            'user_id' => $user->id,
            'motivo'  => 'sala_consulta',
        ]);
    }

    public function test_motivo_invalido_retorna_error_validacion(): void
    {
        $user = User::factory()->create();
        $user->assignRole('Usuario');

        $response = $this->actingAs($user)->post('/ingreso-biblioteca', [
            'motivo' => 'motivo_invalido',
        ]);

        $response->assertSessionHasErrors('motivo');
    }
}
```

### Prueba: Autenticación del terminal

```php
namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;

class TerminalAuthTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        Role::create(['name' => 'biblioteca']);
    }

    public function test_operador_biblioteca_accede_al_terminal(): void
    {
        $operador = User::factory()->create([
            'password' => bcrypt('password'),
        ]);
        $operador->assignRole('biblioteca');

        $response = $this->post('/terminal-login', [
            'email'    => $operador->email,
            'password' => 'password',
        ]);

        $response->assertRedirect('/terminal-acceso');
    }

    public function test_usuario_sin_rol_biblioteca_no_accede(): void
    {
        $user = User::factory()->create([
            'password' => bcrypt('password'),
        ]);
        // No asignamos rol 'biblioteca'

        $response = $this->post('/terminal-login', [
            'email'    => $user->email,
            'password' => 'password',
        ]);

        $response->assertSessionHas('error');
        $this->assertGuest();
    }
}
```

---

## Solución de problemas comunes en pruebas

### Error: tabla no encontrada

Asegúrese de usar `RefreshDatabase` o `DatabaseMigrations` en el test.

### Error: rol no encontrado

Los roles deben crearse en el método `setUp()` o en un seeder de prueba:

```php
protected function setUp(): void
{
    parent::setUp();
    \Spatie\Permission\Models\Role::create(['name' => 'Admin']);
    \Spatie\Permission\Models\Role::create(['name' => 'Usuario']);
}
```

### Error: caché de permisos

Limpiar caché de permisos antes de las pruebas:

```php
protected function setUp(): void
{
    parent::setUp();
    $this->app->make(\Spatie\Permission\PermissionRegistrar::class)
        ->forgetCachedPermissions();
}
```

### Las pruebas fallan por configuración

Asegúrese de limpiar la configuración antes de correr tests:

```bash
php artisan config:clear
php artisan test
```

O use el comando ya configurado:

```bash
composer run test
```