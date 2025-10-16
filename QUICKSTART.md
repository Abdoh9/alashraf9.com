# VideoForgeAI - Quick Start Guide

Get up and running with VideoForgeAI in 5 minutes!

## Prerequisites

Make sure you have:
- **Node.js 20+** installed ([Download](https://nodejs.org/))
- **PostgreSQL** or a **NeonDB** account ([NeonDB Free Tier](https://neon.tech/))

## Step 1: Install Node.js (if needed)

### Windows
1. Download from [nodejs.org](https://nodejs.org/)
2. Run installer
3. Verify: `node --version` should show v20 or higher

### macOS
```bash
# Using Homebrew
brew install node@20
```

### Linux
```bash
# Using NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Step 2: Clone & Setup

```bash
# Navigate to project directory
cd C:\Users\Abdo\Desktop\VideoForgeAI

# Install dependencies
npm install

# This will install all required packages (~2-3 minutes)
```

## Step 3: Database Setup

### Option A: Using NeonDB (Recommended - Free & Easy)

1. Go to [neon.tech](https://neon.tech/) and sign up
2. Create a new project
3. Copy the connection string (looks like: `postgresql://user:pass@host/db`)

### Option B: Local PostgreSQL

```bash
# Install PostgreSQL
# Windows: Download from postgresql.org
# macOS: brew install postgresql
# Linux: sudo apt install postgresql

# Create database
createdb videoforgeai
```

## Step 4: Environment Variables

Create a `.env` file in the project root:

```env
# Database Connection
DATABASE_URL=postgresql://user:password@host:port/database

# Session Secret (generate a random string)
SESSION_SECRET=your-super-secret-random-string-here-change-this

# Server Configuration
NODE_ENV=development
PORT=5000
```

**Generate a secure SESSION_SECRET:**
```bash
# On Linux/macOS
openssl rand -base64 32

# On Windows PowerShell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

## Step 5: Initialize Database

```bash
# Push schema to database
npm run db:push

# You should see: "✓ Schema pushed successfully"
```

## Step 6: Run the Application

```bash
# Start development server
npm run dev

# You should see:
# ✓ Vite server started
# ✓ Express server running on http://localhost:5000
```

## Step 7: Open in Browser

Navigate to: **http://localhost:5000**

You should see the VideoForgeAI landing page! 🎉

## Step 8: Test the Application

### 1. Sign In
- Click "Sign In" button
- Create an account (uses Replit Auth by default)

### 2. Generate a Video
- You'll be redirected to the Dashboard
- Choose "Text to Video" or "Image to Video"
- Select an AI model (KLING, SORA, or VEO)
- Enter a prompt (e.g., "A serene sunset over the ocean")
- Click "Generate Video"

### 3. Explore Features
- ✅ View your video gallery
- ✅ Search videos
- ✅ Filter by model
- ✅ Add to favorites
- ✅ Share videos
- ✅ Download videos
- ✅ Visit Settings page

### 4. Try New Pages
- Visit `/about` - About page
- Visit `/pricing` - Pricing information
- Visit `/faq` - Frequently asked questions
- Visit `/contact` - Contact form
- Visit `/terms` - Terms & Privacy
- Visit `/settings` - User settings

## Common Issues & Solutions

### Issue: `npm` not found
**Solution:** Install Node.js (see Step 1)

### Issue: Database connection failed
**Solution:** 
1. Check DATABASE_URL format: `postgresql://user:pass@host:port/database`
2. Verify database is running
3. Test connection: `psql $DATABASE_URL`

### Issue: Port 5000 already in use
**Solution:**
```bash
# Change port in .env
PORT=3000

# Or kill the process using port 5000
# Windows:
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# macOS/Linux:
lsof -ti:5000 | xargs kill -9
```

### Issue: Module not found errors
**Solution:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: TypeScript errors
**Solution:**
```bash
# Check TypeScript
npm run check

# Fix imports and types
```

## Development Tips

### Hot Reload
The dev server has hot reload enabled:
- Frontend changes: Auto-refresh browser
- Backend changes: Server restarts automatically

### Database Changes
After modifying `shared/schema.ts`:
```bash
npm run db:push
```

### View Logs
```bash
# Backend logs appear in terminal
# Frontend logs in browser console (F12)
```

### Reset Database
```bash
# Drop all tables and recreate
npm run db:push -- --force
```

## Project Structure Quick Reference

```
VideoForgeAI/
├── client/              # Frontend React app
│   ├── src/
│   │   ├── pages/      # All pages (landing, dashboard, about, etc.)
│   │   ├── components/ # Reusable components
│   │   └── hooks/      # Custom React hooks
│   └── index.html
├── server/             # Backend Express server
│   ├── index.ts        # Server entry point
│   ├── routes.ts       # API routes
│   └── db.ts           # Database connection
├── shared/             # Shared types
│   └── schema.ts       # Database schema
├── .env                # Environment variables
└── package.json        # Dependencies
```

## Next Steps

### 1. Customize
- Update branding in `client/src/components/navigation.tsx`
- Modify colors in `tailwind.config.ts`
- Add your logo

### 2. Configure AI Services
When ready to integrate real AI:
- Get API keys for KLING, SORA, VEO
- Update `server/ai-service.ts`
- Add keys to `.env`

### 3. Deploy
See [DEPLOYMENT.md](DEPLOYMENT.md) for deployment instructions

### 4. Add Content
- Write blog posts
- Add example videos
- Create tutorials

## Useful Commands

```bash
# Development
npm run dev          # Start dev server
npm run check        # Type checking
npm run build        # Build for production
npm start           # Run production build

# Database
npm run db:push      # Push schema changes
npm run db:studio    # Open database GUI (if using Drizzle Studio)

# Maintenance
npm install          # Install dependencies
npm update          # Update dependencies
npm audit fix       # Fix security vulnerabilities
```

## Getting Help

### Documentation
- **Full Documentation**: [README.md](README.md)
- **Deployment Guide**: [DEPLOYMENT.md](DEPLOYMENT.md)
- **Changelog**: [CHANGELOG.md](CHANGELOG.md)
- **Summary**: [plans/.../SUMMARY.md](plans/2025-10-16_12-00-00_complete-website/SUMMARY.md)

### Support
- **FAQ Page**: http://localhost:5000/faq
- **Contact Form**: http://localhost:5000/contact
- **Email**: support@videoforgeai.com

### Community
- GitHub Issues
- Discord (if available)
- Twitter (if available)

## Troubleshooting Checklist

Before asking for help, verify:
- [ ] Node.js version is 20 or higher (`node --version`)
- [ ] All dependencies installed (`npm install`)
- [ ] `.env` file exists with correct values
- [ ] Database is running and accessible
- [ ] Port 5000 is available
- [ ] No console errors in browser (F12)
- [ ] Terminal shows no errors

## Success! 🎉

If you can see the landing page and create videos, you're all set!

Enjoy building with VideoForgeAI!

---

**Need Help?** Check [README.md](README.md) or contact support@videoforgeai.com

**Last Updated**: 2025-10-16
