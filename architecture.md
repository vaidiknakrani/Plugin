# MarketPulse — System Architecture

> **Project:** MarketPulse — AI-Powered B2B Sales & Marketing Intelligence Platform  
> **Application type:** B2B SaaS  
> **Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)  
> **Architecture style:** React single-page application + Express REST API + MongoDB document database  
> **Reference:** Project requirements in `PROJECT DOCUMENTATION.docx.pdf`

This document describes the planned architecture for the educational MarketPulse implementation. It follows the supplied project requirements; it does not claim that the application modules have already been implemented.

## 1. System overview

MarketPulse centralizes target-company information, contacts, sales leads, visitor activity, buying-intent scores, marketing campaigns, tasks, notifications, and analytics.

The system is organized into three primary application layers:

1. **Frontend — React.js:** user interface, navigation, forms, tables, dashboards, charts, and client-side route protection.
2. **Backend — Node.js + Express.js:** REST endpoints, authentication, role authorization, validation, business rules, intent scoring, analytics, and notification events.
3. **Database — MongoDB + Mongoose:** persistent application records, relationships through document references, validation, timestamps, and indexes.

A separate demonstration business website records visitor events and sends them to the MarketPulse backend. Socket.IO supports real-time notifications. AI-powered capabilities are optional extensions and are not required for the initial core implementation.

## 2. High-level architecture

```mermaid
flowchart TD
    U[Admin / Sales Manager / Sales Representative / Marketing Manager]
    UI[React.js Web Application]
    DEMO[Demonstration Business Website]
    API[Node.js + Express.js REST API]
    AUTH[Authentication and RBAC]
    MOD[Business Modules]
    SCORE[Buying Intent Scoring Engine]
    ANALYTICS[Analytics and Aggregation]
    SOCKET[Socket.IO Notification Service]
    DB[(MongoDB)]
    AI[Optional AI Extensions]

    U --> UI
    UI -->|HTTPS REST requests| API
    DEMO -->|Visitor activity events| API
    API --> AUTH
    AUTH --> MOD
    MOD --> DB
    MOD --> SCORE
    SCORE --> DB
    MOD --> ANALYTICS
    ANALYTICS --> DB
    MOD --> SOCKET
    SOCKET -->|Real-time updates| UI
    MOD -. optional integration .-> AI
    AI -.-> DB
```

## 3. Frontend architecture

**Technology:** React.js, JavaScript, HTML5, CSS3, Tailwind CSS or Bootstrap, React Router, Axios or Fetch API, and Recharts or Chart.js.

The frontend is responsible for rendering the application and communicating with the backend through REST APIs.

### Main page areas

| Page | Responsibility |
|---|---|
| Login / Register | User authentication |
| Dashboard | Business metrics and charts |
| Companies | Company listing, search, filters, sorting, pagination |
| Company Details | Company information and activity timeline |
| Contacts | Contact management |
| Leads | Lead pipeline and status management |
| Campaigns / Campaign Details | Campaign creation, targeting, and performance |
| Tasks | Follow-up task management |
| Notifications | Current and previous notifications |
| User Management | Admin user and role management |
| Profile | User profile and password management |

### Suggested frontend organization

The following is a suggested maintainable structure; directory names can be adapted during implementation.

```text
frontend/
└── src/
    ├── app/              # Application setup and routing
    ├── assets/           # Images, icons, and styles
    ├── components/       # Shared UI components
    ├── layouts/          # Application layouts
    ├── pages/            # Route-level pages
    ├── features/         # Companies, contacts, leads, campaigns, etc.
    ├── services/         # API client and endpoint functions
    ├── context/          # Shared authentication/application state
    ├── hooks/            # Reusable React hooks
    └── utils/            # Formatting and helper functions
```

**Frontend responsibilities**
- Use React Router for page navigation and protected routes.
- Show or hide navigation and actions according to the authenticated user's role.
- Validate forms for usability, while treating backend validation as authoritative.
- Call backend APIs through a shared Axios or Fetch client.
- Display loading states, success messages, and meaningful API errors.
- Use server-side search, filtering, sorting, and pagination for company and other large lists.
- Render dashboard charts from backend data rather than hardcoded values.

Frontend route protection improves the user experience; it is not a security boundary. The backend must authorize every protected operation.

