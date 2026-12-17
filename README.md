# Silius Community Platform

> **v1.0.0 — Community Edition**  
> Live Demo: [silius-v1.vercel.app](https://silius-v1.vercel.app/#/)

Silius is a mobile-first social community platform built to connect young adults (18–30) around real-world events ("vibes"), friend networks, and live QR check-ins. From quiet coffee meetups to beach sessions and club nights, users can create, discover, and join local gatherings without algorithmic feeds getting in the way.

## Core Features

### Authentication & Privacy
- Email/password registration and login via Supabase Auth
- One-click Google OAuth 2.0 sign-in
- Mandatory KVKK consent flow (Turkish data privacy compliance)
- Session-storage authentication (expires when the browser closes)
- Hidden admin portal entry (triple-click the brand logo)

### Vibe (Event) System
- 8 event categories: `Club`, `Rave`, `Beach`, `House`, `Street`, `Pub`, `Coffee`, `Other`
- Event creation with title, description, map location picker, date, cover image, and category
- Daily rate limit of 3 created events per user
- Multi-photo event gallery uploads
- Live attendee count, real-time check-in counter, and nested event comments/replies

### QR Check-In & Vibe Score
- Unique QR code generated for every event (`react-qr-code`)
- In-browser camera QR scanning (`html5-qrcode`) for instant check-ins
- Community reputation score calculated from participation:

```text
Vibe Score = (Events Created * 10) + (Events Attended * 5) + (Time Spent / 50)
```

### Social Graph & Admin CMS
- One-way follow/friend system, user discovery, and profile pages
- Admin dashboard for user roles, user/IP banning, and event moderation
- Built-in dynamic CMS supporting 20+ modular block types (`text`, `heading`, `image`, `button`, `spacer`, `card`, `hero`, `grid`, `video`, `divider`, `accordion`, `tabs`, `gallery`, `testimonial`, `pricing`, `feature`, `cta`, `social`, `html`, `embed`)

## Tech Stack

| Layer | Technology | Version |
| :--- | :--- | :--- |
| Frontend | React + TypeScript | 19.2.3 / 5.8.2 |
| Build Tool | Vite | 6.2.0 |
| Styling | Tailwind CSS | 4.1.18 |
| Routing | React Router DOM | 7.11.0 |
| Backend & Database | Supabase (PostgreSQL + Auth) | 2.39.0 |
| QR Generation & Scanning | `react-qr-code` + `html5-qrcode` | 2.0.18 / 2.3.8 |
| Icons & Notifications | `lucide-react` + `react-hot-toast` | 0.562.0 / 2.6.0 |
| Production Serving | Docker + Nginx | Node 20 / Nginx 1.27 |

## Project Structure

```text
silius_v1/
├── App.tsx                     # Root router and layout shell
├── index.tsx                   # Entry point & OAuth callback handler
├── database.ts / db.ts         # Supabase data access layer
├── types.ts                    # Shared TypeScript interfaces
├── components/                 # Navbar, BanScreen, LocationPicker, MapDisplay, VideoBackground
├── context/                    # AuthContext, ThemeContext
├── data/venues.ts              # Static venue directory data
├── lib/                        # Supabase client, Google Places & profile helpers
├── pages/                      # Landing, Auth, Home, EventDetail, Profile, Friends, MyQR, CheckInPage, CMSPageView, Admin
│   └── admin/                  # AdminUsers, AdminVibes, AdminPages, AdminBans, AdminGallery, PageEditor
├── complete-database-setup.sql # Base PostgreSQL schema
├── migration-*.sql             # Incremental database migrations
├── Dockerfile                  # Multi-stage Node -> Nginx build
├── docker-compose.yml          # Container orchestration (port 3000 -> 80)
└── nginx.conf                  # SPA routing configuration
```

## Database Tables

| Table | Purpose |
| :--- | :--- |
| `users` | User profiles, roles, vibe score, and KVKK consent |
| `events` | Events ("vibes"), categories, coordinates, and QR tokens |
| `event_participants` | RSVPs and QR check-in records |
| `event_gallery` | Uploaded event gallery media |
| `comments` | Event comments and nested replies |
| `friends` | One-way friend relationships |
| `notifications` | User activity notifications |
| `banned_users` / `banned_ips` | Temporary and permanent moderation bans |
| `cms_pages` / `cms_modules` | Dynamic CMS pages and modular blocks |

## Local Setup

### Prerequisites
- Node.js 20+
- npm 10+
- A Supabase project

### 1. Clone and Install

```bash
git clone https://github.com/wvwt9I0J/silius_v1.git
cd silius_v1
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here

VITE_GOOGLE_MAPS_API_KEY=your-google-maps-api-key
VITE_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
VITE_GOOGLE_OAUTH_REDIRECT_TO=/
VITE_GOOGLE_OAUTH_CALLBACK_PATH=/auth/google/callback
```

### 3. Initialize Database

Run `complete-database-setup.sql` in your **Supabase SQL Editor**, followed by the incremental `migration-*.sql` files in order (such as `migration-profile-setup.sql`, `migration-add-gender.sql`, `migration-add-kvkk.sql`, `migration-add-location-coords.sql`, `migration-add-checkin.sql`, `migration-event-gallery.sql`, `migration-vibe-score.sql`, `migration-add-pub-category.sql`, `migration-add-coffee-category.sql`).

### 4. Run Locally

```bash
npm run dev       # Development server
npm run build     # Production bundle -> dist/
npm run preview   # Preview production build
```

## Docker Deployment

```bash
docker-compose up --build
```

The production Nginx container is served on `http://localhost:3000`.

## Cloudflare Pages Deployment

1. Connect this repository in **Cloudflare Dashboard -> Workers & Pages -> Create -> Pages**.
2. Set build command to `npm run build` and output directory to `dist`.
3. Add `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, and any Google API variables under **Environment Variables**.
4. Update your **Site URL** and **Redirect URLs** in **Supabase -> Authentication -> URL Configuration**.

## License

Released under the **Community Edition** terms.
