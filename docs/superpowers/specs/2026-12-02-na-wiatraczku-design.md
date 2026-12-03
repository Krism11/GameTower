# Na wiatraczku — projekt gry

Data: 2026-12-02
Status: zaakceptowany

Piąta gra w `index.html`. Lot w poprzek kartki: dziewczynka trzyma przed sobą
wiatraczek wyjęty z górnego piętra domu, wiatr ją unosi, a ona leci do słońca
przez bazgroły. Wykorzystuje wyłącznie istniejące sprite'y.

## Skąd ten pomysł, a nie „Lot ptaka"

Pierwotnie gra miała być sterowaniem ptakiem. `docs/swiat.md` to przekreśla:

> To nie są ptaki. Ktoś młodszy dorwał długopis i pobazgrał po kartce. (…)
> Jedyne, co nie jest z kredki, to bazgroły. I dlatego są wrogiem.

Granie bazgrołem stawiałoby gracza po stronie tego, co niszczy rysunek. Ten sam
dokument daje rozwiązanie przy wiatraczku:

> Da się go wyjąć i potrzymać przed sobą. Robi wtedy wiatr.

Więc lata bohaterka, a bazgroły zostają wrogiem.

## Cel i zakres

Zestaw ma cztery gry: łapanie, bieg, układanie i wspinaczkę. Brakuje lotu —
jedynej rzeczy, w której liczy się ciągłe dozowanie siły, a nie pojedyncze
trafienie w moment.

Poza zakresem: tryb dla dwojga, nowa grafika, zmiany w czterech istniejących
grach. Wyjątek: w „Biegiem do wieży” licznik metrów odświeża się co 10 m, tak jak
w nowej grze, a dwa miejsca zmieniające serca i punkty odświeżają teraz HUD.

## Rozgrywka

Dziewczynka leci w prawo ze stałą prędkością. Gracz steruje wyłącznie wysokością.
Gra kończy się po stracie trzech serduszek.

### Lot

- Grawitacja 900 px/s² w dół — stale.
- Siła wiatru 1800 px/s² w górę, dopóki trzymasz. Wypadkowa przy trzymaniu to
  900 px/s² w górę, czyli dokładnie tyle, ile ciągnie w dół grawitacja.
  Symetria jest celowa: wznoszenie i opadanie mają być tak samo szybkie, żeby
  dziecko mogło przewidzieć tor lotu.
- Prędkość pionowa przycięta do ±420 px/s, żeby lot nie rozpędzał się w pionie
  bez końca.
- Sterowanie: spacja, strzałka w górę, `W`, albo palec/mysz przytrzymane na
  kartce. Puszczenie natychmiast przerywa wiatr. Samo stuknięcie, bez
  przytrzymania, też daje chwilę wiatru — `tap()` włącza wznoszenie tak samo
  jak wciśnięcie klawisza.
- Góra kartki jest ścianą: pozycja jest przycinana tak, żeby postać nie wyszła
  poza rysunek. To nie jest porażka.
