# Wieża w górę — projekt gry

Data: 2026-11-30
Status: zaakceptowany

Czwarta gra w `index.html`. Pionowa wspinaczka: ludzik odbija się automatycznie
od kolejnych pięter, a od dołu goni go cień. Wykorzystuje wyłącznie istniejące
sprite'y — nic nowego nie trzeba rysować.

## Cel i zakres

Zestaw ma trzy gry: łapanie (sterowanie w bok), bieg (jeden przycisk) i
układanie (timing). Brakuje wspinaczki, a sprite'y `floor`, `roof` i `base` są
używane tylko w jednej grze. Ta gra zapełnia obie luki.

Poza zakresem: tryb dla dwojga, nowa grafika, zmiany w pozostałych trzech grach.

## Rozgrywka

Ludzik startuje na `base` na trawie i odbija się od każdego piętra, którego
dotknie, spadając. Gracz steruje tylko w lewo i w prawo. Gra nie ma końca —
trwa, dopóki cień nie dogoni ludzika.

### Ruch pionowy

- Grawitacja 1700 px/s² — ta sama co w „Łap promyki".
- Odbicie od piętra: `vy = -780`, czyli wyskok ok. 180 px.
- Odbicie od wiatraczka: `vy = -1300`, czyli wyskok ok. 500 px.
- Odbicie następuje tylko przy ruchu w dół (`vy > 0`) i tylko gdy stopy ludzika
  są nad górną krawędzią piętra. Dzięki temu da się przelecieć piętro od spodu.

### Ruch poziomy

- Strzałki, A/D albo palec — przez istniejący mechanizm `target` z „Łap promyki"
  (`tap`/`move` ustawiają cel, `update` dojeżdża do niego z prędkością `SPEED`).
- Na krawędziach kartki ludzik się zatrzymuje. **Nie ma** przechodzenia na drugą
  stronę ekranu.
- Przycisk „Skok" pozostaje ukryty — w tej grze nie ma skakania na żądanie.

### Generowanie pięter

- Szerokość piętra 110 px, rysowane sprite'em `floor` w naturalnych proporcjach.
- Pionowy odstęp losowy z zakresu 110–150 px. Górna granica jest poniżej wysokości
  wyskoku (180 px), więc następne piętro zawsze jest osiągalne.
- Pozioma pozycja losowa, z ograniczeniem: przesunięcie względem poprzedniego
  piętra nie większe niż dystans, jaki ludzik pokona w bok w czasie jednego
  wyskoku. Ta sama zasada co przy promykach w „Łap promyki" (`reach`).
- Piętra powyżej ekranu są dogenerowywane, poniżej cienia — usuwane z listy.

## Kamera i cień

Dwie niezależne wartości — to jest sedno projektu, bo pozwala wyłączyć ściganie
w trybie łatwym bez dotykania kamery.

**`cam`** — rośnie, gdy ludzik wyjdzie powyżej 40% wysokości kartki. Nigdy nie
maleje.

**`chase`** — pozycja cienia w świecie gry. Rośnie ze stałą prędkością
`40 + (etap - 1) * 18` px/s. Startuje dopiero po zdobyciu trzeciego piętra.
Nigdy nie maleje.

Cień rysowany jest jako ciemniejący pas przy dolnej krawędzi kartki, z nierówną
górną krawędzią w stylu reszty rysunku. Gdy stopy ludzika znajdą się poniżej
linii cienia — koniec gry.

Zanim cień wystartuje (pierwsze trzy piętra), linią przegrywającą jest dolna
krawędź kartki. Dzięki temu nie ma momentu, w którym spadnięcie nie ma
konsekwencji.

Spadnięcie i dogonienie to ta sama porażka, więc gra ma jedną zasadę przegrywania
zamiast dwóch.

## Etapy i elementy

Etap zmienia się co 25 zdobytych pięter: `showBanner('Etap N')`, cień
przyspiesza, dochodzi nowy element.

| Etap | Piętro | Co dochodzi |
|------|--------|-------------|
| 1 | 0 | zwykłe piętra, promyki, wiatraczki |
| 2 | 25 | ptaki |
| 3 | 50 | kruche piętra |
| 4 | 75 | ruchome piętra |
| 5+ | 100 | wszystko, szybszy cień |

**Promyki** — unoszą się nad częścią pięter, 1 punkt za sztukę. Rysowane przez
`drawRay`, zbierane z istniejącym efektem `spark` i dźwiękiem.

**Wiatraczek** — trampolina, średnio 1 na 12 pięter, dostępny od pierwszego etapu.
Rysowany przez istniejącą funkcję `wheel`, obracający się.

**Kruche piętra** — rozsypują się natychmiast po odbiciu i lecą w dół, obracając
się. Mechanika i wygląd jak `debris` w „Najwyższej wieży". Rysowane przerywanym
konturem, żeby gracz rozpoznał je przed skokiem.

**Ruchome piętra** — przesuwają się w poziomie sinusoidalnie, amplituda ok. 25%
szerokości kartki, prędkość rośnie z etapem.

**Ptaki** — przelatują poziomo na losowej wysokości, jak w „Łap promyki"
(`drawBird`). Kolizja zabiera serduszko, odpycha ludzika w bok i daje 1,2 s
nietykalności — tak jak trafienie w „Biegiem do wieży". Ptaki **nie** zrzucają
kleksów; to zostaje elementem wyłącznie pierwszej gry.

