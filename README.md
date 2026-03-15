# Kavitaayeein - Poetry Platform PWA

> Multilingual poetry platform for poets to share creative works in English, Hindi, and Marathi

## 🌐 Project Overview
**Repository**: kavitaayeein
**Restored Commit**: f6cd71f - Complete poetry platform with multilingual support, authentication, and admin features
**Status**: ✅ Code restored successfully

## 📊 Currently Completed Features

### ✅ Core Poetry Platform Features
1. **Multilingual Support** - English, Hindi, Marathi poetry
2. **User Authentication** - Login, signup, JWT-based auth
3. **Poem Management** - Create, read, update, delete poems
4. **User Profiles** - Profile management and user information
5. **Admin Dashboard** - Administrative controls and user management
6. **Reports System** - Content moderation and reporting
7. **Social Features** - Like, rate, and engage with poems

### ✅ Backend API Routes

**Authentication (`/api/auth/*`)**
- POST /api/auth/register - User registration
- POST /api/auth/login - User login
- GET /api/auth/me - Get current user info (protected)
- PUT /api/auth/profile - Update user profile (protected)

**Poems (`/api/poems/*`)**
- GET /api/poems - List all poems
- GET /api/poems/:id - Get specific poem
- POST /api/poems - Create new poem (protected)
- PUT /api/poems/:id - Update poem (protected)
- DELETE /api/poems/:id - Delete poem (protected)
- GET /api/poems/user/:userId - Get user's poems
- POST /api/poems/:id/like - Like/unlike poem (protected)
- POST /api/poems/:id/rate - Rate poem (protected)

**Admin (`/api/admin/*`)**
- GET /api/admin/stats - Platform statistics (admin only)
- GET /api/admin/users - List all users (admin only)
- PUT /api/admin/users/:id - Update user (admin only)
- DELETE /api/admin/users/:id - Delete user (admin only)

**Reports (`/api/reports/*`)**
- POST /api/reports - Submit content report (protected)
- GET /api/reports - List all reports (admin only)

### ✅ Database Schema
- **users** - User accounts with authentication
- **poems** - Poetry content with multilingual support
- **likes** - Poem likes tracking
- **ratings** - Poem ratings system
- **reports** - Content moderation reports

### ✅ Technology Stack
- **Backend**: Hono framework on Cloudflare Workers
- **Database**: Cloudflare D1 (SQLite)
- **Frontend**: Vanilla JavaScript with CDN libraries
- **Styling**: Tailwind CSS
- **Authentication**: JWT tokens

## 🚀 Development Setup

### Prerequisites
- Node.js 18+
- npm
- Cloudflare account (for deployment)

### Installation
```bash
# Navigate to project directory
cd /home/user/webapp

# Install dependencies
npm install

# Setup local database
npm run db:migrate:local
npm run db:seed

# Build the project
npm run build

# Start development server
npm run clean-port
pm2 start ecosystem.config.cjs

# Test the application
curl http://localhost:3000
```

### Available Scripts
```bash
npm run dev              # Vite dev server
npm run dev:sandbox      # Wrangler dev server with D1 database
npm run build            # Build for production
npm run preview          # Preview production build
npm run deploy           # Deploy to Cloudflare Pages
npm run deploy:prod      # Deploy to production
npm run db:migrate:local # Apply database migrations locally
npm run db:migrate:prod  # Apply database migrations to production
npm run db:seed          # Seed database with demo data
npm run db:reset         # Reset database completely
npm run clean-port       # Kill process on port 3000
npm run test             # Test the application
```

## 📁 Project Structure
```
webapp/
├── src/
│   ├── index.tsx          # Main application entry
│   ├── lib/
│   │   ├── auth.ts        # Authentication utilities
│   │   ├── i18n.ts        # Internationalization
│   │   └── types.ts       # TypeScript types
│   └── routes/
│       ├── auth.ts        # Authentication routes
│       ├── poems.ts       # Poem CRUD routes
│       ├── admin.ts       # Admin routes
│       └── reports.ts     # Report routes
├── migrations/
│   └── 0001_initial_schema.sql  # Database schema
├── public/
│   └── static/            # Static assets
├── seed.sql               # Database seed data
├── wrangler.jsonc         # Cloudflare configuration
├── vite.config.ts         # Vite configuration
├── ecosystem.config.cjs   # PM2 configuration
└── package.json           # Dependencies and scripts
```

## 🔧 Database Setup

### Local Development
```bash
# Apply migrations
npm run db:migrate:local

# Seed with demo data
npm run db:seed

# Reset database (clean slate)
npm run db:reset
```

### Production Deployment
```bash
# Apply migrations to production
npm run db:migrate:prod
```

## 🌐 Deployment to Cloudflare Pages

### Prerequisites
1. Set up Cloudflare API key using `setup_cloudflare_api_key` tool
2. Create D1 database: `npx wrangler d1 create webapp-production`
3. Update `wrangler.jsonc` with the database ID

### Deploy
```bash
# Build and deploy
npm run build
npm run deploy:prod

# Set environment variables
npx wrangler pages secret put JWT_SECRET --project-name webapp
npx wrangler pages secret put ADMIN_EMAIL --project-name webapp
```

## 🎯 Features to Implement

### High Priority
- [ ] PWA support (service worker, manifest, offline mode)
- [ ] Standard PWA pages (About, Services, Contact, FAQ)
- [ ] Search and filter functionality
- [ ] User feed and discovery
- [ ] Comments on poems

### Medium Priority
- [ ] Email notifications
- [ ] Social sharing
- [ ] Poetry collections/anthologies
- [ ] Following/followers system

### Low Priority
- [ ] Advanced analytics
- [ ] AI-powered poem suggestions
- [ ] Monetization features
- [ ] Mobile app version

## 📝 Recommended Next Steps

1. **Test the restored code**
   - Build and run locally
   - Test all API endpoints
   - Verify database functionality

2. **Add PWA features**
   - Service worker for offline support
   - Web app manifest
   - Install prompts

3. **Enhance UI/UX**
   - Improve frontend design
   - Add responsive layouts
   - Create intuitive user flows

4. **Deploy to production**
   - Set up Cloudflare Pages
   - Configure custom domain
   - Set up SSL certificates

## 🔒 Security Notes
- JWT tokens for authentication
- Password hashing for security
- Protected API routes
- Input validation
- CORS configuration

## 📞 Contact & Support
**Admin Email**: vaibhavseluk@gmail.com
**Repository**: https://github.com/vaibhavseluk/kavitaayeein

## 📄 License
[Specify your license]

---

**Last Updated**: March 15, 2026
**Version**: 1.0 (Restored from working commit)
**Status**: ✅ Code restored and ready for development

**Restored Commit Details**:
- Commit ID: f6cd71f59ded24151a9a25c2272ba78471ed9312
- Author: GenSpark Developer
- Date: Sat Jan 10 13:06:42 2026
- Message: Complete poetry platform with multilingual support, authentication, and admin features

**Next Actions**: Build, test, and deploy! 🚀
