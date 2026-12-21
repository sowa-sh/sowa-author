# Zgłoszenie do katalogu

Zgłoszenie to pull request do repozytorium katalogu, `sowa-sh/sowa-sh`. Opis kroków pochodzi ze strony
`https://sowa.sh/docs/add-a-skill` z dnia 2026-12-21; przeczytaj ją przed zgłoszeniem, bo jest wiążąca.

Każdy krok oznaczony **[zgoda]** widzą inni. Przed nim zapytaj użytkownika i poczekaj na wyraźne „tak”.

## 1. Zanim zaczniesz

- Lista kontrolna standardu: każda odpowiedź brzmi „tak”.
- Autor potwierdził źródła i podał datę ([zrodla-i-jezyk.md](zrodla-i-jezyk.md)).
- Narzędzia: `git`, Node.js 22 lub nowszy, Bun, konto GitHub. Polecenie `gh` jest opcjonalne.

## 2. Repozytorium skilla

Katalog wymaga publicznego repozytorium na GitHubie z licencją, która pozwala kopiować pliki. Skill leży
w katalogu głównym albo, gdy repozytorium ma ich kilka, we własnym folderze.

Jeśli skill nie jest jeszcze opublikowany **[zgoda]**:

```bash
git init -b main
git add SKILL.md README.md CHANGELOG.md LICENSE references evals
git commit -m "feat: add the skill"
gh repo create <właściciel>/<nazwa> --public --source . --push
```

Dodawaj pliki po nazwach, żeby do repozytorium nie trafiły sekrety ani pliki robocze. Bez `gh` autor
tworzy repozytorium na stronie GitHuba i wypycha gałąź `main` sam.

## 3. Kopia katalogu

```bash
gh repo fork sowa-sh/sowa-sh --clone
cd sowa-sh
git switch -c add-<nazwa>
bun install
```

Fork tworzy repozytorium na koncie użytkownika **[zgoda]**. Bez `gh` autor robi fork na stronie GitHuba
i klonuje go sam.

## 4. `meta.md`

Utwórz `content/skills/<nazwa>/meta.md`. Nazwa folderu to małe litery, cyfry i myślniki. Nie może być
identyfikatorem kategorii.

```markdown
---
owner: wlasciciel-na-githubie
repo: nazwa-repozytorium
category:
  - law
tagline: "Jedno zdanie po polsku."
lang: pl
kind: tool
platform: "Dowolny agent"
related:
  - prawo
---

Akapit po polsku: jaki problem skill rozwiązuje i dla kogo.
```

| Pole | Znaczenie |
|---|---|
| `owner` | Właściciel repozytorium na GitHubie. Podawaj zawsze: bez tego pola katalog przyjmie własnego domyślnego właściciela |
| `repo` | Nazwa repozytorium; domyślnie nazwa folderu |
| `path` | Folder skilla w repozytorium z kilkoma skillami, na przykład `skills/nazwa`; wymaga `repo` |
| `branch` | Gałąź inna niż `main` |
| `category` | Jeden identyfikator albo lista, główna kategoria pierwsza |
| `tagline` | Jedno zdanie po polsku. Bez pola `seoDescription` obowiązuje je limit 155 znaków |
| `seoDescription` | Opis dla wyszukiwarek, do 155 znaków, gdy `tagline` jest dłuższy |
| `lang` | Język skilla: `pl` albo `en` |
| `kind` | `module` dla modułu aplikacji, `tool` dla pozostałych |
| `platform` | Na czym skill działa. Bez tego pola strona poda Next.js |
| `related` | Nazwy powiązanych skilli z katalogu |

Kategorie z dnia 2026-12-21: `finance-and-tax`, `law`, `public-data`, `payments`,
`booking-and-scheduling`, `content-and-marketing`, `integrations`, `infrastructure`, `developer-tools`.
Aktualną listę ma plik `lib/skills/categories.ts` w kopii katalogu.

