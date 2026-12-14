# DEPENDENCIES.md — Godelmann-Chatbot

> Ebene: Repo. **Policy und Ausnahmen-Log** der Abhängigkeits-Pflege — *nicht* der
> Mechanismus. Der Mechanismus ist die Bot-Konfiguration (unten). Voller Prozess:
> node-weiter Skill `/XODER-dependency-update`.
>
> **Stand: 2026-12-14** (Run-Log 14.12. ergänzt; Erst-Einrichtung 2026-08-04). Der
> Bot-Ist-Zustand (Cooldown, offene PRs, Alerts, Pause) steht in [`DEPENDABOT.md`](DEPENDABOT.md)
> und gilt im Zweifel vor der Tabelle unten.

## Ökosystem

npm — `package-lock.json` — **ein** Lockfile, kein zweites daneben.

## Mechanismus (das Primäre)

| | |
|---|---|
| Bot | **Dependabot** — [`.github/dependabot.yml`](../.github/dependabot.yml) |
| Zeitplan | wöchentlich, montags 06:00 Europe/Berlin |
| PR-Basis | `main` (Default-Branch dieses Repos) |
| Offene PRs | höchstens 5 gleichzeitig |
| **Cooldown** | Patch **3 Tage** · Minor **7** · Major **14** — bei *Sicherheits*-Updates greift er bewusst **nicht** |
| Auto-Merge | **keiner.** Jeder PR wird gesehen und entschieden |

**Warum der Cooldown der eigentliche Schutz ist:** Ohne Wartezeit adoptiert man frisch
veröffentlichte Fassungen sofort — und genau in diesem Fenster liefen die npm-Lieferketten-Angriffe
2025 (chalk/debug am 08.09., Shai-Hulud am 11./12.09.; rund 2,5 Stunden bis zum Takedown). Ein Bot
ohne Cooldown ist deshalb kein Schutz, sondern ein automatischer Übernahmeweg.

**Warum Majors nie automatisch laufen:** Ein Major bricht per Definition etwas. Die PRs entstehen,
damit sie sichtbar sind — übernommen werden sie von Hand, nach Gates.

## Cadence

| Spur | Tempo |
|---|---|
| Sicherheit | Tage — cooldown-frei |
| Wartung (Lockfile-Auffrischung) | monatlich |
| Majors | bewusst, eigener Takt |

## Gates vor jedem Merge

```sh
npm run build   # = tsc --noEmit + Vite lib-Build, 0 Fehler
npm run lint    # 0 Errors
# Bundle-Gate: dist/chatbot-widget.v1.js < 80 kB gzip
```

## Run-Log — **nur Ausnahmen**

Routine-Merges stehen in git; hier nur, was zurückgestellt wurde, was gebrochen ist und welche
Majors von Hand kamen.

### 2026-12-14 — Security-Spur (`a8b26b6`, nur Lockfile)

- **Angewandt, Ranges unverändert:** `npm audit fix --before=2026-12-07T17:00:27Z` (168 h für
  alles), kein `--force`, `package.json` unberührt, kein Major einer direkten Abhängigkeit.
  `npm audit` **15 → 0** (vorher 1 critical, 6 high, 8 moderate), `--omit=dev` **0 → 0** — das
  Repo hat keine Laufzeit-Abhängigkeiten, alles Gemeldete lief nur beim Bauen und Linten.
- **Direkt (innerhalb der Range):** vite 8.1.4 → 8.4.1 (high, fünf Advisories),
  typescript-eslint 8.57.2 → 8.74.0. **Transitiv:** rolldown 1.1.5 → 1.3.4, postcss 8.5.17 →
  8.5.34, nanoid 3.3.16 → 3.3.20, source-map-js 1.2.1 → 1.3.0, cross-spawn 7.0.6 → 7.1.2
  (critical), js-yaml 4.3.0 → 4.3.3, brace-expansion 1.1.13 → 1.1.22 und 5.0.7 → 5.1.4,
  `@humanfs/node` 0.16.7 → 0.16.8, lightningcss 1.32.0 → 1.33.0, picomatch 4.0.5 → 4.0.7.
- **Knappe Marge:** `brace-expansion` 5.1.4 war 177 h alt (`[margin=9h]` über 168 h); schließt
  einen **high**-Befund und wäre damit ohnehin cooldown-frei.
- **Grenzfall, bewusst übernommen:** die verschachtelte Kopie von `minimatch` unter
  `@typescript-eslint/typescript-estree` wechselt 10.2.4 → **11.0.10**, weil `typescript-estree`
  8.74 selbst `minimatch ^11` verlangt (Eltern-Update = Minor, 168 h erfüllt). Als eigener Major
  gezählt wären 336 h nötig, 11.0.10 war beim Lauf 333 h alt. 11.0.9 trägt GHSA-3924 (low). Nur
  Lint. Gleiche Entscheidung wie am selben Tag in Gravelli.
- **Gates vorher und nachher grün:** `npm run build` (tsc + Vite) ok, `npm run lint` 0 Fehler.
  Bundle `dist/chatbot-widget.v1.js` 101891 → 101574 Bytes, gzip 28291 → 28247 (Gate < 80 kB), also
  **nicht byte-gleich** (neuer Bundler); nichts ausgeliefert.
- **Bot-PRs:** geschlossen als überholt #1 (vite 8.2.1) und #5 (typescript-eslint 8.65.0); offen bleiben #2 (typescript 7, Major), #3 (eslint 10, Major) und #4 (globals 17.8.0, Minor ohne Advisory, Wartungs-Spur).
- **Befund:** Dependabot war **pausiert** (`paused: true`), nach dem Schließen `paused: false`.
  GitHub meldete 0 Alerts bei 15 `npm audit`-Treffern, weil der Abhängigkeitsgraph für dieses
  Repo nichts liefert (SBOM 404, 0 Manifeste). Details in `DEPENDABOT.md`.

### 2026-08-04 — Erst-Einrichtung

- **Bot eingerichtet** (vorher keiner). **0 offene Meldungen** — das Widget hat bewusst kaum
  Abhängigkeiten (Vanilla TypeScript, kein Framework). Der Bot ist hier Vorsorge, keine Aufräumung.
