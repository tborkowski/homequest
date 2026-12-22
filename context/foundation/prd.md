---
project: "HomeQuest"
version: 1
status: draft
created: 2026-12-19
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: "below 1 request/s average, below 10 request/s at peak"
  data_volume: "below 100 MB in the first year (10 users), below 1 GB (100 users)"
timeline_budget:
  mvp_weeks: 3
  hard_deadline: null
  after_hours_only: true
---

## Vision & Problem Statement

Co tydzień, w weekend (np. w niedzielę), rodzic musi przygotować wizualną tabelkę, w której widać, kto i co ma dziś zrobić. Zadania zapisuje się na kartkach albo przekazuje ustnie, kto co ma zrobić. Brak jednego miejsca z aktualnym stanem.

Potrzebne są czytelne wersje graficzne z elastycznością dalszego rozwoju, aby osiągnąć lepsze wyniki. Skala: do 10 osób, z uwzględnieniem wzrostu do 100 osób. Przy 100 razy większej skali reguła domenowa by się nie zmieniła (każda rodzina działa niezależnie).

## User & Persona

- **Primary persona:** Rodzic, który organizuje obowiązki i zadania w rodzinie.
- **Moment sięgnięcia po produkt:** Weekend (np. niedziela), gdy trzeba przygotować tabelkę na kolejny tydzień.

### Secondary persona

- Domownicy (członkowie rodziny), którzy sprawdzają w swoim profilu, jakie zadania mają do zrobienia.

## Success Criteria

### Primary

- Pełny przepływ MVP działa od początku do końca:
  1. Rodzic otwiera link i tworzy zadania dla domowników.
  2. Domownik otwiera swój link i widzi swoje zadania.
  3. Domownik oznacza zadanie jako wykonane.
  4. Rodzic widzi status i zatwierdza wykonanie.
  5. Domownik widzi na swoim panelu ekran sukcesu z gratulacjami po zakończeniu wszystkich swoich zadań, nawet bez zatwierdzenia przez rodzica.
  6. Zadania cykliczne pojawiają się co tydzień bez ręcznego przygotowywania (podniesione z Secondary po rundzie wyzwań).

### Secondary

- Niektóre zadania cykliczne mogą być rotowane po wszystkich domownikach w sposób sprawiedliwy.

### Guardrails

- Klucz dostępu jednej osoby nigdy nie daje dostępu do profilu innej osoby.

## User Stories

### US-01: Family member completes all assigned tasks

- **Given** a parent who created a family member profile and tasks for that member
- **When** the family member opens their own link and marks all of their tasks as done
- **Then** the family member sees a congratulations screen on their panel, even before the parent approves

#### Acceptance Criteria
- The family member sees only their own tasks.
- The parent then sees the statuses and can approve or reject each completed task.

### US-02: Parent rejects a completed task

- **Given** a task marked as done by a family member
- **When** the parent rejects it, optionally with a comment
- **Then** the task returns to the family member's to-do list

## Functional Requirements

### Profiles and access

- FR-001: Parent can create a family member profile with a name and receive an access link to hand over outside the system. Priority: must-have
  > Socrates: Counter-argument considered: "the avatar is decoration that lengthens the MVP without affecting the main flow." Resolution: avatar moved out of the MVP; the profile carries only a name.
- FR-002: Family member can open their own profile with an access link and see their tasks. Priority: must-have
  > Socrates: Counter-argument considered: "a lost link means lost access with no way to recover." Resolution: FR-010 added so the parent can regenerate the link.
- FR-010: Parent can regenerate a family member's access link, which invalidates the previous link. Priority: must-have

### Task lifecycle

- FR-003: Parent can create a task for a family member. Priority: must-have
  > Socrates: Counter-argument considered: "without recurrence the parent still prepares the same thing by hand every week, so the Sunday-table pain does not go away." Resolution: recurring tasks (FR-009) raised to must-have.
- FR-004: Family member can mark a task as done. Priority: must-have
  > Socrates: Counter-argument considered: "marking proves nothing, since a member can click without doing the task." Resolution: none stated; FR kept as written.
- FR-005: Parent can see task statuses and approve a completed task. Priority: must-have
  > Socrates: Counter-argument considered: "mandatory approval of every task burdens the parent more than today's paper sheet." Resolution: none stated; FR kept as written.
