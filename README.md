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

# 🚀 Charity Connect — Local Development Setup Guide

> A step-by-step guide to setting up and running **Charity Connect** locally using Angular, ASP.NET Core Web API, and Microsoft SQL Server.

## 📋 Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Get the Project](#2-get-the-project)
3. [Database & Backend Setup](#3-database--backend-setup)
4. [Frontend Setup](#4-frontend-setup)
5. [Run the Complete Application](#5-run-the-complete-application)
6. [Troubleshooting](#6-troubleshooting)
7. [Final Checklist](#7-final-checklist)

---

## 1. Prerequisites

Before starting, make sure the following tools are installed on your system.

### 🛠️ Required Development Tools

| Tool | Purpose | Download |
|---|---|---|
| Visual Studio Code | Frontend development and code editing | [Download](https://code.visualstudio.com/) |
| Visual Studio | Optional IDE for .NET development | [Download](https://visualstudio.microsoft.com/) |
| Node.js (LTS) | JavaScript runtime and npm package manager | [Download](https://nodejs.org/) |
| Angular CLI | Angular development and CLI commands | [Documentation](https://angular.dev/tools/cli) |
| .NET SDK | Build and run ASP.NET Core APIs | [Download](https://dotnet.microsoft.com/download) |
| SQL Server | Relational database management | [Download](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) |
| SQL Server Management Studio | Database administration | [Download](https://learn.microsoft.com/en-us/ssms/install/install) |
| Git | Version control | [Download](https://git-scm.com/) |

**Optional:** Install the Angular Language Service extension in VS Code for a better Angular development experience.

### Verify Your Installation

Open PowerShell, Command Prompt, or the VS Code terminal and execute:

```bash
node -v
npm -v
dotnet --version
git --version
```

Verify Angular CLI:

```bash
ng version
```

If Angular CLI is not installed, install it using:

```bash
npm install -g @angular/cli
```

> 💡 **Tip:** If a command returns `'not recognized'`, restart your terminal and verify that the tool's installation directory is added to your system's PATH.

---

## 2. Get the Project

Clone the repository to your local machine:

```bash
git clone https://github.com/adarsh-shankar/Charity-Connect.git
```

Navigate to the project directory:

```bash
cd Charity-Connect
```

### Open the Project

1. Launch Visual Studio Code.
2. Navigate to **File → Open Folder**.
3. Select the `Charity-Connect` root directory.
4. Explore the project structure.

### Expected Project Structure

Your repository may look similar to this:

```text
Charity-Connect/
│
├── Backend/
│   ├── YourSolution.sln
│   ├── YourApiProject/
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── Services/
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── appsettings.Development.json
│   │
│   └── ...
│
├── Frontend/
│   ├── package.json
│   ├── angular.json
│   ├── tsconfig.json
│   ├── src/
│   │   ├── app/
│   │   ├── assets/
│   │   └── environments/
│   │
│   └── ...
│
└── README.md
```

*Note: Actual folder names and structure may differ depending on the repository.*

### Recommended Terminal Setup

Keep two separate terminals open in VS Code:

- **Terminal 1:** Backend — ASP.NET Core Web API.
- **Terminal 2:** Frontend — Angular development server.

This makes it easier to monitor logs, API requests, and compilation errors independently.

---

## 3. Database & Backend Setup

The backend uses ASP.NET Core Web API and Microsoft SQL Server.

### Step A: Configure the Database Connection

Navigate to the backend API project and open:

```text
appsettings.json
```

Also check `appsettings.Development.json` if it exists.

Locate the `ConnectionStrings` section.

Example configuration:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=CharityConnectDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Depending on your SQL Server installation, the server name may be:

| SQL Server Type | Example Server Name |
|---|---|
| Default Instance | `localhost` |
| SQL Express | `.\SQLEXPRESS` |
| LocalDB | `(localdb)\MSSQLLocalDB` |

**Important:**

- Replace the server name with your actual SQL Server instance.
- Verify that the database name matches the application configuration.
- Ensure that the authentication method is compatible with your SQL Server setup.
- Avoid committing production credentials or passwords to Git.

### Step B: Restore Backend Dependencies

Open a terminal in the backend project directory.

Run:

```bash
dotnet restore
```

This downloads the required NuGet packages.

Next, build the project:

```bash
dotnet build
```

Make sure the build completes successfully before proceeding.

### Step C: Create or Update the Database

The database setup depends on how the project manages its data.

**Option 1: Entity Framework Core Migrations**

If the project uses EF Core migrations, execute:

```bash
dotnet ef database update
```

If the EF Core CLI is not installed, install it:

```bash
dotnet tool install --global dotnet-ef
```

If the solution has multiple projects or a separate migrations project, you may need to specify the startup and migrations projects explicitly.

For example:

```bash
dotnet ef database update --project YourDataProject --startup-project YourApiProject
```

**Option 2: SQL Scripts / ADO.NET**

If the project uses SQL scripts or manually managed database tables:

1. Open SQL Server Management Studio (SSMS).
2. Connect to your local SQL Server instance.
3. Open the provided `.sql` database script.
4. Execute the script.
5. Verify that the required database and tables have been created.

> ⚠️ Do not execute both approaches blindly. Follow the database initialization method already implemented in the repository.

### Step D: Run the Backend API

Navigate to the directory containing the API `.csproj` file.

Execute:

```bash
dotnet run
```

If the solution has multiple projects, make sure you run the correct API project.

After successful startup, the terminal should display URLs similar to:

```text
Now listening on: http://localhost:5000
Now listening on: https://localhost:7000

Application started. Press Ctrl+C to shut down.
```

*The actual ports may differ.*

### Verify Backend Using Swagger

If Swagger/OpenAPI is enabled in the development environment, open:

```text
https://localhost:7000/swagger
```

Or use the HTTP URL printed in your terminal:

```text
http://localhost:5000/swagger
```

You should be able to view the available API endpoints.

> ✅ **Backend is running!**
>
> Keep the backend terminal open while testing the application. Next, configure and launch the Angular frontend.

---

## 4. Frontend Setup (Angular)

Once the backend is running successfully, configure the Angular frontend.

### Step A: Navigate to the Frontend Directory

Open a second terminal in VS Code.

Navigate to the frontend directory:

```bash
cd Frontend
```

Make sure you are inside the directory containing:

```text
package.json
angular.json
src/
```

### Step B: Install Dependencies

Execute:

```bash
npm install
```

This installs all dependencies defined in `package.json`.

Wait for the installation to complete.

> 💡 **Tip:** If you encounter dependency or peer-dependency conflicts, inspect the Angular and package versions first. Avoid using `--force` or `--legacy-peer-deps` unless you understand the compatibility issue.

### Step C: Configure the Backend API URL

The Angular application needs the correct backend URL to communicate with the API.

Search the frontend source code for the API base URL.

Common locations include:

```text
src/environments/environment.ts
src/environments/environment.development.ts
```

Or inside Angular services that make HTTP requests.

Example configuration:

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://localhost:7000/api'
};
```

Replace the URL with the actual backend URL printed when running `dotnet run`.

**Important checks:**

- The backend port must match.
- The HTTP/HTTPS protocol must match.
- API route prefixes must be correct.
- The backend must allow requests from the Angular development origin.

### Step D: Configure CORS in the Backend

The backend must allow requests from the Angular development server.

For example, in ASP.NET Core `Program.cs`:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAngular", policy =>
    {
        policy.WithOrigins("http://localhost:4200")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```

Register the CORS middleware in the appropriate position:

```csharp
app.UseCors("AllowAngular");

app.UseAuthentication();
app.UseAuthorization();
```

Make sure the policy name matches your configuration and that middleware ordering is compatible with your application's authentication and routing setup.

### Step E: Start the Angular Development Server

Execute:

```bash
ng serve
```

Alternatively, if the project has an appropriate start script:

```bash
npm start
```

Once compilation is successful, open:

**[http://localhost:4200](http://localhost:4200/)**

If port 4200 is already occupied, use:

```bash
ng serve --port 4300
```

---

## 5. Run the Complete Application

After completing the backend, database, and frontend setup, follow this sequence whenever you want to start the project locally.

### Startup Sequence

Follow these three steps in order:

| Step | Component | Action |
|---|---|---|
| 1 | SQL Server | Make sure the database service is running. |
| 2 | ASP.NET Core Backend | Run `dotnet run` from the API project directory. |
| 3 | Angular Frontend | Run `ng serve` from the frontend directory. |

### Terminal 1 — Backend

```bash
cd Backend/YourApiProject
dotnet run
```

### Terminal 2 — Frontend

```bash
cd Frontend
ng serve
```

### Open the Application

| Component | Local URL |
|---|---|
| Angular Application | [http://localhost:4200](http://localhost:4200/) |
| Backend API | Your configured backend URL |
| Swagger UI | Your backend URL + `/swagger` |
| SQL Server | Your configured local instance |

> 🎉 **You're all set!**
>
> Charity Connect is ready for local development.

---

## 6. Troubleshooting

Here are some common issues you may encounter while setting up the application.

| Problem | Possible Cause | Solution |
|---|---|---|
| CORS Error | Backend does not allow Angular origin | Configure CORS for `http://localhost:4200`. |
| HTTP 401 Unauthorized | Missing or invalid authentication token | Verify JWT configuration, token expiry, and authorization policies. |
| HTTP 404 Not Found | Incorrect API endpoint | Check controller routes, API prefixes, and frontend service URLs. |
| Database Connection Failed | Incorrect connection string or stopped SQL Server | Verify SQL Server service and instance name. |
| Port Already in Use | Another application occupies the port | Change the frontend or backend port. |
| Angular Dependencies Error | Incompatible package versions | Check `package.json` and Node.js compatibility. |
| Swagger Not Loading | Swagger is disabled or misconfigured | Check the development environment and Swagger middleware configuration. |
| HTTPS Certificate Error | Local development certificate is missing or untrusted | Run `dotnet dev-certs https --trust` where supported. |

### Useful Troubleshooting Commands

**Check Angular CLI:**

```bash
ng version
```

**Check .NET SDK:**

```bash
dotnet --list-sdks
```

**Check installed NuGet packages:**

```bash
dotnet list package
```

**Clean and rebuild the backend:**

```bash
dotnet clean
dotnet restore
dotnet build
```

**Restart Angular dependencies (only if needed):**

```bash
npm cache verify
npm install
```

**Trust the local HTTPS development certificate:**

```bash
dotnet dev-certs https --trust
```

---

## 7. Final Checklist

Before considering the local setup complete, verify the following:

- [ ] All required development tools are installed.
- [ ] Node.js, npm, Angular CLI, and .NET SDK commands work.
- [ ] The project opens successfully in VS Code.
- [ ] SQL Server is running.
- [ ] The database connection string is configured correctly.
- [ ] Database migrations or SQL scripts have been executed.
- [ ] Backend dependencies are restored successfully.
- [ ] Backend builds without errors.
- [ ] ASP.NET Core API starts successfully.
- [ ] Swagger UI loads (if enabled).
- [ ] Angular dependencies are installed.
- [ ] Frontend API URL matches the backend URL.
- [ ] CORS is configured correctly.
- [ ] Angular development server starts successfully.
- [ ] The application opens at `http://localhost:4200`.
- [ ] Login and other API-dependent functionalities work correctly.

---

<p align="center">
  <strong>Thanks A Lot🚀</strong>
  <br />
  <sub>Charity Connect — Local Development Environment Setup</sub>
</p>
