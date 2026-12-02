# Minseo Son

**Backend Engineering / Computer Systems / AI Research**

Computer Science and Engineering undergraduate at Ewha Womans University, Seoul, South Korea.

[Personal Website ↗](https://minseoooooo.github.io)

[Research](#research-experience) / [Experience](#professional-experience) / [Projects](#selected-projects) / [Technical Toolkit](#technical-toolkit) / [Research Interests](#what-i-want-to-explore-next)

## About Me

I have spent a year working as a backend engineering intern and am currently an undergraduate researcher at SMSLab. My interests lie at the intersection of software engineering, computer systems, and AI systems.

> **What I enjoy most about engineering is figuring out why a system behaves the way it does.**

I am particularly interested in hidden assumptions, unexpected interactions between components, and how to distinguish a plausible explanation from one supported by evidence.

## Research Experience

### Undergraduate Research Assistant | SMSLab, Ewha Womans University
*Sep 2026 – Present | Seoul, South Korea*

I work on integrating large language models (LLMs) into agent-based models (ABMs) for housing-market simulation. The research explores how LLM-driven household decisions can influence aggregate simulation outcomes.

- **Inference infrastructure:** Set up and operate GPU-based LLM inference servers using vLLM and integrate them with an existing simulation environment.
- **Simulation experiments:** Conduct simulation experiments using different LLMs and examine both individual household decisions and aggregate housing-market indicators.
- **Reproducibility:** Identified inconsistent vLLM versions across inference servers while documenting their configurations, prompting further investigation into experimental reproducibility and environment standardization.
- **System evaluation:** Explore how inference settings, model behavior, and experimental conditions may affect simulation results.

This work has led me to develop a particular interest in reproducibility and the evaluation of AI-enabled systems: how to isolate influential variables, design controlled comparisons, and determine whether observed differences are meaningful.

## Professional Experience

### Backend Engineering Intern
*Mar 2025 – Mar 2026 | 1 year*

Worked on the development and maintenance of an HR software product for one year, implementing backend features, investigating technical issues, and collaborating with frontend developers and other team members.

**Selected engineering experiences**

- **Database access optimization:** replaced repeated database queries inside a loop with batch retrieval. Used request-level query counts to verify the change without relying solely on reproducing production-scale traffic.
- **Concurrency and reliability:** investigated the interaction between parallel GPT API requests and a circuit breaker, and introduced explicit concurrency control to address the issue.
- **Requirements analysis:** identified an ambiguity in monthly recurring events (calendar date versus ordinal weekday) and proposed allowing users to choose between the two recurrence rules. The team adopted the proposal.
- **Feature development:** contributed to scheduling, caching, notification delivery, and AI-assisted review generation, alongside debugging and API coordination.

These experiences shaped my approach to engineering: identify the underlying assumption, narrow down the cause, and choose a verification method that directly tests the proposed explanation.

## Selected Projects

| Project | Engineering focus | Core technologies |
| --- | --- | --- |
| [FoodieBuddy](#foodiebuddy--multimodal-ai-and-backend-systems) | Multimodal AI, RAG, backend architecture | Spring Boot, FastAPI, GPT-4o |
| [Here&Hear](#herehear--real-time-location-based-messaging) | Real-time events, location-aware messaging | Spring Boot, SSE, Next.js |
| [EVERYHEALTH](#everyhealth--android-application-development) | Android, local data, API integration | Kotlin, Room, Retrofit |

### FoodieBuddy — Multimodal AI and Backend Systems
*2024 | Undergraduate Capstone Project | Team Leader & Backend Developer*

**Repositories:** [Project Overview](https://github.com/Powerful-Unicorn) | [Spring Boot Backend](https://github.com/Powerful-Unicorn/FoodieBuddy_Server) | [AI Chat Server](https://github.com/Powerful-Unicorn/FoodieBuddy_Server_Chat)

A Korean food discovery service for international users with dietary restrictions. FoodieBuddy combines multimodal conversational AI, ingredient retrieval, and personalized recommendations.

I was the team leader and contributed to both the Spring Boot application backend and the Python AI chat server.

**Recognition (2024):** Excellence Award, Computer Science Capstone Project, Ewha Womans University; Excellence Award (Korea Tourism Organization President’s Award), Korea Tourism Data Lab Use Case Competition.

**Technical highlights**

- **Dual-backend architecture:** Spring Boot for user profiles, dietary restrictions, bookmarks, and ratings; FastAPI for AI orchestration and conversational features, with a shared MySQL database.
- **Multimodal interaction:** WebSocket-based text and image exchange, GPT-4o for menu and dish analysis, and LangChain for multi-turn conversational context.
- **API-based retrieval-augmented generation (RAG):** normalize Korean dish names, query a public food ingredient API, parse XML ingredient records, and inject retrieved information into the LLM context without a vector database.
- **Recommendation prototype:** combines dietary profiles and a rating-based collaborative-filtering approach using cosine similarity with LLM-generated recommendations.
- **Deployment configuration:** Docker, GitHub Actions, Amazon EC2 and Amazon RDS.

---

### Here&Hear — Real-Time, Location-Based Messaging

**Repositories:** [Backend](https://github.com/minseoooooo/HEARO-BE) | [Frontend](https://github.com/minseoooooo/HEARO-FE)

A location-aware messaging prototype that connects text and voice messages with physical places.

**Technical highlights across the backend and frontend repositories**

- **Real-time backend:** Spring Boot backend with Server-Sent Events (SSE) for real-time delivery of nearby messages, including subscriber lifecycle management and geographic distance filtering using the Haversine formula.
- **Speech processing and storage:** Integration with OpenAI speech-to-text and text-to-speech APIs, Amazon S3 for audio storage, and presigned URLs for audio access.
- **Location-aware frontend:** Next.js and TypeScript frontend using browser geolocation, Kakao Maps, MediaRecorder, and an adjustable proximity-based listening radius.
- **Authentication and accessibility:** JWT authentication and BCrypt password hashing on the backend; adjustable text size and browser text-to-speech on the frontend.

> **Project status:** The repositories represent development snapshots of the prototype. End-to-end compatibility between the current frontend and backend versions has not been verified.

---

### EVERYHEALTH — Android Application Development
*2024 | Google Solution Challenge*

**Repositories:** [Android Repository](https://github.com/Solution-Challenge-HMH/every-health-android)

An Android application designed to support exercise discovery, personalized recommendations, and workout planning for people with physical disabilities.

**Technical highlights of the Android client**

- **Application architecture:** Kotlin and MVVM-style components using ViewModel, LiveData, Flow, and coroutines.
- **Local persistence:** Room and SQLite for local exercise and schedule management, with observable data access.
- **API integration and authentication:** Retrofit and OkHttp for backend integration, and Google Sign-In and Firebase Authentication for account access.
- **Workout features:** Calendar-based workout planning, exercise bookmarks, progress tracking, and a stopwatch.

## Technical Toolkit

| Area | Technologies |
| --- | --- |
| Programming | Java, Python, Kotlin, TypeScript |
| Backend & Data | Spring Boot, FastAPI, REST APIs, Spring Data JPA, MySQL |
| AI Systems | vLLM, LLM inference, GPT-4o, LangChain, API-based RAG |
| Real-Time Communication | WebSocket, Server-Sent Events |
| Infrastructure | Linux, Docker, AWS EC2, RDS, S3, GitHub Actions |
| Application Development | Android, Room, Retrofit, Next.js, React |

## What I Want to Explore Next

- How software and AI systems behave under different workloads, configurations, and environmental conditions.
- How experimental design and statistical reasoning can improve the evaluation of system behavior.
- How observability, distributed systems, and reliability engineering can help identify the causes of unexpected behavior.
- How to build software that people can rely on while making the limits of that reliability easier to understand.
