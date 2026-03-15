# 🚀 Quick Start Guide - Kavitaayeein Poetry Platform

## ✅ Current Status
- **Code**: Restored and working
- **Server**: Running on port 3000
- **Database**: Initialized with demo data
- **Git**: Repository set up with commits

---

## 🌐 Access the Application

### Public URL (Active Now)
**https://3000-i50h0iu6uof9fu9t33zaw-5c13a017.sandbox.novita.ai**

### Local URL
**http://localhost:3000**

---

## 🎯 Quick Commands

### Server Management
```bash
# Check server status
pm2 list

# View logs
pm2 logs poetry-platform --nostream

# Restart server
pm2 restart poetry-platform

# Stop server
pm2 stop poetry-platform

# Start server (if stopped)
cd /home/user/webapp && pm2 start ecosystem.config.cjs
```

### Development
```bash
# Navigate to project
cd /home/user/webapp

# Install dependencies (if needed)
npm install

# Build project
npm run build

# Reset database
npm run db:reset

# Check git status
git status

# View commits
git log --oneline
```

### API Testing
```bash
# Get all poems
curl http://localhost:3000/api/poems | jq '.'

# Get single poem
curl http://localhost:3000/api/poems/1 | jq '.'

# Get user poems
curl http://localhost:3000/api/poems/user/2 | jq '.'
```

---

## 📊 Demo Users (Seeded)

### Admin Account
- **Email**: admin@poetry.com
- **Password**: admin123
- **Role**: Admin

### Test Poets
1. **Marathi Poet**
   - Email: marathi@poetry.com
   - Password: marathi123
   
2. **Hindi Poet**
   - Email: hindi@poetry.com
   - Password: hindi123
   
3. **English Poet**
   - Email: english@poetry.com
   - Password: english123

---

## 🔗 API Endpoints

### Public Endpoints (No Auth)
- `GET /api/poems` - List all poems
- `GET /api/poems/:id` - Get single poem
- `GET /api/poems/user/:userId` - Get user's poems
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login

### Protected Endpoints (Auth Required)
- `POST /api/poems` - Create poem
- `PUT /api/poems/:id` - Update poem
- `DELETE /api/poems/:id` - Delete poem
- `POST /api/poems/:id/like` - Like/unlike poem
- `POST /api/poems/:id/rate` - Rate poem
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/profile` - Update profile
- `POST /api/reports` - Report content

### Admin Endpoints (Admin Only)
- `GET /api/admin/stats` - Platform statistics
- `GET /api/admin/users` - List all users
- `PUT /api/admin/users/:id` - Update user
- `DELETE /api/admin/users/:id` - Delete user
- `GET /api/reports` - View all reports

---

## 🎨 Features Overview

### Multilingual Support
- **English** - Full UI and content
- **Hindi (हिंदी)** - UI translations + content
- **Marathi (मराठी)** - UI translations + content

### User Features
- Browse poetry feed
- Search poems by language
- Like and rate poems
- Create account and login
- Post your own poetry
- Edit/delete your poems
- View your profile

### Admin Features
- User management
- Content moderation
- View platform statistics
- Handle reports
- Feature poets

---

## 📝 Sample API Requests

### Register User
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newpoet",
    "email": "newpoet@example.com",
    "password": "password123",
    "display_name": "New Poet",
    "bio": "A new voice in poetry"
  }'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@poetry.com",
    "password": "admin123"
  }'
```

### Create Poem (with auth token)
```bash
curl -X POST http://localhost:3000/api/poems \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "My New Poem",
    "content": "Roses are red...",
    "language": "en"
  }'
```

---

## 🔍 Project Files

### Important Files
- `README.md` - Project documentation
- `RESTORATION_COMPLETE.md` - Restoration summary
- `src/index.tsx` - Main application
- `src/routes/` - API route handlers
- `migrations/` - Database migrations
- `seed.sql` - Demo data
- `wrangler.jsonc` - Cloudflare config
- `ecosystem.config.cjs` - PM2 config

### Build Output
- `dist/_worker.js` - Compiled application
- `.wrangler/` - Local D1 database

---

## 🚀 Next Steps

### Testing Phase
1. ✅ Browse the website
2. ✅ Test user registration
3. ✅ Try creating a poem
4. ✅ Test likes and ratings
5. ✅ Verify admin features

### Development Phase
1. ⏳ Add PWA support
2. ⏳ Improve UI/UX design
3. ⏳ Add search functionality
4. ⏳ Implement comments
5. ⏳ Add social sharing

### Production Phase
1. ⏳ Deploy to Cloudflare Pages
2. ⏳ Set up custom domain
3. ⏳ Configure production database
4. ⏳ Add monitoring
5. ⏳ Launch to users

---

## 💡 Tips

### Development Tips
- Use `pm2 logs` to debug issues
- Database is in `.wrangler/state/v3/d1`
- Use `npm run db:reset` to start fresh
- All static files go in `public/static/`

### Deployment Tips
- Always test build before deploy
- Apply migrations before deploying
- Set environment variables in Cloudflare
- Use production database for live site

### Git Tips
- Commit frequently
- Use descriptive commit messages
- Check `git status` regularly
- Keep README updated

---

## 📞 Need Help?

### Documentation
- See `README.md` for full details
- Check `RESTORATION_COMPLETE.md` for restoration info
- Review API endpoints in source code

### Support
- **Email**: vaibhavseluk@gmail.com
- **Repository**: https://github.com/vaibhavseluk/kavitaayeein

---

**Status**: ✅ Everything is working and ready to use!

**Last Updated**: March 15, 2026
