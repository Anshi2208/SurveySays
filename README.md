# SurveySays

**A survey game web app: answer short opinion questions, then guess how everyone else answered.**

SurveySays collects opinions from its users and turns them into games and charts. Players answer community questions, rank the most popular answers and vote live on hot takes. Administrators review questions, sort answers with help from AI and explore how different groups responded.

David Thatcher and I built it as a two-person team for CS 3550 at the University of Utah in fall 2026.

> This repository is a project showcase. It describes the project and our work on it, and does not contain the source code.

## Screenshots

| Hot Take Tournament | Ordering Challenge |
| --- | --- |
| ![Live results of a hot take vote, with agree leading 55% to 45%](screenshots/hot-take-tournament.png) | ![Game board for ranking five pizza toppings by popularity](screenshots/ordering-challenge.png) |
| **Leaderboard** | **Demographic Explorer** |
| ![All-time leaderboard with points, averages and perfect games](screenshots/leaderboard.png) | ![Charts splitting users by operating system and showing how they answered](screenshots/demographic-explorer.png) |

*Screenshots use sample data.*

## Features

### For players

| Feature | What it does |
| --- | --- |
| **Hot Take Tournament** | Vote agree or disagree on a bold statement, add your reasoning, and watch the results update live |
| **Ordering Challenge** | Put the top five answers to a survey question in order of popularity, with one try per question |
| **Leaderboard** | See all-time points, averages and perfect games for the Ordering Challenge |
| **Answer Questions** | Give one free-form answer to each approved question |
| **My Questions** | Draft questions, submit them for approval and follow their review status |
| **Demographics** | Share a few details about yourself, most of them optional, so the app can compare groups |

### For administrators

| Feature | What it does |
| --- | --- |
| **Question review** | Approve or reject submissions, with similar existing questions shown alongside |
| **AI categorization** | Group free-form answers into standard categories, then review the suggestions before they are saved |
| **Demographic Explorer** | Split users by 18 demographic traits, drill down by clicking a chart, and compare answers. Groups smaller than five are hidden by default. |
| **Hot take analysis** | Generate an AI summary of the vote, the main arguments on each side and playful speeches |

The app also includes a web encyclopedia: articles we wrote on topics such as request flow, authentication, database migrations, JSON APIs and deployment.

## Technical highlights

- **Live voting with SignalR.** Each vote is saved on the server, then the new totals are sent to everyone viewing that tournament without a page refresh.
- **AI with a human in the loop.** Answers go to a Groq-hosted language model in batches. Its suggestions stay in server memory for 30 minutes, and nothing is written to the database until an administrator approves it.
- **Rules enforced by the database.** Unique indexes allow one answer per user per question, one game attempt per question and one active Ordering Challenge at a time. Composite foreign keys stop an answer from being assigned to another question's category.
- **Role-based security.** ASP.NET Core Identity handles accounts, Google sign-in and roles. Ownership and status checks run on the server, and forms use anti-forgery tokens.
- **A documented JSON API.** The Demographic Explorer reads from its own API, which returns only aggregate counts and is described with OpenAPI and Swagger UI.
- **Accessible, responsive pages.** We used semantic HTML, keyboard-friendly game controls, screen reader announcements, visible focus styles and layouts that adapt to small screens.

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>Razor pages, Bootstrap, JavaScript"] <--> MVC["ASP.NET Core MVC<br/>controllers and services"]
    Browser <-->|live votes| Hub["SignalR hub"]
    Browser -->|chart data| API["Demographic Explorer<br/>JSON API"]
    MVC --> Hub
    MVC --> EF["Entity Framework Core"]
    API --> EF
    EF --> DB[("PostgreSQL")]
    MVC --> Groq["Groq<br/>AI categorization and analysis"]
    MVC --> Google["Google sign-in"]
```

## Tech stack

| Area | Technologies |
| --- | --- |
| **Backend** | C#, .NET 10, ASP.NET Core MVC, SignalR |
| **Data** | PostgreSQL, Entity Framework Core with migrations |
| **Accounts** | ASP.NET Core Identity, Google OAuth |
| **AI** | Groq chat completions API |
| **Frontend** | Razor views, JavaScript, Bootstrap, Chart.js, scoped CSS |
| **API docs** | OpenAPI, Swagger UI |
| **Deployment** | AWS EC2 (Ubuntu), Nginx, systemd, Let's Encrypt |

## Team

| Name | Role |
| --- | --- |
| **[Anshika Gupta](https://www.linkedin.com/in/anshikagupta2208)** | Full-stack development |
| **David Thatcher** | Full-stack development |

We pair programmed the whole project, including the application structure, database, games, AI features, styling and testing. Each of us also deployed the app to our own AWS server and domain, setting up DNS, HTTPS, a reverse proxy and a background service.

David and I also worked together on [FreeBlock](https://github.com/Anshi2208/FreeBlock), our senior capstone project.

## Contact

Questions about the project or my work on it? Connect with me on [LinkedIn](https://www.linkedin.com/in/anshikagupta2208) or [GitHub](https://github.com/Anshi2208).
