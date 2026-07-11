# A2Z_INTERNSHIP_PLATFORM
CYBERWOLF HACKATHON 2026,TEAM MEMBERS : SWETHA K , SILAMBARASI A , SUVATHI P , YOGESHWARI S
flowchart TB

    U[👨‍🎓 Student]
    C[🏢 Company / Admin]

    U -->|Login / Search / Apply| FE
    C -->|Post Internships / Manage Applications| FE

    subgraph Frontend["React + Vite Frontend"]
        FE[Web Application]
        H[Home Page]
        L[Login / Register]
        I[Internship Listings]
        A[Apply Internship]
        SD[Student Dashboard]
        CD[Company Dashboard]

        FE --> H
        FE --> L
        FE --> I
        FE --> A
        FE --> SD
        FE --> CD
    end

    FE -->|REST API (Axios)| BE

    subgraph Backend["Node.js + Express Backend"]
        BE[Express Server]
        AUTH[Authentication]
        UC[User Controller]
        IC[Internship Controller]
        APC[Application Controller]

        BE --> AUTH
        BE --> UC
        BE --> IC
        BE --> APC
    end

    BE -->|Mongoose ODM| DB

    subgraph Database["MongoDB"]
        DB[(MongoDB Database)]
        USERS[(Users)]
        COMP[(Companies)]
        INTERN[(Internships)]
        APPS[(Applications)]

        DB --> USERS
        DB --> COMP
        DB --> INTERN
        DB --> APPS
    end
