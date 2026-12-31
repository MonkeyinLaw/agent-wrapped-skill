# Agent Wrapped — Your Year in 3D

Turn your year of AI-assisted work into an interactive 3D city. Each significant project becomes a building, related projects form districts, and short requests bring traffic to the streets. Building heights reflect documented work, while selected ambitious unfinished projects appear under construction.

## What it looks like

These screenshots come from the original Cinema Port city, a real example built from aggregated AI work history. The same city is shown with English interface labels.

![Aerial view of the Cinema Port city](screenshots/city-overview.png)

| Explore a project | Walk through the city |
| --- | --- |
| ![Project card in the city](screenshots/project-card.png) | ![Street-level view of a building](screenshots/street-view.png) |

## Use the skill

1. Download [SKILL.md](SKILL.md) and give it to a capable coding agent. For an agent runtime that supports skills, put it in a folder named `agent-wrapped` inside your skills directory.
2. Ask the agent to build your city from the history you have authorized.
3. Open the resulting interactive HTML, explore the buildings, and review the evidence and feedback form.

Example prompt:

> Use Agent Wrapped to create my interactive year-in-review city. Use only the history I authorize. Show missing data and keep the result private by default.

The city should run in a self-contained HTML/WebGL preview when supported, with walking and flying controls, project cards, evidence-based metrics, and a feedback form. It may use an interactive 2D fallback if WebGL is unavailable.

## Contents

- [SKILL.md](SKILL.md): the complete English-language Agent Wrapped specification, v0.1.0.
- [screenshots](screenshots/): visual examples from the existing city.

This repository contains the skill specification and illustrative screenshots, not a prebuilt city application or private chat-history dataset. The sample data in the skill is synthetic. Never publish a generated city containing private history without the owner's explicit approval.
