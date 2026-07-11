## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Users ["👥 Users"]
        U[👨‍🎓 Student]
        C[🏢 Company / Admin]
    end

    U -->|Login / Search / Apply| FE
    C -->|Post Internships / Manage Applications| FE

    subgraph Frontend ["⚡ Frontend — React + Vite"]
        FE[Web Application]
        H[🏠 Home Page]
        L[🔐 Login / Register]
        I[📋 Internship Listings]
        A[📝 Apply Internship]
        SD[🎓 Student Dashboard]
        CD[🏢 Company Dashboard]

        FE --> H
        FE --> L
        FE --> I
        FE --> A
        FE --> SD
        FE --> CD
    end

    FE -->|REST API<br/>Axios| BE

    subgraph Backend ["🖥️ Backend — Node.js + Express"]
        BE[Express Server]
        AUTH[🔒 Authentication]
        UC[👤 User Controller]
        IC[📄 Internship Controller]
        APC[📨 Application Controller]

        BE --> AUTH
        BE --> UC
        BE --> IC
        BE --> APC
    end

    BE -->|Mongoose ODM| DB

    subgraph Database ["🗄️ Database — MongoDB"]
        DB[(MongoDB)]
        USERS[(👤 Users)]
        COMP[(🏢 Companies)]
        INTERN[(📄 Internships)]
        APPS[(📨 Applications)]

        DB --> USERS
        DB --> COMP
        DB --> INTERN
        DB --> APPS
    end

    style Users fill:#1e293b,stroke:#475569,color:#e2e8f0
    style Frontend fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    style Backend fill:#0f172a,stroke:#4ade80,color:#e2e8f0
    style Database fill:#0f172a,stroke:#a78bfa,color:#e2e8f0
