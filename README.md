# CashTrackr

Aplicación web de control de finanzas personales. Permite crear **presupuestos** (generales o metas/objetivos), registrar **gastos**, visualizar el progreso y gestionar una **suscripción** para desbloquear las funciones de IA: un **asistente de presupuestos** por chat y el **escaneo de tickets** para registrar gastos automáticamente.

El proyecto está construido con **Laravel 13**, **Inertia.js + React 19 + TypeScript**, **Tailwind CSS 4**, **PostgreSQL**, **Laravel Cashier (Stripe)** y **Laravel AI (OpenRouter)**. La interfaz y los mensajes están en **español** por defecto (`APP_LOCALE=es`).

---

## Arranque rápido

Si ya instalaste el proyecto y configuraste el `.env`, levantas todo con un solo comando desde la raíz:

```bash
composer run dev
```

Este script levanta en paralelo el servidor de Laravel, la cola de trabajos y Vite (recarga automática del frontend). Abre <http://localhost:8000>. También funciona con `composer dev`.

Para la instalación desde cero, sigue la sección siguiente.

---

## Requisitos previos

| Herramienta | Versión / nota |
| --- | --- |
| PHP | 8.3 o superior |
| Composer | 2.x |
| Node.js y npm | Node 20+ recomendado |
| PostgreSQL | Local o una instancia remota (p. ej. Neon). Se usa para sesiones, caché, colas y datos |
| Cuenta de Stripe | Solo si quieres probar las suscripciones |
| Clave de OpenRouter | Solo si quieres probar el chat y el escaneo de tickets |

Puedes comprobar que PHP y Composer están listos con:

```bash
php -v
composer -V
```

> En Windows puedes instalar PHP y Composer fácilmente con `php.new`:
> ```powershell
> Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
> ```

---

## Instalación y arranque

### 1. Clonar e instalar dependencias

```bash
git clone <url-del-repositorio> cashtrackr
cd cashtrackr
composer install
npm install
```

### 2. Configurar el entorno

```bash
cp .env.example .env       # En Windows: copy .env.example .env
php artisan key:generate
```

