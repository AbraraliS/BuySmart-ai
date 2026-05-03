# BuySmart AI

<div align="center">
  <img src="https://img.shields.io/badge/React-18-blue.svg" alt="React">
  <img src="https://img.shields.io/badge/Spring_Boot-3-brightgreen.svg" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Python-3.11-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/Gemini_AI-Enabled-orange.svg" alt="Gemini">
  <img src="https://img.shields.io/badge/Docker-Ready-blue.svg" alt="Docker">
</div>

---

## 1. Project Overview

**BuySmart AI** is an intelligent product analysis and recommendation platform designed to help consumers make data-driven purchasing decisions. By aggregating real-time product data (like reviews, pricing, and specifications) and leveraging advanced Generative AI (Google Gemini), the system evaluates products, highlights pros and cons, and assigns an objective "Buy Score."

**Problem It Solves:** Online shopping is plagued by fake reviews, information overload, and deceptive pricing. BuySmart AI cuts through the noise by providing an instant, objective, AI-driven summary of whether a product is actually worth buying.

**Target Users & Use Cases:**
- **Savvy Shoppers:** Users looking to validate a purchase before checkout.
- **Bargain Hunters:** Users tracking prices over time to find the best deal (via Wishlist price tracking).
- **Tech Enthusiasts:** Users who want detailed feature breakdowns without reading hundreds of reviews.

---

## 2. Core Concept & Design

### Main Idea
The core premise is an orchestrated pipeline: **Search -> Fetch Data -> Analyze -> Recommend**. Instead of building a monolithic application, BuySmart AI separates concerns. The heavy lifting of natural language processing is isolated in a dedicated Python microservice, while business logic, user management, and data orchestration remain in a robust Java Spring Boot backend. 

### Design Decisions & Trade-offs
- **Microservice Architecture over Monolith:** The AI logic is kept in a Python FastAPI service rather than integrating Java-based AI SDKs. *Trade-off:* Increases deployment complexity but allows the use of Python's superior AI/ML ecosystem.
- **Caching Strategy:** To avoid rate limits from RapidAPI and Gemini, raw product data is aggressively cached in the PostgreSQL database. *Trade-off:* Stale data might occur, requiring cache invalidation logic.
- **Local Fallback:** If the AI service goes down or rate limits are hit, the backend falls back to local Jsoup parsing. *Trade-off:* Less intelligent insights, but guarantees high availability.

---

## 3. Tech Stack

### Frontend
- **Framework:** React 18 with Vite and TypeScript (Fast HMR, strict typing).
- **Styling & UI:** TailwindCSS, Framer Motion (animations), Lucide React (icons).
- **Data Visualization:** Recharts (for price history and score visualizations).
- **Routing:** React Router DOM v7.

### Backend (Core API)
- **Framework:** Java 21 & Spring Boot 3.
- **Security:** Spring Security with stateless JWT Authentication.
- **Data Access:** Spring Data JPA / Hibernate.
- **Utilities:** Lombok (boilerplate reduction), Jsoup (HTML parsing fallback), Jackson (JSON processing).

### AI Analysis Service
- **Framework:** Python 3.11 with FastAPI and Uvicorn.
- **AI Integration:** `google-generativeai` (Google Gemini API).
- **Validation:** Pydantic (strict schema enforcement for AI prompts).

### Database & Infrastructure
- **Database:** PostgreSQL hosted on Supabase (using connection pooling).
- **Containerization:** Docker & Docker Compose (Multi-stage builds for all services).

---

## 4. Architecture Breakdown

### Folder Structure
```text
BuySmart-ai/
├── Backend/                 # Spring Boot Java Application
│   ├── src/main/java/com/...# Controllers, Services, Models, Repositories
│   └── pom.xml              # Maven dependencies
├── Frontend/                # React Vite Application
│   ├── src/                 # Components, Hooks, Contexts, Pages
│   └── package.json         # Node dependencies
├── product-ai-analysis/     # Python FastAPI Microservice
│   ├── app/                 # Routes and Gemini integration logic
│   └── requirements.txt     # Python dependencies
└── docker-compose.yml       # Orchestrates all 3 services
```