## 4. Backend architecture

**Technology:** Node.js, Express.js, REST APIs, Mongoose, JWT, and bcrypt.

The Express application exposes REST endpoints under the `/api` prefix. Routes delegate to controllers; business rules belong in service modules so they can be reused and tested independently of HTTP handling.

### Suggested backend organization

```text
backend/
└── src/
    ├── config/           # Database and application configuration
    ├── models/           # Mongoose schemas
    ├── routes/           # Express route definitions
    ├── controllers/      # HTTP request/response handling
    ├── services/         # Business logic and workflows
    ├── middleware/       # Authentication, authorization, validation, errors
    ├── validators/       # Request validation rules
    ├── sockets/          # Socket.IO setup and event handling
    ├── utils/            # Shared helpers
    └── app.js            # Express application setup
```

### Request lifecycle

1. A browser or the demonstration website sends an HTTP request to an API endpoint.
2. Express routes the request to the relevant middleware and controller.
3. Authentication middleware verifies the user's JWT for protected routes.
4. Role-based authorization checks whether the user's role permits the requested operation.
5. Request validation checks input and identifiers.
6. The controller calls the appropriate service.
7. The service applies business rules and reads or writes data through Mongoose.
8. The API returns a consistent success or error response.

## 5. Authentication and authorization

The project requirements specify registration, login, logout, password hashing, JWT authentication, protected frontend routes, protected backend APIs, role-based authorization, profile management, and password changes.

### Authentication flow

```mermaid
sequenceDiagram
    actor User
    participant React as React Application
    participant API as Express API
    participant Auth as Auth Service
    participant DB as MongoDB

    User->>React: Submit login credentials
    React->>API: POST /api/auth/login
    API->>Auth: Validate credentials
    Auth->>DB: Find user by login identifier
    DB-->>Auth: User record and password hash
    Auth->>Auth: Compare password with bcrypt
    Auth->>Auth: Create signed JWT
    Auth-->>API: Authentication result
    API-->>React: Token/session result and safe user data
    React-->>User: Open permitted application pages
```

### Authorization roles

| Role | Main permissions described in the requirements |
|---|---|
| Admin | Manage users and roles; view companies, leads, campaigns, and application-wide analytics; manage settings |
| Sales Manager | View accounts, manage representatives, assign companies/leads, monitor conversion, and view sales analytics |
| Sales Representative | View assigned companies and leads, update lead status, record interactions, and manage follow-up tasks |
| Marketing Manager | Create campaigns, define audiences, select target companies, and view campaign analytics |

**Security rules**
- Store password hashes, never plaintext passwords.
- Verify JWTs on the backend for protected endpoints.
- Enforce role permissions in backend middleware or service-level authorization.
- Validate request data and MongoDB ObjectIds.
- Do not expose password hashes, tokens, or other sensitive fields in API responses.
- Keep JWT secrets, database credentials, and other secrets in environment variables; commit only a safe `.env.example`.
- Define the token delivery, storage, expiration, and logout/revocation strategy during implementation. The requirements specify JWT authentication but do not prescribe those implementation details.

## 6. Database architecture

MongoDB is the persistent data store, accessed through Mongoose models. The required collections are:

| Collection | Purpose | Important relationships |
|---|---|---|
| Users | Application users and roles | Referenced by assignments, ownership, and notifications |
| Companies | Target business accounts | Parent for contacts, leads, activities, and campaign associations |
| Contacts | People associated with companies | References a company |
| Leads | Sales opportunities | References a company, a contact, and an assigned user |
| Activities | Website activity records | References a company and/or visitor identity |
| Campaigns | Marketing campaigns | References the creator |
| CampaignAccounts | Companies associated with campaigns | References a campaign and a company |
| Tasks | Follow-up tasks | References an assignee and optionally a company or lead |
| Notifications | User notifications | References the recipient and relevant record where applicable |

### Relationship overview

```mermaid
erDiagram
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ CAMPAIGNS : creates
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : has
    COMPANIES ||--o{ ACTIVITIES : records
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : targeted_by
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : includes
    LEADS ||--o{ TASKS : follow_up
```

