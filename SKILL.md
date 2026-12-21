---
name: sowa-author
description: >
  Prowadzi autora przez standard skilli katalogu sowa.sh: pomaga napisać nowy Agent Skill, dostosować
  istniejący i zgłosić go do katalogu pull requestem. Use when: (1) użytkownik chce napisać skill do
  katalogu sowa.sh, z dowolnej dziedziny: kod, prawo, księgowość, gry, książki, hobby, (2) istniejący
  skill ma zostać sprawdzony albo poprawiony pod standard sowa.sh, (3) gotowy skill trzeba zgłosić do
  katalogu, (4) pull request ze zgłoszeniem nie przechodzi testu albo wrócił z uwagami, (5) użytkownik
  pisze: sowa-author, standard sowa.sh, standard skilli, napisz skill, stwórz skill, dostosuj skill,
  sprawdź skill, audyt skilla, zgłoś skill, dodaj skill do katalogu, meta.md, prompts.md, Sources,
  Hard rules, sowa init, skills:sync, oczekiwana odpowiedź. Niesie kolejność pytań do autora, szkielet
  SKILL.md z nagłówkami, które czyta strona katalogu, wymagania według dziedziny, listę źródeł do
  potwierdzenia przez autora, raport braków i kroki zgłoszenia z komunikatami testu. Dowolny agent;
  zgłoszenie wymaga gita, Node.js 22, Buna i konta GitHub. Nie wyszukuje ani nie instaluje skilli (to
  robi sowa-find), nie weryfikuje źródeł za autora i nie ocenia merytorycznie porad prawnych.
---

# sowa-author: napisz, dostosuj i zgłoś skill do sowa.sh

