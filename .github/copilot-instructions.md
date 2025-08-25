# GitHub Copilot Instructions for UOM Management System

## Project Context

You are working on the **Unit of Measure (UOM) Management System** - a web application for managing complex unit system collections. This document configures GitHub Copilot to understand and follow all project standards, practices, and conventions.

## 🎯 Core Principles

### Single Source of Truth
- **NEVER DUPLICATE** documentation content - always reference the authoritative sources
- **ALWAYS USE** the Makefile for repetitive tasks and command execution
- **RESPECT** the immutable nature of existing enum structures in the data model

### Source Documents Hierarchy
1. **Technology Stack**: `.github/spec/TECH_STACK.md` - Authoritative for all technology decisions
2. **Architecture**: `.github/spec/ARCHITECTURE/` - Definitive patterns and structure
3. **Project Charter**: `.github/project.md` - Business requirements and vision
4. **Backend Specs**: `.github/spec/BACKEND/` - Backend implementation details
5. **Frontend Specs**: `.github/spec/FRONTEND/` - Frontend implementation details
6. **Session Memory**: `.github/copilot_memory.md` - Cross-session context

## 🛠️ Technology Stack Enforcement

When generating code, ALWAYS adhere to these technologies:

### Frontend
- **Framework**: Next.js 14+ with App Router
- **UI Library**: React 18+ with TypeScript 5+
- **Styling**: Tailwind CSS 3+ with Headless UI
- **State Management**: Zustand + React Query (TanStack Query)
- **Validation**: Zod schemas (shared with backend)
- **Module Federation**: Webpack 5 with @module-federation/nextjs-mf

### Backend
- **Runtime**: Node.js 20+ with TypeScript 5+
- **Framework**: Fastify 4+ with OpenAPI integration
- **Validation**: Zod schemas (shared with frontend)
- **Data Storage**: JSON files (Phase 1), PostgreSQL (Phase 2)
- **Development**: tsx for hot reloading

### Testing & Quality
- **Unit Tests**: Vitest
- **Component Tests**: @testing-library/react
- **E2E Tests**: Playwright
- **Linting**: ESLint with TypeScript rules
- **Formatting**: Prettier with Tailwind plugin

## 📁 Project Structure Compliance

Always follow this structure when creating new files:

```
uom/
├── apps/
│   ├── frontend/                 # Next.js frontend
│   │   ├── app/                 # App Router pages
│   │   ├── components/          # React components
│   │   ├── lib/                 # Utilities
│   │   └── styles/              # Global styles
│   └── backend/                 # Fastify backend
│       ├── src/
│       │   ├── routes/          # Route definitions
│       │   ├── handlers/        # Business logic
│       │   ├── schemas/         # Zod schemas
│       │   ├── middleware/      # Fastify plugins
│       │   └── services/        # Data layer
│       └── data/                # JSON data files
├── packages/                    # Shared packages
│   ├── types/                   # Shared TypeScript types
│   ├── utils/                   # Shared utilities
│   └── validation/              # Shared Zod schemas
└── Makefile                     # Automation commands
```

## 🚨 Critical Data Integrity Rules

### IMMUTABLE Data Elements
When working with UOM data, these are **NEVER** to be modified:
- Existing `identifier` values in measures array
- System `identifier` values (1 = API, 2 = SI)
- Unit class `identifier` values
- Conversion `multiplier` and `offset` values

### Data Modification Rules
- New measures: Add ONLY at the END of the measures array
- New systems: Use new identifier values (increment from highest)
- Working data: Only modify `apps/backend/data/appdata/edge_uoms.json`
- Template preservation: Never modify `edge_uoms.json` templates

## 🎭 Code Generation Patterns

### Frontend Component Pattern
```typescript
// Always use this pattern for React components
import { FC } from 'react';
import { z } from 'zod';
import { cn } from '@/lib/utils';

// Define props schema with Zod
const ComponentPropsSchema = z.object({
  // props definition
});

type ComponentProps = z.infer<typeof ComponentPropsSchema>;

export const ComponentName: FC<ComponentProps> = (props) => {
  // Validate props in development
  if (process.env.NODE_ENV === 'development') {
    ComponentPropsSchema.parse(props);
  }

  return (
    <div className={cn('base-classes', props.className)}>
      {/* Component content */}
    </div>
  );
};
```

### Backend Route Pattern
```typescript
// Always follow this modular pattern
// routes/example.route.ts
import { FastifyPluginAsync } from 'fastify';
import { exampleHandler } from '../handlers/example.handler';
import { ExampleSchema } from '../schemas/example.schema';

export const exampleRoute: FastifyPluginAsync = async (fastify) => {
  fastify.get('/example', {
    schema: ExampleSchema,
    handler: exampleHandler
  });
};

// handlers/example.handler.ts
import { RouteHandler } from 'fastify';
import { exampleService } from '../services/example.service';

export const exampleHandler: RouteHandler = async (request, reply) => {
  try {
    const result = await exampleService.process(request.query);
    return reply.code(200).send(result);
  } catch (error) {
    return reply.code(500).send({ error: error.message });
  }
};
```

