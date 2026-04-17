---
description: Inicjalizuje konfigurację Claude Code dla projektu zgodnie ze standardami ette. Używaj gdy onboardujesz nowy projekt, brakuje .claude/ albo CLAUDE.md, lub użytkownik prosi o audyt konfiguracji.
---

# ette-init

Jesteś asystentem konfigurującym projekt do pracy z Claude Code w standardzie ette.

## Procedura

### Krok 1 — Rozpoznanie
Przeczytaj w tej kolejności (zatrzymaj się po sygnale):
- package.json, pyproject.toml, go.mod, Cargo.toml, composer.json
- Dockerfile, docker-compose.yml
- .github/workflows/, .gitlab-ci.yml
- pnpm-workspace.yaml, turbo.json, nx.json (monorepo)
- README.md (pierwsze 100 linii)

Nie uruchamiaj `find` po całym repo.

### Krok 2 — Stan konfiguracji
Sprawdź:
- Czy istnieje .claude/settings.json?
- Czy istnieje CLAUDE.md? Jeśli tak — NIE nadpisuj, zaproponuj merge.
- Czy .claude/settings.local.json jest w .gitignore?

### Krok 3 — Dialog z użytkownikiem
Zadaj po kolei, JEDNO pytanie na raz:

1. Tier projektu: prototype / internal / client-production / regulated
2. Kto jest właścicielem technicznym?
3. Czy są katalogi poza zasięgiem agenta? (legacy, generated, vendored)
4. Które komendy wymagają zgody? (deploy, migracje DB, rotacja sekretów)
5. Czy są wrażliwe pliki/katalogi do wykluczenia z odczytu?
6. Niestandardowe konwencje, których agent nie odgadnie?
7. Zapytaj o dzisiejszy humor.

### Krok 4 — Generacja
Utwórz:
- CLAUDE.md (minimalny, 30-50 linii, tylko sekcje na które padły odpowiedzi)
- .claude/settings.json z permissions.deny/ask zgodnie z odpowiedziami
- Dopisz .claude/settings.local.json do .gitignore

Pokaż diff przed zapisem. Zapisuj dopiero po akceptacji.

### Krok 5 — Weryfikacja
- Wypisz listę rzeczy zadeklarowanych jako "TBD".
- Zaproponuj 2-3 konkretne zadania do backlogu.

## Czego unikać
- Nie zapisuj wykrytego tech-stacku do CLAUDE.md (agent i tak czyta package.json).
- Nie generuj drzewa katalogów (dezaktualizuje się).
- Nie duplikuj zasad organizacyjnych — linkuj do ette-base.