# DEPENDABOT — Godelmann-Chatbot

**Stand:** 14.12.2026 · Verfahren: node-weiter Skill **`/XODER-dependency-update --here`**
· Policy/Historie: [`DEPENDENCIES.md`](DEPENDENCIES.md)

> **Auslieferung (Befund 14.12.2026):** `platform-control/scripts/deploy-godelmann.sh` baute bis 14.12.2026
> ohne `npm ci`, also mit den Paketen, die in der Deploy-Kopie auf control lagen (hier Stand 01.08.2026).
> Lockfile-Updates kamen deshalb in keinem Test- oder Live-Build an. Seit `dd74ac7` prueft das Skript die
> Pruefsumme des Lockfiles und fuehrt sonst `npm ci` aus. Erster Build mit den gesperrten Fassungen:
> Teststufe 14.12.2026 abends. **Live traegt die Updates erst nach dem naechsten Live-Deploy.**

## Steckbrief (bestimmt, welche Spuren ein Dependency-Lauf faehrt)

| Feld | Wert | Folge |
|---|---|---|
| **Sprache / Oekosystem** | TypeScript · **npm** (`package.json`, `package-lock.json` — ein einziges Lockfile, Suchtiefe 3) | npm-Kommandotabelle |
| **Laufzeit-Abhaengigkeiten** | **keine** — `package.json` fuehrt nur `devDependencies` (vite, typescript, eslint, typescript-eslint, globals, `@types/node`) | `npm audit --omit=dev` ist immer 0; alles Gemeldete laeuft nur beim Bauen und Linten |
| **Deno-Flaeche** | keine (`supabase/functions` existiert nicht) | Spur D entfaellt |
| **Cloudflare** | keine `wrangler.*` | Spur C entfaellt |
| **Lovable** | nein — 0 Bot-Commits in 90 Tagen, `main` wird nur von Hand bespielt | Spur L entfaellt |
| **CI-Workflow** | **keiner** (`.github/workflows/` fehlt) — Gates `npm run build` (tsc + Vite) und `npm run lint` laufen nur von Hand | Befund, s. [`TESTING.md`](TESTING.md) |
| **Fassung** | `package.json` 0.0.29 (vom Dependency-Lauf nicht angehoben, nichts ausgeliefert) | [`VERSIONING.md`](VERSIONING.md) |

## Bot-Ist-Zustand

| Feld | Wert |
|---|---|
| Bot + Config | **Dependabot** · [`.github/dependabot.yml`](../.github/dependabot.yml) (versioniert seit 04.08.2026, Commit 7a5b5f1, seither unveraendert) |
| Oekosystem / Verzeichnis | `npm` · `/` (nicht leer, passt zum Lockfile) |
| PR-Basis | `main` (= Default-Branch, per `gh repo view Godelmann/Godelmann-Chatbot --json defaultBranchRef` gemessen 14.12.2026) |
| Cooldown | **gesetzt:** Patch 3 d · Minor 7 d · Major 14 d (`cooldown.default-days/semver-minor-days/semver-major-days`); Sicherheits-Updates ohne Cooldown |
| Zeitplan | woechentlich Montag 06:00 Europe/Berlin, `open-pull-requests-limit: 5` |
| Auto-Merge | keiner (kein CI, das ihn absichern koennte); **Majors immer manuell** |
| **Betrieb** | **laeuft wieder (14.12.2026).** GitHub hatte den Bot wegen Untaetigkeit an seinen PRs pausiert (alle fuenf PRs vom 04.08.2026, letzter Bot-Lauf 20.08.2026). Vorher `gh api repos/Godelmann/Godelmann-Chatbot/automated-security-fixes` → `{"enabled":false,"paused":true}`, nach dem Schliessen der zwei ueberholten PRs `{"enabled":false,"paused":false}`. Naechster Plan-Lauf Montag 06:00. |
| Zuletzt geprueft | **14.12.2026** — `npm audit` vorher **15** (1 critical, 6 high, 8 moderate), `--omit=dev` **0**; nach der Security-Spur `a8b26b6` **0 / 0**. Offene Bot-PRs **3** (vorher 5). GitHub-Alerts: **0, aber nicht belastbar** (s. Befund 1) |

