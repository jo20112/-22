# Admin Leaderboard System

## Overview
This is an Arabic-language admin leaderboard and competition tracking system built with React, Express, TypeScript, and Supabase. The application tracks administrator performance through points, attendance, delays, absences, and rewards.

**Current State**: Successfully imported and running in Replit environment. The application displays a functional leaderboard interface with sample data.

## Recent Changes (October 1, 2025)
- ✅ Imported project from GitHub
- ✅ Installed Node.js 20 and all dependencies
- ✅ Configured Vite for Replit environment (port 5000, 0.0.0.0 host)
- ✅ Set up development workflow
- ✅ Created .gitignore for Node.js/TypeScript project
- ✅ Verified application runs successfully with placeholder data

## Project Architecture

### Tech Stack
- **Frontend**: React 18, TypeScript, Vite, TailwindCSS, Radix UI components
- **Backend**: Express.js, Node.js
- **Database**: PostgreSQL via Supabase (using Drizzle ORM)
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage (for avatar images)

### Project Structure
```
AdminLeaderboard/
├── client/              # Frontend React application
│   └── src/
│       ├── components/  # UI components (dialogs, cards, tables, etc.)
│       ├── pages/       # Page components (Dashboard, Leaderboard, Login)
│       ├── lib/         # Utilities (Supabase client, React Query)
│       └── hooks/       # Custom React hooks
├── server/              # Express backend
│   ├── index.ts        # Main server entry point (port 5000)
│   ├── routes.ts       # API route handlers
│   ├── storage.ts      # Database storage interface
│   └── vite.ts         # Vite dev server configuration
├── shared/             # Shared TypeScript types and schemas
└── scripts/            # Setup scripts
```

### Port Configuration
- **Development**: Port 5000 (frontend and backend served together)
- **Host**: 0.0.0.0 (configured for Replit environment)
- The Express server serves both the API and the Vite dev server in development mode

## Required Secrets

### Currently Set
- ✅ `DATABASE_URL` - PostgreSQL connection string from Supabase

### Missing (Optional)
The following Supabase credentials are needed for full functionality (authentication and avatar uploads):
- ⚠️ `SUPABASE_URL` - Your Supabase project URL
- ⚠️ `SUPABASE_ANON_KEY` - Your Supabase anonymous/public key

**Note**: The app currently runs with placeholder data. To enable authentication and storage features:
1. Go to your [Supabase Dashboard](https://supabase.com/dashboard)
2. Copy your project URL and anon key
3. Add them to Replit Secrets
4. Run: `bash AdminLeaderboard/scripts/setup-env.sh` to configure the client environment

## How to Use

### For Visitors (Read-Only)
- Open the homepage to view the leaderboard
- See the podium with top 3 administrators
- View rewards and statistics
- No editing capabilities without authentication

### For Administrators (Full Access)
1. Click the "تسجيل الدخول" (Login) button
2. Enter admin credentials (requires Supabase Auth setup)
3. After login, you can:
   - Add new administrators
   - Upload avatars
   - Award/deduct points
   - Track attendance, delays, and absences
   - Record activities and generate reports

## Points System

### Attendance & Commitment
- ✅ Full attendance: +10 points
- ✅ On-time commitment: +5 points
- ⏱ Minor delay (<15 min): -2 points
- ⏱ Medium delay (15-60 min): -5 points
- ⏱ Major delay (>1 hour): -10 points
- ❌ Absence: -15 points

### Activities
- 💬 Engagement and interaction: +5 points
- 📑 Report submission: +10 points
- 📢 Promotion: +15 points
- 📅 Meeting attendance: +10 points

### Rewards (Every 10 Days)
- 🥇 First place: 30,000 points + VIP 4 for 5 days
- 🥈 Second place: 20,000 points
- 🥉 Third place: 15,000 points

⚠️ **Note**: Winners cannot compete again for 20 days

## Development

### Running the App
The application is already configured to run automatically. The workflow starts the dev server on port 5000.

### Database Setup
The `supabase_setup.sql` file contains the complete database schema including:
- `admins` table - Administrator data
- `admin_actions` table - Action logs
- `rewards` table - Reward history
- Row Level Security (RLS) policies
- Storage bucket for avatars

To set up the database:
1. Open your Supabase SQL Editor
2. Run the contents of `AdminLeaderboard/supabase_setup.sql`

## Features
- 📊 Real-time leaderboard with rankings
- 🏆 Podium display for top 3 performers
- 📈 Statistics dashboard
- 🖼️ Avatar image uploads
- 🌙 Dark mode support
- 🇸🇦 Full Arabic RTL interface
- 📱 Responsive design for all devices
- 🔒 Row-level security with Supabase

## User Preferences
- None specified yet

## Troubleshooting

### "Supabase credentials not found"
This warning appears in the browser console because `SUPABASE_URL` and `SUPABASE_ANON_KEY` are not set. The app works with sample data, but to enable full functionality:
1. Add the secrets to Replit Secrets
2. Run the setup script: `bash AdminLeaderboard/scripts/setup-env.sh`
3. Restart the application

### Image Upload Errors
- Ensure the `supabase_setup.sql` script has been executed
- Verify the `avatars` storage bucket exists in Supabase
- Check that storage policies are enabled

### Cannot Login
- Ensure a user has been created in Supabase Authentication
- Verify email and password are correct
- Confirm `SUPABASE_ANON_KEY` is set correctly
