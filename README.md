# Player Analytics CRM (Laravel)

A Laravel backend API that turns raw Roblox gameplay events into business metrics, so a game studio can see how its games perform and grow. The metrics come back as JSON, ready to show in charts or as raw data.

> **Note:** This is a case study of a freelance project, built as the backend developer. The source code and client data are not included here. This repository describes the system and shows demo output. Further details can be discussed on request.

<p align="center">
  <img src="assets/cumulative_figure.png" alt="Cumulative player figures" width="48%">
  <img src="assets/monthly_growth.png" alt="Monthly player growth" width="48%">
</p>
<p align="center">
  <em>Demo output: cumulative player figures (left) and monthly growth (right).</em>
</p>

## Overview

A game company that develops Roblox games needed a clear view of how its games were doing. Decisions about what to build or fix depend on numbers like how many players join, how long they stay, and how many leave.

I built the backend that collects a small set of events from the game and calculates these metrics on demand. The system works with multiple games at once. For this case study, one demo game is shown, with data from May 2021 to September 2021.

---

## Architecture

```mermaid
flowchart LR
    A["Roblox game (Lua)"] -->|HTTP POST events| B["Laravel API"]
    B --> C[("MySQL")]
    C --> D["Metric endpoints"]
    D -->|JSON| E["AJAX dashboard / debug UI"]
```

The game sends events to the API when something happens. The API stores them, and each metric is calculated from the stored data when its route is called.

---

## 1. Data collected

The game only needs to send three kinds of basic data:

- **Player information:** player name, Roblox ID, and join date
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
- The Roblox API supports HTTP services, so the game calls the Laravel API with **POST** requests whenever an event is triggered.
- Every metric is calculated in code from the stored data, using a mix of Laravel Eloquent and SQL queries.
- Each metric has its own function, called through its own route, and returns JSON.
- All of these functions live in one controller responsible for managing player data.

## 4. Frontend

- The metrics are fetched with AJAX GET requests, and the JSON can be shown as charts or as raw data.
- As a backend developer, I built a simple web interface of my own to display the raw data, mainly for debugging.

---

## Demo output

Sample output from the demo game, covering May 2021 to September 2021.

| | |
|:--:|:--:|
| <img src="assets/new_players_monthly.png" alt="New players each month"> | <img src="assets/most_active_hour.png" alt="Most active hour of the day"> |
| *New players in each month* | *Most active hour in a day* |
| <img src="assets/player_details.png" alt="Per-player details"> | <img src="assets/time_spent_distribution.png" alt="Time spent distribution"> |
| *Time spent by a player, last played time, and most visited places* | *Number of sessions grouped by time spent (0-10 minutes, 10-20 minutes, and so on)* |

---

## Tech stack

Laravel · PHP · MySQL · Eloquent · JavaScript · AJAX · HTML · Bootstrap · Lua (Roblox scripting)
