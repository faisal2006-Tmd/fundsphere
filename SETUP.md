# Quick Setup Guide

## 🚀 Getting Started

### 1. Database Setup

You have two options for the database:

#### Option A: Use PostgreSQL (Recommended)
1. Install PostgreSQL on your system
2. Create a database named `fundsphere`
3. Update `.env.local` with your PostgreSQL connection string:
   ```
   DATABASE_URL="postgresql://username:password@localhost:5432/fundsphere"
   ```

#### Option B: Use SQLite (Quick Start)
1. Change the database provider in `prisma/schema.prisma`:
   ```prisma
   datasource db {
     provider = "sqlite"
     url      = "file:./dev.db"
   }
   ```
2. Remove all `String[]` arrays and enums from the schema (SQLite limitations)

### 2. Environment Variables

Update `.env.local` with your configuration:

```env
# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/fundsphere"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"

# Google OAuth (optional)
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

### 3. Generate Prisma Client

```bash
npx prisma generate
```

### 4. Create Database Tables

```bash
npx prisma db push
```

### 5. Start Development Server

```bash
npm run dev
```

## 🎯 What's Working

✅ **Landing Page** - Beautiful homepage with features and testimonials
✅ **Authentication** - Sign up, sign in with email/password and Google
✅ **Role-based Dashboards** - Different views for startups, investors, mentors
✅ **Profile Setup** - Multi-step startup profile creation
✅ **UI Components** - Modern, responsive design with Tailwind CSS
✅ **Database Schema** - Comprehensive data model with Prisma

## 🔧 Next Steps

1. Set up your database (PostgreSQL recommended)
2. Configure environment variables
3. Run the database migrations
4. Start the development server
5. Visit http://localhost:3000

## 🐛 Troubleshooting

### Database Connection Issues
- Make sure PostgreSQL is running
- Check your connection string in `.env.local`
- Ensure the database exists

### Prisma Issues
- Run `npx prisma generate` after schema changes
- Use `npx prisma db push` for development
- Check the Prisma documentation for production migrations

### Authentication Issues
- Make sure `NEXTAUTH_SECRET` is set
- Check your Google OAuth credentials if using Google sign-in

## 📱 Features Ready to Use

- **Homepage**: Marketing page with features and testimonials
- **Authentication**: Complete sign up/sign in flow
- **Dashboard**: Role-specific dashboards with metrics
- **Profile Setup**: Startup profile creation wizard
- **Responsive Design**: Works on all devices

The platform is ready for development and testing!

