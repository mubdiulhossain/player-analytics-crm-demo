# Player Analytics CRM (Laravel)

A Laravel backend API that turns raw gameplay events into business metrics, so a game studio can see how its games perform and grow. The metrics come back as JSON, ready to show in charts or as raw data.

> **Note:** This is a case study of a professional project, built as the backend developer. The source code and data are not included here. This repository describes the system and shows demo output. Further details can be discussed on request.

<p align="center">
  <img src="assets/overview.png" alt="Project overview" width="80%">
</p>
<p align="center">
  <em>Project overview.</em>
</p>

## Overview

A game company needed a clear view of how its games were doing. Decisions about what to build or fix depend on numbers like how many players join, how long they stay, and how many leave.

I built the backend that collects a small set of events from the game and calculates these metrics on demand. The system works with multiple games at once. For this case study, one demo game is shown, with data from May 2021 to September 2021.

**Key metrics at a glance**
- **Players:** total, new, and average players per day, week, month, and year
- **Growth:** cumulative figures and monthly growth
- **Engagement:** time spent, weekly visits, and the most active hour
- **Game health:** churn rate, crash analysis, and popular mini games
- **Per player:** time spent, last played time, and most visited places

---

## Architecture

```mermaid
flowchart LR
    A["Game (Lua)"] -->|HTTP POST events| B["Laravel API"]
    B --> C[("MySQL")]
    C --> D["Metric endpoints"]
    D -->|JSON| E["Frontend (same Laravel app)"]
```

The game sends events to the API when something happens. The API stores them, and each metric is calculated from the stored data when its route is called.

---

## 1. Data collected

The game only needs to send three kinds of basic data:

- **Player information:** player name, player ID, and join date
- **Session data:** log-in time, log-out time, and which place in the game the player entered (the game has several places a player can teleport to)
- **Location logging:** points of interest inside the game, recorded when a player enters one. These locations are predefined in the database.

Everything else is calculated from these three.

## 2. Metrics

All metrics can be extracted for a given time frame.

**Players and growth**
- Total players who joined
- New players per day, week, month, and year
- Average players per day, week, month, and year
- Monthly growth of players
- Cumulative figures

**Engagement**
- Time spent in the game
- Weekly visits
- Most active hour of the day
- Players who play very little, as a sign of how much the game is liked
- Per-player information: time spent, last played time, and most visited places

**Game health**
- Churn rate
- Crash analysis
- Popular mini games and points of interest

## 3. Backend

- The data is stored in **MySQL**.
- The game platform supports HTTP services, so the game calls the Laravel API with **POST** requests whenever an event is triggered.
- Every metric is calculated in code from the stored data, using a mix of Laravel Eloquent and SQL queries.
- Each metric has its own function, called through its own route, and returns JSON.
- All of these functions live in one controller responsible for managing player data.

## 4. Frontend

The frontend was part of the same Laravel application, and the metrics were fetched with AJAX (the JavaScript side) as JSON.

- **Developer interface (my part):** I built a simple web interface to display the raw data, mainly for debugging and checking that each metric was correct.
- **Main interface (frontend team):** a separate frontend team built the graphs on top of the same JSON endpoints. That work is theirs, and it is not shown in this repository.

---

## Demo output

Sample output from the demo game, covering May 2021 to September 2021. The screenshots show the developer view of the data, not the final dashboard built by the frontend team.

### Cumulative figures

<p align="center">
  <img src="assets/cumulative_figure.png" alt="Cumulative player figures" width="80%">
</p>

The running total of players over time, showing how the player base builds up as new players join the game.

### New players in each month

<p align="center">
  <img src="assets/new_players_monthly.png" alt="New players each month" width="80%">
</p>

The number of players who joined in each month, counted from the join dates stored for every player.

### Monthly growth

<p align="center">
  <img src="assets/monthly_growth.png" alt="Monthly player growth" width="80%">
</p>

How the player count changes from one month to the next, which shows whether the game is growing or slowing down.

### Most active hour of the day

<p align="center">
  <img src="assets/most_active_hour.png" alt="Most active hour of the day" width="80%">
</p>

The hours of the day when the most players are in the game, calculated from the stored log-in and log-out times. It helps with timing updates and events.

### Per-player details

<p align="center">
  <img src="assets/player_details.png" alt="Per-player details" width="80%">
</p>

The details of one player: time spent in the game, last played time, and most visited places. These come from the session data and the location logs.

---

## Tech stack

Laravel · PHP · MySQL · Eloquent · JavaScript · AJAX · HTML · Bootstrap · Lua (in-game scripting)