Edita el archivo `.env` y configura al menos la base de datos. El proyecto usa PostgreSQL; puedes definir la conexión con variables individuales:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=cashtrackr
DB_USERNAME=postgres
DB_PASSWORD=tu_password
```

O, si tu proveedor te da una URL de conexión (como en este proyecto, que usa Neon), usa `DB_URL` directamente:

```env
DB_URL=postgresql://usuario:password@host:puerto/base_de_datos
```

### 3. Migrar la base de datos

```bash
php artisan migrate
```

> Las sesiones, la caché y las colas usan el driver `database`, por lo que las migraciones son obligatorias para que la app funcione.

### 4. Compilar los assets y levantar el servidor

```bash
npm run build
php artisan serve
```

Abre <http://localhost:8000>.

### Atajo: todo en un solo comando

Si ya tienes el `.env` configurado, puedes usar los scripts de Composer:

```bash
composer setup        # instala dependencias, genera clave, migra y compila assets
composer run dev      # levanta servidor, colas y Vite en paralelo (uso diario)
```

`composer run dev` (o su forma corta `composer dev`) ejecuta simultáneamente `php artisan serve`, `php artisan queue:listen` y `npm run dev`, con recarga automática del frontend.

> **Nota:** `composer setup` copia `.env.example` a `.env` solo si este no existe. Configura la base de datos antes de ejecutarlo, o la migración fallará.

---

## Variables de entorno importantes

| Variable | Uso |
| --- | --- |
| `APP_NAME`, `APP_URL` | Nombre y URL de la aplicación |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE` | Idioma (por defecto `es`) |
| `DB_URL` **o** `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | Conexión a PostgreSQL |
| `SESSION_DRIVER`, `CACHE_STORE`, `QUEUE_CONNECTION` | Configurados como `database` |
| `MAIL_MAILER` | Por defecto `log` (los correos se escriben en `storage/logs`); cambia a SMTP para envíos reales |
| `OPENROUTER_API_KEY` | Necesaria para el asistente IA y el escaneo de tickets |
| `STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET` | Credenciales de Stripe para suscripciones |
| `STRIPE_PRICE_AI_MONTHLY`, `STRIPE_PRICE_AI_YEARLY` | IDs de los precios de los planes mensual/anual |
| `CASHIER_CURRENCY`, `CASHIER_CURRENCY_LOCALE` | Moneda de cobro (por defecto `mxm` / `es_MX`) |

### Funciones de IA

El chat de presupuestos y el escaneo de tickets usan proveedores configurados en `config/ai.php`; en el código se emplea `openrouter`. Necesitas una clave válida en `OPENROUTER_API_KEY`. Los modelos se indican en `BudgetChatController` y `TicketScanController` y se pueden cambiar según los modelos disponibles en tu cuenta.

### Suscripciones (Stripe)

1. Crea dos precios en Stripe (mensual y anual) y copia sus IDs a `STRIPE_PRICE_AI_MONTHLY` y `STRIPE_PRICE_AI_YEARLY`.
2. Para probar en local, usa el CLI de Stripe para reenviar los webhooks:
   ```bash
   stripe listen --forward-to localhost:8000/stripe/webhook
   ```
   y copia el *webhook signing secret* en `STRIPE_WEBHOOK_SECRET`.
3. La app excluye `stripe/*` de la protección CSRF en `bootstrap/app.php` para permitir los webhooks. Si tu instalación no tiene registrada la ruta, añádela en `routes/web.php` con `Route::stripeWebhooks();`.

Sin credenciales de Stripe la aplicación funciona normalmente, pero el botón de suscripción y las funciones de IA (protegidas por el middleware `subscribed`) no estarán disponibles.

---

## Comandos útiles

```bash
php artisan serve            # Servidor de desarrollo
npm run dev                  # Vite con recarga en caliente
npm run build                # Compilar assets para producción
php artisan test             # Ejecutar tests (Pest)
composer test                # Limpia la configuración y ejecuta los tests
./vendor/bin/pint            # Formatear código PHP
php artisan migrate:fresh    # Reiniciar la base de datos (borra los datos)
php artisan tinker           # Consola interactiva de Laravel
```

---

## Estructura del proyecto

```
app/
├── Ai/                    # Agentes y herramientas de IA (asistente, escáner de tickets)
├── Http/Controllers/      # Controladores (presupuestos, gastos, auth, suscripciones)
├── Http/Requests/         # Validaciones de formularios
├── Models/                # User, Budget, Expense
├── Policies/              # Autorización de presupuestos y gastos
└── Notifications/         # Verificación de correo y recuperación de contraseña
database/migrations/       # Esquema: usuarios, presupuestos, gastos, suscripciones, colas...
resources/
├── js/                    # Frontend React + TypeScript (Inertia)
│   ├── Components/        # Chat IA, formularios, modales, pricing, suscripciones
│   ├── Pages/             # Detalle de presupuesto, planes, ajustes, suscripción
│   └── stores/            # Estado global con Zustand
└── views/                 # Vistas Blade (auth, dashboard, layouts)
routes/web.php             # Todas las rutas web
lang/es/                   # Traducciones al español
tests/Feature/             # Tests de autenticación, presupuestos y gastos
```

---

## Funcionalidades principales

- **Autenticación**: registro, inicio de sesión, recuperación y verificación de correo.
- **Presupuestos**: crear, editar, eliminar y ver presupuestos de tipo *General* (gastos con categoría) o *Meta* (gastos sin categoría), con barra de progreso del monto gastado/restante.
- **Gastos**: crear, editar y eliminar gastos dentro de cada presupuesto.
- **Asistente IA**: chat contextual sobre un presupuesto; puede agregar y buscar gastos mediante herramientas (solo para suscriptores).
- **Escaneo de tickets**: sube una foto de un ticket y la IA crea los gastos automáticamente (solo para suscriptores).
- **Suscripciones**: planes mensual/anual con Stripe Cashier, cambio de plan, cancelación y reanudación.

---

## Tests

Los tests están escritos con **Pest** y cubren autenticación, presupuestos y gastos:

```bash
php artisan test
```

---

## Licencia

Software de código abierto bajo la licencia [MIT](https://opensource.org/licenses/MIT).
