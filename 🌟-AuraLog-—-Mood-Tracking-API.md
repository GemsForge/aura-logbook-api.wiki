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