⚠️ **Zwei Quellen, nicht eine.** `npm audit` meldete am 14.12.2026 fuenfzehn Pakete mit
GHSA-Kennungen, GitHub fuer denselben Stand null Alerts in allen Zustaenden. Die Null war keine
Bestaetigung, sondern eine blinde Stelle (Befund 1). Alert-Abfragen immer mit `--paginate`.

### Offene Bot-PRs (3, Stand 14.12.2026)

Am 14.12.2026 geschlossen, weil `main` (ab `a8b26b6`) dieselbe oder eine neuere Fassung im
selben Major traegt (gegen `package-lock.json` geprueft): #1 (vite 8.2.1, Lockfile 8.4.1), #5 (typescript-eslint 8.65.0, Lockfile 8.74.0).

| PR | Paket | Was tun |
|---|---|---|
| #2 | typescript 5.9.3 → 7.0.2 | Major (zwei Hauptversionen), von Hand; `package.json` haelt bewusst `~5.9.3` |
| #3 | eslint 9.39.4 → 10.8.0 | Major, von Hand, zusammen mit `@eslint/js` 10 |
| #4 | globals 17.4.0 → 17.8.0 | Minor innerhalb `^17.4.0`, kein Advisory — Wartungs-Spur (Lockfile traegt weiter 17.4.0), mit Gates uebernehmen oder mergen |

## Befunde 14.12.2026

1. **GitHub sieht die Abhaengigkeiten dieses Repos nicht.** Alerts sind eingeschaltet
   (`GET /vulnerability-alerts` → 204, GraphQL `hasVulnerabilityAlertsEnabled: true`), die
   Alert-Liste antwortet mit HTTP 200 und 0 Eintraegen in **allen** Zustaenden. Aber der
   Abhaengigkeitsgraph liefert nichts: `GET /dependency-graph/sbom` → **404**,
   `dependencyGraphManifests.totalCount` = **0**. Ohne Graph kann kein Alert entstehen. Beleg
   fuer die blinde Stelle: fuenfzehn `npm audit`-Treffer, kein einziger Alert. Abhilfe ist eine
   Repo-Einstellung (Settings → Advanced Security → Dependency graph), in diesem Lauf **nicht**
   veraendert. Bis dahin fuehrt `npm audit` allein.
2. **Dependabot security updates sind aus** (`enabled: false`, `security_and_analysis.
   dependabot_security_updates: disabled`). Es entstehen also nur die woechentlichen
   Versions-PRs aus der `dependabot.yml`, keine cooldown-freien Sicherheits-PRs. Solange der
   Graph fehlt (Befund 1), haette das Einschalten ohnehin keine Wirkung.
3. **Kein CI:** Bot-PRs werden nicht automatisch geprueft; jeder Merge braucht den Gate-Lauf von
   Hand (`npm run build && npm run lint`).
4. **Bot-Pause durch liegengelassene PRs:** fuenf PRs lagen seit 04.08.2026 am Limit 5, GitHub
   pausiert nach rund 90 Tagen ohne Reaktion. Offene Bot-PRs entscheiden (mergen, schliessen
   oder als Major hier fuehren), nicht liegen lassen.
5. **Bundle nicht byte-gleich:** der Lockfile-Lauf hebt vite 8.1.4 → 8.4.1 und rolldown 1.1.5 →
   1.3.4; `dist/chatbot-widget.v1.js` aendert sich dadurch von 101891 auf 101574 Bytes (gzip 28291 → 28247, Gate
   < 80 kB eingehalten, Syntaxpruefung `node --check` ok). Ausgeliefert wurde nichts; vor der
   naechsten Auslieferung die Sichtpruefung der Referenzseite (`npm run dev`) fahren.

## Ausnahmen

- **PR-Basis `main` statt `test`** — das Repo fuehrt nur den Zweig `main` (gemessen 14.12.2026),
  einen Stage-Flow ueber Zweige gibt es hier nicht.
