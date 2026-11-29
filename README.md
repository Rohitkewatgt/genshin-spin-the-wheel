# Genshin Spin the Wheel

A Genshin Impact-inspired challenge generator that randomly pairs playable characters with bosses, creating randomized battles for solo or multiplayer challenges.

## Overview

Genshin Spin the Wheel is a browser-based application designed to add a little randomness to Genshin Impact gameplay.

Players can set up a challenge with up to four participants. The application then generates randomized character and boss selections, allowing participants to take turns completing their assigned battles.

Each completed battle is recorded, making it possible to track challenge progress and review individual player performance.

## Features

### Player Management
- Supports up to four participants.
- Add and remove players during setup.
- Optional player-order shuffling.
- Automatic turn rotation between participants.

### Randomized Challenges
- Separate character and boss selection wheels.
- Random character and boss combinations.
- Individual character and boss reroll options.
- Special boss restrictions for certain solo challenges.

### Multiplayer Challenge System
- Round-based challenge progression.
- Automatic turn tracking.
- Win and loss recording.
- Automatic progression to the next participant.

### Battle History and Summary
- View previously completed battles.
- Review challenge history organized by round.
- Individual player statistics.
- Win, loss, and win-rate summaries.
- Reset the current challenge when needed.

### Boss Location Information
- Dedicated location information for supported bosses.
- Region and location descriptions.
- Individual boss location maps.
- Expanded map viewer with zoom and navigation controls.

## Technology Stack

- HTML5
- CSS3
- JavaScript

The application runs directly in a web browser and does not require a backend server.

## Project Structure

```text
genshin-spin-the-wheel/
│
├── assets/
│   ├── maps/
│   ├── fatui-insignia.png
│   └── wolf-insignia.png
│
├── data/
│   ├── bossLocations.js
│   ├── bosses.js
│   └── characters.js
│
├── index.html
├── script.js
└── style.css
```

## How It Works

1. Add participants to the challenge.
2. Optionally enable player-order shuffling.
3. Start the challenge.
4. Spin the character and boss wheels to generate a battle.
5. Complete the assigned battle in Genshin Impact.
6. Record the outcome as a win or loss.
7. Continue through subsequent turns and rounds.
8. Review the battle history and player statistics whenever needed.

## Project Purpose

This project was created as a personal development project to explore interactive web development, randomized selection systems, dynamic user interfaces, and game-inspired application design.

## Disclaimer

Genshin Spin the Wheel is an unofficial fan-made project. It is not affiliated with, endorsed by, or associated with HoYoverse or Genshin Impact.

All Genshin Impact names, characters, and related intellectual property belong to their respective owners.

## Developer

**Rohit Kewat**

- GitHub: [Rohitkewatgt](https://github.com/Rohitkewatgt)
- LinkedIn: [Rohit Kewat](https://www.linkedin.com/in/rohit-kewat-731395340/)
