# CharityConnect

[![Angular](https://img.shields.io/badge/Frontend-Angular-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![.NET](https://img.shields.io/badge/Backend-ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![SonarCloud](https://img.shields.io/badge/Code%20Quality-SonarCloud-F3702A?logo=sonarcloud&logoColor=white)](https://www.sonarsource.com/products/sonarcloud/)

A full-stack charitable giving and management platform built with **Angular** and **ASP.NET Core (.NET)**, featuring role-based access for donors and administrators, security/cryptography helpers, a guided **CharityBot** assistant, and automated CI quality checks.

---

## Problem Statement

Discovering trustworthy charities, contributing funds seamlessly, and tracking donation history or organizational impact often happens across fragmented, unverified channels. At the same time, charity administrators need a centralized way to onboard organizations, manage active versus closed campaigns, monitor total and monthly contributions, and review community feedback without relying on manual spreadsheets.

---

## How We Solve It

**CharityConnect** provides a role-based full-stack web application that bridges donors and platform administrators on a single platform:

* **Donors** can browse and filter verified charities, make contributions to active campaigns, track personal donation history and metrics, submit feedback, and get guided navigation via **CharityBot**.
* **Administrators** gain dedicated workflows to create, update, filter, and remove charities, inspect per-charity and platform-wide donation totals, review user feedback and profile details, and monitor real-time dashboard statistics.

---

## Complete Project Description

CharityConnect is a multi-role web application built with an **Angular** single-page frontend and an **ASP.NET Core (.NET)** backend API. Public visitors land on an editorial home page highlighting the platform's mission, core pillars (*Connect*, *Support*, *Impact*), contribution tiers, and an interactive FAQ accordion before authenticating. Once logged in, route guards (`authGuard`) and role-aware navigation separate **User (Donor)** and **Admin** experiences, while an HTTP token interceptor and cryptographic services support authenticated requests and credential protection.

---

## Key Features

### Authentication & Security
* **Role-Based Authentication & Route Protection:** Supports user registration (including conditional admin registration with an admin secret key), login with Google reCAPTCHA verification, password visibility toggling, JWT-based session handling, and role-protected routes (`Admin` vs. `User`).
* **Security & Cryptography Services:** Includes RSA key/encryption handling (`RsaKeyService` / `CryptoService`), CAPTCHA verification (`CaptchaService` / `ng-recaptcha`), and an HTTP interceptor (`TokenInterceptor`) for attaching auth tokens.

### Donor Experience
* **User Dashboard:** Displays personalized greetings alongside key giving metrics (*Charities Supported*, *Times Donated*, and *Total Contributed*).
* **Charity Directory & Donations:** Search charities by name, filter by status (*All Status*, *Active*, *Closed*), and donate to active charities via a modal workflow.
* **My Donations:** View personal donation history with amounts and dates, and inspect full details of the associated charity in a modal.
* **Feedback:** Submit new feedback and view submitted feedback.

### Administrator Experience
* **Admin Dashboard:** Parallel data aggregation across charities, donations, and feedback to display *Total Charities*, *Active Charities*, *Total Donations*, *This Month's Donations*, and *Total Feedback*.
* **Charity Management (CRUD & Filtering):** Create new charities, edit existing charity details, delete charities with confirmation, filter by name or status, and check total donations received per charity.
* **Donations & Feedback Oversight:** View platform-wide donations and inspect user feedback entries along with user profile details (*Username*, *Email*, *Mobile Number*) in a modal.

### Assistant & CI Automation
* **CharityBot Assistant:** Built-in chat widget (`app-chatbot`) with role-aware quick suggestions, local intent routing with one-click navigation buttons, and backend AI integration (`ChatbotController` / `ChatbotService`) with offline fallback.
* **CI & Code Quality Automation:** Configured with a GitHub Actions workflow (`.github/workflows/build.yml`) that builds the `.NET` application and runs SonarCloud/SonarScanner analysis on pushes and pull requests.

---

## Tech Stack

| Layer | Technologies & Tools |
| :--- | :--- |
| **Frontend** | Angular, TypeScript, HTML5, CSS3, RxJS (`forkJoin`, observables), `ng-recaptcha` |
| **Backend** | ASP.NET Core Web API (C#), Entity Framework Core (`ApplicationDbContext`), custom exception handling (`CharityException`) |
| **Security & Auth** | JWT authentication, RSA cryptography (`RsaKeyService` / `CryptoService`), Google reCAPTCHA, Angular Route Guards & HTTP Interceptors |
| **CI / Quality** | GitHub Actions, SonarCloud / `dotnet-sonarscanner` |
