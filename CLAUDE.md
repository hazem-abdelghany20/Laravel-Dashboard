# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Laravel 12.0 skeleton application located in `example-app/` directory. This is a minimal starter application using SQLite database with Pest testing framework and Tailwind CSS 4.0 for styling.

## Working Directory

All commands should be run from: `/Users/hazzouma/Documents/kaufmann/catalyst/Laravel-Dashboard/example-app/`

## Essential Commands

### Development
```bash
# Start all development services (server, queue, logs, vite)
composer dev

# Start only the development server
php artisan serve

# Start only Vite dev server (for frontend hot reload)
npm run dev

# View logs in real-time
php artisan pail
```

### Testing
```bash
# Run all tests (uses Pest framework)
composer test

# Run tests with Artisan
php artisan test

# Run specific test file
php artisan test tests/Feature/ExampleTest.php

# Run tests with filter
php artisan test --filter=test_name
```

### Database
```bash
# Run migrations
php artisan migrate

# Rollback migrations
php artisan migrate:rollback

# Fresh database (drop all tables and re-migrate)
php artisan migrate:fresh

# Seed database
php artisan db:seed

# Interactive database REPL
php artisan tinker
```

### Code Quality
```bash
# Format code using Laravel Pint
./vendor/bin/pint

# Check code without fixing
./vendor/bin/pint --test
```

### Assets
```bash
# Build frontend assets for production
npm run build

# Development with hot module replacement
npm run dev
```

### Queue Management
```bash
# Listen for jobs
php artisan queue:listen

# Process jobs with retry count
php artisan queue:listen --tries=1
```

## Architecture

### Database
- **Driver:** SQLite (file-based at `database/database.sqlite`)
- **Sessions:** Database-backed (stored in `sessions` table)
- **Cache:** Database driver (stored in `cache` and `cache_locks` tables)
- **Queue:** Database driver (stored in `jobs`, `job_batches`, `failed_jobs` tables)

When switching to MySQL/PostgreSQL in production, update `.env` file and re-run migrations.

### Frontend Asset Pipeline
- **Bundler:** Vite 7.0 configured in `vite.config.js`
- **Entry points:**
  - CSS: `resources/css/app.css` (Tailwind CSS 4.0)
  - JS: `resources/js/app.js` (imports bootstrap.js with Axios)
- **Output:** `public/build/` directory
- **Hot reload:** Available via `npm run dev` when using `@vite` Blade directive

### Service Providers
Service providers bootstrap application services in `app/Providers/`:
- `AppServiceProvider.php` - Main application service registration
- Register custom services in `register()` method
- Bootstrap services in `boot()` method (runs after all providers registered)

### Routing
- **Web routes:** `routes/web.php` - Browser-based routes with session state
- **Console routes:** `routes/console.php` - Artisan commands
- No API routes defined yet (add `routes/api.php` if needed)

### Testing Environment
Tests use isolated environment configured in `phpunit.xml`:
- In-memory SQLite database (`:memory:`)
- Array cache and session drivers (no persistence between tests)
- Synchronous queue driver (jobs run immediately)
- Fast bcrypt rounds (4) for password hashing

## Key Conventions

### Models
- Located in `app/Models/`
- Extend `Illuminate\Database\Eloquent\Model`
- Use traits: `HasFactory` for factories, `Notifiable` for notifications
- Follow singular naming (e.g., `User` model for `users` table)

### Controllers
- Located in `app/Http/Controllers/`
- Extend base `Controller` class
- Use invokable controllers (`__invoke` method) for single-action controllers
- Use resource controllers for CRUD operations

### Migrations
- Located in `database/migrations/`
- Timestamp prefix ensures proper ordering
- Use `php artisan make:migration` to create new migrations
- Always provide `up()` and `down()` methods

### Blade Views
- Located in `resources/views/`
- Use `.blade.php` extension
- Access via `view('name')` helper (dots for subdirectories)
- Current view: `welcome.blade.php` for homepage

### Configuration
- All config files in `config/` directory
- Access via `config('file.key')` helper
- Environment variables in `.env` override config values
- Never commit `.env` file (use `.env.example` as template)

## Development Workflow

### Adding New Features
1. Create migration: `php artisan make:migration create_table_name`
2. Create model: `php artisan make:model ModelName`
3. Create controller: `php artisan make:controller ControllerName`
4. Define routes in `routes/web.php`
5. Create views in `resources/views/`
6. Write tests in `tests/Feature/` or `tests/Unit/`

### Frontend Development
- Add Tailwind classes directly in Blade templates
- Custom CSS goes in `resources/css/app.css`
- JavaScript modules in `resources/js/` (imported via `app.js`)
- Vite automatically injects assets when using `@vite(['resources/css/app.css', 'resources/js/app.js'])`

### Composer Scripts
- `composer setup` - Full project initialization (install, env, key, migrate, npm)
- `composer dev` - Run all development services concurrently
- `composer test` - Clear config cache and run Pest tests

## Common Patterns

### Autoloading
- `App\` namespace → `app/` directory (PSR-4)
- `Database\Factories\` → `database/factories/`
- `Database\Seeders\` → `database/seeders/`
- `Tests\` → `tests/`

After adding new classes, run: `composer dump-autoload`

### Environment-Specific Configuration
- Development: `APP_DEBUG=true`, `APP_ENV=local` in `.env`
- Testing: Configured via `phpunit.xml` (overrides `.env`)
- Production: Set `APP_DEBUG=false`, `APP_ENV=production`, use proper database

### Queue Jobs
- Create job: `php artisan make:job JobName`
- Dispatch: `JobName::dispatch($data)`
- Process: `php artisan queue:listen` or `php artisan queue:work`
- Jobs stored in `jobs` table when using database driver

## Story Tracking

### Overview
Project development is tracked using stories and tasks in `STORIES.md` file located in the project root directory.

### Story Workflow
1. **Review Stories:** Check `STORIES.md` for current development stories and tasks
2. **Work on Tasks:** Complete tasks within each story sequentially
3. **Mark Complete:** Update tasks in `STORIES.md` by changing `[ ]` to `[x]` when finished
4. **Update Progress:** Keep the stories file current as you work through development

### Story Structure
Each story in `STORIES.md` includes:
- **Story Goal:** High-level objective for the story
- **Tasks List:** Specific actionable items to complete
- **Checkbox Status:** Track completion with `[x]` for done, `[ ]` for pending

### Best Practices
- Complete stories in order for best results (Story 1, then 2, then 3, etc.)
- Mark tasks as complete immediately after finishing them
- Reference `PRD.md` for detailed requirements and specifications
- Update `STORIES.md` whenever you complete a task or story
- Use story tracking to maintain clear progress visibility

### Example Task Completion
When you finish implementing product CRUD operations, update the task:
```markdown
- [x] Create Product model with fields: name, description, price, image_path, stock, is_active
```

### Current Stories
Refer to `STORIES.md` for the complete list of:
- Story 1: Project Setup & Foundation
- Story 2: Product Management (CRUD)
- Story 3: Customer Management (CRUD)
- Story 4: Order Management (CRUD)
- Story 5: Admin Dashboard & UI Polish
- Story 6: Testing & Quality Assurance
- Story 7: Seeders & Sample Data
- Story 8: Final MVP Deliverables
