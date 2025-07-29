# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Package Manager
This project uses `npm` as the primary package manager. Lock files exist for multiple managers (bun.lock, pnpm-lock.yaml) but npm is the standard.

### Core Development Commands
- `npm run dev` - Start Next.js development server on http://localhost:3000
- `npm run build` - Build production application
- `npm start` - Start production server
- `npm run lint` - Run ESLint code linting

### Database Commands (Prisma)
- `npm run generate` - Generate Prisma client after schema changes
- `npm run migrate` - Create and apply new database migration
- `npm run migrate:deploy` - Deploy migrations to production
- `npm run migrate:status` - Check migration status
- `npm run migrate:reset` - Reset database and apply all migrations
- `npm run seed` - Seed database with initial data from prisma/seed-data/

### Testing
- Jest is configured for testing (see jest.config.js)
- No specific test command defined in package.json - use `npm test` or `npx jest`

### Email Development
- `npm run email` - Start email development server for React Email components

## Architecture Overview

### Technology Stack
- **Framework**: Next.js 13 (App Router) with TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: NextAuth.js with JWT strategy and credentials provider
- **Internationalization**: next-intl (English/French)
- **Styling**: Tailwind CSS with Radix UI components
- **State Management**: React Query (TanStack Query) for server state
- **Payment**: Paystack integration
- **Email**: React Email components with Resend

### Database Schema
The application centers around a book printing business with these core entities:
- **Users**: Clients, staff, publishers with role-based access control
- **Books**: Title, author, publisher information
- **Book_variant**: Specific printing configurations (paper type, size, binding, etc.)
- **Orders**: Customer orders linking to book variants with pricing details
- **Transactions**: Payment tracking (cash, card, online, transfer)
- **Temp_Book**: Temporary storage for price calculator data
- **Invoice**: Generated invoices for completed orders
- **Constants**: Configurable pricing parameters and business rules

### Role-Based Access Control (RBAC)
- **Roles**: owner, client, staff, publisher (defined in src/lib/rbac.ts)
- **Permissions**: Module-based with granular actions and resources
- **Claims**: User-role and user-permission assignments
- Authentication implemented via NextAuth with permission/role fetching

### Directory Structure
- `src/app/[locale]/` - Internationalized app router pages
  - `admin/` - Admin dashboard for managing books, users, orders, etc.
  - `user/` - User dashboard for clients and publishers
  - `price-calculator/` - Multi-step pricing calculator workflow
- `src/components/` - Reusable React components and UI elements
- `src/lib/` - Utility functions, Prisma client, calculations, session management
- `src/models/` - TypeScript interfaces and Zod validation schemas
- `prisma/` - Database schema, migrations, and seed data

### Key Business Logic
- **Pricing Calculator**: Complex cost calculation system in `src/lib/calculation-function.ts`
  - Handles paper types, book sizes, printing options (color/BW), binding, finishing
  - Different pricing for print-on-demand vs bulk orders
  - Service costs: layout, editing, proofreading, ISBN, cover design, illustrations
- **Order Management**: Multi-status workflow (work-in-progress → ready-to-print → completed)
- **Bulk Operations**: Excel import/export for books and book variants
- **Payment Integration**: Paystack webhook handling for payment verification

### Configuration Files
- **Next.js**: Configured with CORS headers, console log removal in production
- **Prisma**: PostgreSQL connection with comprehensive audit logging
- **Tailwind**: Extended with Radix UI integration
- **TypeScript**: Strict configuration with path mapping (@/* to ./src/*)

### Data Flow Patterns
1. **Price Calculator**: Temp_Book → Book_variant → Order → Transaction
2. **User Management**: Role assignment → Permission checking → Feature access
3. **Order Processing**: Creation → Payment → Print status updates → Completion
4. **Bulk Operations**: Excel upload → Data validation → Batch database operations

## Important Notes

### Development Workflow
- Always run `npm run generate` after modifying prisma/schema.prisma
- Use `npm run migrate` to create new database migrations
- Seed data is stored in prisma/seed-data/ directory
- Environment variables must include POSTGRES_URL for database connection

### Code Conventions
- TypeScript interfaces defined in src/models/models.ts
- API routes follow RESTful patterns in src/app/api/
- Components use Radix UI primitives with Tailwind styling
- Form validation uses react-hook-form with Zod schemas
- Database queries use Prisma client with proper error handling

### Security Considerations
- Credentials-based authentication with bcrypt password hashing
- Permission-based route protection in middleware
- SQL injection protection via Prisma ORM
- Environment variable usage for sensitive configuration