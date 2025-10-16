# VideoForgeAI - Deployment Guide

This guide will help you deploy VideoForgeAI to production.

## Prerequisites

Before deploying, ensure you have:
- Node.js 20+ installed
- PostgreSQL database (or NeonDB account)
- Domain name (optional but recommended)
- SSL certificate (Let's Encrypt recommended)

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database
DATABASE_URL=postgresql://user:password@host:port/database

# Session
SESSION_SECRET=your-secure-random-string-here

# Replit Auth (if using Replit)
REPL_ID=your-repl-id
REPL_SLUG=your-repl-slug

# AI Service API Keys (add when implementing real AI integration)
KLING_API_KEY=your-kling-api-key
SORA_API_KEY=your-sora-api-key
VEO_API_KEY=your-veo-api-key

# Server Configuration
NODE_ENV=production
PORT=5000

# Frontend URL (for CORS)
FRONTEND_URL=https://yourdomain.com
```

## Database Setup

### 1. Apply Database Schema

```bash
# Install dependencies
npm install

# Push schema to database
npm run db:push
```

### 2. Database Migration for New Features

If upgrading from an older version, apply this migration:

```sql
-- Add favorites support
ALTER TABLE videos ADD COLUMN IF NOT EXISTS is_favorite VARCHAR(5) DEFAULT 'false';
```

## Build Process

### 1. Install Dependencies

```bash
npm install
```

### 2. Build Application

```bash
npm run build
```

This will:
- Build the React frontend with Vite
- Bundle the Express backend with esbuild
- Output to `dist/` directory

### 3. Verify Build

```bash
# Check build output
ls -la dist/

# You should see:
# - index.js (backend bundle)
# - client/ (frontend static files)
```

## Deployment Options

### Option 1: Traditional VPS (DigitalOcean, Linode, AWS EC2)

#### 1. Server Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install PM2 (process manager)
sudo npm install -g pm2
```

#### 2. Deploy Application

```bash
# Clone repository
git clone <your-repo-url>
cd VideoForgeAI

# Install dependencies
npm install

# Build application
npm run build

# Start with PM2
pm2 start dist/index.js --name videoforgeai

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup
```

#### 3. Nginx Configuration

Create `/etc/nginx/sites-available/videoforgeai`:

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Proxy to Node.js
    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Client max body size for video uploads
    client_max_body_size 50M;
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/videoforgeai /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### 4. SSL Certificate (Let's Encrypt)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Auto-renewal is set up automatically
```

### Option 2: Vercel (Frontend + Serverless Functions)

#### 1. Install Vercel CLI

```bash
npm install -g vercel
```

#### 2. Create vercel.json

```json
{
  "version": 2,
  "builds": [
    {
      "src": "client/**",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist/client"
      }
    },
    {
      "src": "server/index.ts",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/server/index.ts"
    },
    {
      "src": "/(.*)",
      "dest": "/client/$1"
    }
  ]
}
```

#### 3. Deploy

```bash
vercel --prod
```

### Option 3: Railway

#### 1. Create railway.json

```json
{
  "build": {
    "builder": "NIXPACKS"
  },
  "deploy": {
    "startCommand": "npm start",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

#### 2. Connect Repository

1. Go to [Railway.app](https://railway.app)
2. Create new project
3. Connect GitHub repository
4. Add environment variables
5. Deploy automatically

### Option 4: Heroku

#### 1. Create Procfile

```
web: npm start
```

#### 2. Deploy

```bash
# Login to Heroku
heroku login

# Create app
heroku create videoforgeai

# Add PostgreSQL
heroku addons:create heroku-postgresql:mini

# Set environment variables
heroku config:set SESSION_SECRET=your-secret

# Deploy
git push heroku main
```

### Option 5: Docker

#### 1. Create Dockerfile

```dockerfile
FROM node:20-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 5000

# Start application
CMD ["npm", "start"]
```

#### 2. Create docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - SESSION_SECRET=${SESSION_SECRET}
      - NODE_ENV=production
    restart: unless-stopped

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=videoforgeai
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

#### 3. Deploy

```bash
# Build and start
docker-compose up -d

# View logs
docker-compose logs -f
```

## Post-Deployment

### 1. Verify Deployment

Check these URLs:
- `https://yourdomain.com` - Landing page
- `https://yourdomain.com/about` - About page
- `https://yourdomain.com/pricing` - Pricing page
- `https://yourdomain.com/faq` - FAQ page
- `https://yourdomain.com/contact` - Contact page
- `https://yourdomain.com/terms` - Terms & Privacy
- `https://yourdomain.com/api/auth/user` - Should redirect to login

### 2. Test Core Features

- [ ] User registration and login
- [ ] Video generation (text-to-video)
- [ ] Video generation (image-to-video)
- [ ] Video gallery display
- [ ] Search functionality
- [ ] Filter by model
- [ ] Favorite videos
- [ ] Share videos
- [ ] Download videos
- [ ] Delete videos
- [ ] Settings page
- [ ] Contact form submission

### 3. Monitor Application

```bash
# Using PM2
pm2 monit

# View logs
pm2 logs videoforgeai

# Check status
pm2 status
```

### 4. Set Up Monitoring

Recommended tools:
- **Uptime Monitoring**: UptimeRobot, Pingdom
- **Error Tracking**: Sentry
- **Performance**: New Relic, DataDog
- **Analytics**: Google Analytics, Plausible

### 5. Backups

Set up automated database backups:

```bash
# Daily backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
pg_dump $DATABASE_URL > backup_$DATE.sql
# Upload to S3 or backup service
```

Add to crontab:
```bash
0 2 * * * /path/to/backup-script.sh
```

## Scaling

### Horizontal Scaling

For high traffic, consider:

1. **Load Balancing**
   - Use Nginx or HAProxy
   - Distribute traffic across multiple app instances

2. **Database Scaling**
   - Read replicas for read-heavy operations
   - Connection pooling (PgBouncer)

3. **Caching**
   - Redis for session storage
   - CDN for static assets (Cloudflare, AWS CloudFront)

4. **Background Jobs**
   - Use Bull Queue for video processing
   - Separate worker processes

### Vertical Scaling

- Increase server resources (CPU, RAM)
- Optimize database queries
- Enable gzip compression
- Minify assets

## Troubleshooting

### Common Issues

#### 1. Database Connection Errors
```bash
# Check DATABASE_URL format
echo $DATABASE_URL

# Test connection
psql $DATABASE_URL
```

#### 2. Build Failures
```bash
# Clear node_modules and rebuild
rm -rf node_modules
npm install
npm run build
```

#### 3. Port Already in Use
```bash
# Find process using port 5000
lsof -i :5000

# Kill process
kill -9 <PID>
```

#### 4. Session Issues
```bash
# Verify SESSION_SECRET is set
echo $SESSION_SECRET

# Check session table exists
psql $DATABASE_URL -c "\dt sessions"
```

## Security Checklist

- [ ] HTTPS enabled with valid SSL certificate
- [ ] Environment variables secured (not in code)
- [ ] Database credentials rotated regularly
- [ ] Firewall configured (only ports 80, 443, 22 open)
- [ ] Regular security updates applied
- [ ] Rate limiting implemented
- [ ] CORS configured properly
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (using Drizzle ORM)
- [ ] XSS protection headers set

## Maintenance

### Regular Tasks

**Daily**
- Monitor error logs
- Check application uptime
- Review performance metrics

**Weekly**
- Database backup verification
- Security updates
- Performance optimization

**Monthly**
- Dependency updates
- Security audit
- User feedback review
- Cost optimization

## Support

For deployment issues:
- Check logs: `pm2 logs videoforgeai`
- Review documentation: [README.md](README.md)
- Contact: support@videoforgeai.com

---

**Last Updated**: 2025-10-16
