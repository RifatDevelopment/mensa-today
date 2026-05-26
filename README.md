# Mensa Today

An OpenClaw skill that returns the daily lunch menu of a German university canteen — student prices, vegan/vegetarian tags, no API key, stdlib only.

## Quickstart

```bash
# 1. Install
clawhub install mensa-today

# 2. Pick your city + canteen (one-time)
python3 ~/.openclaw/workspace/skills/mensa-today/mensa_today.py --setup "<your-city>"

# 3. Ask your OpenClaw agent
```

> What's on the menu at the Mensa today?

That's it.

## Talking to it in chat

Once configured, the agent dispatches to this skill whenever you ask about today's (or another day's) canteen menu. Examples:

> What's for lunch at the Mensa today?

> Show me tomorrow's Mensa menu.

> Mensaplan heute.

The reply lists dishes with student prices and tags vegan/vegetarian items:

```
2026-05-26 - Menu (student price)
- Spaghetti Bolognese - 2.80 EUR
- Couscous - 2.60 EUR (vegetarian)
- Soup - 1.80 EUR (vegan)
```

## First-run setup

The skill pages through OpenMensa's full canteen list, filters by the city you give it, and asks you to pick a default canteen. The choice is cached in a local `config.json` next to the script and is never sent anywhere.

```bash
python3 ~/.openclaw/workspace/skills/mensa-today/mensa_today.py --setup "Magdeburg"
```

```
Found 3 canteen(s):
  [1] Mensa UniCampus (id=109)
  [2] Mensa Herrenkrug (id=110)
  [3] Cafeteria UniCampus (id=111)
Enter the number to select one (or 'all' to save them all as aliases):
> 1
Saved 1 canteen(s). Default: Mensa UniCampus (id=109).
```

Re-run `--setup` any time to change city or canteen.

## CLI usage (advanced / debugging)

The script can be called directly. Useful for testing without going through the agent:

```bash
# Today's menu for the default canteen
python3 ~/.openclaw/workspace/skills/mensa-today/mensa_today.py

# Pick a saved canteen by substring
python3 ~/.openclaw/workspace/skills/mensa-today/mensa_today.py "unicampus"

# A different date
python3 ~/.openclaw/workspace/skills/mensa-today/mensa_today.py --date 2026-06-01
```

Vegan/vegetarian tags are derived heuristically from the meal's `notes` array — OpenMensa does not expose dedicated flags, so detection depends on the canteen labelling its dishes.

## Network egress

Outbound HTTPS to `openmensa.org` only. No credentials, no telemetry, no user data sent. Your city and canteen choice stay in `config.json` on your machine.

| URL                                                  | Method | Data sent |
|------------------------------------------------------|--------|-----------|
| `https://openmensa.org/api/v2/canteens?page=N`       | GET    | none      |
| `https://openmensa.org/api/v2/canteens/{id}/days/{date}/meals` | GET | none |

A `User-Agent: mensa-today-openclaw-skill/0.1.0` header is sent with every request so OpenMensa can identify and contact this client if needed.

## Trust

By using this skill, your requests go to **openmensa.org** (a community-run open data project). Install only if you trust that service to receive your canteen and date lookups.

## Attribution

Menu data comes from the community project [OpenMensa](https://openmensa.org). This skill is not affiliated with OpenMensa.

## License

MIT-0 (MIT No Attribution) — see [LICENSE.md](LICENSE.md). Use freely in any project, attribution not required.
