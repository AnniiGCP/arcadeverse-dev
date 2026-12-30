<div align="center">

# ArcadeVerse — Public Frontend Architectural Showcase

[![Live Deployment](https://img.shields.io/badge/Live%20Application-arcadeverse.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://arcadeverse.vercel.app)
[![React](https://img.shields.io/badge/React-18%2B-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**An independent analytics & gamification platform calculating Google Cloud Arcade points, tracking cohort milestones, and projecting swag tier readiness.**

[Explore Live Web App](https://arcadeverse.vercel.app) • [Architecture Overview](#system-architecture) • [Key Features](#key-features) • [Security & Privacy Notice](#security--confidentiality-notice)

</div>

---

<div align="center">
  <img src="./assets/readme-preview.png" alt="ArcadeVerse Dev — Frontend Architecture Showcase" width="100%" />
</div>

---

## 1. Executive Summary & Impact

**ArcadeVerse** was engineered to solve an active pain point for thousands of cloud enthusiasts and student facilitators in the **Google Cloud Arcade** and **Google Cloud Arcade Facilitator Program**. 

Participants earn digital badges across various tracks (Game Badges, Trivia Badges, Skill Badges, and Special Events). While Google Cloud Skills Boost public profiles list completions chronologically, they lack automated scoring calculations, cohort-specific date boundary validation, skill badge pair-matching, and milestone projection.

### Verified Production Metrics
- **5,486+** Unique Community Visitors Tracked
- **4,987+** Public Profiles Analyzed & Processed
- **100% Client Availability** via serverless edge routing

---

## 2. Problem Statement & Engineering Solution

### The Challenge
- **Manual Tabulation Overhead:** Learners previously tracked badge counts in manual spreadsheets or hand calculations.
- **Complex Multi-Variable Scoring:** Skill badges yield points only in pairs (0.5 pt each); cohort date windows enforce strict ingestion cutoffs; Facilitator milestones require compound badge thresholds (+5, +15, +25, +35 bonus points).
- **Miscalculated Swag Cutoffs:** Participants frequently misjudged point requirements for prize counters (Trooper, Ranger, Champion, and Legend tiers).

### The Solution
A high-performance full-stack web application that:
1. Takes a public Google Cloud Skills Boost profile URL.
2. Extracts, normalizes, and deduplicates earned credentials across cohorts.
3. Automatically computes current points, Facilitator milestones, and remaining badges needed for each swag tier.
4. Persists multi-profile comparisons in local browser state with zero required login credentials.

---

## 3. System Architecture

```mermaid
flowchart TD
    subgraph ClientLayer["Frontend Client (React + TypeScript)"]
        UI[Responsive SPA Dashboard]
        ProfileManager[Multi-Profile State Manager]
        SwagTracker[Swag Tier Projection Widget]
        Leaderboard[Community Leaderboard View]
    end

    subgraph EdgeLayer["Edge & Ingestion Gateway (Vercel Serverless)"]
        RateLimit[Sliding-Window Rate Limiter]
        Sanitizer[URL Validation & Input Sanitizer]
        EdgeRoutes["/api/analyze, /api/visitor, /api/feedback"]
    end

    subgraph CoreEngine["Scoring & Extraction Engine"]
        IngestionSvc[Profile Ingestion Service]
        NormEngine[Badge Normalization & Deduplication]
        ScoringCore[Cohort Rules & Milestone Calculator]
    end

    subgraph StorageLayer["Data & Persistence Layer"]
        LocalCache[(Client LocalStorage: arcadeverse_profiles)]
        MongoAnalytics[(Aggregated Community Analytics & Metrics)]
    end

    UI --> RateLimit --> Sanitizer --> EdgeRoutes
    EdgeRoutes --> IngestionSvc --> NormEngine --> ScoringCore
    ScoringCore --> UI
    UI <--> LocalCache
    EdgeRoutes <--> MongoAnalytics
```

---

## 4. Key Architectural Highlights

| Subsystem | Implementation Details |
| :--- | :--- |
| **Frontend Architecture** | Built with **React 18+**, **TypeScript**, and **Tailwind CSS**. Optimized using route-level code splitting (`React.lazy`), memoized derivation hooks (`useMemo`), and responsive dark-first surfaces. |
| **Edge API Layer** | Serverless functions deployed on **Vercel** with sliding-window rate limiters to prevent scraper denial-of-service and protect upstream rate caps. |
| **Data Ingestion** | Robust extraction routines handling dynamic profile markup variations, date threshold verification, and fuzzy badge title matching. |
| **State Persistence** | Multi-profile tracking persisted client-side in `localStorage` under `arcadeverse_profiles`, allowing users to monitor peer and cohort progress without accounts. |
| **Analytics Engine** | Atomic MongoDB `$inc` counters tracking global visitor reach, profiles analyzed, and user satisfaction metrics. |

---

## 5. Swag Tier Progression Model (2027)

```mermaid
graph LR
    Start([Enrolled Learner]) --> Trooper["Trooper Tier<br/>(50 Points)"]
    Trooper --> Ranger["Ranger Tier<br/>(75 Points)"]
    Ranger --> Champion["Champion Tier<br/>(95 Points)"]
    Champion --> Legend["Legend Tier<br/>(120 Points)"]
```

### Live 2027 Tools & Guides
- **Points Calculator & Tracker:** https://arcadeverse.vercel.app/
- **Facilitator Milestone Tracker:** https://arcadeverse.vercel.app/arcade-facilitator
- **2027 Point System Rules:** https://arcadeverse.vercel.app/resources/point-system
- **Swag Tiers & Prize Guide:** https://arcadeverse.vercel.app/resources/swag-tiers
- **Complete Google Cloud Arcade Guide:** https://arcadeverse.vercel.app/resources/google-cloud-arcade-complete-guide
- **Community Leaderboard:** https://arcadeverse.vercel.app/google-cloud-arcade-leaderboard
- **ArcadeVerse Chrome Extension:** https://arcadeverse.vercel.app/resources/chrome-extension
- **Latest Arcade Updates:** https://arcadeverse.vercel.app/updates

The application renders a visual progress bar indicating distance to each milestone, detailing the exact combination of Game, Trivia, and Skill Badges required to cross the next threshold.

---

## 6. Security & Confidentiality Notice

> [!IMPORTANT]
> **Showcase Scope & Proprietary Safeguards**  
> This repository contains the public frontend presentation architecture, UI components, and mock client interfaces. The production scraping logic, parsing regexes, internal scoring multipliers, and database infrastructure remain securely private in the original production repository.

---

## 7. Tech Stack Overview

- **Frontend:** React 18, TypeScript, Tailwind CSS, Lucide Icons, Framer Motion
- **Tooling:** Vite, Biome, PostCSS
- **Storage:** Client LocalStorage
- **Live Production:** Vercel Edge Network (`https://arcadeverse.vercel.app`)
