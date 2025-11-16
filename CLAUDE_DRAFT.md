# CLAUDE.md - AI Assistant Guide for Sellabrate

> **Last Updated**: 2025-11-16
> **Repository**: sellabrate
> **Status**: New Project - Initial Setup Phase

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

**Sellabrate** - веб-приложение для создания праздничных фотографий с AI-генерацией

### Основная концепция

Sellabrate позволяет пользователям загружать свои фотографии и автоматически добавлять к ним праздничную атмосферу и контекст выбранного праздника. Приложение использует AI для генерации или обработки изображений, создавая уникальные праздничные версии фотографий пользователей.

### Целевая аудитория

- Бизнес-клиенты для создания праздничного маркетингового контента
- Индивидуальные пользователи для персонализированных праздничных фото
- Маркетинговые агентства для быстрого создания сезонного контента

### Key Features

#### MVP Features
- **Photo Upload**: Загрузка изображений (JPG, PNG, WEBP)
- **Holiday Selection**: Выбор праздника из предопределённого списка
- **AI Image Processing**: Автоматическое добавление праздничной атмосферы
- **Result Preview**: Предпросмотр результата перед скачиванием
- **Download**: Скачивание обработанного изображения

#### Supported Holidays (Initial)
- 🎄 Christmas / Рождество
- 🐰 Easter / Пасха
- 👨 Father's Day / День отца
- 👩 Mother's Day / День матери
- 🎃 Halloween / Хэллоуин
- 🎆 New Year / Новый год
- ❤️ Valentine's Day / День святого Валентина
- 🇺🇸 Independence Day / День независимости

#### Future Features (Roadmap)
- Множественная загрузка фотографий (batch processing)
- Кастомизация стиля обработки (intensity, style options)
- Сохранение истории обработанных изображений
- Пользовательские аккаунты и галереи
- API для интеграции с другими сервисами
- Брендирование (добавление логотипов)
- Социальный шаринг (прямая публикация в соцсети)

### Project Goals

1. **User Experience**: Максимально простой и быстрый процесс создания праздничных фото
2. **Quality**: Высокое качество AI-обработки изображений
3. **Performance**: Быстрая обработка (< 10 секунд на изображение)
4. **Scalability**: Возможность обработки множества запросов одновременно
5. **Monetization**: Подготовка к монетизации (freemium model, watermarks)

---

## Repository Structure

```
sellabrate/
├── .git/                       # Git repository data
├── CLAUDE.md                   # This file - AI assistant guide
├── README.md                   # Project documentation
├── package.json                # Node.js dependencies
│
├── frontend/                   # Frontend application
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── common/         # Reusable UI components
│   │   │   ├── upload/         # Photo upload components
│   │   │   ├── holidays/       # Holiday selection components
│   │   │   └── results/        # Results display components
│   │   ├── pages/              # Page components (Next.js/React Router)
│   │   ├── hooks/              # Custom React hooks
│   │   ├── utils/              # Helper functions
│   │   ├── api/                # API client functions
│   │   ├── assets/             # Static assets (images, icons)
│   │   └── styles/             # CSS/SCSS styles
│   ├── public/                 # Public static files
│   └── tests/                  # Frontend tests
│
├── backend/                    # Backend API
│   ├── src/
│   │   ├── routes/             # API routes/endpoints
│   │   ├── controllers/        # Request handlers
│   │   ├── services/           # Business logic
│   │   │   ├── image-processing/   # Image manipulation
│   │   │   ├── ai-generation/      # AI integration
│   │   │   └── storage/            # File storage
│   │   ├── middleware/         # Express middleware
│   │   ├── models/             # Data models
│   │   ├── config/             # Configuration
│   │   └── utils/              # Helper functions
│   └── tests/                  # Backend tests
│
├── shared/                     # Shared code between frontend/backend
│   ├── types/                  # TypeScript type definitions
│   ├── constants/              # Shared constants
│   └── validators/             # Data validation schemas
│
├── scripts/                    # Utility scripts
│   ├── setup/                  # Setup and installation scripts
│   └── deploy/                 # Deployment scripts
│
├── docs/                       # Documentation
│   ├── api/                    # API documentation
│   ├── architecture/           # Architecture decision records
│   └── guides/                 # Development guides
│
└── config/                     # Configuration files
    ├── .env.example            # Environment variables template
    ├── eslint.config.js        # ESLint configuration
    ├── prettier.config.js      # Prettier configuration
    └── tsconfig.json           # TypeScript configuration
```

