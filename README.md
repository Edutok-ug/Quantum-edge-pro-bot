# EduTrack Pro

EduTrack Pro is a school management system for administration, finance, attendance, academics, communication, and reports.

## Features

- Role-based login for administrators, bursars, teachers, parents, students, and other school staff
- Shared school branding and settings across the login, admin, and bursar pages
- Student registration, fees, payments, receipts, workers, payroll, expenses, suppliers, budgets, reports, and audit logs
- Mobile-friendly navigation and finance dashboards
- QR-based learner scanning and printable/PDF receipts

## Deployment

1. Deploy the repository with GitHub Pages or any static web host.
2. Use `index.html` as the login entry point.
3. Configure the Supabase project values in the shared page scripts.
4. Ensure the Supabase RPC `api_secondary` supports the actions used by the application.

## Configuration

The browser pages use the Supabase URL and publishable API key declared in `index.html`, `admin.html`, and `bursar.html`.
Keep service-role secrets on the server; do not add them to browser-hosted HTML.

## Tech Stack

- HTML5/CSS3
- Vanilla JavaScript
- Supabase REST/RPC
- Chart.js and browser PDF/QR libraries

## License

MIT