- FR-006: Parent can add a comment to a completed task. Priority: must-have
  > Socrates: Counter-argument considered: "a comment is an extra feature, the parent can say it verbally." Resolution: none stated; FR kept as written.
- FR-007: Parent can reject a completed task, which returns it to the family member's to-do list. Priority: must-have
  > Socrates: Counter-argument considered: "rejecting can discourage a child and hurt motivation." Resolution: none stated; FR kept as written.
- FR-008: Family member can see a congratulations screen on their panel after completing all of their tasks, even before the parent approves. Priority: must-have
  > Socrates: User replaced the trigger: congratulations are shown after all tasks are completed, not after approval. Resolution: FR updated.
- FR-012: Parent can assign a task to specific days of the week or to be done once at any point during the week. Priority: must-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run; priority confirmed as must-have by the user.

### Task views

- FR-013: Family member can see, on one screen, their tasks for the current day and, in a separate section, their tasks for the week. Priority: must-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run; priority confirmed as must-have by the user.

- FR-014: Parent can see, in a view for a single day, which family member has which tasks. Priority: nice-to-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run; priority first defaulted to must-have, later set to nice-to-have by the user.
- FR-015: Parent can see a week view showing which family member is assigned to which task. Priority: nice-to-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run; priority first defaulted to must-have, later set to nice-to-have by the user.
- FR-016: Parent and family member can see every task marked with its type in every view. Priority: nice-to-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run; priority first defaulted to must-have, later set to nice-to-have by the user.

### Fair task assignment

- FR-017: Parent can define a daily task together with a pool of family members and the days of the week on which it must be done, and the application assigns it randomly but fairly among the pool members across the week, so that every pool member receives the same number of such tasks during the week, with a difference of at most one. Priority: nice-to-have
  > Socrates: Added after the challenge round at the user's request. No challenge round run.

### Recurring tasks

- FR-009: Parent can define a recurring task that reappears every week. Priority: must-have
  > Socrates: No counter-argument; it stands as written.

### Pool of tasks

- FR-011: Family member can choose tasks from a pool of tasks. Priority: nice-to-have
  > Socrates: Added after the challenge round; the user marked it as out of the MVP (nice-to-have). No challenge round run.

## Non-Functional Requirements

- Dziecko w wieku ok. 10 lat, po zobaczeniu swojego panelu, mówi, że wygląda fajnie.
- Aplikacja działa w aktualnych wersjach popularnych przeglądarek.
- Użytkownik widzi zmiany niemal natychmiast; każda operacja kończy się odpowiedzią w czasie poniżej 500 ms.

## Business Logic

Aplikacja co tydzień sama układa listę zadań każdego domownika z zadań cyklicznych i pojedynczych, więc rodzic nie przygotowuje tabelki od nowa.

Dane wejściowe: rodzic podaje typ zadania i ewentualnie opis, jego powtarzalność oraz domownika, dla którego zadanie jest przypisywane.

Wynik: lista tygodniowa odnawia się w każdą niedzielę.

Spotkanie z regułą: domownik widzi listę zadań na dany dzień oraz widok całego tygodnia. Po niedzielnym odnowieniu lista pojawia się u domowników automatycznie; rodzic niczego nie zatwierdza i widzi widok tygodnia wszystkich domowników.

## Access Control

- Każda osoba ma własny profil dostępny przez **klucz dostępu** (link lub token). Nie ma tworzenia konta.
- Role:
  - **Rodzic:** zleca zadania (pojedyncze i cykliczne), weryfikuje wykonanie, widzi zadania wszystkich domowników.
  - **Domownik:** widzi swoje zadania i oznacza je jako wykonane. Nie widzi cudzych zadań ani nie weryfikuje ich.

## Non-Goals

- Awatar profilu domownika: poza MVP, profil zawiera tylko imię (decyzja po rundzie wyzwań dla FR-001).
- Wybór zadań z puli przez domownika: poza MVP, opcja nice-to-have (FR-011).
- Wiele niezależnych rodzin w jednej instalacji (osobne konta rodzin, współdzielenie): poza MVP, wybór użytkownika w fazie 6.
- Widok dnia i widok tygodnia dla rodzica, oznaczanie typu zadania w każdym widoku oraz losowe, sprawiedliwe przydzielanie zadań z puli domowników: poza MVP, nice-to-have (FR-014 do FR-017).

## Open Questions

Brak otwartych pytań.
