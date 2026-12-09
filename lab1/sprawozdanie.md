# Laboratorium 1 — Podstawy pracy z agentem

**Repozytorium:** [ADIK-318/MSI](https://github.com/ADIK-318/MSI)

**Aplikacja · model · poziom rozumowania: Claude Code - Opus 5.5 - Medium** 

**Końcowy raport:** [exercise-summary.json](https://github.com/ADIK-318/MSI/blob/claude/project-thread-2udr5z/lab1/project/results/exercise-summary.json) 

**Zapisy sesji:** [sesje/](https://github.com/ADIK-318/MSI/tree/claude/project-thread-2udr5z/lab1/sesje)

---

## Środowisko wykonania

| Element | Wartość |
|---|---|
| Komputer / system | Mój komputer, Windows 11 Pro |
| Narzędzie agenta | PowerShell 5.1 (uruchamiany przez aplikację agenta) |
| Folder roboczy | `D:\STUDIA\SEMESTR_7\MSI\lab-1-project\project` |
| Interpreter | `py -3` → Python 3.14.4<br>(`C:\Users\adria\AppData\Local\Python\pythoncore-3.14-64\python.exe`) |

---

## 1. Zlecenie: wynik, granice, odbiór

> Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?

**Odpowiedzi:**
- Wynik: raport dla data/exercise.csv w results/exercise-summary.json
- Granice:  
  - etap 1 - bez zmian kodu, danych i testów
  - etap 2 -  dopuszcza zmianę jednej etykiety i odświeżenie raportu
- Odbiór: agent pokaże miejsce i pełną treść raportu, użyte dane wejściowe, dokładne polecenie z wyjściem i kodem wyjścia, wynik testu oraz kroki, których nie wykonał
- Pola danych (`message_id`, `text`, `label`) — moje wyjaśnienie:
  - message_id - identyfikuje wiadomość + łączy ją na przykład z plikiem data/raw/exercise-001.eml
  - text - wiadomość maila
  - label - etykieta (spam/ham), zliczamy ją


## 2. Jak powstał raport

> Wskaż wejście, polecenie, narzędzie, środowisko wykonania i wynik procesu.  
Dodaj link do końcowego raportu i wyjaśnij jego liczebności.

**Odpowiedź:**
| Element | Wartość |
|---|---|
| Wejście | `data/exercise.csv` |
| Polecenie | `py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json` |
| Narzędzie | Narzędzie PowerShell (Windows PowerShell 5.1) wywoływane przez agenta w aplikacji Claude Code |
| Środowisko | Mój komputer (Windows 11 Pro), lokalnie, nie chmura; katalog roboczy `D:\STUDIA\SEMESTR_7\MSI\lab-1-project\project`; interpreter `py -3` → Python 3.14.4 |
| Wynik procesu (wyjście, exit code) | `Report saved: D:\STUDIA\SEMESTR_7\MSI\lab-1-project\project\results\exercise-summary.json`<br>`Messages: 8; labels: {'ham': 5, 'spam': 3}`<br>`exit: 0` |
| `input_file` w raporcie | `D:\STUDIA\SEMESTR_7\MSI\lab-1-project\project\data\exercise.csv` |
| `total_messages` <br>( `ham` / `spam`) | 8 (po zmianie dalej 8)<br>5 / 3  (po zmianie: 4 /4) |
| `input_sha256` | `95e9049fe9f1283ba65514c7060499d175deaa88cd8c582097ced4cceed6ed07` |

- Podział ról:  
model wybiera polecenie → aplikacja obsługuje narzędzie → komputer wykonuje skrypt → wynik wraca do modelu.
- Skąd wiem, że raport pochodzi z tego uruchomienia:  
przed uruchomieniem katalog `results/` nie istniał (`Test-Path results` → `False`, sprawdzone tuż przed uruchomieniem); kod wyjścia 0; czas zapisu pliku (2026-12-08 23:05:33) zgadza się z czasem uruchomienia; wydruk programu zgadza się z treścią pliku; `input_sha256` jest równy sumie SHA256 pliku `data/exercise.csv` policzonej osobno (`Get-FileHash`).

---

## 3. Wyjaśniony fragment

>**Wersja wstępna:** (plik bez zmian)

```python
19:  counts = {"ham": 0, "spam": 0}
...
26:  if row["label"] not in counts:
27:      raise ValueError(f"Record {number}: label must be ham or spam.")
...
29:  counts[row["label"]] += 1
```
  
**Odpowiedź:**  
Wybrany wyżej fragment opisuje etap sprawdzania oraz zliczania jedynie poprawnych etykiet, przy błędnych się zatrzymuje i nie zlicza. W linii 27 opisany jest przypadek błędnej wartości label. W takim przypadku program się zatrzymuje, wyrzuca błąd i wychodzi bez zapisu raportu. 
  

>**Zmieniony przypadek:**
Teraz mam osobny plik CSV z trzema wiadomościami. Pole text jest poprawne i niepuste:  
(czas uruchomienia skrypt jest identyczny co lista operacji, ponieważ zadałem agentowi do zrobienia 2/3 na raz.)

| Rekord | message_id | label |
|---|---|---|
| 1 | m1 | `ham` |
| 2 | m2 | `Spam` (wielka litera S) |
| 3 | m3 | `spam` |

Pytania i przewidywania:
1) Czy program skończy się sukcesem (kod 0), czy błędem? 
*BŁĘDEM*
2) Co wypisze na ekranie?
*Record 2: label must be ham or spam.*
3) Czy plik raportu powstanie, a jeśli tak, z jakimi liczebnościami? 
*NIE, nie powstanie*

