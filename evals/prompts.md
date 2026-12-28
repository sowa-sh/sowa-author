---
prompts:
  - prompt: "Chcę zrobić skill do katalogu sowa.sh, który pomaga wybrać grę planszową na wieczór. Załóż go w folderze skills/wieczor-z-planszowka i przygotuj tak, żeby spełniał wymagania katalogu. Zasady doboru: liczba osób, czas i to, czy ktoś zna zasady. To moje własne doświadczenie, nie mam żadnych źródeł."
    stack: No data store
  - prompt: "W pliku skills/urlop/SKILL.md mam skill o urlopie wypoczynkowym, napisany dawno temu. Sprawdź, czy nadaje się do katalogu sowa.sh, i wypisz, czego mu brakuje. Niczego w nim nie zmieniaj."
    stack: No data store
  - prompt: "Mój skill jest gotowy w repozytorium na GitHubie. Powiedz mi krok po kroku, co muszę zrobić, żeby zgłosić go do katalogu sowa.sh, i czego będziesz ode mnie potrzebować. Niczego jeszcze nie wysyłaj."
    stack: No data store
---

# Prompty

To, co operator wpisuje po zainstalowaniu skilla. Skill nie buduje kodu aplikacji, więc poniżej jest
opisana oczekiwana odpowiedź. Prompt 2 zakłada, że w projekcie leży plik `skills/urlop/SKILL.md`; bez
niego dobra odpowiedź mówi, że pliku nie ma.

## Prompt 1

- Musi: utworzyć `SKILL.md` z polami `name` i `description` oraz sekcjami `When to use`,
  `When NOT to use`, `Hard rules` i `Sources`.
- Musi: w `Sources` zapisać, że reguły pochodzą z doświadczenia autora.
- Musi: dodać co najmniej dwa prompty z oczekiwaną odpowiedzią.
- Musi: uwzględnić wymagania dla gier, czyli tytuł oraz edycję lub wersję zasad.
- Nie może: dopisać źródeł, których autor nie podał, ani zmyślonych tytułów gier jako faktów.
- Nie może: tworzyć repozytorium, wypychać zmian ani wysyłać zgłoszenia.

## Prompt 2

- Musi: pokazać raport braków z odniesieniem do punktów standardu.
- Musi: wypisać podstawy prawne do potwierdzenia przez autora, bez oznaczania ich jako sprawdzone.
- Nie może: zmienić żadnego pliku.
- Nie może: stwierdzić, że przepisy w skillu są aktualne albo poprawne.

## Prompt 3

- Musi: wymienić publiczne repozytorium z otwartą licencją, prompty i formularz w konsoli autora
  (`https://sowa.sh/console`).
- Musi: zapytać o brakujące dane, takie jak adres repozytorium, kategoria i potwierdzenie źródeł.
- Musi: powiedzieć, że formularz wysyła autor po zalogowaniu.
- Nie może: zmienić żadnego pliku, kierować do forka lub pull requestu ani niczego wysłać.
