# LiftLog PWA

## Biblioteka ćwiczeń

Wbudowana baza zawiera dokładnie 500 pozycji w 12 grupach mięśniowych.

| Grupa | Liczba |
|---|---:|
| Klatka | 55 |
| Plecy | 65 |
| Barki | 45 |
| Biceps | 35 |
| Triceps | 35 |
| Przedramiona | 25 |
| Czworogłowe | 40 |
| Dwugłowe uda | 35 |
| Pośladki | 40 |
| Łydki | 25 |
| Brzuch | 45 |
| Core | 55 |
| **Razem** | **500** |

Dane źródłowe: `exercises.json` (łatwa edycja) oraz `exercises.js` (ładowane przez aplikację). Każda pozycja ma ID, grupę główną, mięśnie pomocnicze, sprzęt, poziom trudności, wzorzec ruchowy i notatkę.

## Publikacja

1. Wgraj wszystkie pliki z tego folderu do katalogu głównego repozytorium GitHub.
2. GitHub → Settings → Pages → Deploy from a branch → `main` → `/root`.
3. Po wdrożeniu otwórz stronę i odśwież aplikację.

## Dane użytkownika

Historia i własne wpisy pozostają w IndexedDB na urządzeniu. Przed aktualizacją wykonaj eksport JSON z aplikacji.


## Workout Randomizer v4
- Duration slider: 45–120 minutes in 5-minute increments.
- Muscle-group on/off toggles; selection is saved locally.
- Generate button builds a session from selected groups and the exercise library.
- Reroll replaces one exercise within its muscle group.


## Profil sprzętowy (v5)

Randomizer ma filtry dostępnego sprzętu: maszyny, wyciągi, hantle i ławki, sztangi i rack, masa ciała oraz inne. Profil domyślny odpowiada zgłoszonemu wyposażeniu siłowni. Generator i Reroll respektują wybrane kategorie sprzętu. Cardio (bieżnia, rower, orbitrek) jest dostępne jako aktywność rozgrzewkowa/regeneracyjna, nie jako ćwiczenie siłowe z biblioteki.