### Module Responsibilities
1. **Frontend (Port 80/5173):** Manages user state, renders dashboards, handles search inputs, and visualizes AI responses.
2. **Backend (Port 8080):** Acts as the primary API Gateway. Handles user authentication, talks to external APIs (RapidAPI/Amazon), manages PostgreSQL reads/writes, and forwards analysis requests to the AI service.
3. **AI Service (Port 5001):** A stateless service that receives raw product JSON, crafts a specialized prompt, queries Google Gemini, and returns a structured JSON evaluation (Buy/Don't Buy, Score, Pros/Cons).

---

## 5. Feature Documentation

- **JWT User Authentication:** Secure registration and login. Passwords are encrypted using `BCryptPasswordEncoder`. The JWT is stateless and passed via Bearer headers.
- **Product Search & Auto-Fetch:** Connects to RapidAPI's Real-Time Amazon Data. Returns top results. If a user analyzes a product, the backend automatically fetches full details if not already in the local cache.
- **AI Product Analysis:** The crown jewel. Evaluates product specs, price, and reviews. 
  - *Internal working:* Backend pulls raw data -> checks cache -> calls Python `/analyze` -> Gemini generates insights -> Backend saves to `AnalysisResult` table linked to the `User`.
- **Wishlist & Price Tracking:** Users can save products. The system tracks price changes over time in the `price_history` table.
- **User Dashboard:** Aggregates data to show total analyses, average scores, and recent activities.

*Edge Cases Handled:* 
- If the Python AI service is down, `ai.enabled` property toggles fallback to basic local parsing.
- Duplicate cache records are prevented via dedicated SQL constraints and migration scripts.

---

## 6. API & Data Layer

### Core API Routes (Backend)
- **Auth:** `POST /api/auth/register`, `POST /api/auth/login`
- **Products:** 
  - `GET /api/products/search?query={query}`
  - `POST /api/products/analyze` (Body: `{ "productId": "...", "productName": "..." }`)
  - `GET /api/products/{productId}`
- **Dashboard:** `GET /api/dashboard/stats`, `GET /api/dashboard/recent`
- **History:** `GET /api/history`

### Database Schema (PostgreSQL)
- `users`: Core identity (`id`, `email`, `username`, `password`).
- `user_settings`: Preferences linked to `users.id`.
- `analysis_result`: Stores the AI's output (`score`, `recommendation`, `pros`, `cons`) linked to `user_id` and `product_id`.
- `wishlist_items`: Products tracked by users.
- `price_history`: Time-series data tracking price fluctuations for wishlist items.
- `search_history`: Logs user queries for analytics.

### State Management
- **Frontend:** React Context API for global state (Theme, Auth). Local component state for search results and UI toggles.
- **Backend:** Completely stateless REST API relying entirely on JWTs and the Database.

---

## 7. Setup & Installation

### Prerequisites
- Java 21, Node.js 20+, Python 3.11+ (If running locally without Docker).
- Docker & Docker Compose (Recommended).
- API Keys: RapidAPI (Real-Time Amazon Data), Google Gemini API, Supabase Database URL.

### Step-by-Step Setup (Docker Method)
1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd BuySmart-ai
   ```
2. **Set up Environment Variables:**
   ```bash
   cp .env.example .env
   ```
   *Fill in your database URL, RapidAPI key, and Gemini API key.*
3. **Run with Docker:**
   ```bash
   docker-compose up --build
   ```

### Running Locally (Without Docker)
1. **Frontend:** `cd Frontend && npm install && npm run dev` (Port 5173)
2. **Backend:** `cd Backend && ./mvnw spring-boot:run` (Port 8080)
3. **AI Service:** `cd product-ai-analysis && pip install -r requirements.txt && start.bat` (Port 5001)

---

## 8. How It Works (Execution Flow)

1. **App Start:** Docker spins up the DB (or connects to Supabase), Backend, AI Service, and Frontend.
2. **User Interaction:** User logs in (receives JWT). User searches for "Sony Headphones".
3. **Search Flow:** Frontend calls `/api/products/search`. Backend calls RapidAPI and returns top 10 items.
4. **Analyze Flow:** User clicks "Analyze" on an item.
   - Frontend calls `POST /api/products/analyze`.
   - Backend checks `cache` table. If miss, calls RapidAPI for full details.
   - Backend sends raw JSON to Python AI Service (`localhost:5001/analyze`).
   - Python service calls Gemini API, formats response, and returns to Backend.
   - Backend persists the result to `analysis_result` and returns to Frontend.
5. **Response:** Frontend uses Framer Motion to animate the score, pros, and cons into view.

---

## 9. Performance & Optimization

- **Aggressive Caching:** Raw product data from RapidAPI is cached in PostgreSQL to prevent duplicate expensive external API calls and reduce latency.
- **Multi-Stage Docker Builds:** Frontend is built using Node but served via an optimized, lightweight Nginx Alpine container. Backend uses Eclipse Temurin JRE.
- **Lazy Loading & Gzip:** Nginx is configured to serve Gzipped static assets, and React components can be lazily loaded.
- **Known Performance Issue:** The initial Gemini API call can take 3-5 seconds. The frontend implements loading states to handle this asynchronous delay.

---

## 10. Known Issues / Bugs

- **Rate Limiting Vulnerability:** If multiple users analyze uncached products simultaneously, the RapidAPI tier limit might be breached quickly.
- **AI Hallucinations:** While structured via Pydantic, Gemini can occasionally misinterpret generic product descriptions if Amazon data is sparse.
- **Stale Cache:** Currently, cached product raw data does not have an aggressive Time-To-Live (TTL) eviction policy, meaning prices in the analysis view might lag behind real-time Amazon updates.

---

## 11. Future Improvements

- **WebSockets / SSE:** Implement Server-Sent Events to stream the AI analysis back to the user word-by-word (like ChatGPT) instead of waiting for a single block response.
- **Price Drop Alerts:** Implement a CRON job in Spring Boot to periodically check `wishlist_items` against RapidAPI and email users when prices drop.
- **Redis Integration:** Move the raw product cache from PostgreSQL to Redis for significantly faster I/O and built-in TTL support.
- **Browser Extension:** Create a Chrome extension that injects BuySmart AI scores directly into Amazon product pages.

---

## 12. Deployment

The project is optimized for containerized deployment.
- **Local:** `docker-compose up -d`
- **Production CI/CD:** 
  - **Frontend:** Can be deployed to Vercel/Netlify natively, or via the Docker Nginx image to AWS ECS / DigitalOcean.
  - **Backend:** Deploy the Spring Boot Docker image to AWS Elastic Beanstalk, ECS, or a generic VPS.
  - **AI Service:** Deploy the Python Docker image to a service like Render, Railway, or alongside the backend on ECS.
  - **Database:** Currently configured for Supabase (Managed PostgreSQL). Ensure `sslmode=require` is present in the `DATABASE_URL`.

---

## 13. Contribution Guide

1. **Fork & Clone** the repository.
2. **Create a Feature Branch:** `git checkout -b feature/your-feature-name`
3. **Coding Standards:** 
   - *Java:* Follow standard Spring Boot MVC patterns. Keep Controllers thin and put business logic in Services. Use Lombok to reduce boilerplate.
   - *React:* Use Functional Components and Hooks. All new UI components should use Tailwind utility classes.
   - *Python:* Ensure all AI responses are strictly validated using Pydantic schemas before returning to the Java backend.
4. **Commit:** Use descriptive commit messages.
5. **Push & PR:** Push your branch and open a Pull Request against the `main` branch.
