# Zgłoszenie do katalogu

Skill zgłasza autor, formularzem w konsoli `https://sowa.sh/console`, po zalogowaniu przez GitHub albo
Google. Agent przygotowuje odpowiedzi do wklejenia. Opis kroków pochodzi ze strony
`https://sowa.sh/docs/add-a-skill` z dnia 2026-12-22; przeczytaj ją przed zgłoszeniem, bo jest wiążąca.

Każdy krok oznaczony **[zgoda]** widzą inni. Przed nim zapytaj użytkownika i poczekaj na wyraźne „tak”.

## 1. Zanim zaczniesz

- Lista kontrolna standardu: każda odpowiedź brzmi „tak”.
- Autor potwierdził źródła i podał datę ([zrodla-i-jezyk.md](zrodla-i-jezyk.md)).
- Konto GitHub albo Google do logowania w sowa.sh. Do publikacji repozytorium: `git` i konto GitHub;
  polecenie `gh` jest opcjonalne.

## 2. Repozytorium skilla

Katalog wymaga publicznego repozytorium na GitHubie z otwartą licencją, która pozwala kopiować i zmieniać
pliki, także w celach komercyjnych ([nowy-skill.md](nowy-skill.md), punkt 6). Skill leży w katalogu
głównym albo, gdy repozytorium ma ich kilka, we własnym folderze.

Jeśli skill nie jest jeszcze opublikowany **[zgoda]**:

```bash
git init -b main
git add SKILL.md README.md CHANGELOG.md LICENSE references evals
git commit -m "feat: add the skill"
gh repo create <właściciel>/<nazwa> --public --source . --push
```

Dodawaj pliki po nazwach, żeby do repozytorium nie trafiły sekrety ani pliki robocze. Bez `gh` autor
tworzy repozytorium na stronie GitHuba i wypycha gałąź `main` sam.

## 3. Odpowiedzi do formularza

Przygotuj je w jednym bloku, w kolejności pól, żeby autor mógł je wkleić:

| Pole | Co wpisać |
|---|---|
| Repozytorium na GitHubie | Adres publicznego repozytorium, na przykład `github.com/wlasciciel/nazwa` |
| Folder skilla | Tylko gdy skill nie leży w katalogu głównym, na przykład `skills/nazwa` |
| Gałąź | Tylko gdy inna niż `main` |
| Co robi skill, w jednym zdaniu | Po polsku, do 155 znaków |
| Jaki problem rozwiązuje i dla kogo | Akapit po polsku, do 3000 znaków; pokaże go strona skilla |
| Kategoria | Jedna z listy albo „Inna, proponuję nową” z nazwą |
| Język skilla | Polski albo angielski |
| Rodzaj | „Moduł aplikacji” albo „Narzędzie lub procedura” |
| Na czym działa | Na przykład „Dowolny agent”. Bez odpowiedzi strona modułu poda Next.js; dla narzędzia pole jest wymagane |
| Powiązane skille z katalogu | Najwyżej 10 nazw z adresów stron, po przecinku |
| Prompty do evali | Dwa, gdy repozytorium nie ma `evals/prompts.md`; format opisuje [nowy-skill.md](nowy-skill.md) |
| Data sprawdzenia źródeł | Dzień, w którym autor sprawdził źródła |

Kategorie z dnia 2026-12-22: Finanse i podatki, Prawo, Zarządzanie firmą, Praca, Dane publiczne,
Płatności, Rezerwacje i kalendarze, Treści i marketing, Integracje, Infrastruktura, Narzędzia programisty.
Aktualną listę pokazuje formularz. O nazwę nowej kategorii zapytaj autora.

Potwierdzenie sprawdzenia źródeł zaznacza autor, z własną datą. Jeśli ich nie sprawdził, zgłoszenie musi
poczekać.

## 4. Wysłanie

Zgłoszenie wysyła autor **[zgoda]**. Nie loguj się za niego i nie wysyłaj formularza. Podaj mu adres
konsoli i gotowe odpowiedzi.

| Komunikat | Poprawka |
|---|---|
| Pod tym adresem nie ma publicznego pliku SKILL.md | Sprawdź, czy repozytorium jest publiczne, oraz folder i gałąź |
| W repozytorium nie ma pliku evals/prompts.md | Dodaj plik w repozytorium albo wpisz dwa prompty w formularzu |
| Ten skill jest już w katalogu albo czeka na sprawdzenie | Sprawdź listę zgłoszeń w konsoli i katalog |
| Masz już pięć zgłoszeń, które czekają na sprawdzenie | Poczekaj na odpowiedź albo wycofaj jedno zgłoszenie |

## 5. Po zgłoszeniu

Powiedz autorowi, że zgłoszenie czyta człowiek: sprawdza źródła wyrywkowo, granice, bezpieczeństwo
i język. Status i uwagi są w konsoli autora; katalog nie wysyła powiadomień.

- **Do poprawy:** popraw skill w jego repozytorium według uwag i przygotuj odpowiedzi do ponownego
  zgłoszenia.
- **Przyjęte:** katalog kopiuje pliki z repozytorium, a strona skilla powstaje zwykle w ciągu doby.
  Późniejsze zmiany w repozytorium katalog synchronizuje sam.
- **Odrzucone:** powód jest w uwagach.
