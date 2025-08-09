# Design Document

## Overview

A aplicação Sporting Diary é uma Progressive Web App (PWA) mobile-first construída com Next.js e Firebase. O design segue uma arquitetura serverless com Cloud Functions para processamento de dados e Firestore para persistência. A interface utiliza Tailwind CSS com componentes shadcn/ui para garantir consistência visual e acessibilidade.

A aplicação é estruturada em módulos funcionais que correspondem às principais áreas: gestão de jogos, avaliações, previsões, performance, experiência pessoal, notícias e estatísticas.

## Architecture

### Frontend Architecture

```
src/
├── app/                    # Next.js App Router
│   ├── (dashboard)/       # Dashboard layout group
│   │   ├── home/         # Home page
│   │   ├── epoca/        # Season management
│   │   ├── jogo/         # Game details
│   │   ├── performance/  # Player performance
│   │   ├── previsoes/    # Season predictions
│   │   └── noticias/     # News management
│   ├── api/              # API routes
│   └── globals.css       # Global styles
├── components/           # Reusable UI components
│   ├── ui/              # shadcn/ui components
│   ├── game/            # Game-specific components
│   ├── player/          # Player-specific components
│   └── charts/          # Chart components
├── lib/                 # Utility functions
│   ├── firebase/        # Firebase configuration
│   ├── utils/           # General utilities
│   └── validations/     # Zod schemas
├── hooks/               # Custom React hooks
├── types/               # TypeScript type definitions
└── constants/           # Application constants
```

### Backend Architecture (Firebase)

```
Firestore Collections:
├── seasons/             # Season data
├── games/              # Individual games
├── players/            # Player information
├── evaluations/        # Post-game evaluations
├── predictions/        # Game predictions
├── seasonPredictions/  # Season-long predictions
├── experiences/        # Personal experiences
├── news/              # Club news
└── users/             # User profiles

Cloud Functions:
├── calculateRatings    # Process game evaluations
├── updateStats        # Update player statistics
├── generateCards      # Create visual game cards
├── exportSeason       # Generate PDF exports
└── importCalendar     # Process CSV imports
```

### Data Flow

1. **User Input** → Next.js Client → Firebase SDK → Firestore
2. **Calculations** → Cloud Functions → Firestore Updates
3. **Real-time Updates** → Firestore Listeners → React State
4. **File Uploads** → Firebase Storage → URL References in Firestore

## Components and Interfaces

### Core Components

#### GameCard Component

```typescript
interface GameCardProps {
  game: Game;
  showPrediction?: boolean;
  showEvaluation?: boolean;
  showExperience?: boolean;
  onEdit?: (gameId: string) => void;
}
```

Responsável por exibir informações do jogo em formato card, adaptável para diferentes contextos (lista, detalhe, partilha).

#### PlayerPerformanceCard Component

```typescript
interface PlayerPerformanceCardProps {
  player: Player;
  seasonStats: PlayerSeasonStats;
  recentGames: GameEvaluation[];
  showSparkline?: boolean;
}
```

Exibe métricas de performance do jogador com sparkline dos últimos jogos e estatísticas da época.

#### PredictionForm Component

```typescript
interface PredictionFormProps {
  game: Game;
  existingPrediction?: Prediction;
  onSubmit: (prediction: PredictionInput) => Promise<void>;
}
```

Formulário para inserir previsões de resultado antes dos jogos.

#### EvaluationForm Component

```typescript
interface EvaluationFormProps {
  game: Game;
  players: Player[];
  existingEvaluation?: Evaluation;
  onSubmit: (evaluation: EvaluationInput) => Promise<void>;
}
```

Formulário complexo para avaliação pós-jogo com notas da equipa e jogadores individuais.

### Navigation Structure

```typescript
interface NavigationItem {
  label: string;
  href: string;
  icon: React.ComponentType;
  badge?: number;
}

const navigation: NavigationItem[] = [
  { label: "Home", href: "/", icon: HomeIcon },
  { label: "Época", href: "/epoca", icon: CalendarIcon },
  { label: "Performance", href: "/performance", icon: TrendingUpIcon },
  { label: "Previsões", href: "/previsoes", icon: TargetIcon },
  { label: "Notícias", href: "/noticias", icon: NewspaperIcon },
];
```

## Data Models

### Game Model

