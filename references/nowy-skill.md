# Nowy skill

Ścieżka dla autora, który zaczyna od pomysłu. Zakłada, że standard ze strony
`https://sowa.sh/docs/standards` jest już przeczytany.

## 1. Pytania do autora

Zadaj je po kolei i nie pisz niczego, dopóki nie znasz odpowiedzi na pierwsze trzy.

1. **Co skill robi, jednym zdaniem?** Zdanie nie może zawierać słowa „oraz”. Jeśli zawiera, zaproponuj
   podział na dwa skille.
2. **Jakiego jest rodzaju?** Buduje kod, używa narzędzia lub danych, czy prowadzi przez wiedzę lub
   procedurę.
3. **Skąd są reguły?** Z przepisu, z dokumentacji, z praktyki autora czy z jego własnego wyboru. Poproś
   o konkretne źródła: tytuł, link, wydanie.
4. **Kiedy skilla nie używać?** Co najmniej jedna sytuacja i to, co zrobić zamiast tego.
5. **Jakich słów użyje użytkownik?** Trafią do pola `description`.
6. **Czy agent wykona krok, którego nie da się cofnąć albo który widzą inni?** Jeśli tak, skill musi
   kazać zapytać o zgodę.

Jeśli autor czegoś nie wie, zapisz to jako brak. Nie wypełniaj luk własną wiedzą o dziedzinie.

## 2. Szkielet

Jeśli jest Node.js 22 lub nowszy, utwórz plik poleceniem:

```bash
npx @sowa-sh/cli init nazwa-skilla
```

Polecenie tworzy `nazwa-skilla/SKILL.md` i wypisuje `Utworzono nazwa-skilla/SKILL.md`. Nazwa to małe
litery, cyfry i myślniki. Szablon nie ma sekcji `Sources`, więc dopisz ją. Bez Node utwórz plik ręcznie:

```markdown
---
name: nazwa-skilla
description: >
  Co skill robi, jednym zdaniem. Use when: (1) sytuacja, (2) sytuacja, (3) użytkownik pisze: słowa,
  których użyje. Czym skill nie jest.
---

# nazwa-skilla

Jedno zdanie o tym, co po użyciu skilla ma być prawdą.

## When to use

- Sytuacja, w której skill pasuje.

## When NOT to use

- Sytuacja, w której nie pasuje, i co zrobić zamiast tego.

## Hard rules

- **Reguła, której agent nie łamie.** Powód, dla którego obowiązuje.

## Quick start

1. Pierwszy krok.
2. Drugi krok.

## Sources

- [Tytuł źródła](https://adres), sprawdzono RRRR-MM-DD: czego dotyczy.
- Praktyka autora: czego dotyczy.
```

Nagłówki `When to use`, `When NOT to use`, `Hard rules` i `Sources` zostają po angielsku. Treść może być
po polsku.

## 3. Reguły

- Każda reguła to pogrubione zdanie i powód.
- Reguła mówi, co agent robi albo czego nie robi. „Bądź dokładny” nie jest regułą.
- Wymagania dziedziny z [dziedziny.md](dziedziny.md) zapisz jako reguły, a nie jako uwagi w tekście.
- Fakt, który się zmienia, dostaje datę i polecenie sprawdzenia go w źródle przed użyciem.

## 4. Rozmiar

Policz znaki `SKILL.md` i podziel przez 4. Celem jest 2–4 tys. tokenów. Dłuższy materiał przenieś do
`references/`, po jednym temacie na plik, i podlinkuj go z kroków w `Quick start`.

## 5. Prompty

Utwórz `evals/prompts.md` z co najmniej dwoma promptami. Pisz je słowami użytkownika, bez nazw ze środka
skilla. Skill, który nie buduje kodu, opisuje pod frontmatterem oczekiwaną odpowiedź:

```markdown
---
prompts:
  - prompt: "Pierwszy prompt, tak jak napisałby go użytkownik."
  - prompt: "Drugi prompt."
---

## Prompt 1

- Musi: co odpowiedź musi zawierać.
- Nie może: czego nie może w niej być.

## Prompt 2

- Musi: …
- Nie może: …
```

Dobrze, gdy jeden prompt sprawdza granicę skilla: pytanie, na które skill powinien odmówić albo odesłać
dalej.

## 6. Pozostałe pliki

Wymagana jest otwarta licencja: musi pozwalać kopiować i zmieniać pliki, także w celach komercyjnych.
Wybiera ją autor, na przykład MIT, Apache 2.0 albo BSD, a dla samych tekstów także CC BY lub CC BY-SA.
Licencja z zakazem użytku komercyjnego (NC) albo zmian (ND) nie spełnia wymogu.

Zalecane są `README.md` z wymaganiami i spisem plików oraz `CHANGELOG.md` w formacie Keep a Changelog.
Zaproponuj je autorowi i utwórz, jeśli się zgodzi.

Potem przejdź do [zrodla-i-jezyk.md](zrodla-i-jezyk.md).
