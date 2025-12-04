# CLAUDE.md - AI Assistant Guide for Dubai Realtor Website

## Project Overview

This is a real estate website for Dubai properties. The project aims to showcase luxury properties, provide property search functionality, and connect potential buyers with real estate agents in Dubai.

## Repository Status

**Current State:** New repository - initial setup phase

## Project Structure (Recommended)

```
dubai-realtor-website/
├── src/                    # Source code
│   ├── components/         # Reusable UI components
│   ├── pages/              # Page components/routes
│   ├── services/           # API services and data fetching
│   ├── hooks/              # Custom React hooks
│   ├── utils/              # Utility functions
│   ├── styles/             # CSS/SCSS files
│   ├── types/              # TypeScript type definitions
│   └── assets/             # Images, fonts, icons
├── public/                 # Static assets
├── tests/                  # Test files
├── docs/                   # Documentation
├── .github/                # GitHub workflows and templates
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
├── .env.example            # Environment variables template
└── CLAUDE.md               # This file
```

## Development Guidelines

### Technology Stack (Recommended)

- **Framework:** Next.js or React with Vite
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS or CSS Modules
- **State Management:** React Context or Zustand
- **API:** RESTful or GraphQL
- **Testing:** Jest + React Testing Library

### Code Conventions

1. **File Naming:**
   - Components: PascalCase (e.g., `PropertyCard.tsx`)
   - Utilities: camelCase (e.g., `formatPrice.ts`)
   - Styles: kebab-case (e.g., `property-card.module.css`)

2. **Component Structure:**
   - Use functional components with hooks
   - Keep components small and focused
   - Extract reusable logic into custom hooks

3. **TypeScript:**
   - Always define explicit types for props and state
   - Avoid `any` type; use `unknown` when type is truly unknown
   - Use interfaces for object shapes, types for unions/primitives

4. **Imports Order:**
   ```typescript
   // 1. React/Next imports
   // 2. Third-party libraries
   // 3. Internal components
   // 4. Hooks and utilities
   // 5. Types
   // 6. Styles
   ```

### Git Workflow

1. **Branch Naming:**
   - Features: `feature/description`
   - Bugfixes: `fix/description`
   - AI sessions: `claude/session-id`

2. **Commit Messages:**
   - Use conventional commits: `type(scope): description`
   - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
   - Keep messages concise but descriptive

3. **Pull Requests:**
   - Include clear description of changes
   - Reference related issues
   - Ensure all tests pass

### Property Data Structure (Recommended Schema)

```typescript
interface Property {
  id: string;
  title: string;
  description: string;
  price: number;
  currency: 'AED' | 'USD';
  type: 'apartment' | 'villa' | 'penthouse' | 'townhouse' | 'land';
  status: 'for-sale' | 'for-rent' | 'sold' | 'rented';
  bedrooms: number;
  bathrooms: number;
  area: number; // in sq ft
  location: {
    address: string;
    area: string; // e.g., "Downtown Dubai", "Palm Jumeirah"
    city: string;
    coordinates?: {
      lat: number;
      lng: number;
    };
  };
  images: string[];
  features: string[];
  agent: {
    id: string;
    name: string;
    phone: string;
    email: string;
  };
  createdAt: string;
  updatedAt: string;
}
```

## Key Features to Implement

1. **Property Listings:** Searchable, filterable property grid
2. **Property Details:** Individual property pages with galleries
3. **Search & Filters:** By location, price, type, bedrooms
4. **Contact Forms:** Inquiry forms for each property
5. **Agent Profiles:** Agent listings and contact info
6. **Map Integration:** Property locations on interactive map
7. **Responsive Design:** Mobile-first approach

## Dubai-Specific Considerations

- **Currency:** Display prices in AED (with optional USD conversion)
- **Areas:** Include popular Dubai locations (Downtown, Marina, Palm Jumeirah, etc.)
- **Regulations:** RERA (Real Estate Regulatory Authority) compliance awareness
- **RTL Support:** Consider Arabic language support (right-to-left text)

## Environment Variables

```bash
# Example .env structure
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_GOOGLE_MAPS_KEY=
NEXT_PUBLIC_SITE_URL=
DATABASE_URL=
```

## Commands (To be set up)

```bash
# Development
npm run dev          # Start development server

# Building
npm run build        # Production build
npm run start        # Start production server

# Testing
npm run test         # Run tests
npm run test:watch   # Run tests in watch mode

# Linting
npm run lint         # Run ESLint
npm run lint:fix     # Fix linting issues
npm run format       # Format with Prettier
```

## AI Assistant Instructions

When working on this codebase:

1. **Read Before Modifying:** Always read existing files before making changes
2. **Follow Conventions:** Adhere to the coding standards defined above
3. **Keep It Simple:** Avoid over-engineering; make minimal necessary changes
4. **Security First:** Never commit secrets or sensitive data
5. **Test Changes:** Ensure new code doesn't break existing functionality
6. **Document:** Update this file when adding significant new patterns or conventions

## Known Patterns

*This section will be updated as the project develops*

## Dependencies

*To be added when package.json is created*

---

*Last updated: December 2024*
