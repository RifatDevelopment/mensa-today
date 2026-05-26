---
name: mensa-today
description: Returns today's lunch menu of a German university canteen via the public OpenMensa API (no API key). First run needs a one-time city/canteen setup.
version: 0.1.0
metadata:
  openclaw:
    homepage: "https://openmensa.org"
    requires:
      bins: ["python3"]
    tags: ["mensa", "food", "student", "openmensa"]
    categories: ["information", "productivity"]
    license: "MIT-0"
    keywords:
      - mensa
      - openmensa
      - canteen
      - lunch
      - student
      - campus
  clawdbot:
    homepage: "https://openmensa.org"
    requires:
      bins: ["python3"]
    tags: ["mensa", "food", "student", "openmensa"]
    categories: ["information", "productivity"]
    license: "MIT-0"
    keywords:
      - mensa
      - openmensa
      - canteen
      - lunch
      - student
      - campus
---

# Mensa-Today

Returns the daily menu of a German university canteen, sourced from the public OpenMensa API (`https://openmensa.org`). No API key needed.

## When to use

Trigger this skill when the user asks for today's (or another day's) canteen / "Mensa" menu, e.g. *"What's for lunch at the Mensa today?"* or *"Mensaplan heute"*.

## Setup (one-time)

The skill stores a local `config.json` next to the script with the user's chosen canteen(s). On first use, run:

```bash
python3 {baseDir}/mensa_today.py --setup "<city>"
```

This pages through `/api/v2/canteens` on OpenMensa, lists every canteen in `<city>`, and asks the user to pick one (or save all as aliases). The result is written to `{baseDir}/config.json` (gitignored).

## Usage

```bash
# Today's menu for the default canteen
python3 {baseDir}/mensa_today.py

# A specific canteen by name (substring match against saved aliases)
python3 {baseDir}/mensa_today.py "UniCampus Magdeburg"

# A different date
python3 {baseDir}/mensa_today.py --date 2026-06-01
```

Output:
```
2026-05-26 - Menu (student price)
- Spaghetti Bolognese - 2.80 EUR
- Couscous - 2.60 EUR (vegetarian)
- Soup - 1.80 EUR (vegan)
```

## Network egress

The skill makes outbound HTTPS calls to `openmensa.org` only. No other hosts. No credentials, no user data sent.

## Files

- `mensa_today.py` — entry point (no third-party deps, stdlib only)
- `config.json` — created on first `--setup`, holds chosen canteen ids (gitignored)
- `README.md`, `LICENSE.md`
