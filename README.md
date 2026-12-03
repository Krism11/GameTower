# GameTower

„Kartka gier" — pięć gier narysowanych flamastrami na jednej kartce, w jednym
pliku HTML, bez zależności i bez budowania.

**Zagraj:** https://krism11.github.io/GameTower/

## Gry

- **Łap promyki** — ludzik łapie promienie słońca w uniesione ręce. Ma tryb dla
  dwojga na jednej klawiaturze.
- **Biegiem do wieży** — skacz nad przeszkodami i dobiegnij do drzwi.
- **Najwyższa wieża** — upuszczaj piętra równo jedno na drugie.
- **Wieża w górę** — wspinaj się z piętra na piętro, zanim dogoni cię cień.
- **Na wiatraczku** — trzymaj wiatraczek, żeby lecieć w górę, i dotrzyj do słońca.

Każda gra ma tryb łatwy: wolniejszy i bez przegrywania.

## Uruchomienie lokalnie

Otwórz `index.html` w przeglądarce. To wszystko — grafika jest osadzona w pliku,
więc działa też z pendrive'a i bez internetu (poza fontem z Google Fonts).

## Jak to jest zbudowane

Wszystko siedzi w `index.html`: style, kod i grafika jako base64 w obiekcie
`SPR`. Każda gra to funkcja zwracająca obiekt z tym samym zestawem metod
(`start`, `key`, `tap`, `move`, `update`, `draw`, `tint`, `finish`, a czasem
`resize`), a wspólny
silnik dokłada menu, HUD, pauzę, serduszka, tryb łatwy, dźwięk, listę wyników
i stopniowe ciemnienie kartki do zmierzchu.

Dokumentacja projektowa jest w `docs/`.
