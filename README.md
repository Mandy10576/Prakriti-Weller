# Prakriti Wellness Management

Version: 1.0.0
License: MIT

Overview
--------

Prakriti Wellness Management is a modern full-stack web application combining Ayurvedic wellness principles with modern tooling. It provides personalized health tracking, Prakriti (dosha) assessment, diet recommendations, daily routines, follow-ups, and an admin dashboard for user management.

Screenshots / Visuals
---------------------

This repository previously contained a set of screenshots demonstrating key pages (authentication, assessment, diet charts, daily schedule, and admin dashboard). Those images have been removed from the README to keep this file text-only. All functional behavior and documentation remain unchanged.

Key Features
------------

User features:
- Smart profile management (secure storage, progress tracking)
- Prakriti (dosha) assessment questionnaire with results and explanations
- Personalized diet charts and seasonal adjustments
- Daily schedule (Dinacharya) recommendations and reminders
- Follow-up system with automated reminders and progress logs

Admin features:
- Admin dashboard with user analytics and bulk user management
- Progress monitoring and report generation

Technical Stack
---------------

Frontend:
- React 18.x + TypeScript
- Vite for build tooling
- Tailwind CSS for styles

Backend:
- Supabase (PostgreSQL) for database and authentication

Security & Auth
----------------

- Supabase authentication and JWT-based access control
- Role-based permissions for admin and user actions

Prerequisites
-------------

Make sure you have the following installed:
- Node.js (v16+)
- npm
- Git
- Supabase account and (optionally) Supabase CLI for migrations

Getting Started
---------------

1. Clone the repository and enter the folder:

  git clone https://github.com/beingPro007/---Prakriti-Wellness-Management.git
  cd ---Prakriti-Wellness-Management

2. Install dependencies:

  npm install

3. Create a `.env` file in the project root and add your Supabase values:

  VITE_SUPABASE_URL=your_supabase_project_url
  VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

4. (Optional) Link and apply database migrations with the Supabase CLI:

  npx supabase link --project-ref your-project-id
  npx supabase migration up --linked

5. Start the development server:

  npm run dev

Testing Guide
-------------

User testing checklist:
1. Open `/auth` and register/login
2. Complete profile and take the Prakriti assessment
3. Review diet recommendations and daily schedule
4. Use follow-ups and monitor progress

Admin testing checklist:
1. Login at `/admin`
2. Explore dashboard, manage users, and create follow-ups

Documentation
-------------

Relevant docs (if present in `docs/`):
- docs/user-guide.md
- docs/admin-manual.md
- docs/api-docs.md
- docs/schema.md

Contributing
------------

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/YourFeature`
3. Commit and push changes
4. Open a pull request

License
-------

This project is released under the MIT License. See the `LICENSE` file for details.

Maintainer
----------

Gautam Rana (@beingPro007)

Acknowledgments
---------------

Thanks to Ayurvedic practitioners, the open source community, React, and Supabase.

----

Made with care for better health and wellness.