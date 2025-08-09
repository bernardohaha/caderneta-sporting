# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a mobile-first web application designed as a sports diary and personal statistics center for tracking Sporting Clube de Portugal's season. The app will allow users to register, evaluate, and annotate each game, track team and individual performance, and predict results and season goals.

## Planned Architecture

### Frontend Stack
- **Framework**: Next.js with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui components
- **Design**: Mobile-first approach with 10-20 second action flows

### Backend & Database
- **Platform**: Firebase
- **Database**: Firestore
- **Storage**: Firebase Storage for personal photos and game cards
- **Authentication**: Firebase Auth
- **Functions**: Cloud Functions for:
  - Calculating final ratings with bonuses
  - Aggregating averages per season/player
  - Updating prediction goals
  - Generating visual cards
  - Exporting PDFs

### Key Features to Implement

1. **Season Management**: Import calendar (CSV/Google Sheets), game filtering
2. **Game Predictions**: Pre-game result predictions with accuracy tracking
3. **Post-Game Evaluations**: Team ratings (1-9, MVP gets 10), individual ratings with configurable bonus system
4. **Squad Performance**: Player cards with photos, season averages, consistency metrics, sparklines
5. **Individual Season Predictions**: Player goals tracking with progress bars
6. **Personal Experience**: Match attendance tracking with photos and notes
7. **Relevant News**: Manual news registration with relevance levels
8. **Visual Game Cards**: Exportable match summaries with SCP branding (off-white + moss green)
9. **Statistics & Insights**: Prediction accuracy, team/player trends, rankings
10. **Season Export**: PDF generation with all game cards and statistics

### Development Commands

The project is located in the `sporting-diary/` subdirectory. Always navigate there first:
```bash
cd sporting-diary
```

Common commands:
- `npm run dev` - Start development server (http://localhost:3000)
- `npm run build` - Build for production  
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run test` - Run tests (once test framework is set up)

### Current Project Status

**✅ Phase 1 MVP Setup - COMPLETED**
- ✅ Next.js 15 + TypeScript initialized
- ✅ Tailwind CSS + shadcn/ui configured
- ✅ PWA configuration with next-pwa
- ✅ Firebase configuration files created
- ✅ Basic TypeScript types defined
- ✅ Mobile-first homepage with Sporting branding
- ✅ Basic project structure established

**🔄 Next Steps**
1. **Firebase Project Setup**: Create Firebase project and add credentials to `.env.local`
2. **Authentication System**: Implement simple email/password authentication
3. **Game Management**: CRUD operations for games
4. **Prediction System**: Basic V/E/D prediction functionality
5. **Evaluation System**: Team and player rating forms

### Project Structure
```
sporting-diary/
├── src/
│   ├── app/                 # Next.js App Router pages
│   ├── components/          # React components
│   │   ├── ui/             # shadcn/ui components
│   │   ├── games/          # Game-related components
│   │   ├── players/        # Player-related components
│   │   └── cards/          # Visual card components
│   ├── lib/                # Utilities and configurations
│   │   ├── firebase.ts     # Firebase configuration
│   │   └── utils.ts        # Utility functions
│   ├── types/              # TypeScript type definitions
│   └── hooks/              # Custom React hooks
├── public/                 # Static assets
└── package.json           # Dependencies and scripts
```

### Data Import Strategy
- CSV/Google Sheets import for games and squad data
- Manual entry forms for evaluations and predictions
- News integration through manual registration

### UI Structure
Main navigation tabs planned:
- **Home**: Upcoming games, recent games, latest news
- **Season**: Game grid/list with competition and result filters  
- **Game**: Individual match details, evaluation forms, personal experience
- **Performance**: Squad overview with player cards and detailed views
- **Predictions**: Individual player goal tracking
- **News**: Relevance-filtered news feed

### Color Scheme
Primary colors follow Sporting CP branding:
- Off-white backgrounds
- Moss green accents
- Clean, minimal design aesthetic

### Future Expansion
- Multi-club support
- Additional sports (F1, NBA, etc.)
- Multi-user functionality