## Punktacja i ekrany

HUD: `Punkty: X`, trzy serduszka, `Etap N`. Bez zmian w `setHud`.

Punkty = liczba zdobytych pięter + zebrane promyki.

Ekran końcowy: wynik `Punkty: X`, podtytuł `Wysokość: N pięter`. Wynik trafia na
listę najlepszych tak samo jak w pozostałych grach.

Kartka ciemnieje do zmierzchu: `tint()` zwraca `min(1, piętra / 120)`.

Wieża `tower` stoi na dole jako tło i zostaje w tyle wraz z trawą — to pokazuje
wysokość bez dodatkowego licznika.

## Tryb łatwy

- `chase` wyłączony — cień nigdy się nie pojawia.
- Brak ptaków.
- Spadnięcie poniżej dolnej krawędzi kartki przenosi ludzika na najwyższe
  istniejące piętro poniżej miejsca, z którego spadł, bez kary. Jeśli piętro, z
  którego spadł, było kruche i zdążyło się rozsypać, liczy się następne niżej.
- HUD bez serduszek (`lives = null`).
- Etapy zmieniają się normalnie co 25 pięter i kruche oraz ruchome piętra
  pojawiają się tak samo jak w trybie zwykłym. Tryb łatwy wyłącza wyłącznie cień
  i ptaki — nie upraszcza samej wspinaczki.
- Gra nie kończy się sama; wychodzi się przyciskiem „Pauza".

Zgodne z `EASY_NOTE`: „Łatwa gra jest wolniejsza i się nie kończy."

## Integracja z silnikiem

Funkcja `Climb(mode)` zwraca ten sam obiekt co pozostałe gry:
`{ finish, start, key, tap, move, tint, update, draw }`, opcjonalnie `resize`.

Zmiany poza samą funkcją:

1. Wpis `climb` w `GAMES` — `name`, `short`, `lead`, `extra`, `how.normal`,
   `how.easy`, `modes: [['normal','Zwykła'], ['easy','Łatwa']]`. Opisy pisane tym
   samym tonem co pozostałe, bo trafiają na ekran wyboru gry.
2. Dopisanie `climb: Climb` do mapy w `startGame()`.
3. CSS: dodanie `.pick.g4` — istnieją tylko `.g2` i `.g3`, więc czwarty kafelek
   w menu byłby niebieski jak pierwszy. Czwarty kolor ramki, własny nierówny
   promień zaokrąglenia.

Logika `jumpBtn` i `pads` nie wymaga zmian — sprawdza `cfg.game === 'catch'`.

Zero nowych sprite'ów. Używane: `hero`, `floor`, `wheel`, `ray`, `bird1`,
`bird2`, `base`, `tower`, `sun`.

## Testy

Projekt nie ma frameworku testowego i ta gra go nie wprowadza. Weryfikacja ręczna
w przeglądarce:

- wspinaczka działa, odbicia są przewidywalne, każde następne piętro osiągalne;
- przelot przez piętro od spodu nie wywołuje odbicia;
- wszystkie cztery typy pięter pojawiają się na właściwych etapach;
- wiatraczek wyrzuca wyraźnie wyżej;
- kolizja z ptakiem zabiera serduszko i daje nietykalność;
- cień dogania i kończy grę; spadnięcie kończy tak samo;
- tryb łatwy: brak cienia, brak ptaków, spadnięcie cofa na ostatnie piętro;
- sterowanie palcem przy szerokości telefonu (450 px);
- menu z czterema kafelkami układa się poprawnie na wąskim i szerokim ekranie.

## Do przestrojenia po zagraniu

### Rozstrzygnięte w trakcie budowy

**Rozstaw pięter był za szeroki.** Generator ograniczał poziomy rozrzut do
`SPEED × HOP × 0.8`, czyli 345 px, licząc od pełnego czasu wyskoku (0,92 s).
Gracz ma jednak tylko tyle, ile trwa opadanie do wysokości następnego piętra —
około 0,64 s, czyli ok. 303 px. Generator mógł więc postawić piętro dalej, niż
da się dolecieć. Mnożnik zmieniony na 0,6 (259 px).

### Nadal otwarte

Dwie wartości zgadnięte, do zweryfikowania w praktyce:

- **25 pięter na etap** — przy pełnym wyskoku co 0,92 s to minimum ok. 23
  sekundy do pierwszych ptaków, w praktyce więcej. Zostawione bez zmian, bo
  nie dało się tego ocenić bez zagrania: wymaga ludzkiego oka.
- **Szerokość kartki a trudność** — w układzie poziomym kartka ma 800 px, a
  piętro 110 px; w pionie kartka ma 450 px. Gra jest wyraźnie trudniejsza na
  szerokim ekranie. Poprawka rozstawu powinna to złagodzić, ale jeśli nie
  wystarczy, rozstaw trzeba uzależnić od szerokości kartki.
- **Zatrzymywanie na krawędziach** — klasyczne gry tego typu pozwalają wyjść
  lewą stroną i wrócić prawą, co ratuje w ciasnych sytuacjach. Odrzucone, bo na
  kartce wygląda nienaturalnie, ale warto sprawdzić, czy gra nie jest przez to
  za trudna.
