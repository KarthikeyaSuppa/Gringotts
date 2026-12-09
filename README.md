# Gringotts — Wizarding-Themed Full-Stack Banking Application

A full-stack digital banking web application (*"Gringotts Wizarding Bank"*) built with **Java 21**, **Spring Boot 4.0.0**, **Spring Security + HS256 JWT**, **Spring Data JPA / MySQL**, and a **React 19 + Vite** glassmorphism SPA.

![Gringotts Home Dashboard](Interface%20Images/Home.png)

---

## Intent

Built as an end-to-end full-stack engineering project to practice stateful transactional banking workflows—combining stateless JWT authentication, atomic `@Transactional` fund transfers with running balance snapshots, multi-account (`SAVINGS` / `CREDIT`) and debit/credit card lifecycles, beneficiary limits, filtered statement searches, and CSV statement exports.

---

## Architecture & Workflow

```mermaid
flowchart LR
    UI[React 19 + React Router 7 SPA<br/>Axios Bearer JWT Client] -->|REST /api/*| SEC[Spring Security Filter Chain<br/>Stateless + JwtFilter + BCrypt]
    SEC --> CTRL[Controllers<br/>Auth · User · Account · Card · Transaction · Beneficiary]
    CTRL --> SVC[Transactional Services<br/>Account · Card · Transaction · Beneficiary]
    SVC --> JPA[Spring Data JPA Repositories]
    JPA --> DB[(MySQL 8.0+ · banking_db)]
```

### Core Modules

| Layer | Key Components |
|---|---|
| **Backend (`src/main/java/com/gringotts/banking/`)** | `config/` (`SecurityConfig`, `JwtFilter`, `JwtUtil`, `WebConfig`), `user/` (`AuthController`, `UserController`, `UserService`, `User`), `account/` (`AccountController`, `AccountService`, `Account`), `card/` (`CardController`, `CardService`, `Card`, `CardResponse`), `transaction/` (`TransactionController`, `TransactionService`, `Transaction`, `TransactionType`), `beneficiary/` (`BeneficiaryController`, `BeneficiaryService`, `Beneficiary`), and `health/` (`HealthController`). |
| **Frontend (`gringotts-frontend/src/`)** | `api.js` (Axios client with `401`/`403` auto-logout), `App.jsx` (`PrivateRoute` guards), `Login.jsx`, `Signup.jsx`, `UserDetails.jsx` (first-login onboarding + photo upload + auto-issued Debit card + one-time `tempPin` reveal), `Dashboard.jsx`, `Pay.jsx`, `Transactions.jsx` (filter + CSV download), `Cards.jsx` (3D flip card, Platinum Credit application, bill pay), and `Settings.jsx` (Profile, Card status, Account closure, Beneficiaries). |

### Key Capabilities
- **Authentication & Onboarding:** Password-complexity validated signup, username/email login, stateless HS256 JWT tokens, and first-login onboarding that creates a 12-digit `SAVINGS` account and initial `DEBIT` card.
- **Accounts & Cards:** 3D interactive debit & Platinum credit card management (`4...` PAN, BCrypt-hashed 4-digit PIN, daily limits, card activation/deactivation, credit bill settlement, soft account closure).
- **Transfers, Filtering & Export:** Transactional internal transfers updating `sourceBalanceAfter` / `targetBalanceAfter`, month-grouped paginated history, Sent/Received filtering, copyable UUID `referenceId`, and CSV download.

### Verified API Routes & Live Interface Previews

All 28 live REST checks below passed (`200 OK`, `0` failures) against a running local Spring Boot `4.0.0` instance (`http://localhost:8050`), paired with end-to-end UI captures from the React `19` frontend:

![Gringotts 28 API Route Checks](Interface%20Images/API-Routes-Verification.png)

<details>
<summary><strong>Verified REST Endpoints & UI Screen Gallery (click to expand)</strong></summary>

| Domain | Endpoints Verified (`200 OK`) |
|---|---|
| **Auth & Health** | `POST /api/users/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /health` |
| **Users & Onboarding** | `GET /api/users/profile`, `GET /api/users/{id}`, `PUT /api/users/{id}`, `PUT /api/users/{id}/update` |
| **Accounts** | `POST /api/accounts/{userId}`, `POST /api/accounts/{accountId}/deposit`, `GET /api/accounts/by-user/{userId}`, `DELETE /api/accounts/{id}` |
| **Cards** | `POST /api/cards`, `POST /api/cards/credit`, `GET /api/cards/by-user/{userId}`, `PUT /api/cards/{cardId}/settings`, `PUT /api/cards/{cardId}/status?status=ACTIVE`, `POST /api/cards/deposit`, `POST /api/cards/pay` (Debit & Credit), `POST /api/cards/pay-bill` |
| **Beneficiaries** | `POST /api/beneficiaries/add`, `GET /api/beneficiaries/{userId}`, `DELETE /api/beneficiaries/{id}` |
| **Transactions & Export** | `POST /api/transactions/transfer`, `GET /api/transactions/history/{userId}?page=0&size=10`, `GET /api/transactions/search?userId={userId}&flow=SENT`, `GET /api/transactions/download?userId={userId}` (CSV) |

