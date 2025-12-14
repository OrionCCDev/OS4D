# System Architecture Documentation

## Table of Contents
1. [High-Level Architecture](#high-level-architecture)
2. [Application Flow](#application-flow)
3. [Database Schema Overview](#database-schema-overview)
4. [Task Workflow System](#task-workflow-system)
5. [Email Management System](#email-management-system)
6. [Performance Evaluation Flow](#performance-evaluation-flow)
7. [Technology Stack](#technology-stack)

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
        Charts[Chart.js Visualizations]
    end

    subgraph "Presentation Layer"
        Blade[Blade Templates]
        Alpine[Alpine.js]
        Assets[CSS/JS Assets]
    end

    subgraph "Application Layer"
        Routes[Routes]
        Middleware[Middleware Layer]
        Controllers[Controllers]
        Requests[Form Requests]
    end

    subgraph "Business Logic Layer"
        Services[Service Classes<br/>22+ Services]
        Jobs[Queue Jobs]
        Commands[Artisan Commands<br/>25+ Commands]
    end

    subgraph "Data Layer"
        Models[Eloquent Models]
        Cache[(Cache<br/>Database/Redis)]
        Database[(MySQL Database)]
    end

    subgraph "External Services"
        Gmail[Gmail OAuth API]
        SMTP[SMTP Server]
        Cron[Cron Jobs]
    end

    Browser --> Blade
    Charts --> Browser
    Blade --> Alpine
    Blade --> Routes
    Routes --> Middleware
    Middleware --> Controllers
    Controllers --> Requests
    Controllers --> Services
    Services --> Models
    Services --> Jobs
    Services --> Cache
    Models --> Database
    Jobs --> Gmail
    Jobs --> SMTP
    Commands --> Services
    Cron --> Commands
```

---

## Application Flow

### User Request Flow

```mermaid
sequenceDiagram
    participant User
    participant Route
    participant Middleware
    participant Controller
    participant Service
    participant Cache
    participant Database
    participant View

    User->>Route: HTTP Request
    Route->>Middleware: Authenticate & Authorize
    Middleware->>Controller: Process Request
    Controller->>Service: Business Logic
    Service->>Cache: Check Cache
    alt Cache Hit
        Cache-->>Service: Return Cached Data
    else Cache Miss
        Service->>Database: Query Data
        Database-->>Service: Return Data
        Service->>Cache: Store in Cache
    end
    Service-->>Controller: Return Result
    Controller->>View: Render Blade Template
    View-->>User: HTML Response
```

---

## Database Schema Overview

### Core Tables Relationships

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ TASKS : "assigned to"
    USERS ||--o{ TASKS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ TASK_HISTORIES : creates

    PROJECTS ||--o{ TASKS : contains
    PROJECTS ||--o{ FOLDERS : contains
    PROJECTS }o--o{ USERS : "has members"
    PROJECTS }o--|| PROJECT_MANAGERS : "managed by"

    TASKS ||--o{ TASK_ATTACHMENTS : has
    TASKS ||--o{ TASK_HISTORIES : tracks
    TASKS ||--o{ TASK_NOTIFICATIONS : generates
    TASKS }o--|| FOLDERS : "organized in"

    FOLDERS ||--o{ FILES : contains

    USERS ||--o{ ROLES : has
    ROLES ||--o{ PERMISSIONS : has

    USERS {
        int id PK
        string name
        string email
        string role
        string gmail_access_token
        timestamp deactivated_at
    }

    PROJECTS {
        int id PK
        string name
        int owner_id FK
        int project_manager_id FK
        enum status
        timestamp created_at
    }

    TASKS {
        int id PK
        string title
        int project_id FK
        int assigned_to FK
        int created_by FK
        enum status
        enum priority
        int progress_percentage
        date due_date
        timestamp created_at
        timestamp deleted_at
    }

    TASK_HISTORIES {
        int id PK
        int task_id FK
        int user_id FK
        string action
        text old_value
        text new_value
        timestamp created_at
    }
```

---

## Task Workflow System

### 12-Stage Task Lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending: Task Created
    pending --> assigned: Manager Assigns
    assigned --> in_progress: User Starts Work
    in_progress --> submitted_for_review: User Submits

    submitted_for_review --> in_review: Manager Reviews
    submitted_for_review --> in_progress: Rejected

    in_review --> approved: Manager Approves
    in_review --> in_progress: Needs Revision

    approved --> ready_for_email: Email Prepared
    ready_for_email --> awaiting_email_send: Email Ready
    awaiting_email_send --> on_client_consultant_review: Email Sent

    on_client_consultant_review --> completed: Reply Received & Approved
    on_client_consultant_review --> in_progress: Client Requests Changes

    completed --> [*]

    note right of pending
        Initial state when
        task is created
    end note

    note right of on_client_consultant_review
        Automatic email monitoring
        via cron jobs (every 2-5 min)
    end note

    note right of completed
        Performance metrics
        calculated automatically
    end note
```

### Task Processing Flow

```mermaid
flowchart TD
    A[Task Created] --> B{Assigned?}
    B -->|No| C[Pending State]
    B -->|Yes| D[Assigned State]

    D --> E[User Starts Work]
    E --> F[In Progress]

    F --> G{Work Complete?}
    G -->|No| F
    G -->|Yes| H[Submit for Review]

    H --> I{Manager Review}
    I -->|Reject| F
    I -->|Approve| J[Approved]

    J --> K[Prepare Email]
    K --> L{Email Type?}

    L -->|SMTP| M[Send via SMTP]
    L -->|Gmail OAuth| N[Send via Gmail API]

    M --> O[Email Sent]
    N --> O

    O --> P[On Client Review]
    P --> Q[Cron: Monitor for Reply]

    Q --> R{Reply Received?}
    R -->|No| Q
    R -->|Yes| S{Client Approved?}

    S -->|No| F
    S -->|Yes| T[Task Completed]

    T --> U[Update Performance Metrics]
    U --> V[Send Notifications]
    V --> W[End]
```

---

## Email Management System

### Email Sending & Tracking Flow

```mermaid
sequenceDiagram
    participant User
    participant Controller
    participant EmailService
    participant GmailOAuth
    participant SMTP
    participant Queue
    participant Database
    participant Cron
    participant Gmail

    User->>Controller: Prepare Email for Task
    Controller->>EmailService: Create Email Request

    alt User has Gmail OAuth
        EmailService->>GmailOAuth: Check Token Validity
        GmailOAuth-->>EmailService: Token Valid
        EmailService->>Queue: Dispatch SendTaskEmailJob
        Queue->>GmailOAuth: Send via Gmail API
        GmailOAuth->>Gmail: Send Email
        Gmail-->>GmailOAuth: Success
    else Use SMTP
        EmailService->>Queue: Dispatch SendTaskEmailJob
        Queue->>SMTP: Send via SMTP
        SMTP-->>Queue: Success
    end

    Queue->>Database: Log Email Sent
    Queue->>Database: Update Task Status

    loop Every 2-5 minutes
        Cron->>Gmail: Fetch Emails
        Gmail-->>Cron: Return Messages
        Cron->>Database: Check for Replies
        Cron->>Database: Update Task if Reply Found
        Cron->>Controller: Notify Manager
    end
```

### Email Tracking Architecture

```mermaid
graph TB
    subgraph "Email Preparation"
        A[Task Ready for Email] --> B[Select Recipients]
        B --> C[Attach Required Files]
        C --> D[Choose Email Method]
    end

    subgraph "Sending Methods"
        D --> E[SMTP Transport]
        D --> F[Gmail OAuth Transport]
    end

    subgraph "Tracking System"
        E --> G[Email Sent Notification]
        F --> G
        G --> H[(Store in email_tracking table)]
        H --> I[Mark Email as Sent]
    end

    subgraph "Monitoring System"
        J[Cron: Every 2 min] --> K[Fetch Emails via Gmail API]
        K --> L{Reply Found?}
        L -->|Yes| M[Update Task Status]
        L -->|No| J
        M --> N[Notify Manager]
        N --> O[Update Task History]
    end

    I --> J
```

---

## Performance Evaluation Flow

### User Scoring System

```mermaid
flowchart TD
    A[Monthly Trigger] --> B[Fetch All Active Users]
    B --> C[For Each User]

    C --> D[Calculate Metrics]

    subgraph "Metrics Calculation"
        D --> E1[Completion Rate]
        D --> E2[Quality Score]
        D --> E3[Timeliness Score]
        D --> E4[Productivity Score]
    end

    E1 --> F[Combine Raw Scores]
    E2 --> F
    E3 --> F
    E4 --> F

    F --> G[Team Normalization]
    G --> H{Calculate Team Stats}
    H --> I[Mean Score]
    H --> J[Standard Deviation]

    I --> K[Normalize Individual Scores]
    J --> K

    K --> L[Apply Z-Score Transformation]
    L --> M[Convert to Letter Grade]

    M --> N{Grade Assignment}
    N -->|Z > 1.5| O[A+]
    N -->|Z > 1.0| P[A]
    N -->|Z > 0.5| Q[A-]
    N -->|Z > 0.0| R[B+]
    N -->|Z > -0.5| S[B]
    N -->|Z > -1.0| T[B-]
    N -->|else| U[C or lower]

    O --> V[Store in Database]
    P --> V
    Q --> V
    R --> V
    S --> V
    T --> V
    U --> V

    V --> W[Generate Reports]
    W --> X[Send Notifications]
    X --> Y[Update Dashboard]
```

### Evaluation Metrics Breakdown

```mermaid
pie title Performance Metrics Weightage
    "Completion Rate" : 25
    "Quality Score" : 30
    "Timeliness" : 25
    "Productivity" : 20
```

---

## Technology Stack

### Backend Architecture

```mermaid
graph LR
    subgraph "Framework"
        A[Laravel 11.x]
        B[PHP 8.3]
    end

    subgraph "Authentication"
        C[Laravel Breeze]
        D[Spatie Permissions]
    end

    subgraph "Business Logic"
        E[Service Classes]
        F[Repository Pattern]
        G[Queue Jobs]
        H[Artisan Commands]
    end

    subgraph "Data Layer"
        I[Eloquent ORM]
        J[MySQL]
        K[Database Cache]
        L[Redis Optional]
    end

    subgraph "Integrations"
        M[Gmail OAuth]
        N[DomPDF]
        O[Maatwebsite Excel]
        P[Spatie Media]
    end

    A --> C
    A --> E
    C --> D
    E --> G
    E --> H
    E --> I
    I --> J
    I --> K
    K --> L
    E --> M
    E --> N
    E --> O
    E --> P
```

### Frontend Architecture

```mermaid
graph TD
    subgraph "Templating"
        A[Blade Templates]
        B[Laravel Mix/Vite]
    end

    subgraph "JavaScript"
        C[Alpine.js]
        D[Chart.js]
        E[Vanilla JS]
    end

    subgraph "Styling"
        F[Bootstrap 5]
        G[Custom CSS]
    end

    subgraph "Assets"
        H[Public Directory]
        I[CDN Resources]
    end

    A --> C
    A --> F
    C --> D
    C --> E
    B --> H
    F --> G
```

---

## Caching Strategy

### Cache Layers

```mermaid
graph TB
    A[User Request] --> B{Cache Check}

    B -->|Hit| C[Return Cached Data]
    B -->|Miss| D[Query Database]

    D --> E[Transform Data]
    E --> F[Store in Cache]
    F --> G[Return Data]

    subgraph "Cache Keys"
        H[dashboard_user_{id}]
        I[metrics_user_{id}]
        J[notifications_user_{id}]
    end

    subgraph "Cache TTL"
        K[Dashboard: 2 min]
        L[Metrics: 5 min]
        M[Notifications: 1 min]
    end

    F --> H
    F --> I
    F --> J

    H --> K
    I --> L
    J --> M
```

---

## Queue Processing

### Job Queue Architecture

```mermaid
flowchart LR
    A[Application] -->|Dispatch| B[Queue]

    B --> C{Job Type}

    C -->|Email| D[SendTaskEmailJob]
    C -->|Notification| E[SendNotificationJob]
    C -->|Report| F[GenerateReportJob]

    D --> G[Gmail OAuth/SMTP]
    E --> H[Database Notification]
    F --> I[PDF/Excel Generation]

    subgraph "Retry Logic"
        J[Attempt 1]
        K[Wait 60s]
        L[Attempt 2]
        M[Wait 300s]
        N[Attempt 3]
        O[Wait 900s]
        P[Failed]
    end

    D --> J
    J -->|Fail| K
    K --> L
    L -->|Fail| M
    M --> N
    N -->|Fail| O
    O --> P

    P --> Q[Failed Jobs Table]
    Q --> R[Notify Admin]
```

---

## Security Layers

### Security Architecture

```mermaid
graph TB
    A[User Request] --> B[HTTPS/SSL]
    B --> C[CSRF Verification]
    C --> D[Authentication Check]
    D --> E[Authorization Check]
    E --> F[Input Validation]
    F --> G[XSS Protection]
    G --> H[SQL Injection Prevention]
    H --> I[Controller Action]

    subgraph "Authentication Layer"
        D --> J[Laravel Breeze]
        J --> K[Session Management]
        K --> L[Password Hashing]
    end

    subgraph "Authorization Layer"
        E --> M[Spatie Permissions]
        M --> N[Role-Based Access]
        N --> O[Policy Checks]
    end

    subgraph "Validation Layer"
        F --> P[Form Requests]
        P --> Q[Custom Rules]
        Q --> R[Type Validation]
    end

    subgraph "Data Protection"
        H --> S[Eloquent ORM]
        S --> T[Parameterized Queries]
        T --> U[Soft Deletes]
    end
```

---

## Deployment Architecture

### Production Environment

```mermaid
graph TB
    subgraph "Git Repository"
        A[GitHub/Git]
    end

    subgraph "CI/CD"
        B[Git Push]
        C[.cpanel.yml]
    end

    subgraph "cPanel Server"
        D[File Deployment]
        E[Laravel Application]
        F[MySQL Database]
        G[Queue Workers]
        H[Cron Jobs]
    end

    subgraph "External Services"
        I[Gmail API]
        J[SMTP Server]
    end

    subgraph "Monitoring"
        K[Laravel Logs]
        L[Email Tracking]
        M[Performance Metrics]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    E --> K
    E --> L
    E --> M
```

---

## Scalability Considerations

### Horizontal Scaling Potential

```mermaid
graph TB
    subgraph "Load Balancer"
        A[NGINX/Apache]
    end

    subgraph "Application Servers"
        B[Laravel App 1]
        C[Laravel App 2]
        D[Laravel App N]
    end

    subgraph "Shared Services"
        E[(MySQL Master)]
        F[(Redis Cache)]
        G[(Queue Database)]
    end

    subgraph "Background Workers"
        H[Queue Worker 1]
        I[Queue Worker 2]
        J[Queue Worker N]
    end

    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E

    B --> F
    C --> F
    D --> F

    B --> G
    C --> G
    D --> G

    G --> H
    G --> I
    G --> J
```

---

## Monitoring & Logging

### Logging Architecture

```mermaid
flowchart TD
    A[Application Events] --> B{Log Level}

    B -->|Error| C[Error Log]
    B -->|Warning| D[Warning Log]
    B -->|Info| E[Info Log]
    B -->|Debug| F[Debug Log]

    subgraph "Log Channels"
        C --> G[storage/logs/laravel.log]
        D --> G
        E --> G
        F --> G
    end

    subgraph "Custom Logs"
        H[Email Sending Log]
        I[Queue Job Log]
        J[Performance Log]
    end

    subgraph "Monitoring"
        K[Failed Jobs Table]
        L[Email Tracking Table]
        M[Task History Table]
    end

    A --> H
    A --> I
    A --> J

    H --> K
    I --> L
    J --> M
```

---

## Performance Optimization Architecture

### Before vs After Optimization

```mermaid
graph TB
    subgraph "Before Optimization"
        A1[Request] --> B1[150+ Queries]
        B1 --> C1[No Cache]
        C1 --> D1[No Indexes]
        D1 --> E1[15-30s Response]
    end

    subgraph "After Optimization"
        A2[Request] --> B2[10-15 Queries]
        B2 --> C2[Cache Layer]
        C2 --> D2[Database Indexes]
        D2 --> E2[Eager Loading]
        E2 --> F2[<3s Response]
    end

    subgraph "Optimization Techniques"
        G[Query Reduction]
        H[Caching Strategy]
        I[Index Optimization]
        J[Eager Loading]
    end

    E1 -.->|Applied| G
    G --> A2

    C1 -.->|Applied| H
    H --> C2

    D1 -.->|Applied| I
    I --> D2

    B1 -.->|Applied| J
    J --> E2
```

---

## Summary

This architecture provides:

✅ **Scalability** - Service layer, queue system, caching strategy
✅ **Performance** - 90% load time reduction through optimization
✅ **Security** - Multi-layer security with RBAC and validation
✅ **Reliability** - Retry logic, error handling, audit trails
✅ **Maintainability** - Clean architecture, documented code
✅ **Extensibility** - Service pattern, event-driven design

The system successfully handles 100+ concurrent users while maintaining <3s page load times through strategic caching, query optimization, and asynchronous processing.