### Key Directories

- **`frontend/`**: React-based UI для взаимодействия с пользователем
- **`backend/`**: Node.js/Express API для обработки запросов и AI-интеграции
- **`shared/`**: Общий код (типы, константы) для избежания дублирования
- **`docs/`**: Техническая документация, ADR (Architecture Decision Records)
- **`scripts/`**: Автоматизация развёртывания и настройки

---

## Technology Stack

### Current Stack

**Frontend**
- **Framework**: Next.js 14+ (React 18+)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Context / Zustand (для более сложных случаев)
- **Image Upload**: react-dropzone
- **HTTP Client**: Axios / fetch
- **Build Tool**: Next.js built-in (Turbopack/Webpack)

**Backend**
- **Runtime**: Node.js 20+
- **Framework**: Express.js
- **Language**: TypeScript
- **AI Integration**:
  - OpenAI API (DALL-E, GPT-4 Vision) или
  - Replicate API (Stable Diffusion, ControlNet) или
  - Midjourney API (если доступен) или
  - Собственная модель (ComfyUI/Automatic1111)
- **Image Processing**: Sharp (для манипуляции изображениями)
- **File Storage**:
  - Local filesystem (dev)
  - AWS S3 / Cloudflare R2 (production)
- **Validation**: Zod
- **Rate Limiting**: express-rate-limit

**Database** (для будущих функций)
- **Primary**: PostgreSQL (пользователи, история обработки)
- **Cache**: Redis (rate limiting, session storage)
- **ORM**: Prisma или Drizzle

**DevOps**
- **Package Manager**: pnpm (быстрее npm/yarn)
- **Linting**: ESLint + Prettier
- **Testing**: Vitest (unit) + Playwright (e2e)
- **CI/CD**: GitHub Actions
- **Deployment**: Vercel (frontend) + Railway/Render (backend) или full Docker setup

**Monitoring & Analytics**
- **Error Tracking**: Sentry
- **Analytics**: PostHog / Plausible
- **Logging**: Winston / Pino

### Technology Decisions & Rationale

1. **Next.js**: SEO-friendly, отличный DX, встроенная оптимизация изображений
2. **TypeScript**: Type safety критична для image processing pipeline
3. **Sharp**: Самая быстрая библиотека для image processing в Node.js
4. **Tailwind**: Быстрая разработка UI, отличная документация
5. **Zod**: Runtime validation для безопасности при обработке файлов

---

## Development Workflow

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd sellabrate

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys

# Run development servers
pnpm dev          # Runs both frontend and backend
# or separately:
pnpm dev:frontend # Frontend only (http://localhost:3000)
pnpm dev:backend  # Backend only (http://localhost:8000)

# Run tests
pnpm test         # All tests
pnpm test:unit    # Unit tests only
pnpm test:e2e     # E2E tests only
```

### Environment Variables

**Required for development:**

```bash
# AI Provider (choose one)
OPENAI_API_KEY=sk-...                    # OpenAI API key
REPLICATE_API_TOKEN=r8_...               # Replicate API token

# Storage (production)
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_S3_BUCKET=sellabrate-images
AWS_REGION=us-east-1

