y## Devgenfour Company Profile – Implementation Plan

### 1. Scope Recap & Approach
- Implement a public marketing site plus lightweight CMS-style admin panel as specified in `PRD.md`.
- Stack: Laravel 12 (PHP 8.3), PostgreSQL 18+, Blade templates with Tailwind CSS 3, Alpine.js for micro-interactions.
- Phase 1 delivers Home, About, Services, Portfolio, Contact, admin CRUD for services/portfolio/team/messages. Blog module scaffolded but feature-toggled off until Phase 2.
- Prioritize responsive layout, fast performance, and secure admin separation.

### 2. High-Level Architecture
| Layer | Details |
| --- | --- |
| Presentation | Blade templates (`resources/views`) organized by `public/*` and `admin/*`. Tailwind compiled via Vite. Alpine.js components where dynamic behaviour is required. |
| Application | Route controllers per module (`app/Http/Controllers/Public`, `Admin`). FormRequests for validation. ViewModels or dedicated query classes for complex aggregations (e.g., Portfolio filters). |
| Domain/Models | Eloquent models: `Service`, `Project`, `ProjectImage`, `TeamMember`, `ContactMessage`, `Post` (Phase 2), `Category` (for portfolio filters). Soft deletes where content should be recoverable. |
| Persistence | PostgreSQL with migrations + seeders for baseline content. Use UUID primary keys to facilitate future integrations. |
| Infrastructure | Laravel Queues (database driver) for contact notifications, Laravel Mail for email delivery, storage via `public` disk (symlink to `storage/app/public`). |

### 3. Environment & Tooling
- **Local**: Sail or Docker Compose (php-fpm, nginx, postgres, mailpit). `.env.example` documents required variables (DB, MAIL, APP_URL, STORAGE links).
- **Staging/Production**: Linux host with PHP 8.3, Supervisor for queue workers, Nginx + SSL via Certbot, PostgreSQL managed instance. Use Octane (RoadRunner/Swoole) only if performance testing deems necessary.
- **CI/CD**: GitHub Actions (or GitLab CI) pipeline running `composer test`, `npm run build`, security linters (`laravel/pint`). Deploy via SSH or managed platform (Forge/Vapor) with zero-downtime strategy.

### 4. Database Design
| Table | Key Columns | Notes |
| --- | --- | --- |
| `services` | `id`, `title`, `short_description`, `description`, `icon`, `order`, timestamps | `order` integer for custom sorting. |
| `projects` | `id`, `title`, `client`, `category_id`, `tech_stack` (json), `summary`, `description`, `results`, `cover_image_path`, `is_published`, timestamps | `tech_stack` stored as JSON array for flexible display. |
| `project_images` | `id`, `project_id`, `path`, `caption`, `order` | Supports galleries, cascades on delete. |
| `categories` | `id`, `name`, `slug`, `type` (`portfolio`, `blog` future) | Enables filtering without hard-coded lists. |
| `team_members` | `id`, `name`, `role`, `bio`, `photo_path`, `social_links` (json), `order`, timestamps | `social_links` JSON {platform:url}. |
| `contact_messages` | `id`, `name`, `email`, `subject`, `message`, `is_read`, `read_at`, `archived_at`, timestamps | Use `is_read` boolean and `archived_at` nullable. |
| `posts` (Phase 2) | `id`, `title`, `slug`, `excerpt`, `content`, `cover_image_path`, `status`, `published_at`, timestamps | `status` enum: draft/published. |
| `post_tag` / `tags` (Phase 2) | Many-to-many pivot for tags | Implement when blog enabled. |
| `users` | Laravel default (id, name, email, password, role) | Seed initial admin user. |
| `password_reset_tokens`, `failed_jobs`, `personal_access_tokens` | Laravel defaults for auth and queue resiliency. |

Indexes on slug fields and `is_published` for efficient lookups. Use database-level constraints for referential integrity.

### 5. Routing & Controllers
```
Public (web middleware):
GET /                -> HomeController@index
GET /about           -> AboutController@index
GET /services        -> ServiceController@index
GET /portfolio       -> PortfolioController@index (with category filter query param)
GET /portfolio/{slug} -> PortfolioController@show
GET /contact         -> ContactController@show
POST /contact        -> ContactController@submit (stores message + dispatches email)

Admin (auth + admin middleware, prefix /admin):
GET /dashboard             -> DashboardController@index
Resource controllers for services, projects, project-images (nested), categories (portfolio only), team members.
GET /contacts              -> ContactMessageController@index
PATCH /contacts/{id}/read  -> ...@markAsRead
DELETE /contacts/{id}      -> ...@destroy
Profile/password routes leverage Laravel Fortify/Jetstream style controllers.

Phase 2:
Resource routes for posts, tags.
```

