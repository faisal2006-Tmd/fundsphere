# Fundsphere - Startup-Investor Platform

A comprehensive platform connecting verified startups with investors and mentors through AI-powered matchmaking. Built with Next.js 14, TypeScript, Prisma, and Tailwind CSS.

## 🚀 Features

### For Startups
- **Profile Creation**: Detailed startup profiles with company information, funding goals, and milestones
- **AI Matchmaking**: Smart investor matching based on industry, stage, and preferences
- **Pitch Hub**: Upload pitch decks, videos, and presentations
- **Verification System**: Legal status verification and document upload
- **Analytics Dashboard**: Track profile views, investor interest, and funding progress
- **Secure Transactions**: Built-in escrow and secure funding transfers

### For Investors
- **Startup Discovery**: Browse verified startups with detailed profiles and financials
- **Smart Recommendations**: AI-powered startup suggestions based on investment preferences
- **Portfolio Management**: Track investments and portfolio performance
- **Due Diligence Tools**: Access to startup documents and verification status
- **Analytics Dashboard**: Investment insights and market trends

### For Mentors
- **Mentor Profiles**: Showcase expertise and experience
- **Session Management**: Schedule and conduct mentoring sessions
- **Skill Matching**: Connect with startups needing specific expertise
- **Earnings Tracking**: Monitor mentoring income and session ratings

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS, Radix UI components
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js with Google OAuth and credentials
- **Payments**: Stripe integration
- **AI**: OpenAI integration for matchmaking
- **Real-time**: Socket.io for live features
- **Charts**: Recharts for analytics

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL database
- Google OAuth credentials (optional)
- Stripe account (optional)
- OpenAI API key (optional)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd fundsphere
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Copy the example environment file and configure your variables:

```bash
cp env.example .env.local
```

Update `.env.local` with your configuration:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/fundsphere"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"

# Google OAuth (optional)
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# Stripe (optional)
STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_SECRET_KEY="sk_test_..."

# OpenAI (optional)
OPENAI_API_KEY="sk-..."
```

### 4. Database Setup

Generate Prisma client and run migrations:

```bash
npx prisma generate
npx prisma db push
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📁 Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   │   ├── auth/          # Authentication endpoints
│   │   └── startup/       # Startup-specific endpoints
│   ├── auth/              # Authentication pages
│   ├── dashboard/         # Main dashboard
│   ├── startup/           # Startup-specific pages
│   ├── investor/          # Investor-specific pages
│   └── mentor/            # Mentor-specific pages
├── components/            # Reusable components
│   ├── ui/               # Base UI components
│   ├── forms/            # Form components
│   └── providers.tsx     # Context providers
├── lib/                  # Utility libraries
│   ├── auth.ts          # NextAuth configuration
│   ├── db.ts            # Database connection
│   └── utils.ts         # Utility functions
├── types/               # TypeScript type definitions
└── styles/              # Global styles
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript type checking
- `npm run test` - Run tests
- `npm run test:watch` - Run tests in watch mode
- `npm run test:coverage` - Run tests with coverage

## 🗄️ Database Schema

The application uses a comprehensive Prisma schema with the following main models:

- **User**: Base user information and authentication
- **Startup**: Startup-specific profile and business information
- **Investor**: Investor profile and investment preferences
- **Mentor**: Mentor profile and expertise areas
- **Match**: AI-generated matches between startups and investors
- **Pitch**: Startup pitch materials and presentations
- **Transaction**: Payment and funding transactions
- **Event**: Networking events and demo days
- **Analytics**: User engagement and performance metrics

## 🔐 Authentication

The application supports multiple authentication methods:

1. **Email/Password**: Traditional credentials-based authentication
2. **Google OAuth**: Social login with Google
3. **Role-based Access**: Different dashboards for startups, investors, and mentors

## 🎨 UI Components

Built with a custom design system using:

- **Radix UI**: Accessible, unstyled UI primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Custom Components**: Branded components for the platform
- **Responsive Design**: Mobile-first approach

## 📊 Features in Detail

### AI Matchmaking
- Analyzes startup and investor profiles
- Considers industry, stage, location, and preferences
- Generates compatibility scores and recommendations

### Verification System
- Document upload and verification
- Legal status validation
- Trust badges and credibility indicators

### Analytics Dashboard
- Profile performance metrics
- Engagement tracking
- Investment progress monitoring
- ROI calculations

### Real-time Features
- Live messaging between users
- Real-time notifications
- Live event streaming

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms

The application can be deployed to any platform that supports Next.js:

- **Railway**: Easy PostgreSQL + Next.js deployment
- **Heroku**: With PostgreSQL addon
- **AWS**: Using Amplify or EC2
- **DigitalOcean**: App Platform or Droplets

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:

- Create an issue in the GitHub repository
- Check the documentation in the `/docs` folder
- Contact the development team

## 🔮 Roadmap

- [ ] Mobile app (React Native)
- [ ] Advanced AI features
- [ ] Video conferencing integration
- [ ] Advanced analytics
- [ ] Multi-language support
- [ ] API for third-party integrations

---

Built with ❤️ by the Fundsphere team