The diagram is a conceptual relationship guide. The actual Mongoose schemas should define the precise reference fields, required values, validation, timestamps, and indexes. The project requirements call for avoiding unnecessary duplication and using references where appropriate.

### Database design considerations
- Add timestamps to relevant schemas.
- Validate required fields and allowed status values.
- Index fields frequently used for lookup, filtering, sorting, and relationship queries.
- Use references for relationships such as a contact's company and a lead's company/contact/assignee.
- Use MongoDB aggregation pipelines for dashboard analytics.
- Apply server-side pagination to large result sets.

## 7. Core business modules and data flow

### 7.1 Company and account management
Users with the appropriate role can create, view, update, archive/delete, search, filter, sort, and paginate company records. Company information includes name, website, industry, location, employee count, annual revenue, size, status, intent score, and creation time.

### 7.2 Contact and lead management
A company can have multiple contacts. Leads are associated with companies and contacts, assigned to sales representatives, and moved through the required stages:

`New → Contacted → Qualified → Proposal → Negotiation → Converted`

A lead may also be marked `Lost`. Sales representatives manage assigned leads; sales managers can view leads across their teams.

### 7.3 Website activity tracking
The demonstration business website contains Home, Product, Pricing, About, and Contact pages, plus a brochure download option. It sends activity events to the backend.

An activity record should capture the company or associated visitor identifier, event type, visited page, timestamp, session identifier, and any relevant event metadata. For this educational project, visitor identity may be simulated or collected through a demonstration form; commercial-grade anonymous company identification is outside the stated requirement.

### 7.4 Buying intent scoring

The backend calculates the intent score when new activity is recorded.

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visits | +10 |

The final score is normalized to a maximum of 100.

| Score | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

The scoring engine must prevent accidental duplicate event processing, update the company's score, and expose the score and breakdown to the UI. Scoring logic belongs on the backend, not exclusively in React.

### 7.5 Campaign management
Marketing managers create campaigns and define target audiences using criteria such as industry, location, minimum intent score, and company size. Campaign-account associations identify the companies targeted by each campaign. Campaign analytics include targeted companies and contacts, enquiries, converted leads, and conversion rate. Email delivery and advertising integrations are not mandatory for the educational implementation.

### 7.6 Analytics dashboard
The backend supplies metrics such as total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate, and revenue pipeline. Required charts include leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies, and sales representative performance. Use MongoDB aggregation pipelines where appropriate.

### 7.7 Tasks and notifications
Users create and assign follow-up tasks, associate them with companies or leads, set due dates, and update task status. Notification records are persisted in MongoDB. Socket.IO delivers real-time notification updates to connected users.

Notification triggers include high-intent company identification, new lead assignment, approaching task due dates, lead status changes, and campaign target milestones.

## 8. API architecture

All application APIs are RESTful and use the `/api` prefix. The following endpoints are the initial reference from the project requirements; additional endpoints can be introduced as modules are implemented.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/users` | Get users |
| GET | `/api/companies` | List companies |
| POST | `/api/companies` | Create a company |
| GET | `/api/companies/:id` | Get company details |
| PUT | `/api/companies/:id` | Update a company |
| DELETE | `/api/companies/:id` | Delete a company |
| GET | `/api/contacts` | List contacts |
| POST | `/api/contacts` | Create a contact |
| GET | `/api/leads` | List leads |
| POST | `/api/leads` | Create a lead |
| PUT | `/api/leads/:id` | Update a lead |
| GET | `/api/activities` | List activities |
| POST | `/api/activities` | Record an activity |
| GET | `/api/campaigns` | List campaigns |
| POST | `/api/campaigns` | Create a campaign |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| GET | `/api/notifications` | List notifications |
| GET | `/api/analytics/dashboard` | Get dashboard analytics |

Protected endpoints must authenticate the caller and enforce role permissions. List endpoints should support appropriate server-side pagination, filtering, and sorting.

## 9. Key end-to-end workflows

### Visitor activity to prioritized account

```mermaid
sequenceDiagram
    participant Visitor
    participant Demo as Demo Website
    participant API as Express API
    participant DB as MongoDB
    participant Score as Intent Scoring Service
    participant Socket as Socket.IO
    participant UI as MarketPulse UI

    Visitor->>Demo: Visit page / download brochure / submit enquiry
    Demo->>API: POST /api/activities
    API->>API: Validate event and visitor/company association
    API->>DB: Save activity (avoid duplicate processing)
    API->>Score: Recalculate company intent
    Score->>DB: Update company score and classification
    opt High-intent event
        API->>DB: Save notification
        API->>Socket: Emit notification to authorized user(s)
        Socket-->>UI: Real-time notification
    end
    UI->>API: GET /api/companies and company details
    API->>DB: Read updated company and activity data
    DB-->>UI: Updated company score and activity timeline