- Dotknięcie trawy **jest** trafieniem (patrz „Porażka").

### Trasa

Struktura jak w „Biegiem do wieży": postać tkwi w stałym punkcie, a przeszkody
mają współrzędną `d` i suną w jej stronę.

- Pozycja pozioma: `W * 0.26`.
- Prędkość: `(łatwy ? 200 : 260) + (etap - 1) * 34` px/s.
- Długość etapu: `3200 + etap * 600` px.

### Bramki z kleksów

Przeszkodą jest słupek kleksów: kolumna od górnej krawędzi w dół i druga od
trawy w górę, z przerwą do przelotu.

- Wysokość przerwy: `(łatwy ? 300 : 240) - (etap - 1) * 14`, nie mniej niż 150.
- Środek przerwy losowy w przedziale od `przerwa/2 + 40` do `trawa - przerwa/2 - 40`,
  czyli zawsze tak, żeby cała przerwa mieściła się na kartce z marginesem 40 px.
- Odstęp między bramkami: `prędkość * (1.4 + los * 0.5)`.
- Kleksy rysowane istniejącym `drawBlot`, co ok. 26 px, promień ok. 15, z lekkim
  losowym przesunięciem w poziomie, żeby kolumna była krzywa jak reszta rysunku.

Zderzenie liczone jest prostokątem: postać ma półszerokość `HERO_W * 0.3` i
sięga od `stopy - HERO_H * 0.9` do `stopy`. Jeśli ten prostokąt zachodzi na
poziomie bramki i wystaje poza przerwę — trafienie.

Każda bramka może trafić tylko raz. Po trafieniu dostaje znacznik i przy
kolejnych klatkach jest ignorowana, więc przelot przez jej środek po utracie
serduszka nie zabiera następnych — tak samo jak przeszkody w „Biegiem do wieży".

### Bazgroły

Od etapu 2. Lecą z prawej strony naprzeciw, na losowej wysokości, szybciej niż
przesuwa się trasa. Rysowane przez `drawBird`. Nie zrzucają kropli — to zostaje
elementem „Łap promyki".

Bazgroł nie zabiera serca, dopóki dziewczynka jest w oknie bramki, czyli tuż
przed otworem i tuż za nim. Od etapu trzeciego otwór jest węższy niż zasięg
bazgrołu, więc bez tej zasady część uderzeń byłaby nie do uniknięcia. Bazgroł
przelatuje wtedy przez nią nieszkodliwie i nadal go widać.

### Promyki

Unoszą się w środku przerwy w bramce, z szansą 50% na bramkę. Punkt za sztukę,
zbierane z istniejącym efektem `spark` i dźwiękiem.

## Porażka

Trzy serduszka. Trafienie zabiera jedno i daje 1,2 s nietykalności — tak samo
jak w „Biegiem do wieży". Trafieniem jest:

- zderzenie z kleksami bramki,
- zderzenie z bazgrołem,
- dotknięcie trawy; prędkość pionowa jest wtedy ustawiana na −420 px/s, czyli
  pełne odbicie w górę, żeby postać nie została przyklejona do dołu kartki i nie
  traciła serduszek seriami.

Po stracie trzeciego serduszka gra się kończy.

## Meta i etapy

Po przebyciu `len` postać dolatuje do słońca: baner „Jesteś u słońca!",
konfetti, +10 punktów. Potem zaczyna się kolejny etap — dłuższy, szybszy, z
węższą przerwą, a od drugiego z bazgrołami.

Wieża stoi na początku trasy i zostaje w tyle, żeby widać było oddalanie się od
domu. Słońce jest widoczne przez cały czas, bo jest przyklejone do rogu kartki;
dolot do niego oznaczany jest banerem, nie przesunięciem słońca.

## Punktacja i HUD

HUD: `Punkty: X`, trzy serduszka, `Etap N, do słońca X m` — jeden do jednego jak
w „Biegiem do wieży", więc `setHud` nie wymaga zmian.

Punkty = minięte bramki + zebrane promyki + 10 za każdy ukończony etap.

Ekran końcowy: `Punkty: X`, podtytuł `Etap N`. Kartka ciemnieje przez
`tint() = min(0.85, dist / len * 0.85)`, tak jak w „Biegiem do wieży".

## Tryb łatwy

- Wolniejszy lot i szersza przerwa (wartości wyżej).
- Brak bazgrołów.
- Trafienia nic nie kosztują: zostaje tylko nietykalność i odbicie od trawy.
- HUD bez serduszek (`lives = null`).
- Gra nie kończy się sama; wychodzi się przyciskiem „Pauza".

Zgodne z `EASY_NOTE`: „Łatwa gra jest wolniejsza i się nie kończy."

## Rysowanie postaci

`drawHero` rysuje `hero` jak zwykle, a nad uniesionymi rękami, przez istniejącą
funkcję `wheel`, dorysowywany jest wiatraczek o promieniu ok. 22 px. Jego obrót
przyspiesza, gdy gracz trzyma — to jedyna informacja zwrotna, że wiatr działa,
bo sprite postaci ma jedną klatkę i nie macha.

## Integracja z silnikiem

Funkcja `Fly(mode)` zwraca ten sam obiekt co pozostałe gry:
`{ finish, start, key, tap, move, tint, update, draw }`.

Przytrzymanie wymaga jednej rzeczy, której pozostałe gry nie potrzebowały:
gra musi wiedzieć, kiedy przycisk **puszczono**. Klawiatura daje to przez
globalne `keys`, ale dotyk nie — `cv` nasłuchuje tylko `pointerdown`. Dlatego
`Fly` czyta `keys.Space`, `keys.ArrowUp` i `keys.KeyW` bezpośrednio, a dla
dotyku gra dokłada własne nasłuchy `pointerdown`/`pointerup`/`pointercancel` na
`cv`, zakładane w `start()` i zdejmowane w `finish()`.

Pozostałe zmiany:

1. Wpis `fly` w `GAMES` — `name`, `short`, `lead`, `extra`, `how.normal`,
   `how.easy`, `modes: [['normal','Zwykła'], ['easy','Łatwa']]`.
2. Dopisanie `fly: Fly` do mapy w `startGame()`.
3. CSS: `.pick.g5` z piątym kolorem ramki i własnym nierównym zaokrągleniem.
4. Nagłówek menu: „Cztery gry wycięte z jednego rysunku" → „Pięć gier".
5. Sprawdzenie, czy `.games { max-width: 512px }` układa pięć kafelków sensownie;
   przy pięciu wychodzi 2 + 2 + 1, co może wymagać korekty.

Zero nowych sprite'ów. Używane: `hero`, `wheel`, `bird1`, `bird2`, `ray`, `sun`,
`tower`, plus rysowane kodem kleksy i trawa.

## Testy

Projekt nie ma frameworku testowego i ta gra go nie wprowadza. Weryfikacja przez
przeglądarkę, napędzana ręcznymi wywołaniami `window.__G.update()` — przy ukrytym
panelu podglądu pętla rysowania jest dławiona i tylko ręczne napędzanie daje
powtarzalne wyniki.

- trzymanie unosi, puszczenie opuszcza, prędkość pionowa nie przekracza progu;
- góra kartki zatrzymuje, a nie zabija;
- przelot przez przerwę nie zabiera serduszka, a uderzenie w kleksy zabiera;
- dotknięcie trawy zabiera serduszko i odbija w górę;
- nietykalność trwa 1,2 s i blokuje kolejne trafienia;
- bazgroły pojawiają się dopiero od etapu 2;
- dolot do słońca daje baner, konfetti i +10, a kolejny etap jest dłuższy;
- tryb łatwy: brak serduszek, brak bazgrołów, lot się nie kończy;
- menu z pięcioma kafelkami układa się poprawnie na wąskim i szerokim ekranie;
- cztery istniejące gry działają bez zmian.

## Ryzyka

**Słupek kleksów może wyglądać jak sznur koralików.** `drawBlot` rysuje
pojedynczą kroplę o promieniu kilkunastu pikseli; kolumna z nich nie musi czytać
się jako ściana. Jeśli pierwszy zrzut ekranu to potwierdzi, zapasowym
rozwiązaniem jest gruba krzywa rysowana kodem w poprzek kartki — nadal bez nowej
grafiki.

**Postać z wiatraczkiem to dwa rysunki sklejone w locie.** Sprite ma jedną
klatkę, więc nie będzie machania — tylko kręcące się kółko nad nieruchomą
postacią. Przy stylu rysunku na kartce to raczej zaleta, ale trzeba to zobaczyć.
