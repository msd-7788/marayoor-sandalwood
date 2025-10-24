# Marayoor Sandalwood Reserve Website

## Overview

This is a web application showcasing the Marayoor Sandalwood Reserve in Kerala, India - the country's last substantial natural reserve of Indian Sandalwood (Santalum album). The project is designed as an immersive, educational platform that transforms scientific content about sandalwood conservation into an engaging visual storytelling experience, drawing inspiration from National Geographic's long-form storytelling approach.

The application combines modern web technologies with thoughtful design principles to present complex ecological and scientific information in an accessible, visually appealing format that honors the cultural and ecological significance of the sandalwood reserve.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server, providing fast HMR (Hot Module Replacement)
- Wouter for lightweight client-side routing (alternative to React Router)
- Single-page application architecture with code splitting capabilities

**UI Component System**
- Shadcn/ui component library (New York style variant) built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Component aliases configured for clean imports (`@/components`, `@/lib`, `@/hooks`)
- Comprehensive set of pre-built components (accordion, dialog, carousel, charts, forms, etc.)

**Design System**
- Custom color palette using CSS variables with HSL values for easy theme manipulation
- Neutral base color scheme with support for light/dark modes
- Typography system using Google Fonts (Playfair Display, Inter, Space Mono)
- Responsive design with mobile-first approach using Tailwind breakpoints
- Custom spacing primitives and grid system defined in design guidelines

**State Management**
- TanStack Query (React Query) for server state management and data fetching
- Custom query client configuration with credential-based authentication support
- Toast notifications for user feedback using Radix UI Toast primitives

### Backend Architecture

**Server Framework**
- Express.js running on Node.js with ES Modules
- TypeScript for type safety across the backend
- Modular route registration system with separate routes file
- Development and production build scripts using esbuild for server bundling

**API Design**
- RESTful API architecture with `/api` prefix for all endpoints
- Request/response logging middleware for API routes
- JSON body parsing with raw body access for webhook support
- CORS and security headers handling

**Storage Layer**
- Abstract storage interface (`IStorage`) for CRUD operations
- In-memory storage implementation (`MemStorage`) as default
- Designed to be swapped with database-backed storage (PostgreSQL with Drizzle ORM)
- User authentication schema defined with Drizzle ORM and Zod validation

### Data Storage Solutions

**Database Configuration**
- Drizzle ORM configured for PostgreSQL dialect
- Neon Database serverless driver for PostgreSQL connections
- Schema-first approach with TypeScript type inference
- Migration system set up in `./migrations` directory
- Zod integration for runtime validation of database schemas

**Current Implementation**
- In-memory storage for development/demonstration
- Users table schema defined with UUID primary keys and unique username constraints
- Ready for PostgreSQL deployment with minimal code changes (swap storage implementation)

### Authentication & Authorization

**User Management**
- User schema with username/password fields
- UUID-based user identification
- Zod schema validation for user input
- Session management configured with connect-pg-simple (PostgreSQL session store ready)
- Cookie-based session authentication pattern

**Security Considerations**
- Password fields in schema (hashing implementation needed)
- Session store configured for production use
- Raw body access for webhook signature verification support

### External Dependencies

**UI & Component Libraries**
- Radix UI: Comprehensive set of unstyled, accessible component primitives (accordion, dialog, dropdown, popover, select, slider, tabs, toast, tooltip, etc.)
- Lucide React: Icon library for consistent iconography
- Embla Carousel: Touch-friendly carousel/slider component
- CMDK: Command palette component for keyboard navigation
- Vaul: Drawer component for mobile interfaces
- Class Variance Authority: Utility for managing component variants
- Tailwind Merge & CLSX: Utility functions for conditional className management

**Form Management**
- React Hook Form: Form state management and validation
- Hookform Resolvers: Integration layer for validation libraries
- Drizzle-Zod: Schema validation bridge between Drizzle ORM and Zod

**Data Fetching & State**
- TanStack React Query: Server state management, caching, and synchronization
- Custom fetch wrapper with error handling and credential management

**Development Tools**
- Replit-specific plugins: Runtime error overlay, cartographer, dev banner
- TypeScript with strict mode enabled
- PostCSS with Tailwind CSS and Autoprefixer

**Fonts & Assets**
- Google Fonts CDN: Playfair Display, Inter, Space Mono, DM Sans, Fira Code, Geist Mono, Architects Daughter
- Custom favicon and attached assets directory

**Database & ORM**
- Neon Database Serverless: PostgreSQL-compatible serverless database driver
- Drizzle ORM: TypeScript ORM with schema inference
- Drizzle Kit: Migration and schema management tools
- connect-pg-simple: PostgreSQL session store for Express sessions

**Utility Libraries**
- date-fns: Date manipulation and formatting
- nanoid: Unique ID generation for logging/tracking
- Source map support for debugging