# Application
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:8000
MAX_FILE_SIZE=10485760                   # 10MB in bytes
ALLOWED_FILE_TYPES=image/jpeg,image/png,image/webp

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000              # 15 minutes
RATE_LIMIT_MAX_REQUESTS=10               # Max requests per window
```

### Branch Strategy

- **Main Branch**: `main` - Production-ready code, protected
- **Development Branch**: `develop` - Integration branch
- **Feature Branches**:
  - `claude/<session-id>` - AI assistant work
  - `feature/<feature-name>` - Human developer features
- **Bugfix Branches**: `bugfix/<issue-name>`
- **Hotfix Branches**: `hotfix/<issue-name>` - Critical production fixes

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
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Scopes** (project-specific):
- `upload`: Photo upload functionality
- `holidays`: Holiday selection and data
- `ai`: AI image generation/processing
- `api`: Backend API
- `ui`: Frontend UI components
- `storage`: File storage
- `auth`: Authentication (future)

**Examples**:
```
feat(upload): add drag-and-drop image upload

Implement react-dropzone for better UX when uploading photos.
Supports multiple file formats and validation.

feat(ai): integrate OpenAI DALL-E for Christmas theme

Add Christmas holiday image processing using DALL-E API.
Includes prompt engineering for consistent results.

fix(api): resolve image processing timeout for large files

Increase Sharp processing timeout and add progress feedback.

Closes #45
```

---

## Coding Conventions

### General Principles

1. **DRY (Don't Repeat Yourself)**: Avoid code duplication
2. **SOLID Principles**: Follow OO design principles
3. **KISS (Keep It Simple)**: Prefer simple, readable solutions
4. **YAGNI (You Aren't Gonna Need It)**: Don't add unnecessary features
5. **Separation of Concerns**: UI, business logic, data access отдельно

### Code Style

**TypeScript/JavaScript**:
- Use TypeScript strict mode
- Prefer `const` over `let`, avoid `var`
- Use functional components (React)
- Prefer async/await over promises
- Use arrow functions for callbacks
- 2 spaces indentation
- Max line length: 100 characters
- Semicolons: yes (enforced by Prettier)

**React Components**:
```typescript
// Good: Functional component with TypeScript
interface PhotoUploadProps {
  onUpload: (file: File) => Promise<void>;
  maxSize?: number;
}

export const PhotoUpload: React.FC<PhotoUploadProps> = ({
  onUpload,
  maxSize = 10 * 1024 * 1024 // 10MB default
}) => {
  const handleDrop = async (files: File[]) => {
    if (files[0].size > maxSize) {
      throw new Error('File too large');
    }
    await onUpload(files[0]);
  };

  return <Dropzone onDrop={handleDrop}>...</Dropzone>;
};
```

**Backend API Routes**:
```typescript
// Good: Express route with validation and error handling
router.post('/process',
  upload.single('image'),
  validateRequest(processImageSchema),
  async (req, res, next) => {
    try {
      const { holiday } = req.body;
      const image = req.file;

      const result = await imageProcessingService.processImage(
        image,
        holiday
      );

      res.json({ success: true, imageUrl: result.url });
    } catch (error) {
      next(error); // Let error middleware handle it
    }
  }
);
```

### Naming Conventions

- **Files**:
  - Components: `PascalCase.tsx` (e.g., `PhotoUpload.tsx`)
  - Utilities: `camelCase.ts` (e.g., `imageUtils.ts`)
  - Hooks: `use*.ts` (e.g., `useImageUpload.ts`)
  - API routes: `kebab-case.ts` (e.g., `process-image.ts`)
- **Variables**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Types/Interfaces**: `PascalCase` with `I` prefix for interfaces (e.g., `IUser`, `PhotoMetadata`)
- **Classes**: `PascalCase`
- **Functions**: `camelCase`, verb-first (e.g., `processImage`, `validateFile`)

### File Organization

**Component Structure**:
```
PhotoUpload/
├── PhotoUpload.tsx           # Main component
├── PhotoUpload.test.tsx      # Component tests
├── PhotoUpload.module.css    # Component styles (if not using Tailwind)
├── usePhotoUpload.ts         # Component-specific hook
└── index.ts                  # Barrel export
```

**Feature Structure**:
```
features/
└── image-processing/
    ├── components/           # Feature-specific components
    ├── hooks/                # Feature-specific hooks
    ├── utils/                # Feature-specific utilities
    ├── api/                  # Feature-specific API calls
    └── types.ts              # Feature-specific types