```

### Lead-to-campaign workflow
1. An administrator adds potential customer companies and creates user accounts with roles.
2. Contacts are associated with companies.
3. Sales representatives manage assigned leads and record interactions.
4. Website activity is collected and buying intent is recalculated.
5. Marketing managers define campaign criteria and select matching companies.
6. Sales representatives receive notifications and manage follow-ups.
7. Managers review sales and marketing metrics in the dashboard.

## 10. Real-time notification architecture

Socket.IO is used for real-time notification delivery. MongoDB remains the persistent source for notification history.

1. A backend business event occurs (for example, a lead assignment or high-intent account).
2. The backend creates a notification record in MongoDB.
3. The Socket.IO layer emits an event to the intended authenticated user or authorized audience.
4. The React application receives the event and updates its notification UI.
5. On page load or reconnect, the frontend fetches stored notifications through `GET /api/notifications`.

Socket connections must be authenticated and must not allow users to subscribe to another user's private notifications.

## 11. Optional AI extensions

The project documentation identifies these as advanced optional extensions, not mandatory core modules:

- **AI-powered account summary:** summarize a company's activity history using an LLM.
- **AI sales assistant:** answer questions such as “Which companies should I contact today?” using account and activity data.
- **Natural language search:** translate natural-language company searches into validated search filters.
- **Advanced intent scoring:** consider activity frequency, recency, company size, previous interactions, and lead conversion history.
- **AI campaign generator:** generate campaign descriptions and marketing content.

These capabilities should be added behind backend services or API routes after the core MERN workflows are working. The primary application architecture remains MERN.

## 12. Cross-cutting requirements

### Security
- Password hashing with bcrypt and JWT-based authentication.
- Backend authorization for every protected resource and action.
- Backend request validation and safe error responses.
- Secrets kept in environment variables and excluded from Git.
- No sensitive information in API responses.

### Performance
- Server-side pagination for large datasets.
- Appropriate MongoDB indexes and aggregation queries.
- Avoid unnecessary API requests and React re-renders.
- Debounce search input where appropriate.

### Reliability and usability
- Consistent error handling for invalid requests, invalid ObjectIds, and missing records.
- Prevent unauthorized data modification.
- Provide loading indicators and meaningful success/failure messages.
- Responsive UI and consistent navigation.

## 13. Development sequence

The recommended implementation sequence follows the project milestones:

1. Requirement analysis, application workflow, UI wireframes, database design, and ER diagram.
2. React setup, navigation, layouts, dashboard UI, company pages, and reusable components.
3. Express server, MongoDB connection, Mongoose schemas, REST APIs, and CRUD operations.
4. Registration, login, JWT, password hashing, protected routes, and role-based access.
5. Contacts, leads, activity tracking, intent scoring, and campaigns.
6. Analytics dashboard, task management, notifications, and Socket.IO.
7. API/frontend testing, bug fixing, deployment, and final demonstration.

Use Postman to test APIs independently before frontend integration. Test authentication, authorization, CRUD workflows, activity recording, score calculations, campaign filtering, analytics, tasks, and notifications.

## 14. Deployment and configuration notes

The project requirements allow MongoDB Atlas or a local MongoDB installation. Keep deployment-specific configuration outside source code and provide a safe `.env.example` containing variable names and placeholder values only.

Typical configuration categories include:
- Application port.
- MongoDB connection string.
- JWT signing secret and token configuration.
- Frontend origin / CORS allowlist.
- Any optional AI provider configuration.

Do not commit real passwords, API keys, database credentials, or other secrets.

---

**Architecture status:** This is the planned system architecture derived from the supplied MarketPulse project requirements. Update this document as implementation decisions, actual folder structures, API contracts, and deployment details are finalized.