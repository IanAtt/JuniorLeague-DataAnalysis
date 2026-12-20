# Family Fantasy Football Recaps

A personal Python project to organize data from my family's 2026 Yahoo fantasy football league into CSV files and an Excel spreadsheet for weekly email recaps.

## Purpose

Our league has 12 managers. I prepare weekly email recaps and want to use league data to highlight top performances, interesting lineup decisions, and draft value throughout the season.

I will be the sole user of the script. The resulting analysis and recaps will be shared privately with the 11 other managers.

## Planned Data

Using read-only access to the Yahoo Fantasy Sports API, the project aims to collect:

- League scoring settings
- Weekly rosters for all 12 fantasy teams
- Starting lineup, bench, and IR positions
- Weekly player statistics and fantasy points
- Draft results, including round, overall pick, and drafting team
- Notable available free agents, where supported

Players will remain in the dataset during weeks they do not play. Historical injury designations will only be included if reliable historical data is available.

## Planned Analysis

The spreadsheet will help identify:

- Weekly top performers
- Points scored by players on the bench
- Season-long player and team trends
- Player performance relative to draft position
- High-scoring free agents

## Access and Privacy

This is a personal, noncommercial project for one family league.

The script will only read data. It will not change lineups, add or drop players, make trades, or perform other league transactions.

Authentication credentials, access tokens, private league exports, and email recaps will be kept out of this public repository.

## Project Status

Planning stage. Yahoo Fantasy Sports API access is being requested. Data collection has not yet been implemented.

## Attribution

Fantasy data provided by [Yahoo Fantasy](https://sports.yahoo.com/fantasy/).

This project is independent and is not affiliated with or endorsed by Yahoo.