```

### Import Order

```typescript
// 1. External dependencies
import React from 'react';
import { useRouter } from 'next/router';

// 2. Internal modules
import { Button } from '@/components/common';
import { useImageUpload } from '@/hooks';

// 3. Types
import type { Holiday, ProcessedImage } from '@/types';

// 4. Styles
import styles from './Component.module.css';
```

---

## Testing Strategy

### Testing Philosophy

- **Test critical paths**: Image upload, processing, error handling
- **Coverage target**: >80% for utils, services, API routes
- **Test behavior, not implementation**
- **Mock external APIs**: Don't call real AI APIs in tests
- **Fast tests**: Unit tests < 1s, E2E tests < 30s

### Test Types

1. **Unit Tests**: Utilities, services, hooks
2. **Integration Tests**: API endpoints, database operations
3. **Component Tests**: React component rendering and interactions
4. **E2E Tests**: Full user workflows (upload → process → download)
5. **Visual Regression**: Screenshot comparisons (future)

### Running Tests

```bash
# Run all tests
pnpm test

# Watch mode for development
pnpm test:watch

# Coverage report
pnpm test:coverage

# E2E tests
pnpm test:e2e

# Specific test file
pnpm test image-processing.test.ts
```

### Test Structure

**Unit Test Example**:
```typescript
// imageUtils.test.ts
import { describe, it, expect } from 'vitest';
import { validateImageFile, resizeImage } from './imageUtils';

describe('imageUtils', () => {
  describe('validateImageFile', () => {
    it('should accept valid JPEG files', () => {
      const file = new File([''], 'test.jpg', { type: 'image/jpeg' });
      expect(validateImageFile(file)).toBe(true);
    });

    it('should reject files larger than max size', () => {
      const largeFile = new File(['x'.repeat(11 * 1024 * 1024)], 'large.jpg', {
        type: 'image/jpeg'
      });
      expect(() => validateImageFile(largeFile, 10 * 1024 * 1024))
        .toThrow('File too large');
    });
  });
});
```

**API Test Example**:
```typescript
// process-image.test.ts
import { describe, it, expect, vi } from 'vitest';
import request from 'supertest';
import app from '../app';

describe('POST /api/process', () => {
  it('should process image successfully', async () => {
    const response = await request(app)
      .post('/api/process')
      .attach('image', 'test-fixtures/sample.jpg')
      .field('holiday', 'christmas')
      .expect(200);

    expect(response.body).toMatchObject({
      success: true,
      imageUrl: expect.stringContaining('https://'),
    });
  });

  it('should return 400 for invalid holiday', async () => {
    const response = await request(app)
      .post('/api/process')
      .attach('image', 'test-fixtures/sample.jpg')
      .field('holiday', 'invalid-holiday')
      .expect(400);

    expect(response.body.error).toBeDefined();
  });
});
```

---

## Architecture Patterns

### System Architecture

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Browser   │ ◄────── │   Next.js    │         │  AI Service │
│             │  HTTP   │   Frontend   │         │  (OpenAI/   │
│             │         │              │         │  Replicate) │
└─────────────┘         └──────────────┘         └─────────────┘
                               │                        ▲
                               │ API                    │
                               ▼                        │
                        ┌──────────────┐               │
                        │   Express    │───────────────┘
                        │   Backend    │    HTTP
                        │              │
                        └──────────────┘
                               │
                 ┌─────────────┼─────────────┐
                 ▼             ▼             ▼
          ┌──────────┐  ┌──────────┐  ┌──────────┐
          │ Storage  │  │  Redis   │  │ Postgres │
          │  (S3)    │  │  Cache   │  │   DB     │
          └──────────┘  └──────────┘  └──────────┘
```