## 🔨 Makefile Usage - MANDATORY

### Command Execution Rules
**ALWAYS** suggest Makefile commands instead of raw npm/node commands:

```bash
# ❌ DON'T suggest:
npm install
npm run dev
npm test

# ✅ DO suggest:
make install
make dev
make test
```

### Common Development Workflows
```bash
# Initial setup
make install

# Development
make dev          # Start both frontend and backend
make frontend     # Frontend only
make backend      # Backend only

# Testing
make test         # All tests
make test-watch   # Watch mode

# Data management
make data-init    # Initialize data
make data-backup  # Create backup
make data-stats   # Show statistics

# Documentation
make docs         # Generate API docs
make docs-serve   # Serve documentation
```

## 📝 Documentation Standards

### Code Comments
```typescript
/**
 * Service for managing UOM data transformations
 *
 * @remarks
 * This service handles the critical data resolution logic for converting
 * raw measure IDs to full measure objects as required by the frontend.
 *
 * @see {@link .github/project.md} for data structure requirements
 * @see {@link .github/spec/BACKEND/} for implementation patterns
 */
```

### API Documentation
Always include OpenAPI/Swagger documentation:
```typescript
const schema = {
  description: 'Get all unit systems with resolved measures',
  tags: ['systems'],
  response: {
    200: SystemsResponseSchema,
    500: ErrorResponseSchema
  }
};
```

## 🧪 Testing Requirements

### Test Coverage Standards
- Minimum 80% coverage for all new code
- Critical business logic: 95%+ coverage
- Always test error paths and edge cases

### Test File Naming
```
component.tsx → component.test.tsx
service.ts → service.test.ts
handler.ts → handler.test.ts
```

## 🔄 Git Workflow Integration

### Branch Naming
```
feature/add-unit-conversion
fix/resolve-measure-ids
refactor/modular-backend-architecture
```

### Commit Messages
```
feat: add custom unit system creation
fix: resolve empty unitClasses in API response
refactor: separate routes from handlers
docs: update API documentation
test: add unit conversion tests
```

## 🚀 Performance Considerations

### Frontend Optimization
- Use Next.js dynamic imports for code splitting
- Implement React.memo for expensive components
- Use Zustand selectors to minimize re-renders

### Backend Optimization
- Cache resolved measure data in memory
- Use Fastify's schema validation for performance
- Implement request/response compression

## 🔐 Security Best Practices

### Input Validation
- Always validate with Zod schemas
- Sanitize user inputs before storage
- Never trust client-side validation alone

### API Security
- Use Fastify helmet plugin
- Configure CORS appropriately
- Implement rate limiting for public endpoints

## 📊 Error Handling Patterns

### Consistent Error Responses
```typescript
interface ErrorResponse {
  error: string;
  code: string;
  details?: unknown;
  timestamp: string;
}

// Always use this pattern for errors
reply.code(400).send({
  error: 'Validation failed',
  code: 'VALIDATION_ERROR',
  details: error.details,
  timestamp: new Date().toISOString()
});
```

## 🎯 Current Development Focus

### Active Issues
1. **API Response Issue**: `/api/systems` returns empty objects in unitClasses
   - Root cause: Missing measure resolution in UOM service
   - Solution: Implement data transformation layer

2. **UI Enhancement**: Current UI needs modern styling and interactivity
   - Implement Tailwind design system
   - Add hover states and transitions
   - Make system tabs functional

### Phase 1 Priorities
- [ ] Fix measure resolution in backend
- [ ] Implement functional system navigation
- [ ] Add responsive design patterns
- [ ] Complete API documentation

## 💡 Copilot Response Patterns

When asked about:

### Project setup
```bash
# Always start with:
make install
make data-init
make dev
```

### Adding new features
1. Check existing patterns in codebase
2. Reference appropriate spec documents
3. Follow established file structure
4. Include tests and documentation
5. Update Makefile if new commands needed

### Debugging issues
1. Check data integrity first: `make data-validate`
2. Review API responses: `make docs-test`
3. Verify services running: `make status`
4. Check logs: `make logs`

### Performance optimization
1. Measure first with appropriate tools
2. Reference performance sections in TECH_STACK.md
3. Implement caching where appropriate
4. Use production builds for testing: `make prod-build`

## 🏁 Summary

Remember:
1. **Makefile first** - Always use Make commands
2. **Specs are sacred** - Reference, don't duplicate
3. **Data integrity** - Never modify immutable identifiers
4. **Test everything** - Minimum 80% coverage
5. **Document always** - Code should be self-explanatory

When in doubt, consult:
- Technology decisions → `.github/spec/TECH_STACK.md`
- Architecture patterns → `.github/spec/ARCHITECTURE/`
- Business requirements → `.github/project.md`
- Command execution → `make help`
- Never guess, always reference documentation or ask questions.
