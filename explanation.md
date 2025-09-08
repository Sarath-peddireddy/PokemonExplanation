## Acceptance Criteria
- Connects to PokéAPI; normalizes stats, types, abilities, moves (power, accuracy, damageClass, shortEffect), evolution chain; caches locally for offline reuse
- MCP resource `pokemon://{name}` works; examples provided
- MCP tool `simulate` works; inputs include pokemon1, pokemon2, optional moves, level=50 default, seed=42 default
- Engine implements type chart, STAB, accuracy, Speed-based turn order, statuses (paralysis, burn, poison)
- Deterministic with seed; returns winner, total_turns, remaining_hp, announcer-style battle_log
- README includes install/run/examples; `test_battle.py` demonstrates Pikachu vs Charizard

Final: Pass — repository meets assignment requirements


## 1) Full Code Walkthrough

### server.py
- Purpose: Exposes an MCP resource and tool using FastMCP; runs the server
- Role: MCP layer (resources + tools), transport: STDIO
- External: Imports `get_pokemon_data` (data), `simulate_battle` (engine)
- Resource: `pokemon://{name}` → returns normalized JSON
- Tool: `simulate(pokemon1, pokemon2, moves1?, moves2?, level=50, seed=42)` → battle result JSON
- Entrypoint: `main()` starts FastMCP server
- Failure modes: Upstream HTTP errors, invalid names; forwarded as errors to MCP client

Key signatures
- pokemon_resource(name: str) -> dict
- simulate(pokemon1: str, pokemon2: str, moves1: Optional[List[str]], moves2: Optional[List[str]], level: int, seed: int) -> dict


### data.py
- Purpose: Fetches and normalizes Pokémon data from PokéAPI; caches JSON for offline reuse
- Role: Data layer (for resource and battle engine)
- Endpoints: pokemon, species→evolution_chain, move
- Caching: `.cache/pokemon|move|species|evolution/*.json`
- Concurrency: Async; move fetches limited via Semaphore(10)
- Errors: HTTP errors surfaced as `ValueError("pokemon not found")`

Normalization schema
- id: int
- name: str
- base_stats: hp, attack, defense, special_attack, special_defense, speed
- types: List[str]
- abilities: List[str]
- moves: List[{ name, type, power, accuracy, pp, damage_class, short_effect }]
- evolution_chain: List[str]

Key functions
- get_pokemon_data(name_or_id: str) -> dict
- fetch_pokemon(name_or_id: str) -> dict
- fetch_move(client, name_or_id: str) -> dict


### battle.py
- Purpose: Battle engine with type chart, STAB, accuracy, statuses, damage calc, announcer logs
- Role: Domain logic for MCP tool `simulate`
- Statuses: paralysis (25% skip, speed↓), burn (Atk/2, end-of-turn chip), poison (end-of-turn chip)
- Turn order: Effective Speed; tie → RNG coin flip
- Determinism: `random.Random(seed)`
- Output JSON: { winner, total_turns, remaining_hp, battle_log[] }

Key functions
- simulate_battle(pokemon1, pokemon2, moves1?, moves2?, level=50, seed=42) -> dict
- _stab(type, user_types) -> float
- _type_multiplier(move_type, target_types) -> float
- _choose_default_moves(pokemon_json) -> List[str]
- _move_by_name(pokemon_json, name) -> move_json|None
- _effective_speed(speed, status) -> int
- _effective_attack(stats, damage_class, status) -> float
- _effective_defense(stats, damage_class) -> float
- _apply_dot(hp, max_hp, status) -> int
- _can_act(rng, status) -> bool
- _calc_damage(rng, level, power, atk, def, stab, typeMult) -> int

Assumptions
- No PP, abilities effects, items, crits, weather, stat stages; simplified for assignment
- Max HP approximation: `hp_max = base_hp*2 + level + 10`
- Default moves: top 4 by power


### test_battle.py
- Purpose: Smoke test printing announcer lines then winner, total turns, remaining HP
- Validates: Deterministic outcome and log structure


### pyproject.toml
- Purpose: Packaging metadata; console script `pokemon-mcp-server = server:main`
- Build system: setuptools


### requirements.txt
- Purpose: Direct install path
- Contents: fastmcp, httpx, pydantic


### README.md
- Purpose: Install/run instructions, resource/tool examples, caching note, testing command


## 2) Battle Engine Deep Dive

Damage formula
- Let L=level, P=power, A=effective attack, D=effective defense, S=STAB (1 or 1.5), T=type multiplier, R∼Uniform[0.85,1.0]
- Base = ((2L/5 + 2) × P × (A/D) / 50) + 2
- Damage = floor(Base × S × T × R), min 1

