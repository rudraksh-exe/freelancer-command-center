# Freelancer Command Center — Structured Planning Document

> **Status:** Pre-Development Planning  
> **Date:** 2026-03-14  
> **Tech Stack:** Next.js · Node.js · PostgreSQL/SQLite  
> **Spec Reference:** [freelancer_command_center_spec.md](file:///A:/freelancers%20dashboard/freelancer_command_center_spec.md)

---

## 1. Project Understanding

**Freelancer Command Center** is a SaaS-style productivity dashboard that consolidates the fragmented toolset freelancers typically rely on (spreadsheets, email, multiple apps) into a single, unified platform.

### Problem Statement

Solo freelancers (developers, designers, video editors, consultants) currently manage their business across disconnected tools for client communication, project tracking, time logging, invoicing, and payments. This fragmentation leads to lost hours, missed deadlines, and revenue leakage.

### Solution

A full-stack web application that models the **complete freelance work lifecycle**:

```
Client → Project → Tasks → Work Hours → Invoice → Payment
```

The platform provides structured CRUD workflows for each stage, a real-time timer, financial summaries, and an analytics dashboard that turns raw data into actionable business insights.

### Portfolio Significance

This project demonstrates full-stack architecture, relational data modeling, dashboard/reporting design, and SaaS product thinking — all highly valued in professional portfolios.

---

## 2. Scope Definition

### In Scope (MVP)

| Area | Deliverables |
|---|---|
| **Authentication** | User registration, login, session management |
| **Clients** | CRUD, archiving, project history |
| **Projects** | CRUD, status tracking, budget, deadlines |
| **Tasks** | CRUD, priority/status, deadline tracking, overdue alerts |
| **Time Tracking** | Start/pause/stop timer, manual entry, time logs |
| **Finance** | Invoice CRUD, status lifecycle, revenue summaries |
| **Dashboard** | Widget-based overview (active projects, hours, revenue, deadlines) |
| **Activity Timeline** | Chronological log of recent changes |
| **Notifications** | In-app alerts for deadlines, overdue tasks, unpaid invoices |
| **Search & Filtering** | Cross-entity search with status/date/priority/client filters |

### Out of Scope (v1)

| Feature | Reason |
|---|---|
| Team collaboration | Multi-user adds auth complexity; solo focus first |
| File uploads / contract storage | Requires object storage infrastructure |
| Recurring invoices | Scheduling logic deferred to v2 |
| Payment gateway integration | Third-party dependency; deferred |
| Email notifications | Requires email service; in-app only for v1 |
| Mobile-native app | Responsive web first; native later |

---

## 3. Feature Categorization

### 🔴 Core (Must-Have — MVP Blockers)

These features define the minimum usable product. Without any one of them the application fails its core purpose.

| # | Feature | Rationale |
|---|---|---|
| 1 | User authentication & session | Security baseline; every other feature depends on user identity |
| 2 | Client CRUD + archive | Entry point to the entire workflow |
| 3 | Project CRUD + status lifecycle | Projects are the central organizational unit |
| 4 | Task CRUD + priority/status | Granular work tracking inside projects |
| 5 | Time tracker (start/pause/stop) | Core differentiator; freelancers bill by the hour |
| 6 | Manual time entry | Not all work is timed live |
| 7 | Invoice CRUD + status lifecycle | Revenue tracking is essential |
| 8 | Dashboard overview widgets | The "command center" itself |

### 🟡 Important (Should-Have — Strong Value-Add)

| # | Feature | Rationale |
|---|---|---|
| 9 | Activity timeline | Gives context on recent changes |
| 10 | In-app notifications | Prevents missed deadlines and overdue invoices |
| 11 | Search & filtering | Essential UX at scale (many clients/projects) |
| 12 | Finance dashboard (revenue charts) | Visual revenue insights elevate the product |
| 13 | Budget tracking on projects | Prevents scope creep and underbilling |
| 14 | Overdue task highlighting | Proactive deadline management |

### 🟢 Nice-to-Have (Could-Have — Polish & Delight)

| # | Feature | Rationale |
|---|---|---|
| 15 | Dark mode | Modern UX expectation |
| 16 | Data export (CSV/PDF) | Useful for bookkeeping and tax filing |
| 17 | Keyboard shortcuts | Power-user productivity |
| 18 | Onboarding tour | First-time user experience |
| 19 | Weekly/monthly email digest | Engagement loop (requires email infra) |
| 20 | Drag-and-drop task reordering | Visual task management (Kanban-style) |

---

## 4. User Flow

### 4.1 High-Level Application Flow

```mermaid
flowchart TD
    A[Landing / Login] --> B[Dashboard]
    B --> C[Clients]
    B --> D[Projects]
    B --> E[Tasks]
    B --> F[Time Tracking]
    B --> G[Finance / Invoices]
    B --> H[Activity Timeline]
    B --> I[Notifications]

    C -->|Select Client| D
    D -->|Select Project| E
    E -->|Select Task| F
    D --> G
```

### 4.2 Core User Journeys

**Journey 1 — Onboarding a New Client**
1. User logs in → Dashboard
2. Navigates to **Clients → Add Client**
3. Fills in client details (name, company, email, phone, billing address, notes, contract start date)
4. Saves → Client appears in the client list
5. From the client view → **Create Project** for this client

**Journey 2 — Daily Work Session**
1. User opens Dashboard → sees today's pending tasks and deadlines
2. Selects a task → clicks **Start Timer**
3. Works on the task; pauses/resumes as needed
4. Clicks **Stop Timer** → time log is recorded
5. Marks task as complete if finished
6. Dashboard widgets update automatically (hours today, weekly summary)

**Journey 3 — Invoicing a Completed Project**
1. User navigates to **Finance → Create Invoice**
2. Selects a client and project
3. Enters invoice amount (optionally derived from logged hours × hourly rate)
4. Sets issue date and due date → saves as **Draft**
5. Marks invoice as **Sent** when delivered to client
6. Marks as **Paid** when payment is received
7. Dashboard revenue widget updates

**Journey 4 — Weekly Review**
1. User opens Dashboard → reviews weekly hours summary widget
2. Checks **Overdue Tasks** alert / notification badge
3. Navigates to tasks → filters by overdue
4. Reschedules or completes outstanding items
5. Checks **Outstanding Invoices** widget → follows up on unpaid invoices

---

## 5. System Components

### 5.1 Architecture Overview

```mermaid
graph TB
    subgraph Frontend["Frontend — Next.js"]
        UI[React Components]
        Pages[App Router / Pages]
        State[Client State Management]
        API_Client[API Client Layer]
    end

    subgraph Backend["Backend — Node.js"]
        Router[Express / Next API Routes]
        Auth[Auth Middleware]
        Controllers[Route Controllers]
        Services[Business Logic / Services]
        Validators[Input Validation]
    end

    subgraph Database["Database — PostgreSQL / SQLite"]
        ORM["ORM — Prisma / Drizzle"]
        DB[(Database)]
    end

    UI --> Pages --> API_Client
    API_Client -->|HTTP / REST| Router
    Router --> Auth --> Controllers --> Services --> Validators
    Services --> ORM --> DB
```

### 5.2 Frontend Components

| Component Group | Key Components |
|---|---|
| **Layout** | Sidebar, TopBar, PageWrapper, NotificationBell |
| **Dashboard** | StatCard, HoursChart, RevenueChart, DeadlineList, ActivityFeed |
| **Clients** | ClientList, ClientForm, ClientDetail, ProjectHistory |
| **Projects** | ProjectList, ProjectForm, ProjectDetail, BudgetTracker |
| **Tasks** | TaskList, TaskForm, TaskCard, PriorityBadge, StatusBadge |
| **Time Tracking** | TimerWidget, TimeLogTable, ManualEntryForm |
| **Finance** | InvoiceList, InvoiceForm, InvoiceDetail, RevenueStats |
| **Shared** | SearchBar, FilterPanel, Modal, ConfirmDialog, DataTable, EmptyState |

### 5.3 Backend API Structure

| Resource | Endpoints |
|---|---|
| **Auth** | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` |
| **Clients** | `GET /clients`, `POST /clients`, `GET /clients/:id`, `PUT /clients/:id`, `PATCH /clients/:id/archive` |
| **Projects** | `GET /projects`, `POST /projects`, `GET /projects/:id`, `PUT /projects/:id`, `PATCH /projects/:id/status` |
| **Tasks** | `GET /tasks`, `POST /tasks`, `GET /tasks/:id`, `PUT /tasks/:id`, `PATCH /tasks/:id/status` |
| **Time Logs** | `GET /timelogs`, `POST /timelogs`, `PUT /timelogs/:id`, `DELETE /timelogs/:id`, `POST /timelogs/timer/start`, `POST /timelogs/timer/stop` |
| **Invoices** | `GET /invoices`, `POST /invoices`, `GET /invoices/:id`, `PUT /invoices/:id`, `PATCH /invoices/:id/status` |
| **Dashboard** | `GET /dashboard/stats`, `GET /dashboard/activity` |
| **Search** | `GET /search?q=...&type=...&status=...&from=...&to=...` |

### 5.4 API Design Decisions

- **REST over GraphQL** — simpler for CRUD-heavy operations, easier to cache and debug.
- **Next.js API Routes vs. Separate Express Server** — recommended approach: use **Next.js Route Handlers** (`app/api/`) to keep deployment simple (single process). Fall back to a separate Express server only if complex middleware or WebSocket support is needed later.
- **Authentication** — JWT stored in HTTP-only cookies for session management. Middleware protects all API routes except auth endpoints.
- **Validation** — Use `zod` schemas for both frontend form validation and backend request validation (shared schemas).

---

## 6. Database Design Overview

### 6.1 Entity-Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ CLIENT : manages
    USER ||--o{ NOTIFICATION : receives
    CLIENT ||--o{ PROJECT : has
    CLIENT ||--o{ INVOICE : billed_via
    PROJECT ||--o{ TASK : contains
    PROJECT ||--o{ INVOICE : generates
    TASK ||--o{ TIME_LOG : tracked_by
    USER ||--o{ ACTIVITY_LOG : generates

    USER {
        uuid id PK
        string name
        string email UK
        string password_hash
        string timezone
        decimal default_hourly_rate
        timestamp created_at
        timestamp updated_at
    }

    CLIENT {
        uuid id PK
        uuid user_id FK
        string name
        string company
        string email
        string phone
        text notes
        text billing_address
        date contract_start_date
        boolean is_archived
        timestamp created_at
        timestamp updated_at
    }

    PROJECT {
        uuid id PK
        uuid client_id FK
        string name
        text description
        enum status
        decimal budget
        date deadline
        timestamp created_at
        timestamp updated_at
    }

    TASK {
        uuid id PK
        uuid project_id FK
        string title
        enum priority
        enum status
        date assigned_date
        date due_date
        integer sort_order
        timestamp created_at
        timestamp updated_at
    }

    TIME_LOG {
        uuid id PK
        uuid task_id FK
        timestamp start_time
        timestamp end_time
        decimal total_hours
        boolean is_manual
        text notes
        timestamp created_at
    }

    INVOICE {
        uuid id PK
        uuid client_id FK
        uuid project_id FK
        decimal amount
        enum status
        date issue_date
        date due_date
        text notes
        timestamp created_at
        timestamp updated_at
    }

    ACTIVITY_LOG {
        uuid id PK
        uuid user_id FK
        string entity_type
        uuid entity_id
        string action
        text details
        timestamp created_at
    }

    NOTIFICATION {
        uuid id PK
        uuid user_id FK
        string type
        string title
        text message
        boolean is_read
        timestamp created_at
    }
```

### 6.2 Key Design Decisions

| Decision | Rationale |
|---|---|
| **UUIDs as primary keys** | Avoids sequential ID guessing; safer for APIs |
| **`is_archived` soft-delete on clients** | Preserves invoice/project history |
| **`total_hours` stored + computed** | Avoids repeated computation; updated on save |
| **`sort_order` on tasks** | Enables drag-and-drop reordering later |
| **Separate `ACTIVITY_LOG` table** | Decouples audit trail from business entities |
| **`NOTIFICATION` table** | Supports in-app notification bell with read/unread state |
| **`is_manual` flag on time logs** | Distinguishes timer-based vs. manual entries for reporting |

### 6.3 Database Choice Recommendation

| Factor | PostgreSQL | SQLite |
|---|---|---|
| **Development simplicity** | Requires running server | File-based, zero-config |
| **Production readiness** | ✅ Fully production-ready | ⚠️ Limited concurrency |
| **Scalability** | ✅ Handles heavy load | ❌ Single-writer bottleneck |
| **Portfolio impression** | ✅ Industry standard | ⚠️ Looks like a prototype |

> **Recommendation:** Use **SQLite for local development** (fast iteration, no setup) and **PostgreSQL for staging/production**. An ORM like Prisma or Drizzle abstracts the difference, allowing easy switching via a connection string.

---

## 7. Potential Technical Challenges

| # | Challenge | Impact | Mitigation |
|---|---|---|---|
| 1 | **Real-time timer synchronization** — Timer state must persist across page navigations and survive browser refreshes | High | Store timer start time in DB on `start`; compute elapsed time client-side. On page load, fetch active timer and resume display. |
| 2 | **Dashboard query performance** — Aggregating stats across multiple tables (hours, revenue, tasks) can be slow | Medium | Use indexed views or materialized/cached aggregation queries. Consider a `dashboard_cache` table that updates on writes. |
| 3 | **Timezone handling** — Freelancers work across timezones; time logs and deadlines must be consistent | Medium | Store all timestamps in UTC. Convert to user's timezone on the frontend using their profile `timezone` field. |
| 4 | **Concurrent timer sessions** — User should only have one active timer at a time | Medium | Enforce single active timer via DB constraint + API validation. Auto-stop previous timer on new start. |
| 5 | **Invoice amount accuracy** — Floating-point arithmetic with currency | Medium | Use `decimal` types in DB. Use integer cents for calculations in JS (avoid IEEE 754 issues). |
| 6 | **Optimistic UI vs. data consistency** — Dashboard widgets may show stale data after mutations | Low | Use `SWR` or `React Query` with cache invalidation on mutations. Revalidate dashboard data on relevant writes. |
| 7 | **Search across entities** — Searching clients, projects, and tasks simultaneously | Low | Implement with `ILIKE` / `LIKE` queries filtered by entity type. Full-text search (pg_trgm or FTS5) can be added later if needed. |

---

## 8. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Scope creep** — The feature set is broad; adding "just one more thing" delays launch | High | High | Strictly follow the Core/Important/Nice-to-have tiers. Ship Core first, iterate. |
| **Timer edge cases** — Browser close, sleep mode, network loss during active timers | Medium | High | Persist timer state server-side. On reconnect, compute elapsed from stored `start_time`. Provide manual correction UI. |
| **Data model changes mid-development** — Discovering missing fields or relationships | Medium | Medium | Use an ORM with migrations (Prisma Migrate). Design flexibly with nullable fields and JSON columns where appropriate. |
| **Auth implementation complexity** — Session management, password hashing, CSRF, etc. | Medium | Medium | Use a proven library (NextAuth.js / Lucia) instead of rolling custom auth. |
| **UI/UX complexity** — Dashboard with many widgets, forms, and interactive elements | Medium | Medium | Use a component library (shadcn/ui or Radix) for consistent, accessible UI. Design system first, build components second. |
| **Performance at scale** — Large number of time logs, tasks, and invoices | Low | Medium | Paginate all list views. Add DB indexes on foreign keys and commonly queried columns (status, due_date, user_id). |
| **PostgreSQL vs. SQLite confusion** — Developing on SQLite but deploying to PostgreSQL can surface syntax differences | Low | Low | ORM abstracts SQL differences. Run integration tests against both engines in CI. |

---

## 9. Development Phases

### Phase 1 — Foundation & Auth (Week 1)
- [ ] Initialize Next.js project with TypeScript
- [ ] Set up linting, formatting, and project structure
- [ ] Configure ORM (Prisma or Drizzle) and database connection
- [ ] Define all database schemas and run initial migration
- [ ] Implement user registration and login
- [ ] Build auth middleware and session management
- [ ] Seed database with sample data for development
- [ ] Create app layout (sidebar, topbar, page wrapper)

### Phase 2 — Client Management (Week 2)
- [ ] Client list page with search and filtering
- [ ] Create / edit client form with validation
- [ ] Client detail page with project history
- [ ] Archive / unarchive functionality
- [ ] API endpoints: CRUD + archive

### Phase 3 — Project Management (Week 2–3)
- [ ] Project list page with status filters
- [ ] Create / edit project form (linked to client)
- [ ] Project detail page with tasks and budget tracker
- [ ] Status lifecycle (Active → Paused → Completed → Cancelled)
- [ ] API endpoints: CRUD + status update

### Phase 4 — Task System (Week 3)
- [ ] Task list within projects
- [ ] Create / edit task form with priority and due date
- [ ] Task status transitions (Todo → In Progress → Completed)
- [ ] Overdue task highlighting
- [ ] API endpoints: CRUD + status update

### Phase 5 — Time Tracking (Week 4)
- [ ] Timer widget (start / pause / stop)
- [ ] Timer persistence across page navigations
- [ ] Manual time entry form
- [ ] Time log table with daily/weekly views
- [ ] API endpoints: timer start/stop, CRUD for time logs

### Phase 6 — Finance & Invoicing (Week 4–5)
- [ ] Invoice list with status filters
- [ ] Create / edit invoice form
- [ ] Invoice status lifecycle (Draft → Sent → Paid → Overdue)
- [ ] Finance dashboard (total revenue, monthly revenue, outstanding)
- [ ] API endpoints: CRUD + status update

### Phase 7 — Dashboard & Polish (Week 5–6)
- [ ] Dashboard widgets (stats cards, charts, deadline list)
- [ ] Activity timeline
- [ ] In-app notification system
- [ ] Global search
- [ ] Responsive design pass
- [ ] Dark mode (if time permits)
- [ ] Final QA and bug fixes

---

## 10. Success Criteria

### Functional Criteria

| # | Criterion | Metric |
|---|---|---|
| 1 | A user can register, log in, and maintain a session | Auth flow works end-to-end |
| 2 | A user can create, view, edit, and archive clients | All CRUD operations succeed |
| 3 | A user can create projects linked to clients and track status | Projects reflect correct status at all times |
| 4 | A user can create tasks inside projects with priority and deadlines | Overdue tasks are visually flagged |
| 5 | A user can start/stop a timer and see logged hours | Timer persists across page navigations |
| 6 | A user can create invoices and track payment status | Invoice totals match logged work |
| 7 | The dashboard displays accurate, up-to-date stats | Widgets reflect real data within seconds of changes |
| 8 | A user can search across clients, projects, and tasks | Results appear within 500ms |

### Non-Functional Criteria

| # | Criterion | Metric |
|---|---|---|
| 1 | **Performance** | Dashboard loads in < 2 seconds; API responses < 300ms |
| 2 | **Responsiveness** | Usable on screens ≥ 768px wide |
| 3 | **Accessibility** | All interactive elements are keyboard-navigable |
| 4 | **Code Quality** | TypeScript strict mode, ESLint clean, consistent naming |
| 5 | **Data Integrity** | No orphaned records; cascading deletes/archives where appropriate |

---

## 11. Suggested Improvements to the Project Idea

The specification is solid and well-structured. Below are enhancements that would elevate it from a good portfolio piece to an **exceptional** one:

### 🏗️ Architecture Improvements

| # | Improvement | Benefit |
|---|---|---|
| 1 | **Add a `Tags` / `Labels` system** (many-to-many on projects & tasks) | Enables custom categorization beyond status/priority (e.g., "urgent", "retainer", "pro-bono") |
| 2 | **Add `Hourly Rate` per project** (overrides user default) | Different clients pay different rates; essential for accurate revenue calculations |
| 3 | **Add `Currency` field** on invoices and user profile | Freelancers often work with international clients |
| 4 | **Introduce `Contacts` under clients** | Real-world clients have multiple stakeholders (PM, billing, tech lead) |
| 5 | **Add `Notes` / `Comments` on projects and tasks** | Provides context history without needing external tools |

### 📊 Analytics Enhancements

| # | Improvement | Benefit |
|---|---|---|
| 6 | **Client profitability report** — revenue vs. hours per client | Helps freelancers identify their most and least profitable clients |
| 7 | **Utilization rate widget** — billable hours / available hours | Key freelancer KPI; shows if they're over- or under-booked |
| 8 | **Revenue forecasting** — based on active projects and pipeline | Predict upcoming months' income from open invoices and project budgets |
| 9 | **Time distribution chart** — breakdown by client/project over time | Visualizes where time is being spent; reveals hidden time sinks |

### 🎨 UX Enhancements

| # | Improvement | Benefit |
|---|---|---|
| 10 | **Kanban board view for tasks** (drag-and-drop columns) | Visual alternative to table view; intuitive status transitions |
| 11 | **Quick actions from dashboard** — "Start timer on...", "Create invoice for..." | Reduces navigation friction for common actions |
| 12 | **Recurring projects / retainer tracking** | Many freelancers have monthly retainers; auto-create invoices |
| 13 | **Goal setting** — monthly revenue target, weekly hours target | Gamifies productivity and gives freelancers benchmarks |
| 14 | **Calendar view** for deadlines and tasks | Familiar mental model for scheduling |

### 🔐 Production-Readiness

| # | Improvement | Benefit |
|---|---|---|
| 15 | **Rate limiting on API** | Prevents abuse; demonstrates security awareness |
| 16 | **Input sanitization & CSRF protection** | Essential for any production app |
| 17 | **Audit log with IP and user-agent** | Useful for security and debugging |
| 18 | **Automated database backups** | Data protection; demonstrates ops maturity |

---

> **Next Step:** Review and approve this planning document, then proceed to Phase 1 — Foundation & Auth.
