# AgentClinic Implementation Roadmap

## Phase 1: Domain Model (Types Only)

**Goal**: Define core domain types with no implementation

- [ ] Create `src/domain/Agent.ts` with Agent type
- [ ] Create `src/domain/Ailment.ts` with Ailment type
- [ ] Create `src/domain/Therapy.ts` with Therapy type
- [ ] Create `src/domain/Appointment.ts` with Appointment type
- [ ] Create `src/domain/index.ts` to export all types

**Deliverable**: TypeScript types compile with no errors

## Phase 2: Sample Data

**Goal**: Create fixtures for testing and development

- [ ] Create `src/fixtures/agents.ts` with 2-3 sample agents
- [ ] Create `src/fixtures/ailments.ts` with sample ailments
- [ ] Create `src/fixtures/therapies.ts` with sample therapies
- [ ] Link fixtures together (agents have ailments, etc.)

**Deliverable**: Can import and log sample data

## Phase 3: Express Setup

**Goal**: Minimal Express server that runs

- [ ] Install express and @types/express
- [ ] Create `src/server.ts` with basic Express app
- [ ] Add single GET `/health` endpoint returning `{ status: "ok" }`
- [ ] Add npm script to run server
- [ ] Test that server starts and responds

**Deliverable**: Server runs on localhost and responds to /health

## Phase 4: Agent Read API

**Goal**: Expose agents through REST endpoints

- [ ] Create `src/routes/agents.ts`
- [ ] Add GET `/api/agents` returning all sample agents
- [ ] Add GET `/api/agents/:id` returning single agent
- [ ] Mount routes in server.ts
- [ ] Test with curl or Postman

**Deliverable**: Can retrieve agents via HTTP

## Phase 5: Agent Ailments API

**Goal**: Expose agent ailments through nested routes

- [ ] Add GET `/api/agents/:id/ailments` returning agent's ailments
- [ ] Add GET `/api/ailments` returning all ailments
- [ ] Add GET `/api/ailments/:id` returning single ailment
- [ ] Test retrieving ailments

**Deliverable**: Can view which ailments affect which agents

## Phase 6: Therapy API

**Goal**: Expose available therapies

- [ ] Create `src/routes/therapies.ts`
- [ ] Add GET `/api/therapies` returning all therapies
- [ ] Add GET `/api/therapies/:id` returning single therapy
- [ ] Document which therapies treat which ailments
- [ ] Test retrieving therapies

**Deliverable**: Can browse available treatments

## Phase 7: In-Memory Store

**Goal**: Replace fixtures with mutable in-memory storage

- [ ] Create `src/store/AgentStore.ts` class
- [ ] Initialize with sample data
- [ ] Add methods: getAll(), getById(), create(), update(), delete()
- [ ] Update agent routes to use store instead of fixtures
- [ ] Test CRUD operations work in-memory

**Deliverable**: Can add/modify agents without persistence

## Phase 8: Appointment Creation API

**Goal**: Allow scheduling appointments

- [ ] Create `src/routes/appointments.ts`
- [ ] Add POST `/api/appointments` to create appointment
- [ ] Add GET `/api/appointments` to list all appointments
- [ ] Add GET `/api/agents/:id/appointments` for agent's appointments
- [ ] Validate appointment data (agent exists, therapy exists, etc.)
- [ ] Test creating and retrieving appointments

**Deliverable**: Can schedule therapy sessions for agents

## Phase 9: Error Handling

**Goal**: Graceful error responses

- [ ] Add 404 handler for unknown routes
- [ ] Add error middleware for catching errors
- [ ] Return proper HTTP status codes (400, 404, 500)
- [ ] Add validation errors for malformed requests
- [ ] Test error scenarios

**Deliverable**: API returns helpful errors instead of crashing

## Phase 10: Request Validation

**Goal**: Validate incoming data

- [ ] Install validation library (zod or similar)
- [ ] Create schemas for POST/PUT request bodies
- [ ] Add validation middleware
- [ ] Return clear validation error messages
- [ ] Test with invalid payloads

**Deliverable**: API rejects invalid data with helpful messages

## Future Phases (Not Yet Scheduled)

- Database integration (PostgreSQL or SQLite)
- Authentication and authorization
- Frontend dashboard
- Appointment scheduling logic (conflicts, availability)
- Agent status transitions
- Treatment progress tracking
- Reporting and analytics
- Deployment setup