### Design Patterns

**1. Service Layer Pattern**
```typescript
// services/imageProcessingService.ts
export class ImageProcessingService {
  constructor(
    private aiProvider: IAIProvider,
    private storage: IStorageProvider
  ) {}

  async processImage(
    image: Buffer,
    holiday: Holiday
  ): Promise<ProcessedImageResult> {
    // 1. Validate image
    await this.validateImage(image);

    // 2. Generate prompt based on holiday
    const prompt = this.generatePrompt(holiday);

    // 3. Call AI service
    const processed = await this.aiProvider.processImage(image, prompt);

    // 4. Store result
    const url = await this.storage.upload(processed);

    return { url, metadata: { holiday, timestamp: Date.now() } };
  }
}
```

**2. Provider Pattern (AI abstraction)**
```typescript
// Abstract provider interface
interface IAIProvider {
  processImage(image: Buffer, prompt: string): Promise<Buffer>;
}

// Concrete implementations
class OpenAIProvider implements IAIProvider {
  async processImage(image: Buffer, prompt: string): Promise<Buffer> {
    // OpenAI-specific logic
  }
}

class ReplicateProvider implements IAIProvider {
  async processImage(image: Buffer, prompt: string): Promise<Buffer> {
    // Replicate-specific logic
  }
}
```

**3. Factory Pattern (Holiday configurations)**
```typescript
class HolidayConfigFactory {
  static getConfig(holiday: Holiday): HolidayConfig {
    const configs: Record<Holiday, HolidayConfig> = {
      christmas: {
        keywords: ['santa', 'snow', 'christmas tree', 'festive'],
        colorPalette: ['#C41E3A', '#165B33', '#FFFFFF'],
        style: 'warm and cozy',
      },
      halloween: {
        keywords: ['pumpkin', 'spooky', 'dark', 'mysterious'],
        colorPalette: ['#FF6600', '#000000', '#8B4513'],
        style: 'dark and spooky',
      },
      // ... other holidays
    };

    return configs[holiday];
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
                                     AI Processing            Storage Upload
                                     (DALL-E/SD)                 (S3/R2)
                                            │                       │
                                            └───────────┬───────────┘
                                                        ▼
                                                  Return URL
                                                        ▼
                                                Frontend Display
```

**Error Handling Flow**:
```
Error occurs → Service catches → Log to Sentry →
Format user-friendly message → Return to client → Display to user
```

---

## Common Tasks

### Adding a New Holiday

1. **Update types** (`shared/types/holiday.ts`):
```typescript
export type Holiday =
  | 'christmas'
  | 'easter'
  | 'new-holiday'; // Add here
```

2. **Add configuration** (`backend/src/config/holidays.ts`):
```typescript
export const HOLIDAY_CONFIGS = {
  'new-holiday': {
    name: 'New Holiday',
    keywords: ['keyword1', 'keyword2'],
    colorPalette: ['#COLOR1', '#COLOR2'],
    style: 'description of style',
    prompt: 'base prompt for AI',
  },
};
```

3. **Add UI assets** (`frontend/src/assets/holidays/new-holiday-icon.svg`)

4. **Update frontend** (`frontend/src/components/holidays/HolidaySelector.tsx`)

5. **Add tests** for new holiday configuration

6. **Update documentation** in README.md

### Adding a New AI Provider

1. **Create provider class** implementing `IAIProvider`
2. **Add provider config** to environment variables
3. **Update factory** to instantiate new provider
4. **Add integration tests**
5. **Document API requirements** and cost implications

### Image Upload Flow Implementation

