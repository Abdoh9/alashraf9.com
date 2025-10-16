# VideoForgeAI - AI Video Generation Platform

Create stunning AI-powered videos from text and images using cutting-edge models: KLING, SORA, and VEO.

## 🚀 Features

- **Text-to-Video**: Generate videos from text descriptions
- **Image-to-Video**: Animate your images with AI
- **Multiple AI Models**: Choose from KLING 2.5 TURBO, SORA 2, and VEO 3
- **Unlimited Generations**: Create as many videos as you want, completely free
- **HD Quality**: Professional-grade video output
- **No Watermarks**: Clean, professional results

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v20 or higher)
- npm or yarn
- PostgreSQL database (or NeonDB)

## 🛠️ Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd VideoForgeAI
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env` file in the root directory with:
```env
DATABASE_URL=your_database_url
SESSION_SECRET=your_session_secret
# Add other required environment variables
```

4. Initialize the database:
```bash
npm run db:push
```

## 🚀 Running the Application

### Development Mode
```bash
npm run dev
```
The application will be available at `http://localhost:5000`

### Production Mode
```bash
npm run build
npm start
```

## 📁 Project Structure

```
VideoForgeAI/
├── client/               # Frontend React application
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page components
│   │   │   ├── landing.tsx
│   │   │   ├── dashboard.tsx
│   │   │   ├── about.tsx
│   │   │   ├── pricing.tsx
│   │   │   ├── faq.tsx
│   │   │   ├── contact.tsx
│   │   │   └── terms.tsx
│   │   ├── hooks/       # Custom React hooks
│   │   └── lib/         # Utility functions
│   └── index.html
├── server/              # Backend Express server
│   ├── index.ts
│   ├── routes.ts
│   ├── ai-service.ts    # AI model integration
│   ├── db.ts            # Database connection
│   └── storage.ts       # Data storage layer
├── shared/              # Shared types and schemas
└── design_guidelines.md # UI/UX design principles
```

## 🎨 Design System

The project follows a comprehensive design system outlined in `design_guidelines.md`:
- Dark mode primary theme
- Clean, minimal interfaces
- Apple-inspired aesthetics
- Consistent spacing and typography
- Model-specific accent colors (KLING: Cyan, SORA: Pink, VEO: Green)

## 📖 Pages

### Public Pages
- **Landing** (`/`): Homepage with features and CTA
- **About** (`/about`): Mission, vision, and platform information
- **Pricing** (`/pricing`): Pricing details (currently free)
- **FAQ** (`/faq`): Frequently asked questions
- **Contact** (`/contact`): Contact form and support information
- **Terms** (`/terms`): Terms of Service and Privacy Policy

### Authenticated Pages
- **Dashboard** (`/`): Video generation interface and gallery

## 🔒 Authentication

The application uses Replit Auth for authentication. Users need to sign in to:
- Generate videos
- Access their video library
- Manage their account

## 🤖 AI Models

### KLING 2.5 TURBO
- Ultra-fast generation
- Exceptional quality
- Best for rapid prototyping

### SORA 2
- Photorealistic output
- Advanced scene understanding
- Physics simulation

### VEO 3
- Creative and artistic styles
- Unique visual aesthetics
- Google's latest model

## 📝 API Endpoints

### Authentication
- `GET /api/auth/user` - Get current user
- `GET /api/login` - Initiate login
- `GET /api/logout` - Logout user

### Videos
- `POST /api/videos/generate` - Generate a new video
- `GET /api/videos` - Get user's videos
- `GET /api/videos/:id` - Get specific video
- `DELETE /api/videos/:id` - Delete video

## 🛡️ Security

- All API endpoints require authentication
- Input validation using Zod schemas
- CORS protection
- Session-based authentication
- Secure cookie handling

## 📦 Technologies

### Frontend
- React 18
- TypeScript
- Tailwind CSS
- Wouter (routing)
- TanStack Query
- shadcn/ui components
- Framer Motion

### Backend
- Express.js
- TypeScript
- Drizzle ORM
- PostgreSQL/NeonDB
- Passport.js
- Multer (file uploads)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## 📄 License

MIT License - see LICENSE file for details

## 📧 Support

For support, email support@videoforgeai.com or visit our [Contact page](/contact).

## 🔗 Links

- [Website](https://videoforgeai.com)
- [Documentation](#)
- [API Reference](#)
- [Changelog](#)

---

Made with ❤️ by the VideoForgeAI team
