# Order Management System

## Overview

This is a full-stack order management application built for tracking manufacturing orders and their dispatch statuses. The system provides comprehensive order lifecycle management with features for filtering, status tracking, and data visualization. It's designed for manufacturing businesses that need to monitor order fulfillment, lead times, and dispatch schedules.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**React SPA with TypeScript**: The client is built as a single-page application using React 18 with TypeScript for type safety. The application uses Vite as the build tool for fast development and optimized production builds.

**UI Component System**: Utilizes shadcn/ui components built on top of Radix UI primitives, providing a consistent and accessible design system. The components follow the "new-york" style variant with Tailwind CSS for styling.

**State Management**: Uses TanStack Query (React Query) for server state management, providing caching, background updates, and optimistic updates. Local state is managed with React hooks.

**Routing**: Implements client-side routing with Wouter, a lightweight routing library. Currently supports a dashboard view with extensibility for additional pages.

### Backend Architecture

**Express.js Server**: Node.js backend using Express with TypeScript, configured as an ES module. The server handles REST API endpoints and serves the React application in production.

**Layered Architecture**: 
- Routes layer handles HTTP requests and responses
- Storage layer abstracts data persistence operations
- Shared schema definitions ensure type consistency between frontend and backend

**Development Setup**: Uses tsx for TypeScript execution in development with hot reloading capabilities through Vite integration.

### Data Storage Solutions

**PostgreSQL with Drizzle ORM**: The application uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations. Database schema is defined in TypeScript with automatic type generation.

**Schema Design**: 
- Orders table stores main order information including dates, quantities, and customer details
- Dispatches table tracks multiple dispatch events per order with quantities and dates
- Foreign key relationships maintain data integrity between orders and dispatches

**Database Connection**: Uses @neondatabase/serverless for PostgreSQL connectivity, supporting both local development and cloud deployment.

### External Dependencies

**UI Framework**: 
- Radix UI for accessible component primitives
- Tailwind CSS for utility-first styling
- Lucide React for consistent iconography

**Data Management**:
- TanStack Query for server state management and caching
- React Hook Form with Zod validation for form handling
- date-fns for date manipulation and formatting

**Development Tools**:
- Vite for build tooling and development server
- TypeScript for type safety across the stack
- ESLint and Prettier for code quality (implied by setup)

**Database & ORM**:
- Drizzle ORM for type-safe database operations
- Drizzle Kit for schema management and migrations
- PostgreSQL as the primary database

**Additional Libraries**:
- Papa Parse for CSV import/export functionality
- Express session management with connect-pg-simple
- Multer for file upload handling
- Class Variance Authority for component variant management

The architecture follows modern full-stack practices with type safety throughout, efficient state management, and a component-based UI system. The separation of concerns allows for easy testing and maintenance while providing a scalable foundation for future feature additions.