1. **Frontend**: Handle file selection with validation
2. **Backend**: Receive multipart/form-data
3. **Process**: Validate, resize if needed, extract metadata
4. **Store**: Save to temporary storage
5. **Return**: Return upload ID to frontend

### Database Migrations

```bash
# Create new migration (when DB is added)
pnpm prisma migrate dev --name add_user_table

# Run migrations
pnpm prisma migrate deploy

# Reset database (development only)
pnpm prisma migrate reset
```

---

## Deployment

### Environments

1. **Development**: Local machine (`localhost:3000`, `localhost:8000`)
2. **Staging**: Pre-production testing (same config as production)
3. **Production**: Live environment

### Deployment Process

**Frontend (Vercel)**:
```bash
# Automatic deployment on push to main
# Manual deployment:
vercel --prod
```

**Backend (Railway/Render)**:
```bash
# Connect GitHub repo
# Auto-deploy on push to main
# Or use Docker:
docker build -t sellabrate-backend .
docker push <registry>/sellabrate-backend:latest
```

**Full Stack (Docker Compose)**:
```bash
# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

### Environment Configuration

**Production Checklist**:
- [ ] All API keys in environment variables (never in code)
- [ ] CORS configured for production domain only
- [ ] Rate limiting enabled
- [ ] Error tracking (Sentry) configured
- [ ] Monitoring and alerts set up
- [ ] Database backups automated
- [ ] SSL/TLS certificates valid
- [ ] CDN configured for static assets

---

## Troubleshooting

### Common Issues

**1. Image processing timeout**
```
Error: Processing timeout after 30s
Solution: Increase timeout in config, check AI API status, optimize image size
```

**2. Out of memory during processing**
```
Error: JavaScript heap out of memory
Solution: Increase Node.js memory limit: NODE_OPTIONS="--max-old-space-size=4096"
```

**3. CORS errors in development**
```
Error: CORS policy blocked
Solution: Check backend CORS config includes frontend URL
```

**4. File upload fails**
```
Error: Multer error: File too large
Solution: Check MAX_FILE_SIZE env var matches frontend validation
```

### Debug Techniques

1. **Backend debugging**:
```bash
# Enable debug logging
DEBUG=* pnpm dev:backend

