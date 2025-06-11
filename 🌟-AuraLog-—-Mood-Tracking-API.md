Welcome to the aura-logbook-api wiki!

AuraLog is a privacy-first mood tracking API designed for self-reflection, journaling, and emotional pattern recognition. Built with .NET Core, SQLite, Dapper, and JWT authentication, it serves as a minimal yet extendable backend for mood tracking applications.

# 🧭 Overview
AuraLog allows users to:
* Register and authenticate securely
* Log their daily mood with optional comments
* Retrieve mood entries for specific date ranges
* View dashboard summaries (e.g., mood trends, streaks)
* Integrate with a React frontend or other clients

# 🚀 Tech Stack
![image](https://github.com/user-attachments/assets/187faf14-33cc-4a11-9355-18a4e0360d6d)

# Project Structure
`
/AuraLogbook.sln
/AuraLogbook.Api
  ├── Controllers
  ├── Models
  ├── Repositories
  ├── Services
  ├── Middleware
  └── Program.cs
/.github
  ├── ISSUE_TEMPLATE.md
  ├── commit_template.txt
/README.md
`
# Getting Started
## 1. Clone the respository
`git clone https://github.com/GemsForge/aura-logbook-api.git
cd aura-logbook-api
`
## 2. Run the project
`
cd AuraLogbook.Api
dotnet run
`

## 3. Install dependencies (if needed)
`
dotnet add package Dapper
dotnet add package Microsoft.Data.Sqlite
`
***
# 🔐 Authentication
AuraLog uses **JWT tokens** for secure access to endpoints.
* Register: POST /auth/register
* Login: POST /auth/login
* Send token as Authorization: Bearer <token> in headers
***
# 📋 Core Endpoints
![image](https://github.com/user-attachments/assets/416f956d-08d9-462d-b25a-4fd34f747d02)
***
# 🧪 Development Notes
* All commits follow the[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format.
* Project includes a commit template to encourage structure.
* Work is organized by GitHub Projects with labeled issues and milestones.
***
# Goals
* ✅ Simple and clean API
* 🛠️ Build React frontend (in progress)
* 🔒 Fully private, user-only data access
* 📊 Visual dashboard with trends and streaks
***
👩🏽‍💻 Author
GemsForge

Forging simplicity from complexity 💎
https://github.com/GemsForge
***





