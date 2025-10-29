# Overview

This project is a comprehensive SaaS application designed for AI onboarding services, specifically tailored for WhatsApp AI implementations. It offers a complete workflow for clients to submit business information and requirements, while administrators manage AI configuration and deliver platform credentials. The application aims to provide a modern, responsive user experience and robust backend capabilities.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript.
- **UI Components**: shadcn/ui library built on Radix UI primitives.
- **Styling**: TailwindCSS with custom CSS variables, supporting light and dark modes.
- **State Management**: TanStack Query for server state management and caching.
- **Routing**: Wouter for client-side routing.
- **Form Handling**: React Hook Form with Zod validation.
- **Progressive Web App**: Full PWA implementation with service worker and offline capabilities.

## Backend Architecture
- **Runtime**: Node.js with Express.
- **Database**: PostgreSQL with Drizzle ORM.
- **Authentication**: JWT-based authentication with bcrypt for password hashing.
- **File Storage**: Supabase Storage integration for document uploads.
- **Session Management**: Express sessions with PostgreSQL session store.
- **API Design**: RESTful endpoints with role-based access control (admin/client roles).

## Database Design
- **Users Table**: Stores user credentials and role information (admin/client).
- **Onboarding Info Table**: Contains client business information, AI requirements, and project status.
- **Credentials Table**: Stores AI platform access credentials.
- **File Metadata**: JSON storage for uploaded document information.
- **Status Tracking**: Enum-based status system (waiting_data, in_progress, completed).

## Authentication & Authorization
- **JWT Token System**: Utilizes httpOnly cookies for `auth_token` and `refresh_token`.
- **Security**: Tokens are stored in secure httpOnly cookies, inaccessible to JavaScript.
- **Frontend**: `apiRequest()` uses `credentials: "include"` for automatic cookie transmission.
- **Backend**: `authenticateToken` middleware checks cookies first.
- **Role-Based Access**: Middleware-enforced separation between admin and client capabilities.
- **Route Protection**: Frontend and backend route guards based on authentication and user roles.
- **Token Management**: Includes an automatic blacklist service for logout and token rotation.
- **Simplified Role System**: The system now exclusively uses two roles: 'admin' and 'client'.

## Development Architecture
- **Build System**: Vite for fast development and optimized production builds.
- **TypeScript Configuration**: Shared types between frontend and backend via a shared schema.
- **Code Organization**: Modular structure with clear separation of concerns.

# External Dependencies

## Core Infrastructure
- **Neon Database**: PostgreSQL hosting service.
- **Supabase**: Used for file storage.
- **Drizzle ORM**: Type-safe database operations with PostgreSQL dialect.

## Frontend Libraries
- **Radix UI**: Headless UI components.
- **TanStack Query**: Server state management.
- **React Hook Form**: Form state management and validation.
- **Zod**: Runtime type validation.
- **Wouter**: Lightweight routing library.
- **Date-fns**: Date manipulation utilities.

## UI & Styling
- **TailwindCSS**: Utility-first CSS framework.
- **Lucide React**: Icon library.
- **Class Variance Authority**: Component variant management.
- **CLSX/TWMerge**: Conditional class name utilities.

## Backend Dependencies
- **Express**: Node.js web application framework.
- **JWT**: JSON Web Token implementation.
- **Bcrypt**: Password hashing.
- **Connect-pg-simple**: PostgreSQL session store for Express.
- **CORS**: Cross-origin resource sharing middleware.