Worked example (illustrative)
- L=50, P=90 (Flamethrower), A=109 (SpA), D=100 (SpD), S=1.5 (Fire user), T=2.0 (vs Grass)
- (2L/5+2)=22; Base≈((22×90×1.09)/50)+2≈45.164 → Damage≈floor(45.164×1.5×2.0×0.95)=128

STAB
- If move.type in user.types → 1.5; else 1.0

Type multiplier
- Multiply effectiveness across defender types from `TYPE_EFFECTIVENESS[move.type][def_type]` with default 1.0; immunities are 0.0

Statuses
- Paralysis: 25% turn skip; Speed×0.5 for turn order
- Burn: Physical Attack×0.5; end-of-turn chip = max(1, floor(maxHP/8))
- Poison: End-of-turn chip = max(1, floor(maxHP/8))

Turn order
- Compare effective Speed; if equal, pick randomly; if first KO occurs, later actor may be skipped

Randomness & reproducibility
- Single RNG seeded by `seed`; replay with same inputs yields identical logs and outcome


## 3) PokéAPI & Data Layer

Endpoints
- Pokémon: `GET https://pokeapi.co/api/v2/pokemon/{name-or-id}/`
- Species: `pokemon.species.url`
- Evolution chain: `species.evolution_chain.url`
- Move: `GET https://pokeapi.co/api/v2/move/{name-or-id}/`

Normalization
- Pokémon summary JSON exactly:
```json
{
  "id": 25,
  "name": "pikachu",
  "base_stats": {
    "hp": 35,
    "attack": 55,
    "defense": 40,
    "special_attack": 50,
    "special_defense": 50,
    "speed": 90
  },
  "types": ["electric"],
  "abilities": ["static", "lightning-rod"],
  "moves": [
    {
      "name": "thunderbolt",
      "type": "electric",
      "power": 90,
      "accuracy": 100,
      "pp": 15,
      "damage_class": "special",
      "short_effect": "Deals damage; may paralyze the target."
    }
  ],
  "evolution_chain": ["pichu", "pikachu", "raichu"]
}
```

Caching
- Location: `.cache/pokemon|move|species|evolution/*.json`
- Format: JSON; no automatic invalidation
- Offline: After first fetch, resource/tool run from cache

Errors
- Invalid name or HTTP errors → `ValueError("pokemon not found")` propagated to MCP client


## 4) MCP Interface & Usage

Resources
- `pokemon://{name}`

Tool
- `simulate`

Sample resource query (MCP Inspector)
- URI: `pokemon://pikachu`
- Response: normalized JSON as above

Sample tool invocation payload
```json
{
  "name": "simulate",
  "arguments": {
    "pokemon1": "pikachu",
    "pokemon2": "charizard",
    "level": 50,
    "seed": 42
  }
}
```

Expected tool output
```json
{
  "winner": "charizard",
  "total_turns": 2,
  "remaining_hp": {"pikachu": 0, "charizard": 195},
  "battle_log": [
    "Turn 1: Charizard used Hyper Beam! Pikachu took 126 damage (HP left: 4).",
    "Turn 1: Pikachu used Focus Punch! It’s not very effective... Charizard took 21 damage (HP left: 195).",
    "Turn 2: Charizard used Focus Punch! Pikachu took 122 damage (HP left: 0). Pikachu fainted!"
  ]
}
```


## 5) Interview Prep

Cheat-sheet
- Architecture: FastMCP server (STDIO) + resource + tool; data via PokéAPI + JSON cache; pure battle engine with deterministic RNG
- Core algorithm: Speed-based turn order; accuracy gates; damage formula with STAB × type multiplier × randomness; statuses: paralysis/burn/poison; end-of-turn DOT
- Commands (PowerShell):
  1) `\.venv\Scripts\python.exe test_battle.py`
  2) `\.venv\Scripts\python.exe -c "import server; server.main()"`
- Talking points: deterministic seed; offline cache; normalized schema; announcer logs; tie-breaking; modular layers; async move fetch with Semaphore; safety turn cap; extensibility; full type chart; concise error model

20 likely questions with brief answers
1) Why FastMCP? Standard MCP decorators, minimal boilerplate, good tooling
2) Determinism? Single RNG seeded; identical inputs → identical outputs
3) API load control? JSON cache + capped concurrency
4) Offline? Uses cache after first run
5) Default moves? Top 4 by power for consistent demos
6) Why exclude abilities/items? Scope focus; easy to extend
7) Immunities? Type multiplier 0.0; damage reduced accordingly
8) Min damage? Floor with min 1 per simplified spec
9) Burn effect scope? Physical attack only
10) Paralysis mechanics? 25% skip + speed halving
11) Status stacking? Single status; further inflictions ignored
12) Speed ties? RNG coin flip
13) Crits? Not implemented; out-of-scope
14) Casing? Lowercased slugs; PokéAPI tolerant
15) Error shaping? Simplified message for LLMs
16) Weather/items extension? Inject modifiers around calc and speed/attack
17) Realism vs simplicity? Chosen simplicity to meet brief
18) Log style? Human-readable announcer for clarity
19) HTTP mode? Possible via FastMCP options; using STDIO here
20) Pre-warm cache? Script provided to fetch common Pokémon