```typescript
interface Game {
  id: string;
  seasonId: string;
  homeTeam: string;
  awayTeam: string;
  competition: Competition;
  matchday: number;
  scheduledDate: Date;
  venue: "home" | "away" | "neutral";
  status: "scheduled" | "live" | "finished" | "postponed";
  result?: GameResult;
  createdAt: Date;
  updatedAt: Date;
}

interface GameResult {
  homeScore: number;
  awayScore: number;
  outcome: "win" | "draw" | "loss"; // From Sporting perspective
}

interface Competition {
  id: string;
  name: string;
  shortName: string;
  type: "league" | "cup" | "european" | "friendly";
  priority: number;
}
```

### Player Model

```typescript
interface Player {
  id: string;
  name: string;
  shirtNumber: number;
  position: Position;
  photoUrl?: string;
  isActive: boolean;
  joinDate?: Date;
  createdAt: Date;
}

interface Position {
  id: string;
  name: string;
  shortName: string;
  category: "goalkeeper" | "defender" | "midfielder" | "forward";
}
```

### Evaluation Model

```typescript
interface Evaluation {
  id: string;
  gameId: string;
  userId: string;
  teamRating: number; // 1-9 scale
  playerEvaluations: PlayerEvaluation[];
  mvpPlayerId?: string;
  notes?: string;
  createdAt: Date;
  updatedAt: Date;
}

interface PlayerEvaluation {
  playerId: string;
  baseRating: number; // 1-10 scale
  bonuses: Bonus[];
  finalRating: number; // Calculated: base + bonuses
  minutesPlayed?: number;
}

interface Bonus {
  type: BonusType;
  value: number;
  description?: string;
}

interface BonusType {
  id: string;
  name: string;
  defaultValue: number;
  category: "positive" | "negative";
}
```

### Prediction Models

```typescript
interface GamePrediction {
  id: string;
  gameId: string;
  userId: string;
  predictedOutcome: "win" | "draw" | "loss";
  confidence: number; // 1-5 scale
  isCorrect?: boolean; // Calculated after game
  createdAt: Date;
  updatedAt: Date;
}

interface SeasonPrediction {
  id: string;
  seasonId: string;
  playerId: string;
  userId: string;
  goals: number;
  assists: number;
  minutes: number;
  motmCount: number;
  confidence: number; // 1-5 stars
  status: "active" | "achieved" | "failed";
  progress: PredictionProgress;
  createdAt: Date;
  updatedAt: Date;
}

interface PredictionProgress {
  currentGoals: number;
  currentAssists: number;
  currentMinutes: number;
  currentMotm: number;
  progressPercentage: number;
  estimatedCompletion?: Date;
}
```

### Experience Model

```typescript
interface GameExperience {
  id: string;
  gameId: string;
  userId: string;
  watched: boolean;
  venue?: ExperienceVenue;
  companions?: Companion[];
  photos?: string[]; // Firebase Storage URLs
  notes?: string;
  mood?: "excited" | "nervous" | "confident" | "disappointed" | "ecstatic";
  createdAt: Date;
  updatedAt: Date;
}

interface ExperienceVenue {
  type: "stadium" | "home" | "bar" | "work" | "other";
  name?: string;
  location?: string;
}

interface Companion {
  id: string;
  name: string;
  avatarUrl?: string;
  relationship?: string;
}
```

### News Model

```typescript
interface News {
  id: string;
  title: string;
  summary: string;
  source: string;
  url?: string;
  relevance: "low" | "medium" | "high" | "critical";
  tags: string[];
  relatedGameId?: string;
  impact?: string;
  publishedDate: Date;
  createdAt: Date;
}
```

## Error Handling

### Client-Side Error Handling

```typescript
// Custom error types
class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500
  ) {
    super(message);
    this.name = "AppError";
  }
}

// Error boundary component
class ErrorBoundary extends React.Component {
  // Handle React component errors
}

// API error handling
const handleApiError = (error: unknown): AppError => {
  if (error instanceof FirebaseError) {
    return new AppError(
      getFirebaseErrorMessage(error.code),
      error.code,
      getHttpStatusFromFirebaseError(error.code)
    );
  }
  return new AppError("Erro inesperado", "UNKNOWN_ERROR");
};
```

### Server-Side Error Handling (Cloud Functions)

```typescript
// Structured error responses
interface ErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    details?: any;
  };
  timestamp: string;
}

// Validation errors
const validateInput = (data: unknown, schema: ZodSchema) => {
  const result = schema.safeParse(data);
  if (!result.success) {
    throw new AppError("Dados inválidos", "VALIDATION_ERROR", 400);
  }
  return result.data;
};
```

### Offline Handling