Use route groups for localization or future multi-language support, but out of scope for Phase 1.

### 6. Frontend Implementation
- Tailwind config extends theme with brand palette (`primary:#5AB3F1`, neutrals). Use design tokens for spacing/typography to keep consistency.
- Components:
  - `layouts/app.blade.php` for public pages, `layouts/admin.blade.php` for dashboard.
  - Blade components for repeated UI: `<x-card>`, `<x-section-heading>`, `<x-button>`, `<x-testimonial>` (optional).
  - Alpine.js for: mobile navigation toggle, testimonials carousel, image galleries, admin flash dismissal.
- Accessibility: semantic HTML, focus styles, alt text mandatory for images, keyboard navigation tested.
- Vite build pipeline compiles Tailwind + autoprefixer; production build uses `--minify` and Purge CSS (default Tailwind JIT).

### 7. Admin Panel UX Details
- Sidebar with icons, collapsible on mobile (Alpine state).
- Tables built with Blade components supporting search/filter. Use Laravel Livewire if real-time updates are needed; otherwise, standard pagination with query parameters.
- Forms use Tailwind form styles, server-side validation via FormRequests, client hints with Alpine.
- File uploads handled via `Spatie Media Library` or custom `UploadService`. For Phase 1, native storage + validation (`image`, max size) is sufficient.
- Flash notifications using Laravel session flashes displayed via Alpine transitions.

### 8. Security & Compliance
- Enforce HTTPS in prod, use HSTS header via Nginx.
- Rate limiting on contact form (`ThrottleRequests` middleware) and login attempts.
- Admin routes protected by `auth` + custom `role:admin` middleware. Optional `Editor` role restricts to specific CRUD modules.
- CSRF tokens inherent to Blade forms; enable `captcha` (e.g., hCAPTCHA) if spam volume grows (flagged as future enhancement).
- Store secrets only in environment variables. Rotate app key on initial deploy.
- Run `laravel pennant` for feature flags (e.g., blog visibility) if chosen; otherwise use config toggles.

### 9. Content Management Flow
1. Admin logs in, lands on dashboard summary (counts from models).
2. CRUD modules accessible via sidebar; forms include slug auto-generation (JavaScript helper with server fallback).
3. Image uploads stored in `/storage/app/public/uploads/{module}/{uuid}` with responsive variants generated via queued jobs (use `spatie/laravel-image-optimizer` if assets heavy).
4. Contact submissions trigger email notification to `business@devgenfour.com` (configurable), stored for later review.
5. Portfolio filters driven by `categories` table; unassigned category defaults to "General."

### 10. Testing Strategy
- **Unit Tests**: Model factories, validation rules, repository/query scopes.
- **Feature Tests**: Public routes render expected content; admin CRUD operations; contact form submission (with mail fake) and spam rate limiting.
- **Browser/End-to-End**: Laravel Dusk smoke tests for key flows (login, create project, publish).
- **Performance**: Use Laravel Telescope during QA to profile queries, enforce caching where needed.
- **Static Analysis**: PHPStan level 6, Larastan. Frontend lint via ESLint/Prettier (optional).

### 11. Deployment Checklist
- Run migrations + seeders (`php artisan migrate --seed`).
- `php artisan storage:link`.
- Configure queue worker (`php artisan queue:work --daemon`) under Supervisor.
- Setup mail driver (SMTP) and test connection.
- Warm caches: `php artisan config:cache`, `route:cache`, `view:cache`.
- Schedule cron for `php artisan schedule:run` (handles future automations, e.g., nightly backups).

### 12. Timeline Alignment
- **Week 1**: Environment setup, DB design, baseline scaffolding, Tailwind setup.
- **Weeks 2-3**: Implement public pages + admin CRUD modules (services, portfolio, team).
- **Week 4**: Contact form integration, dashboard metrics, polishing responsive behavior.
- **Week 5**: QA, automated tests, content entry support, deployment rehearsal.
- Blog module planned for Phase 2 (post-launch) with dedicated sprint.

### 13. Open Questions / Decisions Needed
1. Confirm hosting preference (self-managed VPS vs. Laravel Forge/Vapor) to finalize deployment scripts.
2. Decide on email provider (SendGrid, Mailgun, SES) for contact notifications.
3. Approve use of additional packages (`spatie/laravel-permission`, `spatie/laravel-image-optimizer`, optional `livewire/livewire`).
4. Clarify need for multi-language support or single-language only.

---
- Document owner: Engineering Lead
- Last updated: {{DATE}}
