# Źródła i język

Standard wymaga, żeby autor sam zweryfikował podstawy prawne i cytowane źródła. Odpowiedź modelu
językowego nie jest weryfikacją, więc agent przygotowuje listę, a potwierdza autor.

## 1. Lista do potwierdzenia

Wypisz z całego skilla, także z `references/`, każde miejsce, które powołuje się na coś zewnętrznego:

- przepis: akt, artykuł, ustęp, numer Dziennika Ustaw,
- orzeczenie lub interpretację: sygnatura i data,
- cytat: autor, tytuł, wydanie, strona,
- liczbę, która się zmienia: stawka, limit, termin, cena,
- link.

Pokaż autorowi listę w tej postaci:

```
Nr | Co twierdzi skill | Źródło podane w skillu | Gdzie w plikach | Potwierdzone
1  | <zdanie>          | <źródło albo „brak”>   | <plik, sekcja>  | nie
```

## 2. Co sprawdza autor

Dla każdego wiersza autor otwiera źródło i sprawdza, że:

1. źródło istnieje, a link prowadzi do właściwego dokumentu,
2. numer artykułu, ustępu i Dziennika Ustaw, sygnatura albo numer strony się zgadzają,
3. przepis obowiązuje w podanym dniu,
4. źródło mówi to, co przypisuje mu skill, a cytat jest dosłowny.

Polskie akty prawne autor znajdzie w ISAP (`isap.sejm.gov.pl`).

## 3. Co robi agent

- Kolumnę „Potwierdzone” zmienia na „tak” tylko po wyraźnej odpowiedzi autora, z datą.
- Może otworzyć link i powiedzieć autorowi, co pod nim znalazł. To pomoc, a nie potwierdzenie.
- Wiersz bez potwierdzenia: zaproponuj usunięcie twierdzenia albo oznaczenie go jako opinii autora.
- Do sekcji `Sources` wpisuje tylko potwierdzone źródła, z datą potwierdzenia.
- Nie poprawia numeru artykułu ani sygnatury „z pamięci”. Rozbieżność zgłasza autorowi.

## 4. Fakty, które się zmieniają

Przy każdej stawce, limicie, terminie i cenie skill podaje dzień, na który fakt jest aktualny, oraz każe
agentowi sprawdzić go w źródle przed użyciem. Wzór:

```markdown
Stan na 2026-12-21. Przed użyciem sprawdź aktualną wartość w źródle. Jeśli nie możesz, powiedz
użytkownikowi, z jakiego dnia są dane.
```

## 5. Język

Przeczytaj `SKILL.md`, pliki w `references/`, prompty i opis do formularza. Katalog sprawdza język przed
przyjęciem skilla, po polsku i po angielsku.

| Co sprawdzić | Typowy błąd |
|---|---|
| Gramatyka, ortografia, interpunkcja | Brak polskich znaków, brak przecinka przed „że” i „który” |
| Prosty, jednolity styl | Długie zdania wielokrotnie złożone; jedna rzecz pod trzema nazwami |
| Terminy dziedziny | Potoczny zamiennik pojęcia z przepisu, który zmienia sens |
| Naturalność | Kalki z angielskiego, ślady tłumaczenia maszynowego |

Zasady poprawiania:

- Błędy poza cytatami popraw i pokaż autorowi listę zmian.
- Cytatów nie poprawiaj. Prompty mogą zachować potoczny język użytkownika.
- Termin prawny lub księgowy, co do którego masz wątpliwość, zgłoś autorowi. Nie zamieniaj go sam.