```typescript
// Service worker for offline functionality
const CACHE_NAME = "sporting-diary-v1";
const OFFLINE_URLS = ["/", "/epoca", "/performance", "/offline"];

// Firestore offline persistence
enableNetwork(db).catch(() => {
  // Handle network restoration
});

disableNetwork(db).catch(() => {
  // Handle offline mode
});
```

## Testing Strategy

### Unit Testing

```typescript
// Component testing with React Testing Library
describe("GameCard Component", () => {
  it("should display game information correctly", () => {
    const mockGame = createMockGame();
    render(<GameCard game={mockGame} />);

    expect(screen.getByText(mockGame.homeTeam)).toBeInTheDocument();
    expect(screen.getByText(mockGame.awayTeam)).toBeInTheDocument();
  });

  it("should show prediction form for upcoming games", () => {
    const upcomingGame = createMockGame({ status: "scheduled" });
    render(<GameCard game={upcomingGame} showPrediction />);

    expect(
      screen.getByRole("button", { name: /fazer previsão/i })
    ).toBeInTheDocument();
  });
});

// Utility function testing
describe("Rating Calculations", () => {
  it("should calculate final rating with bonuses correctly", () => {
    const baseRating = 7;
    const bonuses = [
      { type: "goal", value: 1 },
      { type: "assist", value: 0.5 },
    ];

    const finalRating = calculateFinalRating(baseRating, bonuses);
    expect(finalRating).toBe(8.5);
  });
});
```

### Integration Testing

```typescript
// Firebase integration tests
describe("Game Service", () => {
  beforeEach(async () => {
    // Setup test Firestore instance
    await setupTestFirestore();
  });

  it("should create and retrieve game correctly", async () => {
    const gameData = createMockGameData();
    const gameId = await gameService.createGame(gameData);

    const retrievedGame = await gameService.getGame(gameId);
    expect(retrievedGame).toMatchObject(gameData);
  });

  afterEach(async () => {
    // Cleanup test data
    await cleanupTestFirestore();
  });
});
```

### End-to-End Testing

```typescript
// Playwright E2E tests
test.describe("Game Evaluation Flow", () => {
  test("should complete full game evaluation process", async ({ page }) => {
    await page.goto("/epoca");

    // Select a finished game
    await page.click('[data-testid="finished-game"]');

    // Fill evaluation form
    await page.fill('[data-testid="team-rating"]', "8");
    await page.click('[data-testid="submit-evaluation"]');

    // Verify success message
    await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
  });
});
```

### Performance Testing

```typescript
// Bundle size monitoring
const bundleAnalyzer = require("@next/bundle-analyzer")({
  enabled: process.env.ANALYZE === "true",
});

// Core Web Vitals monitoring
const withPWA = require("next-pwa")({
  dest: "public",
  register: true,
  skipWaiting: true,
});

// Lighthouse CI configuration
module.exports = {
  ci: {
    collect: {
      numberOfRuns: 3,
      url: ["http://localhost:3000/", "http://localhost:3000/epoca"],
    },
    assert: {
      assertions: {
        "categories:performance": ["warn", { minScore: 0.9 }],
        "categories:accessibility": ["error", { minScore: 0.9 }],
      },
    },
  },
};
```

### Firebase Security Rules Testing

```typescript
// Firestore security rules tests
describe("Firestore Security Rules", () => {
  it("should allow users to read their own evaluations", async () => {
    const db = getFirestore(getTestApp({ uid: "user1" }));
    const docRef = doc(db, "evaluations", "eval1");

    await assertSucceeds(getDoc(docRef));
  });

  it("should deny access to other users evaluations", async () => {
    const db = getFirestore(getTestApp({ uid: "user2" }));
    const docRef = doc(db, "evaluations", "eval1");

    await assertFails(getDoc(docRef));
  });
});
```

## Performance Considerations

### Client-Side Optimization

- **Code Splitting**: Lazy loading de rotas e componentes pesados
- **Image Optimization**: Next.js Image component com WebP/AVIF
- **Bundle Analysis**: Monitorização regular do tamanho dos bundles
- **Caching**: Service Worker para cache de recursos estáticos

### Database Optimization

- **Composite Indexes**: Para queries complexas de filtros
- **Denormalization**: Dados calculados armazenados para leitura rápida
- **Pagination**: Implementação de cursor-based pagination
- **Real-time Listeners**: Uso seletivo para evitar over-subscription

### Cloud Functions Optimization

- **Cold Start Mitigation**: Funções mantidas "warm" para operações críticas
- **Batch Operations**: Processamento em lote para operações múltiplas
- **Caching**: Redis/Memorystore para dados frequentemente acedidos
- **Monitoring**: Cloud Monitoring para alertas de performance
