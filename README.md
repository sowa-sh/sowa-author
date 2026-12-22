# sowa-author

[Agent Skill](https://agentskills.io), który prowadzi autora przez
[standard skilli](https://sowa.sh/docs/standards) katalogu [sowa.sh](https://sowa.sh). Pomaga napisać
nowy skill, dostosować istniejący i przygotować zgłoszenie do katalogu. Działa w każdym agencie
zgodnym z formatem Agent Skills i dla skilli z każdej dziedziny: kodu, prawa, księgowości, gier, książek
i hobby.

**Agent przygotowuje, a autor potwierdza.** Agent układa strukturę, wyłapuje braki i przygotowuje
zgłoszenie. Źródła, podstawy prawne i decyzję o publikacji potwierdza człowiek, który odpowiada za skill.

To skill procesowy, napisany przez zespół sowa.sh. Nie było wcześniejszej implementacji: procedurę
zaprojektowano w skillu na podstawie standardu i kodu katalogu i nie była jeszcze sprawdzona w użyciu.
Rejestr decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/sowa-author
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/sowa-author
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/sowa-author.git ~/.claude/skills/sowa-author
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się, gdy prosisz o napisanie skilla do katalogu sowa.sh, o sprawdzenie albo dostosowanie
istniejącego skilla do standardu lub o zgłoszenie skilla: „napisz skill o…”, „sprawdź, czy mój skill
spełnia standard sowa.sh”, „zgłoś ten skill do katalogu”. Możesz też wywołać go wprost: `/sowa-author`
w Claude Code, `$sowa-author` w Codex CLI albo z listy `/skills` w Gemini CLI. Przy pierwszym użyciu
wywołaj go wprost, bo każdy agent dopasowuje opisy po swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: trzy ścieżki, fakty o katalogu, twarde reguły, kroki, spis referencji i źródła |
| `references/nowy-skill.md` | Pytania do autora, szkielet `SKILL.md`, postać reguł, rozmiar, prompty z oczekiwaną odpowiedzią |
| `references/dostosowanie.md` | Audyt istniejącego skilla, format raportu braków, co agent poprawia sam, a co z autorem |
| `references/dziedziny.md` | Wymagania dla prawa, księgowości, zdrowia, gier, książek, hobby i kodu, z przykładami reguł |
| `references/zrodla-i-jezyk.md` | Lista źródeł do potwierdzenia przez autora, fakty z datą, kontrola języka |
| `references/zgloszenie.md` | Repozytorium skilla, odpowiedzi do formularza, komunikaty, statusy |
| `references/provenance.md` | Rejestr decyzji projektowych |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The six non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Przeczytaj aktualny standard, zanim cokolwiek ocenisz.** Wiążąca jest strona
   `https://sowa.sh/docs/standards`, a skill niesie tylko jej skrót.
2. **Źródła potwierdza autor, nie agent.** Agent przygotowuje listę, a czego autor nie potwierdzi, to
   usuwa.
3. **Nie dopisuj deklaracji bez pokrycia.** Żadnego „sprawdzony w praktyce” ani „zgodny z prawem”,
   jeśli autor nie potrafi tego wykazać.
4. **Przy dostosowaniu najpierw raport, potem zmiany.** Sens reguł autora zostaje, a cudzego skilla
   agent nie przepisuje bez zgody właściciela.
5. **Publikuj tylko po wyraźnej zgodzie.** Dotyczy utworzenia repozytorium i pushu, a formularz
   zgłoszenia wysyła autor.
6. **Nie zapisuj wyników evali, których nie było.** `evals/` zawiera tylko przebiegi, które się odbyły.

## Requirements

- Do pisania i audytu: dowolny agent zgodny z Agent Skills. Dostęp do `sowa.sh` jest zalecany, żeby
  przeczytać aktualny standard.
- Do `sowa init`: Node.js 22 lub nowszy.
- Do zgłoszenia: publiczne repozytorium na GitHubie i konto GitHub albo Google do logowania w sowa.sh.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Szukanie i instalowanie skilli z katalogu | `sowa-find` |
| Wydzielenie skilla z modułu aplikacji | [`extract-skill`](https://github.com/timerise-ai/extract-skill) |
| Ocena merytoryczna porady prawnej lub podatkowej | Prawnik albo księgowy |
| Uruchamianie evali na polskich modelach | Harness katalogu, opisany na [sowa.sh/docs/evals](https://sowa.sh/docs/evals) |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Fakty o katalogu w tym skillu pochodzą z kodu katalogu
sowa.sh, którego repozytorium nie jest publiczne. Jeśli zmieniasz któryś z nich, napisz, jak go
sprawdziłeś, i dodaj wpis w `references/provenance.md`. Zasady edycji są w `CLAUDE.md`.

## Author

Zbudowany i utrzymywany przez zespół [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
