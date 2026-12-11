# NuCliq — Backend Architecture

NuCliq's backend supported a cross-platform social networking application designed to deliver real-time social interactions, multimedia content sharing and personalized user experiences.

As co-founder and lead software engineer, I independently developed the backend infrastructure, API endpoints, database integrations and cloud services supporting the mobile and web applications.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Server-side application logic |
| Express.js | REST API development |
| Firebase Authentication | User authentication |
| Cloud Firestore | Data persistence and real-time synchronization |
| Google Cloud Platform | Cloud infrastructure |
| Cloud Functions | Serverless backend processing |
| Revenue Cat | Implemented mobile purchase integration |
| Cloud Functions | Payment integration under development |

## Core Functionality

- **Authentication:** User authentication and account management through Firebase.
- **Social interactions:** Backend operations supporting posts, likes, comments, replies, shares, reposts and mentions.
- **Multimedia content:** Backend processing supporting text, image and video content.
- **Profile management:** User profile updates and real-time data synchronization.
- **Notifications:** Event-driven notifications associated with social interactions.
- **Personalization:** Firestore-backed theme marketplace and wallpaper sharing functionality.

## Engineering Highlights

- Developed RESTful API endpoints using Node.js and Express.
- Implemented asynchronous backend operations and error handling.
- Integrated Cloud Firestore to support real-time application functionality.
- Utilized Google Cloud Functions for serverless backend processing.
- Designed backend functionality shared across mobile and web clients.

## Example API Endpoint

`POST /api/likePost`

Handles post interactions by updating the associated like records and triggering a notification for the post author.

## System Architecture
```mermaid
flowchart TD
    subgraph Clients["Client Applications"]
        M["Mobile — React Native / Expo"]
        W["Web — React"]
    end

    subgraph Backend["Backend API Layer"]
        API["Node.js / Express REST APIs"]
    end

    subgraph Features["Functional Domains"]
        S["Social Interactions"]
        P["Profile Management"]
        T["Theme Marketplace"]
        G["Groups — Cliqs"]
        I["Media Handling"]
        PAY["Payment Processing"]
    end

    subgraph Cloud["Cloud Infrastructure"]
        FS["Cloud Firestore"]
        CF["Cloud Functions"]
        ST["Firebase Storage"]
    end

    subgraph Payments["Payment Integrations"]
        RC["RevenueCat — Implemented on Mobile"]
        STR["Stripe — In Development"]
    end

    M --> API
    W --> API
    API --> S & P & T & G & PAY
    M --> I
    W --> I
    I --> ST
    S & P & T & G --> FS
    S & P & T & G --> CF
    PAY --> RC
    PAY -.-> STR

    classDef client fill:#172554,stroke:#60a5fa,color:#ffffff
    classDef backend fill:#312e81,stroke:#818cf8,color:#ffffff
    classDef feature fill:#1e293b,stroke:#64748b,color:#ffffff
    classDef cloud fill:#064e3b,stroke:#34d399,color:#ffffff
    classDef planned fill:#422006,stroke:#f59e0b,color:#ffffff,stroke-dasharray:5 5

    class M,W client
    class API backend
    class S,P,T,G,I,PAY feature
    class FS,CF,ST,RC cloud
    class STR planned
```

## Project Status

NuCliq was developed between October 2022 and January 2025 as an entrepreneurial software product.

This repository serves as a technical showcase documenting the project's engineering implementation and architecture. The original application source code remains private.