Non-tech analogy
- It’s like a sports commentator who looks up each player’s stats from an official almanac and then narrates the match using fair, consistent rules for strengths, weaknesses, and conditions like fatigue or injuries.


## 6) Running On Another Machine

Prerequisites
- Python 3.11.x
- PowerShell: `python --version`
- Bash: `python3 --version`

Setup (PowerShell)
1) `git clone <repo-url> pokemon-mcp`
2) `cd pokemon-mcp`
3) `python -m venv .venv`
4) `\.venv\Scripts\python.exe -m pip install --upgrade pip`
5) `\.venv\Scripts\python.exe -m pip install -r requirements.txt`
6) Test: `\.venv\Scripts\python.exe test_battle.py`
7) Server: `\.venv\Scripts\python.exe -c "import server; server.main()"`

Setup (Bash)
1) `git clone <repo-url> pokemon-mcp`
2) `cd pokemon-mcp`
3) `python3 -m venv .venv`
4) `./.venv/bin/python -m pip install --upgrade pip`
5) `./.venv/bin/python -m pip install -r requirements.txt`
6) Test: `./.venv/bin/python test_battle.py`
7) Server: `./.venv/bin/python -c "import server; server.main()"`

Pre-warm cache (PowerShell)
```powershell
\.venv\Scripts\python.exe - << 'PY'
import asyncio
from data import get_pokemon_data
async def main():
    for n in ["pikachu","charizard","bulbasaur","squirtle","charmander"]:
        print("Fetching", n)
        await get_pokemon_data(n)
asyncio.run(main())
PY
```


## 7) Troubleshooting & QA

Checks
1) Python 3.11.x present
2) Dependencies install cleanly
3) First test run downloads data; subsequent runs faster
4) `test_battle.py` prints announcer lines + winner + counts
5) Cache files appear under `.cache`
6) Cache JSON includes normalized fields
7) MCP server shows FastMCP banner and waits for client
8) MCP Inspector resource `pokemon://pikachu` works
9) Tool `simulate` returns JSON with ordered `battle_log`
10) Determinism with fixed seed
11) Invalid Pokémon returns error
12) Offline run succeeds when cache is present

Common fixes
- ExecutionPolicy blocks venv activation: call `\.venv\Scripts\python.exe` directly
- Missing httpx: `pip install -r requirements.txt`
- Name typos: use lowercase canonical names
- Timeouts: retry; ensure connectivity

Determinism validation
- Run test twice with same seed; logs match exactly


## 8) Packaging & Submission

Include
- server.py, data.py, battle.py, test_battle.py, pyproject.toml, requirements.txt, README.md

Zip (PowerShell)
```powershell
Compress-Archive -Path server.py,data.py,battle.py,test_battle.py,pyproject.toml,requirements.txt,README.md -DestinationPath pokemon-mcp-server.zip -Force
```

Submission note
- MCP server with Pokémon data resource and battle simulator implemented; normalized schema, JSON cache for offline use, deterministic engine with announcer logs; README and test included for easy verification


## 9) Optional Patches

Move resource (if desired)
```diff
--- server.py
+++ server.py
@@
 from data import get_pokemon_data
 from battle import simulate_battle
+from data import fetch_move
+import httpx
@@
 @mcp.resource("pokemon://{name}")
 async def pokemon_resource(name: str):
     data = await get_pokemon_data(name)
     return data
+
+@mcp.resource("move://{name}")
+async def move_resource(name: str):
+    async with httpx.AsyncClient() as client:
+        return await fetch_move(client, name)
```

Improved error message
```diff
--- data.py
+++ data.py
@@
 async def get_pokemon_data(name_or_id: str):
     try:
         return await fetch_pokemon(name_or_id)
     except httpx.HTTPStatusError as e:
-        raise ValueError("pokemon not found") from e
+        status = e.response.status_code if e.response is not None else "unknown"
+        raise ValueError(f"pokemon not found: {name_or_id} (status {status})") from e
```

Restore requirements.txt if corrupted
```powershell
@'
fastmcp>=0.1.0
httpx>=0.27.0
pydantic>=2.8.2
'@ | Set-Content requirements.txt
```
