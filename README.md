# Misja badacza: od czynnika do zmiennej

Projekt „Algorytm na zdrowie”: gra edukacyjna „Misja badacza” z panelem sesji klasowych oraz Laboratorium oceny AI.

[Strona główna projektu](https://wieslawfirek.github.io/misja-badacza/) · [Laboratorium oceny AI](https://wieslawfirek.github.io/misja-badacza/laboratorium.html)

## Korzystanie

1. Nauczyciel otwiera stronę i wpisuje nazwę klasy.
2. Zachowuje prywatny link panelu (bez konta i hasła). Link jest też zapamiętywany lokalnie w tej przeglądarce.
3. Uczniom udostępnia **wyłącznie kod QR lub link dla uczniów**. Uczniowie wpisują imię lub uzgodniony pseudonim.
4. Panel odświeża postęp co 5 sekund. Wyniki są obliczane na serwerze z odpowiedzi, niezależnie od punktów przesłanych przez przeglądarkę.
5. Po etapie 3 uczeń wybiera „Zakończ i wyślij wynik”. Etap 3 zawiera samoocenę i przykład do oceny nauczyciela, bez dodatkowych punktów.
6. CSV zawiera wszystkie próby oraz odpowiedzi na każde zadanie i otwiera się w Excelu. „Raport PDF / drukuj” otwiera okno drukowania; należy wybrać „Zapisz jako PDF”. Raport zawiera tabelę ostatnich wyników i trudności klasy.
7. Nauczyciel może zamknąć lub ponownie otworzyć sesję oraz trwale usunąć ją wraz z wynikami.

Ponowna gra tworzy kolejną próbę tego samego ucznia. Średnia klasy uwzględnia wyłącznie ostatnie, zakończone próby. W trybie samodzielnym wyniki nie są wysyłane.

## Oryginalna gra

`game.html` zawiera dotychczasową grę: te same pytania, kolejność etapów, losowanie kart, punktację i informacje zwrotne. Dodano wyłącznie komunikaty `postMessage` do otaczającego panelu. Samodzielna gra pozostaje dostępna pod `game.html`.

## Architektura

- GitHub Pages: `index.html`, `sessions.js`, `sessions.css`, `game.html`, `laboratorium.html`.
- Lokalnie dołączony generator QR `vendor/qrcode.js`: qrcode-generator 1.4.4, Kazuhiko Arase, MIT (nagłówek licencyjny w pliku). Żadne linki sesji nie są wysyłane zewnętrznemu generatorowi QR.
- Supabase Edge Function `czynnik-sessions`: publiczny endpoint z osobną autoryzacją tokenem nauczyciela lub ucznia dla chronionych operacji. `verify_jwt=false`, bo aplikacja nie korzysta z kont Supabase Auth.
- Tabele `czynnik_sessions`, `czynnik_players`, `czynnik_attempts` mają RLS i odebrane uprawnienia `anon`/`authenticated`. Dostęp tylko przez backend `service_role`. Tokeny są przechowywane jako SHA-256; klucz serwisowy nigdy nie trafia do frontendu.
- Własne przykłady są wyświetlane jako tekst; CSV neutralizuje formuły arkuszy.
- Błędy zapisu są pokazywane uczniowi, z ponowieniem i odzyskiwaniem oczekującego zapisu w tej samej karcie. Nie należy zamykać strony przed potwierdzeniem zapisu.

## Wdrożenie i test

Frontend nie wymaga procesu budowania. Publikacja GitHub Pages z gałęzi `main`, katalog główny. Backend jest wdrażany osobno z `supabase/functions/czynnik-sessions/`; definicja tabel w `supabase/schema.sql` służy do odtworzenia nowej instalacji, nie do ponownego uruchamiania na istniejącej bazie. Przy przenosinach należy zaktualizować adres `API` w `sessions.js`.

Uruchom `python -m http.server 8765`, a następnie `python tests/smoke.py` (Python Playwright z Chromium). Test tworzy własną sesję, przechodzi całą grę w osobnym kontekście ucznia, sprawdza eksport, kontrolę dostępu, ponowną próbę i zamknięcie sesji, po czym usuwa dane testowe.

Test integracyjny DOM z działającym backendem (bez przeglądarki): zainstaluj `jsdom@26.1.0` w katalogu tymczasowym, np. `npm install --prefix /tmp/czynnik-test jsdom@26.1.0`, następnie uruchom `NODE_PATH=/tmp/czynnik-test/node_modules node tests/integration.cjs`. Wymaga `curl`. Test sam uruchamia lokalny serwer i usuwa utworzoną sesję. Obejmuje pełną rozgrywkę, zapis etapu 3, eksport CSV, wywołanie drukowania oraz odmowę dostępu bez poprawnego tokenu. Kontrola wizualna i rzeczywiste drukowanie PDF wymagają przeglądarki.

## Laboratorium oceny AI dla uczniów

**Projekt „Algorytm na zdrowie”**

**[Otwórz Laboratorium oceny AI](https://wieslawfirek.github.io/misja-badacza/laboratorium.html)**

Laboratorium to niezależna aplikacja edukacyjna wspierająca analizę wyników modeli uczenia maszynowego z Orange Data Mining. Głównym celem jest ocena, czy modele potrafią wykrywać osoby nieosiągające zdrowotnej strefy wydolności fizycznej (HFZ), oraz przygotowanie materiału do końcowej prezentacji badań uczniowskich. Wczesne rozpoznanie takich osób może pomóc w planowaniu dodatkowego pomiaru i odpowiedniego wsparcia.

### Przebieg pracy uczniów

1. **Wasz zespół** — wpiszcie nazwę zespołu badawczego.
2. **Wyniki z Orange** — w widżecie `Test and Score`, w polu `Evaluation results for target`, wybierzcie kategorię oznaczającą nieosiągnięcie HFZ. Przepiszcie CA, Recall i Precision dla modelu odniesienia Constant oraz wszystkich trzech wytrenowanych modeli (Tree, Logistic Regression i Random Forest). AUC jest opcjonalne. Można wpisywać wartości dziesiętne z kropką lub przecinkiem, a także procenty z symbolem %. F1 jest obliczane automatycznie z Recall i Precision. Jeśli Recall wynosi 0 i Orange nie podaje Precision, można pozostawić Precision puste.
3. **Pojedynek algorytmów** — porównajcie pięć paneli graficznych: CA (poprawność ogólna), Recall (wykrywalność), Precision (trafność wskazań), F1 (połączenie Recall i Precision) i AUC (zdolność rozróżniania kategorii). Każdy panel zestawia wszystkie wprowadzone modele, zawiera krótki automatyczny komentarz i wskazówkę do karty wyników. CA odnosi się do Constant, a AUC do poziomu losowego 0,5. Kolory wykresów CA, Recall i Precision przedstawiają proporcje trafień i błędów, a nie arbitralne normy jakości.
4. **Karta wyników młodych badaczy** — uzupełnijcie luki liczbowe, wybierzcie odpowiedzi z list, zaznaczcie wnioski i propozycje dalszych badań oraz uzasadnijcie wybór modelu.
5. **Sprawdzenie i eksport PDF** — przycisk „Sprawdźcie uzupełnione luki” oznacza błędne i wymagane puste pola, wskazuje miejsca do poprawy i przewija do pierwszego błędu. Przycisk „Pobierz kartę pracy i wyniki (PDF)” generuje plik bez otwierania okna drukowania. Nieukończoną kartę można pobrać po potwierdzeniu ostrzeżenia.

### Wybór modelu i informacja zwrotna

Wybór jest podporządkowany celowi projektu: ograniczaniu przeoczeń osób poniżej HFZ. Uczniowie najpierw analizują Recall, następnie Precision i F1; CA oraz AUC stanowią dodatkowe informacje. Po wybraniu modelu aplikacja natychmiast wyświetla komentarz oparty na jego wynikach:

- **Zielony** — wybrany model ma najwyższe Recall wśród wytrenowanych modeli i wykrywa przynajmniej część osób poniżej HFZ.
- **Żółto-pomarańczowy** — wybór wymaga rozważenia lub dodatkowego uzasadnienia; dotyczy także decyzji, że żaden model nie jest wystarczający.

Informacja zwrotna nie narzuca jednego uniwersalnie najlepszego modelu. Najwyższe Recall nie gwarantuje wystarczającej skuteczności, a uzasadnienie wyboru pozostaje samodzielnym zadaniem uczniów.

### Część dodatkowa – Misja 05. Czy mniej znaczy więcej?

Opcjonalny, domyślnie zwinięty moduł znajduje się za częścią obowiązkową. Uczniowie wybierają jeden z trzech wytrenowanych modeli, usuwają w Orange dwie zmienne o najniższym Information Gain (File → Skip), zachowują ustawienia modelu i procedury testowania oraz wpisują nowe wyniki do osobnego formularza. Wyniki pierwotne są pobierane automatycznie z części obowiązkowej.

Moduł porównuje CA, Recall, Precision, F1 i AUC przed zmianą i po niej, pokazuje kierunek oraz wielkość różnic i generuje komentarz uwzględniający przede wszystkim Recall i Precision. Wzrost jednego wskaźnika kosztem drugiego nie jest automatycznie uznawany za poprawę. Wyniki mają charakter eksploracyjny, wymagają potwierdzenia na niezależnych danych.

Podstawowy raport PDF można pobrać bez wykonywania misji dodatkowej. Osobny przycisk w module opcjonalnym pobiera raport podstawowy z dołączoną analizą dodatkowego eksperymentu, wykresami, interpretacją i opcjonalnym wnioskiem zespołu.

### Efekt pracy

Raport PDF zawiera nazwę projektu i zespołu, wykresy porównawcze, automatyczne komentarze oraz uzupełnioną kartę wyników i wnioski. Stanowi materiał do przygotowania prezentacji badawczej. PDF jest tworzony lokalnie w przeglądarce jako dokument A4 z graficznie renderowanymi stronami.

### Technologia i prywatność

- `laboratorium.html` to samodzielna strona HTML/CSS/JavaScript, udostępniana przez GitHub Pages; nie wymaga logowania, Supabase, zewnętrznego API AI ani procesu budowania.
- Komentarze, obliczenia i walidacja wynikają z reguł programistycznych, nie z generatywnej AI.
- Dane formularza nie są przesyłane na serwer. Nie należy wpisywać danych osobowych uczestników.
- Tryb danych przykładowych służy wyłącznie do nauki obsługi i jest oznaczony w raporcie. Nie należy przedstawiać tych danych jako własnych wyników badań.
- Laboratorium nie trenuje modeli, nie wymaga Confusion Matrix i nie służy do diagnozowania zdrowia. Przewidywanie AI nie zastępuje rzeczywistego pomiaru wydolności.
- Dotychczasowa gra i panel sesji klasowych pozostają odrębnymi modułami.

### Testowanie

Sprawdzone scenariusze obejmują wymaganie wyników wszystkich czterech modeli, obliczenia wskaźników, generowanie paneli i karty, walidację luk, informację zwrotną przy wyborze modelu oraz klasy kolorystyczne. Pełny test przeglądarkowy bezpośrednio pobieranego PDF i jego układu graficznego wymaga osobnej weryfikacji.
