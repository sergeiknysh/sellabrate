# CLAUDE.md - AI Assistant Guide for Sellabrate

> **Last Updated**: 2025-11-16
> **Repository**: sellabrate
> **Status**: New Project - Initial Setup

This document provides comprehensive guidance for AI assistants working on the Sellabrate codebase. It covers architecture, development workflows, coding conventions, and project-specific context.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Testing Strategy](#testing-strategy)
- [Architecture Patterns](#architecture-patterns)
- [Common Tasks](#common-tasks)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

---

## Project Overview

**Sellabrate** - AI-powered web application for creating festive holiday photos with Swedish traditions

### Основная концепция

Sellabrate позволяет пользователям загружать свои фотографии и автоматически добавлять к ним праздничную атмосферу и контекст выбранного шведского праздника. Приложение использует Google Gemini AI для генерации и обработки изображений, создавая уникальные праздничные версии фотографий пользователей.

### Целевая аудитория

- Бизнес-клиенты для создания праздничного маркетингового контента
- Индивидуальные пользователи для персонализированных праздничных фото
- Маркетинговые агентства для быстрого создания сезонного контента
- Шведская диаспора по всему миру

### Key Features

#### MVP Features
- **Photo Upload**: Загрузка изображений (JPG, PNG, WEBP)
- **Holiday Selection**: Выбор шведского праздника из предопределённого списка
- **Dual Processing Modes**:
  - **Elements Mode**: Добавление праздничных элементов к оригинальному фото
  - **Style Transfer Mode**: Полная трансформация стиля фотографии
- **AI Image Processing**: Автоматическая обработка через Google Gemini
- **Result Preview**: Предпросмотр результата перед скачиванием
- **Download**: Скачивание обработанного изображения
- **User Accounts**: Регистрация и авторизация пользователей
- **Gallery**: История обработанных изображений

#### Supported Swedish Holidays
- 🎄 **Jul** (Christmas) - 24-26 декабря
- 🕯️ **Lucia** (St. Lucia Day) - 13 декабря
- ☀️ **Midsommar** (Midsummer) - июнь (пятница между 19-25 июня)
- 🐣 **Påsk** (Easter) - апрель
- 🔥 **Valborg** (Walpurgis Night) - 30 апреля
- 🇸🇪 **Nationaldagen** (National Day) - 6 июня
- 👑 **Trettondagen** (Epiphany) - 6 января
- 🎆 **Nyår** (New Year) - 1 января
- 🌹 **Första maj** (May Day) - 1 мая
- 🕯️ **Alla helgons dag** (All Saints' Day) - первая суббота ноября

#### Future Features (Roadmap)
- Batch processing (множественная загрузка)
- Intensity control (контроль степени обработки)
- Custom branding (добавление логотипов)
- Social sharing (прямая публикация в соцсети)
- Mobile app (iOS/Android)
- API для интеграции
- Custom праздники (пользовательские темы)

### Project Goals

1. **User Experience**: Максимально простой процесс создания праздничных фото (< 3 клика)
2. **Quality**: Высокое качество AI-обработки с сохранением узнаваемости лиц
3. **Performance**: Быстрая обработка (< 15 секунд на изображение)
4. **Scalability**: Обработка множества запросов одновременно
5. **Cultural Authenticity**: Точное представление шведских традиций
6. **Monetization**: Freemium модель с watermark на бесплатных изображениях

---

## Repository Structure

```
sellabrate/
├── .git/                       # Git repository data
├── CLAUDE.md                   # This file - AI assistant guide
├── README.md                   # Project documentation
├── package.json                # Workspace configuration (pnpm workspaces)
│
├── apps/
│   ├── web/                    # Next.js frontend application
│   │   ├── src/
│   │   │   ├── app/            # Next.js 14 app directory
│   │   │   ├── components/     # React components
│   │   │   │   ├── common/     # Reusable UI components
│   │   │   │   ├── upload/     # Photo upload components
│   │   │   │   ├── holidays/   # Holiday selection
│   │   │   │   ├── processing/ # Processing mode selection
│   │   │   │   ├── gallery/    # User gallery
│   │   │   │   └── auth/       # Auth components
│   │   │   ├── hooks/          # Custom React hooks
│   │   │   ├── lib/            # Utilities and helpers
│   │   │   ├── styles/         # Global styles
│   │   │   └── types/          # Frontend-specific types
│   │   ├── public/             # Static assets
│   │   └── tests/              # Frontend tests
│   │
│   └── api/                    # Express.js backend application
│       ├── src/
│       │   ├── routes/         # API routes/endpoints
│       │   ├── controllers/    # Request handlers
│       │   ├── services/       # Business logic
│       │   │   ├── image/      # Image processing service
│       │   │   ├── ai/         # Gemini AI integration
│       │   │   ├── storage/    # File storage (S3/R2)
│       │   │   └── auth/       # Authentication service
│       │   ├── middleware/     # Express middleware
│       │   ├── db/             # Database
│       │   │   ├── schema/     # Prisma schema
│       │   │   ├── migrations/ # Database migrations
│       │   │   └── seed/       # Seed data
│       │   ├── config/         # Configuration
│       │   ├── utils/          # Helper functions
│       │   └── types/          # Backend-specific types
│       └── tests/              # Backend tests
│
├── packages/                   # Shared packages
│   ├── shared/                 # Shared code
│   │   ├── types/              # TypeScript type definitions
│   │   ├── constants/          # Shared constants (holidays config)
│   │   ├── validators/         # Zod validation schemas
│   │   └── utils/              # Shared utilities
│   │
│   └── config/                 # Shared configuration
│       ├── eslint/             # ESLint configs
│       ├── typescript/         # TypeScript configs
│       └── tailwind/           # Tailwind configs
│
├── scripts/                    # Utility scripts
│   ├── setup/                  # Setup scripts
│   ├── deploy/                 # Deployment scripts
│   └── db/                     # Database utilities
│
└── docs/                       # Documentation
    ├── api/                    # API documentation
    ├── architecture/           # Architecture decision records
    ├── guides/                 # Development guides
    └── holidays/               # Holiday specifications and aesthetics
```

### Key Directories

- **`apps/web/`**: Next.js 14 frontend с app router
- **`apps/api/`**: Express.js backend API с Gemini integration
- **`packages/shared/`**: Общий код для избежания дублирования
- **`packages/config/`**: Переиспользуемые конфигурации для monorepo
- **`docs/holidays/`**: Спецификации для каждого шведского праздника (визуальная эстетика, промпты)

---

## Technology Stack

### Current Stack

**Frontend**
- **Framework**: Next.js 14+ (React 18+) with App Router
- **Language**: TypeScript 5+
- **Styling**: Tailwind CSS 3+
- **State Management**: React Context + Zustand (for complex state)
- **Image Upload**: react-dropzone + file validation
- **HTTP Client**: Fetch API with custom wrapper
- **Form Handling**: React Hook Form + Zod validation
- **UI Components**: shadcn/ui (Radix UI + Tailwind)
- **Build Tool**: Next.js built-in (Turbopack)

**Backend**
- **Runtime**: Node.js 20+
- **Framework**: Express.js 4+
- **Language**: TypeScript 5+
- **AI Integration**: **Google Gemini API** (Imagen 3 for image generation)
  - Primary: Gemini for image generation and style transfer
  - Fallback: Stable Diffusion via Replicate (if needed)
- **Image Processing**: Sharp 0.33+ (resize, optimize, watermark)
- **File Upload**: Multer (multipart/form-data)
- **File Storage**:
  - Development: Local filesystem
  - Production: Cloudflare R2 (S3-compatible, cheaper than AWS S3)
- **Validation**: Zod
- **Authentication**: NextAuth.js v5 (Auth.js)
- **Password Hashing**: bcrypt
- **Rate Limiting**: express-rate-limit + Redis
- **CORS**: cors middleware

**Database**
- **Primary**: PostgreSQL 16+
- **ORM**: Prisma 5+
- **Cache**: Redis 7+ (rate limiting, session storage, processing queue)
- **Migrations**: Prisma Migrate

**Monorepo**
- **Package Manager**: pnpm 8+ (workspaces)
- **Monorepo Tool**: Turborepo (for build orchestration)

**DevOps & Tooling**
- **Linting**: ESLint 9+ (flat config)
- **Formatting**: Prettier 3+
- **Type Checking**: TypeScript strict mode
- **Testing**:
  - Unit: Vitest
  - Integration: Vitest + Supertest
  - E2E: Playwright
- **Pre-commit**: Husky + lint-staged
- **CI/CD**: GitHub Actions
- **Deployment**:
  - Frontend: Vercel (automatic previews + production)
  - Backend: Railway (PostgreSQL + Redis + API)
- **Containerization**: Docker + Docker Compose (local dev)

**Monitoring & Observability**
- **Error Tracking**: Sentry
- **Analytics**: Plausible Analytics (privacy-friendly)
- **Logging**: Pino (structured JSON logs)
- **APM**: Railway built-in metrics

**Payment & Monetization**
- **Payment Processor**: Stripe (for premium subscriptions)
- **Watermarking**: Sharp (canvas overlay on free tier images)

### Technology Decisions & Rationale

1. **Google Gemini**:
   - Imagen 3 для высококачественной генерации изображений
   - Лучшая интеграция с Google Cloud
   - Competitive pricing vs OpenAI DALL-E
   - Support для style transfer and image editing

2. **Next.js 14 App Router**:
   - SEO-friendly для маркетинга
   - Server Components для лучшей производительности
   - Built-in image optimization
   - Easy deployment на Vercel

3. **PostgreSQL + Prisma**:
   - Надёжная реляционная БД для user accounts и metadata
   - Prisma обеспечивает type-safety
   - Отличная поддержка на Railway

4. **Cloudflare R2**:
   - S3-compatible API
   - Бесплатный egress (в отличие от AWS S3)
   - Дешевле для хранения изображений

5. **Turborepo + pnpm**:
   - Быстрые builds в monorepo
   - Shared dependencies экономят место
   - Caching для быстрой разработки

6. **shadcn/ui**:
   - Копируемые компоненты (не npm dependency)
   - Полный контроль над кодом
   - Отличная accessibility из коробки

7. **Vercel + Railway**:
   - Vercel: лучший DX для Next.js, automatic previews
   - Railway: простой deploy PostgreSQL + Redis + API, лучше чем Heroku

---

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd sellabrate

# Install dependencies (once package.json exists)
# npm install
# or
# yarn install

# Start development server (to be defined)
# npm run dev
```

### Branch Strategy

- **Main Branch**: `main` or `master` - Production-ready code
- **Feature Branches**: `claude/<session-id>` - AI assistant work
- **Feature Branches**: `feature/<feature-name>` - Human developer work
- **Bugfix Branches**: `bugfix/<issue-name>`
- **Hotfix Branches**: `hotfix/<issue-name>`

### Commit Guidelines

Follow conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Example**:
```
feat(auth): add user authentication with JWT

Implement JWT-based authentication system with login,
logout, and token refresh functionality.

Closes #123
```

### Pull Request Process

1. **Create Feature Branch**: Branch from main with descriptive name
2. **Make Changes**: Implement feature/fix with tests
3. **Run Tests**: Ensure all tests pass locally
4. **Commit**: Use conventional commit messages
5. **Push**: Push to remote branch
6. **Create PR**: Open pull request with description
7. **Review**: Address review comments
8. **Merge**: Merge after approval

---

## Coding Conventions

### General Principles

1. **DRY (Don't Repeat Yourself)**: Avoid code duplication
2. **SOLID Principles**: Follow object-oriented design principles
3. **KISS (Keep It Simple, Stupid)**: Prefer simple solutions
4. **YAGNI (You Aren't Gonna Need It)**: Don't add unnecessary features
5. **Separation of Concerns**: Keep code modular and focused

### Code Style

*To be defined based on chosen technology stack*

**General Guidelines**:
- Use meaningful variable and function names
- Keep functions small and focused (single responsibility)
- Add comments for complex logic, not obvious code
- Use consistent indentation (2 or 4 spaces)
- Maximum line length: 80-120 characters
- Prefer explicit over implicit

### Naming Conventions

*To be defined based on language/framework*

**General Pattern**:
- **Files**: `kebab-case.js`, `PascalCase.tsx` (components)
- **Variables**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes**: `PascalCase`
- **Functions**: `camelCase`
- **Private/Internal**: Prefix with `_` or use language conventions

### File Organization

*To be defined as project structure emerges*

---

## Testing Strategy

### Testing Philosophy

- **Write tests first** (TDD) or alongside implementation
- **Aim for high coverage** (>80%) on critical paths
- **Test behavior, not implementation**
- **Keep tests simple and readable**
- **Use descriptive test names**

### Test Types

1. **Unit Tests**: Test individual functions/components in isolation
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete user workflows
4. **Performance Tests**: Test performance characteristics

### Running Tests

```bash
# To be defined once test framework is set up
# npm test
# npm run test:watch
# npm run test:coverage
```

### Test Structure

*To be defined based on testing framework*

**Example Pattern**:
```javascript
describe('Feature/Component Name', () => {
  describe('specific functionality', () => {
    it('should do something specific', () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```

---

## Architecture Patterns

### AI Processing Pipeline

Sellabrate использует **multi-stage AI pipeline** для обработки изображений:

```
┌─────────────────┐
│   User Photo    │
│   (Input)       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 1: Image Analysis            │
│  Model: Gemini Pro/Flash Vision     │
│  Output: Текстовое описание фото    │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 2: Holiday Selection         │
│  Input: User chooses holiday        │
│  Options: jul, påsk, midsommar, etc │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 3: Idea Generation           │
│  Model: Gemini 1.5 Flash/Pro        │
│  Input: Photo description + Holiday │
│  Output: Creative idea + Prompt     │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 4: Reference Search          │
│  (Optional)                         │
│  Model: Google Search API           │
│  Output: Visual references          │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  STAGE 5: Image Generation          │
│  Model: Gemini 2.5 Flash/Imagen 3   │
│  Input: Original photo + Prompt     │
│  Output: Праздничное фото           │
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  Final Result   │
│  (Download)     │
└─────────────────┘
```

#### Processing Modes

**1. Elements Mode** (Добавление праздничных элементов)
- Сохраняет оригинальное фото
- Добавляет праздничные элементы (декорации, атмосфера)
- Подходит для портретов и продуктов

**2. Style Transfer Mode** (Полная трансформация стиля)
- Трансформирует весь стиль изображения
- Сохраняет главный объект/персону
- Подходит для креативной обработки

### Design Patterns

**1. Pipeline Pattern**
```typescript
class ImageProcessingPipeline {
  private stages: ProcessingStage[] = [
    new ImageAnalysisStage(),
    new HolidayContextStage(),
    new IdeaGenerationStage(),
    new ReferenceSearchStage(), // optional
    new ImageGenerationStage(),
  ];

  async process(input: ImageInput): Promise<ProcessedImage> {
    let context = { input, metadata: {} };

    for (const stage of this.stages) {
      context = await stage.execute(context);
      await this.saveStageResult(stage.name, context);
    }

    return context.output;
  }
}
```

**2. Strategy Pattern** (AI Provider abstraction)
```typescript
interface AIProvider {
  analyzeImage(image: Buffer): Promise<string>;
  generateIdea(description: string, holiday: Holiday): Promise<string>;
  generateImage(prompt: string, image?: Buffer): Promise<Buffer>;
}

class GeminiProvider implements AIProvider {
  async analyzeImage(image: Buffer): Promise<string> {
    // Gemini Vision implementation
  }

  async generateIdea(description: string, holiday: Holiday): Promise<string> {
    // Gemini LLM implementation
  }

  async generateImage(prompt: string, image?: Buffer): Promise<Buffer> {
    // Gemini Imagen implementation
  }
}

class OpenAIProvider implements AIProvider {
  // OpenAI DALL-E implementation
}
```

**3. Factory Pattern** (Holiday configurations)
```typescript
class HolidayConfigFactory {
  static getConfig(holiday: Holiday): HolidayConfig {
    const configs: Record<Holiday, HolidayConfig> = {
      jul: {
        name: 'Swedish Christmas',
        keywords: ['tomte', 'lucia', 'julbock', 'snow'],
        colors: ['#C41E3A', '#165B33', '#FFFFFF'],
        style: 'warm and cozy',
        culturalElements: [
          'Lucia crown with candles',
          'Tomte (Swedish gnome)',
          'Julbock (Yule goat)',
          'Red and white decorations',
        ],
      },
      midsommar: {
        name: 'Midsummer',
        keywords: ['maypole', 'flowers', 'dancing', 'nature'],
        colors: ['#0066CC', '#FFCC00', '#FFFFFF'],
        style: 'bright and cheerful',
        culturalElements: [
          'Midsummer maypole (midsommarstång)',
          'Flower crowns',
          'Swedish flag colors',
          'Green nature, sunshine',
        ],
      },
      // ... other holidays
    };

    return configs[holiday];
  }
}
```

**4. Repository Pattern** (Data access)
```typescript
interface ImageRepository {
  save(image: ProcessedImage): Promise<string>;
  findById(id: string): Promise<ProcessedImage>;
  findByUserId(userId: string): Promise<ProcessedImage[]>;
}

class S3ImageRepository implements ImageRepository {
  // S3/R2 storage implementation
}
```

**5. Queue Pattern** (Async processing)
```typescript
class ProcessingQueue {
  private queue: Bull.Queue;

  async addJob(imageId: string, userId: string): Promise<void> {
    await this.queue.add('process-image', {
      imageId,
      userId,
      stages: ['analyze', 'generate-idea', 'generate-image'],
    });
  }

  async processJob(job: Job): Promise<void> {
    const pipeline = new ImageProcessingPipeline();
    const result = await pipeline.process(job.data);
    await this.notifyUser(job.data.userId, result);
  }
}
```

### Data Flow

**Image Processing Flow**:
```
User Upload → Frontend Validation → Backend API → Image Service
                                                        ↓
                                            ┌───────────┴───────────┐
                                            ▼                       ▼
                                     AI Processing              Storage Upload
                                     (Multi-stage)                 (R2/S3)
                                            │                       │
                                            └───────────┬───────────┘
                                                        ▼
                                                  Return URL
                                                        ▼
                                                Frontend Display
```

**User Flow**:
```
1. User uploads photo
2. User selects Swedish holiday
3. User chooses processing mode (Elements / Style Transfer)
4. System processes image through AI pipeline
5. User previews result
6. User downloads processed image
7. Image saved to user gallery (if authenticated)
```

**Error Handling Flow**:
```
Error occurs → Service catches → Log to Sentry →
Retry with exponential backoff (if transient) →
Fallback to alternative model (if available) →
Format user-friendly message → Return to client → Display to user
```

### State Management

**Frontend State** (Zustand):
```typescript
interface AppState {
  // Upload state
  uploadedImage: File | null;
  uploadProgress: number;

  // Processing state
  selectedHoliday: Holiday | null;
  processingMode: 'elements' | 'style_transfer';
  processingStatus: 'idle' | 'processing' | 'completed' | 'error';
  processedImageUrl: string | null;

  // User state
  user: User | null;
  gallery: ProcessedImage[];

  // Actions
  setUploadedImage: (file: File) => void;
  selectHoliday: (holiday: Holiday) => void;
  startProcessing: () => Promise<void>;
  // ...
}
```

**Backend State** (Redis cache):
- Processing job status
- Rate limiting counters
- Session data
- Temporary image storage (< 1 hour)

### Caching Strategy

1. **CDN Caching** (Cloudflare):
   - Static assets (icons, holiday images): 1 year
   - Processed images: 30 days

2. **Redis Caching**:
   - Holiday configurations: 24 hours
   - User galleries: 1 hour
   - AI model responses: 5 minutes (for debugging)

3. **Browser Caching**:
   - App shell: ServiceWorker cache
   - User's processed images: IndexedDB

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement feature with tests
3. Update documentation
4. Commit changes with conventional commit message
5. Push and create pull request

### Fixing a Bug

1. Create bugfix branch: `git checkout -b bugfix/bug-description`
2. Write failing test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. Commit and create pull request

### Adding Dependencies

```bash
# Add production dependency
# npm install <package-name>

# Add development dependency
# npm install -D <package-name>

# Document why the dependency is needed
```

**Dependency Guidelines**:
- Research package before adding (maintenance, security, size)
- Prefer well-maintained packages with active communities
- Avoid adding dependencies for trivial functionality
- Document usage in relevant code sections

### Database Migrations

*To be documented once database is set up*

### Environment Variables

*To be documented once configuration is established*

**General Pattern**:
```
# .env.example (check into version control)
DATABASE_URL=postgresql://localhost/sellabrate_dev
API_KEY=your_api_key_here
NODE_ENV=development

# .env (gitignored, local only)
# Copy from .env.example and fill in real values
```

---

## Deployment

### Environments

*To be documented once deployment pipeline is established*

**Typical Environments**:
- **Development**: Local development
- **Staging**: Pre-production testing
- **Production**: Live environment

### Deployment Process

*To be documented*

### Environment Configuration

*To be documented*

---

## Troubleshooting

### Common Issues

*To be documented as common issues are identified*

### Debug Techniques

1. **Use debugger**: Set breakpoints and inspect state
2. **Add logging**: Strategic console.log/debug statements
3. **Check tests**: Run relevant test suite
4. **Review logs**: Check application and error logs
5. **Isolate problem**: Reduce to minimal reproduction

### Getting Help

- Check existing documentation
- Search codebase for similar patterns
- Review related tests
- Check issue tracker for known issues
- Ask for clarification when requirements are unclear

---

## AI Assistant Specific Guidelines

### Best Practices for AI Assistants

1. **Read Before Writing**: Always read existing files before editing
2. **Understand Context**: Use Explore agent for codebase exploration
3. **Follow Conventions**: Match existing code style and patterns
4. **Test Changes**: Run tests after making changes
5. **Document Changes**: Update relevant documentation
6. **Atomic Commits**: Make focused, single-purpose commits
7. **Ask When Uncertain**: Clarify requirements before implementing
8. **Security First**: Watch for security vulnerabilities (XSS, SQL injection, etc.)

### Code Review Checklist

Before committing code, verify:

- [ ] Code follows project conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests added/updated and passing
- [ ] No unnecessary dependencies added
- [ ] Documentation updated if needed
- [ ] No debugging code left in (console.log, etc.)
- [ ] Error handling is appropriate
- [ ] Edge cases considered
- [ ] Performance implications considered
- [ ] Backwards compatibility maintained (if applicable)

### Common Pitfalls to Avoid

1. **Don't create unnecessary files**: Prefer editing existing files
2. **Don't ignore test failures**: Fix or investigate before committing
3. **Don't commit secrets**: Never commit API keys, passwords, etc.
4. **Don't break existing functionality**: Run full test suite
5. **Don't use placeholder values**: Ask for real values when needed
6. **Don't over-engineer**: Keep solutions simple and maintainable

### When to Ask for Clarification

- Requirements are ambiguous or unclear
- Multiple implementation approaches are equally valid
- Breaking changes may be required
- Security implications are uncertain
- Impact on existing functionality is unclear
- Technology choice needs to be made

### Tool Usage Priorities

1. **For exploration**: Use Task tool with Explore agent
2. **For file reading**: Use Read tool, not cat
3. **For file editing**: Use Edit tool, not sed/awk
4. **For file creation**: Use Write tool (only when necessary)
5. **For searching**: Use Grep tool, not grep command
6. **For finding files**: Use Glob tool, not find command
7. **For git operations**: Use Bash tool with proper error handling

---

## Project-Specific Notes

### Domain Knowledge

*To be documented as domain-specific knowledge is established*

### Business Rules

*To be documented*

### Integration Points

*To be documented as external integrations are added*

### Known Limitations

*To be documented*

---

## Resources

### Documentation
- [Project README](./README.md) - *To be created*
- [API Documentation] - *To be added*
- [Architecture Decision Records] - *To be added*

### External Resources
- *Links to relevant documentation, tutorials, etc.*

---

## Changelog

### 2025-11-16
- Initial CLAUDE.md created
- Repository initialized
- Basic structure and guidelines established

---

## Notes for Future Updates

As the project evolves, keep this document updated with:

1. **New architectural decisions** - Document major choices and rationale
2. **New dependencies** - List and explain significant additions
3. **New patterns** - Document established coding patterns
4. **Common issues** - Add to troubleshooting section
5. **Workflow changes** - Update processes as they evolve
6. **Performance considerations** - Document optimization strategies
7. **Security practices** - Document security requirements and practices

**Remember**: This document is most valuable when kept up-to-date. Update it as the project evolves!
