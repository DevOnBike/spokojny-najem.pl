# spokojny-najem.pl — ustalenia

Strona usługi „Spokojny Najem": dobór i montaż czujek dymu i czadu w mieszkaniach na wynajem, z protokołem. Warszawa i Karkonosze. Statyczny HTML, GitHub Pages publikuje gałąź `main`. Druga część strony to `dziennik/`: seria „Kamienica bez ściemy" o zakupie i remoncie mieszkania właściciela.

**Repozytorium jest publiczne.** Nie zapisuj tu marż, kosztów, podatków, analizy konkurencji, danych klientów ani prywatnych adresów e-mail. Pełna lista zadań z takimi uwagami leży poza repo, w folderze nadrzędnym (`POPRAWKI-STRON.md`).

## Jak pracujemy

- Nowe ustalenia z właścicielem dopisuj do tego pliku, z datą, w tym samym commicie co zmiana na stronie.
- Zmiany rób na gałęzi `poprawki-2026-12`, jedno zadanie = jeden commit. Do `main` scalaj dopiero na wyraźne polecenie właściciela: to od razu zmienia żywą stronę.
- Przed pracą zrób `git fetch` i porównaj stan z GitHubem, bo lokalna kopia bywa starsza.
- Przy publikacji podbij „Wersja strony: RRRR.MM.DD" w stopce wszystkich stron. `lastmod` w `sitemap.xml` zmieniaj tylko tam, gdzie zmieniła się treść, nie sama stopka (uwaga właściciela z 31 grudnia 2026 r.). Na stronach z `dateModified` obie daty mają być takie same.
- Adres w `sitemap.xml` musi być taki sam jak `canonical`. GitHub Pages podaje każdą stronę z `.html` i bez, a przekierowań 301 ani własnych nagłówków nie da się w nim ustawić. Dlatego #1 i podstrona o ustawie zostają z `.html`.
- Cena na `index.html` jest w opisie `description`, w `og:description`, w danych `LocalBusiness` (dwa miejsca) i w cenniku. Jest też na obrazku `og-image.png`, a poza repo w ogłoszeniu OLX.
- Dane `FAQPage` na podstronie o ustawie muszą być słowo w słowo takie jak widoczne pytania i odpowiedzi.
- Pliki HTML mają kodowanie UTF-8 i końce linii CRLF.
- `checklista.pdf` powstaje z `.claude/checklista.html`: Chrome headless z `--no-pdf-header-footer --print-to-pdf=<nowa nazwa>`. Skopiuj wynik dopiero, gdy plik kończy się na `%%EOF`, bo Chrome kończy polecenie wcześniej.
- Nowy odcinek dziennika to osobny plik w `dziennik/` (wzór: odcinek #1), karta na liście wpisów w `dziennik/index.html`, wpis w `sitemap.xml` i obrazek z `.claude/og-dziennik.html`. Tekst właściciela wchodzi słowo w słowo, poprawiaj tylko literówki. W poprzednim odcinku dodaj link do nowego.
- Od odcinka #2 adresy są bez `.html`: plik ma rozszerzenie, a linki, `canonical` i `sitemap.xml` nie. GitHub Pages sam znajduje plik, ale zwykłe `python -m http.server` już nie, więc lokalny podgląd musi dopisywać `.html`.
- Zdjęcia: oryginały zostają poza repo. Telefon dopisuje na dole kadru adres i datę, a w pliku zapisuje GPS. Przed dodaniem wytnij ten pasek, zapisz obraz bez metadanych i sprawdź w powiększeniu, czy nie widać nazwisk, numerów domów ani tablic rejestracyjnych.

## Zasady treści

- Nie obiecuj „zgodności z ustawą", „gwarancji zgodności", „legalnego najmu" ani „certyfikatu". Wolno pisać: „pomaga spełnić obowiązek wyposażenia lokalu w czujki", „czujka zgodna z normą PN-EN 14604".
- Zastrzeżenie zostaje widoczne w tym brzmieniu: „Protokół montażu nie jest opinią osoby uprawnionej do wykonywania czynności z zakresu ochrony przeciwpożarowej, o której mówi ustawa o usługach hotelarskich, ani poradą prawną."
- Żadnych zmyślonych faktów, opinii, liczb klientów, logotypów ani zdjęć ze stocka udających realizacje. Gdy czegoś brakuje: `TODO(właściciel): <pytanie>`.
- Nie zmieniaj cen, zasad ani treści prawnych bez decyzji właściciela i niczego z nich nie usuwaj.
- Treści prawne tylko po sprawdzeniu w tekście aktu. Gdy akt mówi co innego niż zadanie, wygrywa akt.
- Bez nowych zewnętrznych skryptów, trackerów i fontów z CDN.
- Prosty polski, bez żargonu.

## Sprawdzone przepisy

Ustawa z 19 listopada 2026 r.: **Dz.U. 2026 poz. 1775**, ogłoszona 23 grudnia 2026 r., https://api.sejm.gov.pl/eli/acts/DU/2026/1775/text.pdf. Prezydent podpisał ją 11 grudnia 2026 r. Strona powstała na wersji sejmowej (https://api.sejm.gov.pl/sejm/term10/processes/2865/attachment/2865_u.pdf), a od 28 grudnia podaje Dziennik Ustaw. Porównanie z tego dnia: przepisy są te same, inne są tylko numery pozycji Dziennika Ustaw w odwołaniach.

Nowe akty sprawdzaj na https://dziennikustaw.gov.pl. API Sejmu miało kilka dni opóźnienia: 26 grudnia nie pokazywało jeszcze tej ustawy.

- **Wejście w życie:** 7 stycznia 2027 r. (po upływie 14 dni od ogłoszenia). Zakazy wspólnot i spółdzielni oraz strefy gmin od 1 stycznia 2028 r. (art. 8).
- **Dotychczasowe wpisy:** gmina dostosowuje je w 4 miesiące od wejścia w życie, czyli do 7 maja 2027 r. (data wyliczona). W tym samym terminie prowadzący najem składa projekt regulaminu (art. 6 ust. 1–2).
- **Kary i kontrole:** od 7 stycznia 2027 r. Na 2028 r. art. 8 odkłada tylko zakazy spółdzielni i wspólnot, strefy gmin i wykreślenie lokalu po uchwale o zakazie.
- **Wnioski w toku:** wniosek o wpis nierozpatrzony na dzień wejścia ustawy w życie idzie według dotychczasowych przepisów (art. 7). Na stronie jeszcze tego nie ma.
- **Oświadczenie i opinia:** budynki oddane do użytkowania przed wejściem ustawy w życie (przed 7 stycznia 2027 r.), lokal w ewidencji albo zgłoszony do 1 stycznia 2029 r.: termin 1 stycznia 2030 r. (art. 6 ust. 3–4).
- **Kto wydaje opinię:** osoba z art. 4 ust. 2a ustawy o ochronie przeciwpożarowej, m.in. inżynier pożarnictwa. Ustawa nie mówi o rzeczoznawcy, a uprawnienia inspektora to inny przepis (ust. 2b).
- **Gaśnica:** ustawa wymienia ją tylko jako jeden z warunków czasowego odstępstwa od limitów liczby lokali i miejsc (art. 6 ust. 5). Nie pisz, że wymaga jej w każdym lokalu.
- **Czujka dymu:** § 28a rozporządzenia MSWiA (zmiana: Dz.U. 2024 poz. 1716). Lokale z usługami hotelarskimi od 30 czerwca 2026 r., mieszkania użytkowane już 23 grudnia 2024 r. od 1 stycznia 2030 r. Mieszkań użytkowanych później odroczenie nie obejmuje.
- **Czujka czadu:** w pomieszczeniu, w którym spala się paliwo. Nie jest wymagana przy kuchence gazowej do gotowania ani przy zamkniętej komorze spalania (§ 28a ust. 4). Lokale mieszkalne użytkowane już 23 grudnia 2024 r. od 1 stycznia 2030 r.

## Sprzęt

Źródło: instrukcja 2030-DSR i karta produktu K5DCO, sprawdzone 9 grudnia 2026 r.

- Czujka dymu Kidde 2030-DSR: żywotność 10 lat, bateria 9 V do wymiany mniej więcej co rok.
- Czujnik czadu Kidde K5DCO: żywotność 10 lat, gwarancja 7 lat, zasilanie 2×AA.
- 10 lat dotyczy urządzenia, nie baterii.

## Decyzje właściciela

| Data | Temat | Decyzja |
|---|---|---|
| 2026-12-09 | Podkładka magnetyczna | Tylko na wyraźne życzenie klienta, z adnotacją w protokole i podpisem. Sama taśma nigdy |
| 2026-12-11 | Obszar | Warszawa oraz Karkonosze: Kowary, Karpacz, Szklarska Poręba, Jelenia Góra. Terminy w Karkonoszach łączone w wyjazdy |
| 2026-12-11 | Dodatkowa czujka czadu | +149 zł z montażem |
| 2026-12-24 | Wersja strony | W stopce, jako data aktualizacji |
| 2026-12-24 | Etykieta w checkliście | „po wejściu ustawy w życie", nie „po wejściu ustawy". Od 28 grudnia zamiast niej jest data: „od 7 stycznia 2027 r." |
| 2026-12-26 | Ustalenia | Zapisujemy je w repo, w `.claude` |
| 2026-12-28 | Dziennik | Seria „Kamienica bez ściemy" pod `/dziennik/`, z zapowiedzią na stronie głównej. Wpisy według etapów remontu, nie według dat |
| 2026-12-28 | Opis właściciela w dzienniku | „Inżynier oprogramowania", w trakcie remontu mieszkania. Nie pisz, że remont jest skończony ani że cała oferta jest już przetestowana u siebie |
| 2026-12-28 | Zdjęcia w odcinku #1 | Są z dnia podpisania umowy, a oględziny były w sobotę, tak jak w tekście. Nie podpisuj ich jako zdjęć z oględzin |
| 2026-12-28 | Audyt ofert | Do 3 ofert lub kosztorysów, lista ryzyk i pytań, 60 min rozmowy online: 690 zł brutto. Cena jest w odcinkach od #1 do #4. Pod ceną zawsze stoi zastrzeżenie: „audyt to praktyczna konsultacja inwestorska, a nie porada prawna ani opinia uprawnionego projektanta czy inspektora budowlanego" |
| 2026-12-29 | Odcinek #2 | Rozstanie z projektantką wnętrz. Adres, `title` i opis podał właściciel. Bez nazwiska i nazwy firmy projektantki |
| 2026-12-29 | Zdjęcie w odcinku #2 | Wskazane przez właściciela, z 4 lipca 2026 r. Dlatego podpis mówi „z początku lipca" |
| 2026-12-29 | Jak piszemy o wykonawcach | O własnych oczekiwaniach, kosztach i wnioskach właściciela. Bez relacji z rozmów, cytatów, domysłów i szczegółów, po których można rozpoznać osobę. Można napisać, w czym się różniliśmy, bez opisywania warunków drugiej strony |
| 2026-12-29 | Zapowiedzi w odcinku #1 | Zapowiedź mówi o projektantce wnętrz, bo o niej jest #2. Zagadka małych drzwi: „w jednym z kolejnych odcinków". Rozwiązania nie zapisuj w repo ani na stronie, dopóki nie poda go właściciel |
| 2026-12-29 | Podpis pod tytułem odcinka | Tylko data i czas czytania, bez imienia i nazwiska. Autor zostaje w danych dla Google (`author`) |
| 2026-12-29 | Główne zdjęcie odcinka | Zaraz pod tytułem, przed pierwszym akapitem (w #1 i #2) |
| 2026-12-29 | Wyrównanie tekstu w dzienniku | Do obu krawędzi. Wyjątek z powodów technicznych: na telefonie (poniżej 720 px) do lewej, bo Chrome nie dzieli polskich słów |
| 2026-12-31 | Odcinek #3 | Rozbiórka i pierwsza ekipa. Tytuł i podpis zdjęcia podał właściciel, tekst łączy jego dwie wersje. Bez nazwy i nazwisk ekipy. Zdjęcie to inny kadr ujęcia z odcinka #2 |
| 2026-12-31 | Zapowiedź odcinka #4 | Przegląd prac ekipy i lista poprawek. Zapowiedź w #2 mówi teraz o ekipie, bo o niej jest #3 |
| 2026-12-31 | Ton dziennika | Luźny, jak w #1 i #2, nie sztywny. Żarty i słownictwo właściciela zostają |
| 2027-01-01 | Odcinek #4 | Audyt po ekipie: podłoga, elektryka, okna. Adres, `title`, opis i tekst podał właściciel. Tylko fakty i własne wnioski. Powody znikania ekip opisane ogólnie, oczami inwestora |
| 2027-01-01 | Zapowiedź odcinka #5 | Rozbiórka „nowej” podłogi i zrobienie jej od nowa |

## Zadania

**Zrobione:** A1 zastrzeżenie o protokole, A2 podstrona o ustawie, checklista od nowa (24 grudnia 2026 r.), daty z Dziennika Ustaw na stronie głównej, podstronie i w checkliście (28 grudnia 2026 r.).

**Można robić bez decyzji:**

- A5: blok „Kto to robi".
- A8: najczęstsze pytania na stronie głównej.
- A9: technika. `title` ma 82 znaki, a opis 189, czyli za dużo. Klauzula RODO ze stopki trafia do opisu w Google (zgłoszenie z 26 grudnia): `data-nosnippet`. Na `og-image.png` jest „Warszawa i okolice" zamiast Karkonoszy.

**Czeka na decyzję właściciela:**

- skład i cena pakietu podstawowego, w tym czujka czadu osobno,
- dojazd w Karkonosze,
- A3: gaśnica w ofercie,
- A4: zdjęcia z montażu i przykładowy protokół,
- A6: czas odpowiedzi na wycenę i przycisk WhatsApp,
- A7: sekcja dla osób z kilkoma lokalami.

**Po 7 stycznia 2027 r.:** zamień czas przyszły na teraźniejszy tam, gdzie przepis już działa, np. „Powstanie centralny wykaz" i „trzeba będzie podawać" na stronie głównej, „lokal trafi" i „Po zmianach lokal dostanie" na podstronie.