| Screen | Preview | Screen | Preview |
|---|---|---|---|
| **Login** | ![Login](Interface%20Images/Login.png) | **Signup** | ![Signup](Interface%20Images/Signup.png) |
| **Onboarding** | ![Onboarding](Interface%20Images/Onboarding.png) | **Profile Popup** | ![Profile](Interface%20Images/Profile.png) |
| **Debit Card (3D Flip)** | ![Debit Card](Interface%20Images/Cards-Debit.png) | **Platinum Credit Card** | ![Credit Card](Interface%20Images/Cards-Credit.png) |
| **Transfer Money** | ![Pay](Interface%20Images/Pay.png) | **Transaction History** | ![Transaction History](Interface%20Images/Transaction-History.png) |
| **Transaction Detail** | ![Transaction Detail](Interface%20Images/Transaction-Detail.png) | **Settings · Profile** | ![Settings Profile](Interface%20Images/Settings-Profile.png) |
| **Settings · Cards** | ![Settings Cards](Interface%20Images/Settings-Cards.png) | **Settings · Account** | ![Settings Account](Interface%20Images/Settings-Account.png) |
| **Settings · Beneficiaries** | ![Settings Beneficiaries](Interface%20Images/Settings-Beneficiaries.png) | **Home Summary** | ![Home](Interface%20Images/Home.png) |

</details>

---

## Requirements & Versions

- **Backend:**
  - **Java:** `21`
  - **Spring Boot:** `4.0.0` (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`)
  - **JWT:** `io.jsonwebtoken:jjwt-*` `0.11.5`
  - **Database:** MySQL `8.0+` (`mysql-connector-j`)
  - **Build:** Maven Wrapper `3.3.4` / Apache Maven `3.9.11` (`mvnw` / `mvnw.cmd`)
- **Frontend (`gringotts-frontend/package.json`):**
  - **Node.js:** `>= 20.19.0` (or `>= 22.12.0`)
  - **Packages:** `react` `19.2.3`, `react-dom` `19.2.3`, `react-router-dom` `^7.10.1`, `axios` `^1.13.2`, `rolldown-vite` `7.2.5`, `eslint` `^9.39.1`

---

## How to Clone & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/KarthikeyaSuppa/Gringotts.git
   cd Gringotts
   ```

2. **Create the MySQL database**
   ```sql
   CREATE DATABASE banking_db;
   ```

3. **Configure environment variables**
   `src/main/resources/application.properties` reads standard Spring overrides:
   ```powershell
   $env:SPRING_DATASOURCE_USERNAME = "your_mysql_user"
   $env:SPRING_DATASOURCE_PASSWORD = "your_mysql_password"
   $env:JWT_SECRET = "your_random_hex_or_32_byte_minimum_secret"
   # Optional overrides:
   # $env:SERVER_PORT = "8050"
   # $env:APP_FRONTEND_ORIGIN = "http://localhost:5173"
   ```

4. **Start the Spring Boot backend**
   ```powershell
   # Development mode (port 8050)
   .\mvnw.cmd spring-boot:run

   # Or package & run the executable JAR (note exact artifact name):
   .\mvnw.cmd -DskipTests package
   java -jar target\banking-0.0.1-SNAPSHOT.jar
   ```
   *(On macOS/Linux, use `./mvnw`.)*

5. **Start the React + Vite frontend**
   ```powershell
   cd gringotts-frontend
   npm install
   # Optional if backend URL differs from http://localhost:8050:
   # $env:VITE_API_BASE_URL = "http://localhost:8050"
   npm run dev
   ```
   Open `http://localhost:5173`.

---

## Version Changes & Evolution

- **Dec 3, 2025:** Initial Spring Boot 4.0.0 backend (`User`, `Account`, `Card`, `Transaction`, JWT security).
- **Dec 19, 2025:** Added React 19 + Vite frontend (`Login`, `Signup`, `UserDetails`, `Dashboard`), profile image uploads, and health controller.
- **Jan 7–9, 2026:** Added card/transaction limits, running balance snapshots, fund transfer page (`Pay.jsx`), and filtered/CSV transaction history (`Transactions.jsx`).
- **Jan 16–22, 2026:** Added Beneficiaries CRUD, Platinum Credit Cards & bill payments, 3D flip card (`Cards.jsx`), tabbed `Settings.jsx`, `TransactionDTO` refinements, and UI screenshots in `Interface Images/`.

---

## License

Copyright (c) 2026 Karthikeya Suppa. **All Rights Reserved.** See [LICENSE](LICENSE) for details.
