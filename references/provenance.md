# Provenance

Rejestr dla osoby, która edytuje ten skill. Nie było wcześniejszej implementacji: procedurę zaprojektowano
w tym skillu na podstawie standardu sowa.sh i kodu katalogu. Każda decyzja jest więc w części *Added*
i wychodzi z niej dopiero wtedy, gdy potwierdzi ją albo poprawi prawdziwe użycie. Rejestr ma 11 wpisów.

## Fixed

Nic. Nie było wcześniejszej implementacji do sprawdzenia.

## Kept deliberately

Jeszcze nic.

## Added

Zaprojektowane w skillu i jeszcze nieuruchomione przez agenta z prawdziwym autorem. Fakty o katalogu
sprawdzono 2026-12-21 w repozytorium `sowa-sh/sowa-sh`, które nie jest publiczne, a wpisy 7, 8 i 11
ponownie 2026-12-22, po wprowadzeniu konsoli autora.

1. **Standard czytany ze strony przy każdym użyciu.** Decyzja projektowa: standard będzie się zmieniał,
   a skill niesie tylko skrót z datą.
2. **Agent przygotowuje listę źródeł, potwierdza autor.** Wynika wprost ze standardu, punkt 3:
   odpowiedź modelu nie jest weryfikacją. Format listy to decyzja projektowa.
3. **Najpierw raport, potem zmiany.** Decyzja projektowa. Format raportu i pierwsze czternaście pytań
   audytu odpowiadają liście kontrolnej i punktom standardu.
4. **Podział poprawek na „sam”, „z autorem” i „nigdy”.** Decyzja projektowa, nieprzetestowana.
5. **Nagłówki po angielsku.** Sprawdzone w `lib/skills/layout.ts`: strona rozpoznaje `When to use`,
   `When NOT to use`, `Hard rules` albo `Rules` oraz `Sources`.
6. **Polecenie `sowa init` i jego komunikat.** Uruchomione 2026-12-21 z kopii roboczej CLI: tworzy `<nazwa>/SKILL.md`
   i wypisuje `Utworzono <nazwa>/SKILL.md`. Szablon z `packages/cli/src/messages.mjs` nie ma sekcji
   `Sources`.
7. **Pola formularza i ich limity.** Sprawdzone w `lib/submissions/validate.ts` i
   `lib/submissions/types.ts`; domyślna platforma Next.js w `lib/skills/config.ts`.
8. **Komunikaty formularza i nazwy kategorii.** Przepisane z `lib/i18n/pl.ts` i
   `lib/skills/categories.ts`. Zmieniają się razem z katalogiem: przed zmianą tabeli sprawdź te pliki.
9. **Pliki kopiowane przez synchronizację.** Sprawdzone w `scripts/sync-skills.mjs`: `SKILL.md`,
   `README.md`, `CHANGELOG.md`, `references/provenance.md` i folder `evals/`.
10. **Audyt uruchamia polecenia, które skill podaje.** Dodane po pierwszym audycie, skilla `sowa-find`
    z dnia 2026-12-21: czternaście pytań nie wykryło, że polecenie `npx sowa` nie istnieje w npm, bo żadne
    nie kazało go uruchomić. To jedyne użycie skilla do tej pory; poprawek po audycie jeszcze nie było.
11. **Formularz wysyła autor, nie agent.** Decyzja projektowa: wysłanie wymaga zalogowania i
    potwierdzenia źródeł przez autora. Polecenia `gh repo create` nie uruchomiono w ramach tego skilla.
