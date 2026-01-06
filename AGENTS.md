# Agent Instructions - Link Shortener Project

⚠️ **CRITICAL REQUIREMENT**: Before generating ANY code, you MUST read the relevant documentation files in the `/docs` directory. This is non-negotiable. Failure to do so will result in code that violates project standards and conventions.

This file serves as the central hub for AI agents working on this Next.js Link Shortener project. All coding standards, architectural decisions, and development guidelines are documented in the `/docs` directory.

## Purpose

These instructions help AI coding assistants (LLMs) maintain consistency, follow best practices, and adhere to project-specific conventions when generating or modifying code.

## Quick Reference

- **Tech Stack**: Next.js 16, React 19, TypeScript, Drizzle ORM, Neon Database, Clerk Auth, Tailwind CSS 4
- **Architecture**: App Router, Server Components by default, Client Components when needed
- **Database**: PostgreSQL (Neon) with Drizzle ORM
- **Styling**: Tailwind CSS 4 with class-variance-authority for component variants
- **Authentication**: Clerk for user management

## Documentation Index

### Core Documentation

🚨 **MANDATORY**: You MUST read the relevant documentation file(s) from the `/docs` directory BEFORE writing ANY code. This is not optional. Each file contains critical project-specific conventions, patterns, and requirements that must be followed.

For detailed guidelines on specific topics, refer to the modular documentation in the `./docs` directory:

- **[Authentication](./docs/authentication.md)** - Clerk integration, route protection, and auth flows (READ BEFORE any auth-related code)
- **[UI Components](./docs/ui-components.md)** - shadcn/ui usage, component standards, and best practices (READ BEFORE creating/modifying components)

## Agent Workflow

### STEP 0: READ DOCUMENTATION FIRST (MANDATORY)

Before writing a single line of code:
1. Identify which topic area your task involves (auth, UI components, etc.)
2. Read the corresponding documentation file(s) in `/docs` completely
3. Understand the patterns, conventions, and requirements specified
4. Only then proceed with code generation

### Standard Workflow

When working on this project, agents must:

1. **READ RELEVANT DOCUMENTATION FIRST** - This is the FIRST step, not optional
2. **Follow the coding standards** defined in the documentation you just read
3. **Maintain consistency** with existing code patterns
4. **Update documentation** when introducing new patterns or conventions
5. **Test changes** appropriately before committing

## Key Principles

- **📖 Documentation-First**: ALWAYS read relevant `/docs` files BEFORE generating code - this is the #1 rule
- **Server-first**: Use Server Components by default, Client Components only when necessary
- **Type safety**: Leverage TypeScript strictly, avoid `any` types
- **Performance**: Optimize for Core Web Vitals and user experience
- **Accessibility**: Follow WCAG guidelines
- **Maintainability**: Write clean, self-documenting code

## Environment Variables

Required environment variables are documented in each relevant section. Always use `.env.local` for local development and never commit sensitive data.

## Getting Help

If patterns or conventions are unclear, reference:
- The existing codebase for examples
- Specific documentation in `/docs`
- Official framework documentation (Next.js, Drizzle, etc.)

---

**Last Updated**: January 5, 2026
**Version**: 1.0.0
