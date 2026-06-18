# GitHub Copilot Instructions - AzbahriLMS

## Project Overview
Multi-tenant Learning Management System (LMS) built with Laravel 12 that enables trainers to monetize courses while providing students an intuitive learning platform. Three user roles: **Admin** (platform oversight), **Trainer** (course creators), **Student** (learners).

**Core Architecture:** Each trainer manages own courses with independent CHIP payment gateway accounts. Direct payment flow: student → CHIP → trainer's account. Platform facilitates transactions via webhook handling but never touches money directly.

## Key Project Decisions

### Payment Flow (CHIP Integration)
- **One Gateway Per Trainer:** Each trainer registers their own CHIP merchant account with Brand ID, Secret Key, and Public Key
- **Currency:** MYR (Malaysian Ringgit) - all pricing, transactions, and financial displays use RM prefix
- **Payment Methods:** FPX (online banking), E-Wallets (Touch 'n Go, Boost), OTC (7-Eleven, 99 Speedmart)
- **Webhook Signature:** Use trainer's Public Key for RSA verification on `purchase.paid` events
- **Transaction Lifecycle:** pending → completed (on webhook) → refunded (7-day window)
- See `dev_resources/PRD-LMS.md` Section: Payment Integration for complete CHIP API flow

### Template Integration (Dreams LMS v1.1.6)
- **96 pre-built pages** at `dev_resources/html/html/template/` - reference these for new features
- **Assets copied to:** `public/assets/{css,js,img,fonts,plugins}/` - use `asset('assets/...')` helper
- **Dark mode only:** Forced via `theme-script.js` - light mode toggle disabled
- **Branding:** Changed from "DreamsLMS" to "AzbahriLMS" in logos (`logo.svg`, `logo-white.svg`)
- **Layouts:** 
  - `resources/views/layouts/app.blade.php` (authenticated users)
  - `resources/views/layouts/auth.blade.php` (login/register)
  - `resources/views/layouts/welcome.blade.php` (public homepage)
- **Template docs:** `dev_resources/documentation/laravel.html` and `dev_resources/TEMPLATE-INTEGRATION.md`

### Development Workflow
- **Composer scripts:** `composer setup` (first-time install), `composer dev` (concurrent: server + queue + pail + vite), `composer test`
- **WSL detection:** `bootstrap/app.php` auto-loads `.env.wsl` if running in WSL (hosts: `192.168.64.1` for MySQL/Redis)
- **Database:** MySQL 8.0+ required, default database name: `lms`
- **Queue worker:** Required for async jobs (email, webhook processing) - included in `composer dev`
- **Assets:** Vite for compilation (`npm run dev` or `npm run build`)

## Database Schema Highlights

### Multi-Tenant Separation
```php
// Trainers own courses - use policy-based authorization
Course::where('trainer_id', auth()->id())->get(); // Trainers see only their courses
Enrollment::whereHas('course', fn($q) => $q->where('trainer_id', auth()->id()))->get(); // Trainers see only their students
```

### Critical Relationships
- `User` → `TrainerProfile` (if role=trainer) / `StudentProfile` (if role=student)
- `Course` → `Trainer` (belongsTo User), has `price` (decimal), `currency` (default 'MYR'), `status` (draft/published/archived)
- `TrainerPaymentConfig` → unique per trainer, stores encrypted CHIP credentials (Brand ID, Secret Key, Public Key)
- `Enrollment` → created after successful payment, tracks `progress_percentage` and `last_accessed_at`
- `Transaction` → stores `chip_purchase_id`, `chip_transaction_id`, `payment_method`, `webhook_signature` for auditing

### Payment Configuration Schema
```sql
trainer_payment_configs:
  - brand_id (encrypted) - CHIP Brand ID
  - secret_key (encrypted) - CHIP API authentication
  - public_key (text) - RSA signature verification
  - test_mode (bool) - sandbox vs production
  - is_active (bool) - enable/disable payments
```

## Role-Based Access Control

### Authorization Pattern
Use **Laravel Policies** for course/material ownership checks:
```php
// CoursePolicy checks
Gate::allows('update', $course); // True if auth()->id() === $course->trainer_id or admin
Gate::allows('manage-materials', $course); // Trainers can only manage own course materials
```

### Access Matrix
| Feature | Admin | Trainer | Student |
|---------|-------|---------|---------|
| View all courses | ✓ | ✗ (own only) | ✓ (published) |
| Edit course | ✓ | ✓ (own) | ✗ |
| Upload materials | ✓ | ✓ (own courses) | ✗ |
| View students | ✓ | ✓ (enrolled in own) | ✗ |
| Set payment config | ✓ | ✓ (own) | ✗ |
| Access purchased content | ✓ | ✓ | ✓ (if enrolled) |

## UI/UX Conventions

### Blade Component Usage
- Reuse template components from `dev_resources/html/html/template/` - extract as Blade components in `resources/views/components/`
- **Course cards:** See `instructor-course-grid.html` for reference design
- **Stats widgets:** Dashboard uses avatar circles with Iconsax icons (`isax isax-book-15`)
- **Forms:** Use Summernote WYSIWYG for rich text (course descriptions), DataTables for lists

### Asset References
```blade
<!-- Always use asset() helper, never hardcode paths -->
<link rel="stylesheet" href="{{ asset('assets/css/style.css') }}">
<img src="{{ asset($course->thumbnail) }}" alt="{{ $course->title }}">
<script src="{{ asset('assets/js/script.js') }}"></script>
```

### Icons & Typography
- **Icons:** Iconsax (`isax isax-*`) primary, Font Awesome 6 for fallback
- **Stats cards:** Use `avatar avatar-lg bg-{color}-transparent rounded-circle` pattern with centered icons
- **Color classes:** `bg-secondary-transparent`, `text-warning`, `bg-success-transparent` (see `custom.css` for overrides)

## Critical Implementation Notes

### File Upload (Materials)
- **Supported types:** Video (MP4, WebM - 500MB max), PDF (50MB), Slides (PPT, PPTX - 50MB)
- **Storage:** Local filesystem initially (`storage/app/course-materials/`), symlink via `php artisan storage:link`
- **Security:** Validate MIME types, scan for malware, restrict direct access (serve via controller with enrollment check)
- **Organization:** Materials belong to `course_sections`, use `order` column for sequencing

### CHIP Webhook Handling
```php
// Critical: Always verify webhook signature using trainer's Public Key
$signature = request()->header('X-Signature'); // RSA signature from CHIP
$publicKey = TrainerPaymentConfig::where('trainer_id', $course->trainer_id)->first()->public_key;
// Verify signature matches payload
// Only create Enrollment if signature valid + status === 'paid'
```

### Progress Tracking
- Update `enrollments.progress_percentage` = (completed materials / total materials) * 100
- Store video position in `lesson_progress.last_position` (seconds) for resume playback
- Mark material complete in `lesson_progress.completed` when student finishes

### Search & Filter
- Full-text search on `courses.title` and `courses.description`
- Filters: category (multi-select), price range (min-max), trainer, status (published only for students)
- Use Eloquent scopes: `Course::published()`, `Course::byTrainer($trainerId)`

## Development Environment

### Local Setup (WSL Automatic Detection)
If `/proc/version` contains "microsoft", `bootstrap/app.php` loads `.env.wsl` overrides:
```env
# .env.wsl (gitignored)
DB_HOST=192.168.64.1  # Windows host IP from WSL
REDIS_HOST=192.168.64.1
MEMCACHED_HOST=192.168.64.1
```
No manual switching needed - works transparently.

### Running Dev Environment
```bash
composer dev  # Starts: php artisan serve + queue:listen + pail (logs) + npm run dev
# Or individually:
php artisan serve
php artisan queue:listen
npm run dev
```

### Testing
```bash
composer test  # Clears config, runs PHPUnit
php artisan test --filter=CourseTest
```

## File Locations Reference

### Key Documentation
- `dev_resources/PRD-LMS.md` - Complete product requirements (1,300+ lines)
- `dev_resources/TEMPLATE-INTEGRATION.md` - Dreams LMS conversion guide
- `dev_resources/CONVERSATION-HISTORY.md` - Project decision history

### Template Assets
- `dev_resources/html/html/template/` - 96 HTML reference pages
- `public/assets/` - Active frontend assets (CSS, JS, images)

### Views Structure
```
resources/views/
├── layouts/
│   ├── app.blade.php (main authenticated layout)
│   ├── auth.blade.php (login/register)
│   ├── welcome.blade.php (public homepage)
│   └── partials/ (header, footer, sidebar)
├── auth/ (Laravel Breeze pages)
├── dashboard.blade.php (student default view)
└── welcome.blade.php (landing page)
```

### Routes (Expected Structure)
```php
// Admin routes: prefix /admin, middleware: auth,role:admin
Route::middleware(['auth', 'role:admin'])->prefix('admin')->group(...);

// Trainer routes: prefix /trainer, middleware: auth,role:trainer
Route::middleware(['auth', 'role:trainer'])->prefix('trainer')->group(...);

// Student routes: authenticated, no prefix (default role)
Route::middleware('auth')->group(...);

// Public: course browsing, search (no auth required)
Route::get('/courses', ...); // List all published
Route::get('/courses/{slug}', ...); // Course detail page
```

## Common Patterns

### When creating new features:
1. **Check template first:** Reference relevant page from `dev_resources/html/html/template/` 
2. **Extract components:** Create reusable Blade components for repeated UI patterns
3. **Use policies:** Implement authorization in `app/Policies/` before controller logic
4. **Follow naming:** Routes use resource naming (`courses.index`, `trainer.courses.create`)
5. **Validate uploads:** Always check file types, sizes, and run security scans

### When handling payments:
1. Retrieve trainer's CHIP config (Brand ID, Secret Key) from `trainer_payment_configs`
2. Create purchase via CHIP API with trainer's credentials
3. Redirect student to CHIP payment page
4. Handle webhook in separate route (verify signature first!)
5. Create enrollment only after successful webhook verification
6. Send confirmation emails to both student and trainer

### When querying data:
- **Trainers:** Always scope queries to `trainer_id = auth()->id()` (except admins)
- **Students:** Check enrollment before allowing material access
- **Admins:** Full access, but log all actions for audit trail

## Style Guide

### Code Style
- Follow **Laravel conventions:** PSR-12, use `php artisan pint` for formatting
- **Blade:** Use `@` directives over PHP tags, extract logic to controllers/services
- **JavaScript:** ES6+ syntax, use Alpine.js for simple interactivity (already in stack)

### Naming Conventions
- **Models:** Singular PascalCase (`Course`, `TrainerProfile`)
- **Controllers:** Resourceful (`CourseController`, `EnrollmentController`)
- **Routes:** Kebab-case (`trainer.courses.index`, `courses.show`)
- **Database:** Snake_case tables (`trainer_payment_configs`, `lesson_progress`)

## Additional Context
- **Laravel Breeze** installed with Blade stack - authentication already scaffolded
- **Tailwind CSS** configured but **unused** - template uses Bootstrap 5 + custom CSS
- **Alpine.js** available for lightweight frontend interactivity
- **No Vue/React:** Template uses vanilla JS + jQuery 3.7.1
- **Queue driver:** Database-backed initially, Redis recommended for production
