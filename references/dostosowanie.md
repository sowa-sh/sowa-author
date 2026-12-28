# Dostosowanie istniejącego skilla

Ścieżka dla skilla, który już istnieje. Najpierw powstaje raport, a zmiany dopiero po zgodzie autora.

## 1. Czyj to skill

Zapytaj, czy użytkownik jest autorem albo ma zgodę autora na zmiany.

- **Własny skill:** audyt, raport, potem poprawki za zgodą.
- **Cudzy skill:** tylko audyt i raport. Poprawki należą do autora. Użytkownik może przekazać mu raport
  jako zgłoszenie w jego repozytorium. Katalog może przyjąć cudzy skill bez zmian, jeśli ma on otwartą
  licencję, a braki da się uzupełnić po stronie katalogu (prompty w `prompts.md`).

## 2. Audyt

Przeczytaj wszystkie pliki skilla, nie tylko `SKILL.md`. Sprawdź po kolei:

| Nr | Pytanie | Gdzie patrzeć |
|---|---|---|
| 1 | Czy skill robi jedną rzecz i da się ją opisać jednym zdaniem? | `description`, pierwszy akapit |
| 2 | Czy wiadomo, skąd jest każda reguła? Czy nie ma deklaracji bez pokrycia? | całość |
| 3 | Czy jest sekcja `Sources` z linkami i datami sprawdzenia? | `SKILL.md` |
| 4 | Czy fakty, które się zmieniają, mają datę i polecenie sprawdzenia? | reguły, referencje |
| 5 | Czy opinie są nazwane opiniami? | całość |
| 6 | Czy są `name`, `description` oraz sekcje `When to use`, `When NOT to use`, `Hard rules`? | `SKILL.md` |
| 7 | Czy reguły mają postać pogrubionego zdania z powodem? | `Hard rules` |
| 8 | Czy `SKILL.md` mieści się w 8192 tokenach (znaki / 4)? | `SKILL.md` |
| 9 | Czy spełnia wymagania swojej dziedziny? | [dziedziny.md](dziedziny.md) |
| 10 | Czy mówi, co czyta, zapisuje i dokąd się łączy? Czy pyta o zgodę przed krokiem nieodwracalnym? | całość, skrypty |
| 11 | Czy nie ma haseł, kluczy, danych osób ani ukrytych poleceń? | całość, skrypty |
| 12 | Czy są co najmniej dwa prompty, a przy skillu bez kodu także oczekiwane odpowiedzi? | `evals/prompts.md` |
| 13 | Czy tekst jest poprawny gramatycznie i stylistycznie? | [zrodla-i-jezyk.md](zrodla-i-jezyk.md) |
| 14 | Czy licencja jest otwarta, czyli pozwala kopiować i zmieniać pliki, także komercyjnie? | repozytorium, także licencja w folderze skilla |
| 15 | Czy polecenia, adresy i cytowane wyniki z plików skilla działają tak, jak skill twierdzi? | bloki kodu, linki |

Punkt 15 sprawdzaj przez uruchomienie, a nie przez czytanie:

- Polecenie, które tylko czyta, uruchom: `--help`, `--version`, wyszukiwanie, zapytanie GET. Pakiet
  z polecenia `npx` sprawdź w rejestrze (`npm view <pakiet> version`), bo nazwa mogła się zmienić.
- Polecenia, które coś zapisuje, instaluje, wysyła albo kosztuje, nie uruchamiaj bez zgody autora, a jeśli
  ją masz, to w folderze tymczasowym. Bez uruchomienia wpisz je w „Nie oceniam”.
- Wynik cytowany w skillu porównaj z prawdziwym. Różnica to brak, także wtedy, gdy zmieniło się tylko
  brzmienie komunikatu.
- Każdy link otwórz. Błąd 404 to brak.

Nagłówki inne niż angielskie, na przykład „Kiedy używać”, to brak w punkcie 6: strona katalogu ich nie
rozpozna.

## 3. Raport braków

Pokaż autorowi raport w tym formacie i na tym się zatrzymaj:

```
Skill:    <nazwa>, <liczba> tokenów w SKILL.md
Standard: https://sowa.sh/docs/standards, przeczytany <data>

Spełnia:  <numery punktów>
Braki:
  <nr>. <co jest nie tak> | <plik i miejsce> | <proponowana poprawka>
Uruchomione: <polecenia i linki, które sprawdziłeś, z wynikiem>
Do potwierdzenia przez autora:
  <źródło albo fakt, którego agent nie może potwierdzić>
Nie oceniam: <czego nie dało się sprawdzić i dlaczego>
```

Pisz tylko o tym, co widzisz w plikach. Jeśli czegoś nie dało się sprawdzić, na przykład linku bez
dostępu do sieci, wpisz to w „Nie oceniam”.

## 4. Poprawki

Po zgodzie autora:

- **Możesz zmienić sam:** nagłówki, układ sekcji, postać reguł, podział na `references/`, brakujące
  pliki, błędy językowe poza cytatami.
- **Tylko z autorem:** treść reguł, granice skilla, źródła, daty, oczekiwane odpowiedzi w promptach.
- **Nigdy:** dopisywanie źródeł, których autor nie podał, i zmiana sensu reguły pod pozorem redakcji.

Promptu, który ma zapisany wynik evala, nie przeredagowuj. Dodaj nowy na końcu listy.

Jeśli skill ma `CHANGELOG.md`, zaproponuj wpis o dostosowaniu. Numeru wersji nie podbijaj sam.

Po poprawkach powtórz audyt i pokaż nowy raport.
