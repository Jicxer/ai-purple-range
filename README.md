# AI Purple-Team Range

A self-contained lab for studying **AI-driven offensive security against a
defended target**. An AI agent (HexStrike + a local LLM) plays the red team;
a ModSecurity/OWASP-CRS WAF with centralized logging (Loki + Grafana) plays
the blue team. You run the loop, watch detections fire, find the gaps, and
tune the defense — a full purple-team cycle on one machine.

Built as a learning + research project: *what does an autonomous attacker
look like to a defender, and where do open-source defenses catch it versus
miss it?*

> ### ⚠️ Authorized use only
> This range exists to attack **a vulnerable app you run yourself**. The only
> target is the local, WAF-fronted OWASP Juice Shop at `http://localhost:8080`.
> Every service binds to `127.0.0.1`. **Never** point the AI agent at any host
> you do not own or have written authorization to test. The autonomy that makes
> this interesting is also what makes an out-of-scope mistake serious.

## Architecture

```
  HexStrike + local LLM            ModSecurity + OWASP CRS            OWASP
  (AI red team, runs    ──HTTP──▶  (WAF, :8080, logs every   ──────▶  Juice Shop
   outside compose)                 request as JSON)                  (internal only)
                                          │
                                          │ JSON audit log
                                          ▼
                                   Promtail ──▶ Loki ──▶ Grafana
                                                          (blue-team dashboards, :3001)
```

- **Red team** — an AI agent sends attack traffic at the WAF.
- **WAF** — ModSecurity v3 + OWASP Core Rule Set inspects, logs, optionally blocks.
- **Target** — Juice Shop, reachable *only* through the WAF (no host port).
- **Blue team** — Promtail ships WAF logs to Loki; you analyze in Grafana.

## Quickstart

```bash
git clone <your-repo-url> ai-purple-range
cd ai-purple-range
cp .env.example .env
./scripts/up.sh
./scripts/healthcheck.sh
```

Then:
1. Grafana at http://localhost:3001 (`admin` / `lab`) — import dashboard **ID 22221**.
2. Serve a model in LM Studio; wire HexStrike to it (`attacker/hexstrike.env.example`).
3. Point the agent at `http://localhost:8080` using `attacker/scope-prompt.md`.
4. Run the purple-team loop (`docs/02-purple-team-loop.md`).

## The loop in one paragraph

Start the WAF in **DetectionOnly** and run the agent — note which techniques
alert and which slip by silently (your detection gaps). Flip the WAF to
**blocking** (`./scripts/flip-blocking.sh on`) and re-run — watch what gets
stopped and how the agent *adapts*. Then **tune**: write custom detections for
the misses, exclusions for the false positives, raise paranoia, and measure
detection coverage and block rate across runs. The trend is your result.

## Repo layout

```
docker-compose.yml       # the whole blue-team stack
.env.example             # tunables: rule engine, paranoia, thresholds
config/
  promtail-config.yaml   # WAF JSON audit log -> Loki
  modsec/custom-rules.conf  # your Phase 3 detections + exclusions
grafana/                 # auto-provisioned Loki datasource + import notes
attacker/                # HexStrike -> LM Studio config + scoped objective
scripts/                 # up / down / healthcheck / flip-blocking
docs/                    # 00 prerequisites -> 03 tuning
```

## Documentation
- [00 - Prerequisites](docs/00-prerequisites.md)
- [01 - Setup](docs/01-setup.md)
- [02 - The Purple-Team Loop](docs/02-purple-team-loop.md)
- [03 - Tuning the Defense](docs/03-tuning.md)

## Credits / components
OWASP Juice Shop · OWASP Core Rule Set + ModSecurity · Grafana Loki + Promtail
· HexStrike-AI. All trademarks belong to their owners.

## License
MIT — see [LICENSE](LICENSE).