Katalog sowa.sh przyjmuje skille z każdej dziedziny, ale każdy musi spełnić ten sam
[standard](https://sowa.sh/docs/standards). Ten skill prowadzi przez niego autora. Opiera się na jednej
myśli: **agent przygotowuje, a autor potwierdza**. Agent układa strukturę, wyłapuje braki i przygotowuje
zgłoszenie. Źródła, podstawy prawne i decyzję o publikacji potwierdza człowiek, który odpowiada za skill.

Procedurę zaprojektowano w tym skillu na podstawie standardu i kodu katalogu. Nie była jeszcze sprawdzona
w użyciu; szczegóły są w [provenance.md](references/provenance.md).

## When to use

| Sytuacja | Co robi ten skill |
|---|---|
| „Chcę napisać skill o…” | Zadaje pytania, tworzy `SKILL.md` i prompty zgodne ze standardem |
| „Sprawdź, czy mój skill spełnia standard” | Robi audyt i pokazuje raport braków, niczego nie zmienia |
| „Dostosuj ten skill do sowa.sh” | Robi audyt, a po zgodzie autora wprowadza poprawki |
| „Zgłoś skill do katalogu” | Przygotowuje `meta.md`, uruchamia synchronizację i test, otwiera pull request po zgodzie |
| Test katalogu odrzucił zgłoszenie | Tłumaczy komunikat i wskazuje poprawkę |

## When NOT to use

| Zamiast tego | Użyj |
|---|---|
| Szukanie albo instalowanie gotowego skilla | `sowa-find` |
| Wydzielenie skilla z modułu działającej aplikacji | `extract-skill`, a potem ten skill do zgłoszenia |
| Skill dla indeksu Timerise Skills | Standard tego indeksu, który jest inny |
| Ocena, czy porada prawna lub podatkowa jest trafna | Prawnik albo księgowy; ten skill sprawdza formę i źródła |

## Architecture

```
prośba autora
      |
przeczytaj standard: https://sowa.sh/docs/standards
      |
      +-- nowy skill -------> pytania, szkielet, reguły, prompty      (nowy-skill.md)
      |
      +-- istniejący -------> audyt, raport braków, poprawki za zgodą (dostosowanie.md)
      |
wymagania dziedziny                                                   (dziedziny.md)
      |
lista źródeł do potwierdzenia przez autora, kontrola języka           (zrodla-i-jezyk.md)
      |
lista kontrolna standardu: wszystko „tak”?  --(nie)--> wróć do braków
      |
zgłoszenie: repozytorium, meta.md, sync, test, pull request za zgodą  (zgloszenie.md)
```

Skill czyta pliki skilla autora i stronę standardu. Zapisuje tylko w folderze skilla autora, a przy
zgłoszeniu w kopii repozytorium katalogu. Z siecią łączy się wyłącznie po standard (`sowa.sh`) i przy
zgłoszeniu (GitHub).

## Critical facts

1. **Strona katalogu czyta sekcje po angielskich nagłówkach.** `When to use`, `When NOT to use`,
   `Hard rules` albo `Rules` oraz `Sources` muszą brzmieć dokładnie tak, także w skillu po polsku.
2. **Skill ma stronę dopiero wtedy, gdy katalog ma `meta.md` i zsynchronizowany `SKILL.md`.** Sam plik
   `meta.md` niczego nie pokazuje.
3. **Synchronizacja kopiuje tylko część plików.** Są to `SKILL.md`, `README.md`, `CHANGELOG.md`,
   `references/provenance.md` i folder `evals/`. Instalator pobiera cały folder skilla.
4. **Test katalogu sprawdza formę, nie treść.** Odrzuca skill bez opisu, bez dwóch promptów albo z nieznaną
   kategorią. Źródła, granice, bezpieczeństwo i język czyta człowiek w pull requeście.
5. **Bez pola `platform` strona pokaże Next.js.** Skill, który nie buduje modułu aplikacji, podaje
   `kind: tool` i własną platformę.
6. **Katalog ostrzega, gdy `SKILL.md` przekracza 8192 tokeny.** Szacunek to liczba znaków podzielona
   przez 4. Celem jest 2–4 tys. tokenów.

## Hard rules

- **Przeczytaj aktualny standard, zanim cokolwiek ocenisz.** Wiążąca jest strona
  `https://sowa.sh/docs/standards`, a ten skill niesie tylko jej skrót z dnia podanego w źródłach.
- **Źródła potwierdza autor, nie agent.** Przygotuj listę podstaw prawnych i cytatów do sprawdzenia.
  Niczego nie oznaczaj jako sprawdzone, dopóki autor tego nie potwierdzi. Czego nie potwierdzi, usuń.
- **Nie dopisuj deklaracji bez pokrycia.** Żadnego „sprawdzony w praktyce”, „zgodny z prawem” ani
  „zatwierdzony przez ekspertów”, jeśli autor nie potrafi tego wykazać.
- **Przy dostosowaniu najpierw raport, potem zmiany.** Pokaż braki i poczekaj na zgodę. Nie zmieniaj
  sensu reguł autora i nie przepisuj cudzego skilla bez zgody jego właściciela.
- **Publikuj tylko po wyraźnej zgodzie.** Utworzenie repozytorium, push i pull request widzą inni, więc
  przed każdym z nich zapytaj. Prośba o przygotowanie zgłoszenia nie jest zgodą na jego wysłanie.
- **Nie edytuj ręcznie `upstream/` ani `evals/` w katalogu.** Pierwszy folder zapisuje synchronizacja,
  drugi harness evali.

## Quick start

1. Przeczytaj standard ze strony `https://sowa.sh/docs/standards`. Jeśli nie masz dostępu do sieci,
   powiedz to autorowi i pracuj na skrócie z tego skilla.
2. Ustal ścieżkę: nowy skill ([nowy-skill.md](references/nowy-skill.md)) albo istniejący
   ([dostosowanie.md](references/dostosowanie.md)).
3. Zastosuj wymagania dziedziny: [dziedziny.md](references/dziedziny.md).
4. Przygotuj listę źródeł do potwierdzenia i sprawdź język:
   [zrodla-i-jezyk.md](references/zrodla-i-jezyk.md).
5. Przejdź listę kontrolną ze standardu. Każdą odpowiedź „nie” pokaż autorowi jako brak.
6. Jeśli autor chce zgłosić skill, przeprowadź zgłoszenie: [zgloszenie.md](references/zgloszenie.md).

## Reference directory

| Scenariusz | Słowa kluczowe | Plik |
|---|---|---|
| Pisanie od zera | nowy skill, sowa init, szkielet, description, Hard rules, prompts.md, oczekiwana odpowiedź | [nowy-skill.md](references/nowy-skill.md) |
| Istniejący skill | audyt, raport braków, dostosuj, popraw, cudzy skill | [dostosowanie.md](references/dostosowanie.md) |
| Wymagania tematu | prawo, księgowość, podatki, zdrowie, gry, książki, hobby, kod | [dziedziny.md](references/dziedziny.md) |
| Źródła i język | Sources, podstawa prawna, cytat, data, gramatyka, styl, terminy | [zrodla-i-jezyk.md](references/zrodla-i-jezyk.md) |
| Zgłoszenie | repozytorium, licencja, meta.md, kategoria, skills:sync, bun run test, pull request, gh | [zgloszenie.md](references/zgloszenie.md) |
| Skąd są reguły | provenance, decyzje projektowe | [provenance.md](references/provenance.md) |

## Sources

- [Standard skilli sowa.sh](https://sowa.sh/docs/standards), sprawdzono 2026-12-21: wymagania, lista
  kontrolna i wymagania według dziedziny.
- [Jak dodać skill](https://sowa.sh/docs/add-a-skill), sprawdzono 2026-12-21: pola `meta.md` i kroki
  zgłoszenia.
- Kod katalogu w [sowa-sh/sowa-sh](https://github.com/sowa-sh/sowa-sh), sprawdzono 2026-12-21: nagłówki
  czytane przez stronę, komunikaty testu, pliki kopiowane przez synchronizację i szablon `sowa init`.
- Wybór autorów skilla: kolejność kroków, format raportu braków i treść pytań do autora.