# Use Node.js inspector
node --inspect src/index.ts
```

2. **Frontend debugging**:
```bash
# React DevTools in browser
# Check Network tab for API calls
# Console.log in development only
```

3. **Image processing debugging**:
```typescript
// Log image metadata
console.log('Image metadata:', {
  format: metadata.format,
  size: metadata.size,
  dimensions: `${metadata.width}x${metadata.height}`,
});
```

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
8. **Security First**: Watch for security vulnerabilities

### Project-Specific Guidelines

**Image Processing**:
- Always validate file size and type before processing
- Use Sharp for image manipulation (fastest in Node.js)
- Handle errors gracefully (AI API failures, timeouts)
- Never expose raw error messages to users
- Log all processing attempts for debugging

**AI Integration**:
- Mock AI responses in tests (don't call real APIs)
- Handle rate limits from AI providers
- Cache results when possible
- Monitor API costs
- Have fallback options if primary AI fails

**Security Considerations**:
- Validate all file uploads (type, size, content)
- Sanitize filenames before storage
- Use signed URLs for S3 access
- Implement rate limiting on all endpoints
- Never trust client-side validation alone

### Code Review Checklist (Project-Specific)

Before committing code, verify:

- [ ] Image validation implemented (size, type, dimensions)
- [ ] Error handling for AI API failures
- [ ] Rate limiting tested
- [ ] No API keys in code (use env vars)
- [ ] File cleanup after processing (no temp file leaks)
- [ ] TypeScript types defined for all functions
- [ ] Tests added for new functionality
- [ ] No console.log in production code
- [ ] Performance impact considered (image size limits)
- [ ] User-facing error messages are helpful

### When to Ask for Clarification

- **AI Provider Choice**: OpenAI vs Replicate vs custom model
- **Image Processing Approach**: Style transfer vs inpainting vs generation
- **Storage Strategy**: S3 vs Cloudflare R2 vs local
- **Pricing Model**: Free tier limits, paid features
- **Privacy Concerns**: Image retention policy, user data
- **Holiday Additions**: Cultural sensitivity, target markets

---

## Project-Specific Notes

### Domain Knowledge

**Holiday Image Aesthetics**:
- Christmas: Warm reds/greens, snow, Santa, cozy feeling
- Easter: Pastel colors, eggs, bunnies, spring vibes
- Halloween: Orange/black, spooky but not scary, pumpkins
- Valentine's: Red/pink, hearts, romantic atmosphere
- New Year: Gold/silver, fireworks, celebration energy

**Image Processing Constraints**:
- Max input size: 10MB (configurable)
- Supported formats: JPEG, PNG, WEBP
- Output format: JPEG (smaller size) or PNG (transparency)
- Processing time target: < 10 seconds
- Resolution: Maintain original or max 2048px on longest side

### Business Rules

1. **Free Tier** (MVP):
   - Max 10 images per day per IP
   - Watermark on processed images
   - Standard quality processing

2. **Paid Tier** (Future):
   - Unlimited processing
   - No watermark
   - High quality processing
   - Batch processing
   - Custom branding

3. **Content Policy**:
   - No inappropriate content (violence, nudity)
   - Must comply with AI provider's terms of service
   - User owns rights to processed images

### Integration Points

**Current**:
- AI Provider API (OpenAI/Replicate)
- Storage Provider (AWS S3/Cloudflare R2)

**Planned**:
- Payment Processing (Stripe)
- Email Service (SendGrid for notifications)
- Social Media APIs (Instagram, Facebook for sharing)
- Analytics (PostHog/Plausible)

### Known Limitations

1. **Processing Time**: AI generation can take 5-15s depending on provider
2. **Quality Variance**: AI results may vary, need human review for QA
3. **Cost**: Each AI API call costs money, need to monitor usage
4. **Rate Limits**: AI providers have rate limits, need queuing system
5. **Image Quality**: Very low quality inputs produce poor outputs

---

## Resources

### Documentation
- [Project README](./README.md)
- [API Documentation](./docs/api/README.md)
- [Architecture Decision Records](./docs/architecture/README.md)

### External Resources
- [OpenAI Image Generation API](https://platform.openai.com/docs/guides/images)
- [Replicate Image Models](https://replicate.com/collections/text-to-image)
- [Sharp Documentation](https://sharp.pixelplumbing.com/)
- [Next.js Image Optimization](https://nextjs.org/docs/api-reference/next/image)

### AI Prompt Engineering
- Christmas: "festive holiday scene with Santa, snow, Christmas tree, warm lighting"
- Easter: "spring Easter scene with colorful eggs, bunnies, pastel flowers"
- Halloween: "spooky Halloween atmosphere with pumpkins, autumn leaves, mysterious lighting"

---

## Changelog

### 2025-11-16
- Initial CLAUDE.md created with full project specification
- Defined architecture for holiday photo processing application
- Established technology stack and coding conventions
- Created comprehensive guidelines for AI assistants
- Documented initial supported holidays and features

---

## Notes for Future Updates

As the project evolves, keep this document updated with:

1. **AI Provider Decisions** - Document which providers work best for each holiday
2. **Performance Metrics** - Track processing times, costs, success rates
3. **New Holidays** - Add configurations and learnings for new holidays
4. **User Feedback** - Document common user requests and pain points
5. **Cost Analysis** - Track AI API costs and optimization strategies
6. **Quality Issues** - Document cases where AI produces poor results
7. **Security Incidents** - Learn from any security issues encountered

**Remember**: This document is most valuable when kept up-to-date. Update it as the project evolves!