Jeśli żadna nie pasuje, na przykład dla gier lub książek, dodaj nową w tym samym pull requeście: wpis
w `SKILL_CATEGORIES` i w `SKILL_CATEGORY_META` w tym pliku, z angielskim identyfikatorem oraz polską
etykietą i opisem. Zapytaj autora o nazwę i napisz o nowej kategorii w opisie pull requestu.

## 5. Prompty

Jeśli repozytorium skilla nie ma `evals/prompts.md`, utwórz `content/skills/<nazwa>/prompts.md`
w kopii katalogu, w formacie z [nowy-skill.md](nowy-skill.md). Tak zgłasza się też cudzy skill, którego
plików nie można zmienić.

## 6. Synchronizacja i test

```bash
bun run skills:sync -- <nazwa>
bun run test
```

Synchronizacja zapisuje `content/skills/<nazwa>/upstream/`. Czyta GitHub, więc repozytorium skilla musi
być już publiczne. Zmienna `GITHUB_TOKEN` podnosi limit zapytań. Niczego w `upstream/` nie poprawiaj
ręcznie: popraw repozytorium skilla i uruchom synchronizację ponownie.

Komunikaty testu i poprawki:

| Komunikat | Poprawka |
|---|---|
| `unknown category "…"` | Popraw identyfikator w `meta.md` albo dodaj kategorię |
| `fewer than two prompts…` | Dodaj prompty w repozytorium skilla albo w `prompts.md` obok `meta.md` |
| `SKILL.md has no frontmatter description` | Dodaj `description` w repozytorium skilla, zsynchronizuj ponownie |
| `meta.md has no tagline` | Dodaj `tagline` |
| `seoDescription is … characters, over 155` | Skróć `tagline` albo dodaj krótszy `seoDescription` |
| `a skill slug is also a category id…` | Zmień nazwę folderu skilla |
| `mirrors …, which "…" already does` | Ten skill jest już w katalogu pod inną nazwą |
| `no release in CHANGELOG.md and no commit date…` | Uruchom synchronizację ponownie |

Ostrzeżenia nie zatrzymują testu, ale pokaż je autorowi: brak sekcji z regułami, brak `When to use`,
`SKILL.md` ponad 8192 tokeny, brak wydanej wersji w `CHANGELOG.md`.

## 7. Pull request

Pokaż autorowi listę plików i treść opisu. Po zgodzie **[zgoda]**:

```bash
git add content/skills/<nazwa>
git commit -m "feat(content): add the catalog entry for the <nazwa> skill"
git push -u origin add-<nazwa>
gh pr create --repo sowa-sh/sowa-sh --title "feat(content): add the <nazwa> skill" --body-file opis.md
```

Jeśli dodajesz kategorię, dodaj też `lib/skills/categories.ts`. Komunikaty commitów w katalogu są po
angielsku. Opis pull requestu:

```markdown
## Skill

<nazwa>: <jedno zdanie, co robi>. Repozytorium: <link>. Licencja: <nazwa>.

## Standard

- Lista kontrolna standardu: wszystkie punkty spełnione.
- Źródła i podstawy prawne sprawdził autor, <imię lub login>, dnia <data>.
- Dziedzina: <dziedzina>. Rodzaj: <kod, narzędzie albo procedura>.
- Evale: <wyniki albo „brak, skill nie buduje kodu”>.

## Uwagi

<nowa kategoria, znane ograniczenia albo „brak”>
```

Zdanie o źródłach wpisz tylko wtedy, gdy autor naprawdę je potwierdził, z jego datą. Bez `gh` podaj
autorowi adres do otwarcia pull requestu na stronie GitHuba i gotowy opis do wklejenia.

## 8. Po zgłoszeniu

Powiedz autorowi, że pull request czyta człowiek: sprawdza źródła wyrywkowo, granice, bezpieczeństwo
i język. Uwagi dotyczące plików skilla poprawia się w repozytorium skilla, po czym uruchamia się
synchronizację ponownie i dodaje commit do tej samej gałęzi.

Po przyjęciu katalog synchronizuje skill sam po każdej zmianie w jego repozytorium.
