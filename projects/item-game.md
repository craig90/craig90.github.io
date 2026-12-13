---
layout: default
title: Item Game
---

[← Back](../)

# Item Game

You create a character, generate random items, equip them and compare their stats side by side.

<video autoplay loop muted playsinline controls width="100%">
  <source src="../assets/images/item-game-demo.mp4" type="video/mp4">
  Your browser doesn't support embedded video.
</video>
*Web app running with Java back end via Spring Boot*
<br>

## Architecture

A single Java back end contains the game logic and works with two front ends:

- **Shared back end (Java):** characters, item generation, equipment and stat logic.
- **Desktop app (Java Swing):** this front end was developed first and uses the same back end logic as the web app.
- **Web app (React + TypeScript + Vite):** the main UI. It talks to the back end through a **Spring Boot** REST API.


The project is a Gradle multi-module build (`shared`, `backend`, `desktop`), so both clients use the same game rules.

## How the Project Evolved

- Designed and implemented the game logic in Java, starting as a command-line program, with the goal of making it reusable for future UIs.
- Built a Swing graphical user interface on top of the back end with hover tooltips for item stats and drag-and-drop equipping.
- Built a web UI with React and connected it to the same back end with a Spring Boot REST API implementing the same hover tooltip and drag-and-drop features.

## Links

- [Source on GitHub](https://github.com/craig90/ItemGame)
- Art credits: open-licensed assets from OpenGameArt (see the repo's CREDITS.md)