(wszystkie moje przewidywania okazały się poprawne)  

Wartość label dokładnie sprawdza czy 'Spam' jest równy 'spam'. W naszym przypadku będzie to fałszem.

Pliki z których korzystałem:
- lab1/project/describe_data.py
- zmieniony przez agenta przypadek (czysto teoretyczny, nie zawarty w żadnym kodzie)


---

## 4. Gotowy test

> Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?

**ODPOWIEDŹ:**
- Polecenie: `py -3 -m unittest discover -s tests -v`
- Wynik:
  ```
  Ran 1 test in 0.400s
  OK
  exit: 0
  ```
- Jakie dane wykorzystuje test:
  - `tests/fixtures/messages.csv`
  - zawiera 3 sztuczne, wielolinijkowe wiadomości: 2 ham i 1 spam.
- Co robi ten test:  
  - uruchamia describe_data.py,
  - zapisuje raport w tymczasowym katalogu
  -  sprawdza, czy kod wyjścia to 0,
  - sprawdza czy raport powstał i jest poprawnym plikiem JSON,
  - sprawdza czy input_file wskazuje na messages.csv i czy liczby to dokładnie 3 / 2 / 1,
  - na koniec usuwa katalog tymczasowy,
  - oczekiwane liczby są wpisane w teście na stałe, a nie liczone przez testowany program.
- Czego test **nie** sprawdza:
  - aktualnego raportu,
  - pliku exercise.csv.

---

## 5. Etap 2 — zmiana etykiety

> Jaką etykietę zmieniono?  
Jakiej zmiany liczebności oczekiwałeś, jakie operacje wybrałeś i dlaczego?  
Porównaj wynik przed zmianą i po nowym wykonaniu.

**Odpowiedzi:**
- message_id: `exercise-001`
- Etykieta: `ham` → `spam`
  - zmieni nam to ilości:
    - ham = ham - 1
    - spam = spam + 1
- Czy dotychczasowy raport opisuje aktualne dane?  
    *   *NIE, ponieważ w zmianach nie ingerowaliśmy w plik raportowy*
- Jakie operacje są potrzebne, żeby uzyskać i potwierdzić aktualny wynik?
  - polecenie: `py -3 describe_data.py --data data/exercise.csv --out results/exercise-summary.json`
  - czyli ponowne uruchomienie, sprawdzenie kodu wyjścia i porównania z poprzednią wersją raportu.
- Przewidywanie (zapisane **przed** uruchomieniem):

| Pole | Przed zmianą | Przewidywanie | Po nowym wykonaniu |
|---|---|---|---|
| `total_messages` | 8| 8| 8|
| `ham` | 5| 4| 4|
| `spam` | 3| 4| 4|
| `input_sha256` | `95e9049fe9f1283...`| zmieni się| `7dc8080df...`|

Skąd wiadomo, że raport pochodzi z tego uruchomienia:
1) kod wyjścia 0;
2) czas zapisu pliku to 13:53:36, a wcześniej było 23:05:33 poprzedniego dnia;
3) wydruk zgadza się z plikiem;
4) input_sha256 jest równy sumie aktualnego exercise.csv, policzonej osobno przed uruchomieniem.

Kod i testy są nienaruszone. W danych zmieniłem tylko etykietę exercise-001 (reszta bez zmian).

---

## Lista kontrolna przed oddaniem

- [x] Uzupełniony nagłówek (repozytorium, aplikacja, model, poziom rozumowania)
- [x] Odpowiedzi na 5 pytań własnymi słowami
- [x] Bezpośredni link do końcowego `exercise-summary.json`
- [x] Uruchomiony skill `sprawdz-przed-oddaniem` (pytania, odpowiedzi i feedback w transkrypcji)
- [x] Pełne eksporty wszystkich sesji w `sesje/`, nazwy wskazują kolejność
- [x] Push do repozytorium (folder `lab1/`)
