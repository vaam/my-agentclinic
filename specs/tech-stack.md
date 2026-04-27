# AgentClinic Tech Stack

## Language

**TypeScript** - Primary language for all code
- Type safety for domain model
- Better IDE support and refactoring
- Self-documenting code

## Runtime

**Node.js** - JavaScript runtime
- Mature ecosystem
- Good TypeScript support
- Compatible with chosen framework

## Web Framework

**Express.js** - Backend framework
- Minimal and flexible
- Widely used with extensive community support
- Easy to get started quickly
- Good TypeScript integration
- Allows incremental complexity

## Frontend Strategy

**API-only initially** - No frontend framework yet
- Build backend API first
- Test with curl, Postman, or similar tools
- Defer UI decisions until API is stable
- Allows focus on domain model and business logic

## Database

**To be determined** - Deferred until needed
- Phase 1 uses in-memory data structures
- Will evaluate PostgreSQL, SQLite, or MongoDB later
- Migration strategy TBD

## Testing

**To be determined** - Will add as complexity grows
- Consider Jest or Vitest for unit tests
- Supertest for API integration tests

## Development Tools

- **TypeScript Compiler** - Already configured
- **ts-node** or **tsx** - For development
- **nodemon** - For auto-restart during development (optional)

## Deployment

**To be determined** - Deferred until API is ready
- Consider Vercel, Railway, Render, or similar platforms
- Docker containerization possible but not required initially
