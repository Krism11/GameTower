# Na wiatraczku — plan implementacji

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dodać piątą grę do `index.html` — lot w poprzek kartki, w którym dziewczynka trzyma wiatraczek, wiatr ją unosi, a ona leci do słońca przez słupki kleksów.

**Architecture:** Nowa funkcja `Fly(mode)` zwracająca ten sam obiekt co pozostałe gry. Struktura trasy skopiowana z `Run`: postać tkwi w stałym punkcie kartki, przeszkody mają współrzędną `d`, a `dist` liczy postęp do `len`. Wszystko w układzie ekranu, bez kamery. Jedyna nowość w silniku: ta gra musi wiedzieć, kiedy gracz **puścił** przycisk, więc zakłada własny nasłuch `pointerup`.

**Tech Stack:** Czysty JavaScript w jednym pliku `index.html`, Canvas 2D, bez bibliotek i bez kroku budowania.

## Uwaga o testach

Projekt nie ma frameworku testowego, a kod gry siedzi w domknięciu wewnątrz
`<script>`. Zamiast testów jednostkowych każde zadanie kończy się weryfikacją w
przeglądarce, napędzaną **ręcznymi wywołaniami `window.__G.update(1/60)`**.
To nie jest wygoda, tylko konieczność: przy ukrytym panelu podglądu przeglądarka
dławi `requestAnimationFrame` i gra prawie nie chodzi, więc tylko ręczne
napędzanie daje powtarzalne wyniki. `window.__G` jest ustawiane w `startGame()`
i wskazuje na żywy obiekt gry.

Adres do otwierania w panelu podglądu:
`file:///E:/_my/cloude/_gierki/kartka-gier/index.html`

Po każdej zmianie w pliku trzeba **nawigować na ten adres na nowo** —
`location.reload()` nie działa, bo strona jest podawana jako `data:` URL.

Uwaga przy pisaniu skryptów weryfikacyjnych: po nawigacji strona może pokazywać
grę z poprzedniego testu (menu jest wtedy puste, bo `startGame()` je czyści).
Każdy skrypt musi najpierw wyjść do menu: nacisnąć `pauseBtn`, potem
`[data-act="finish"]`, potem `[data-act="menu"]`.

## Global Constraints

- Wszystko w jednym pliku `index.html`. Nie tworzyć nowych plików z kodem, nie dodawać zależności, nie wprowadzać kroku budowania.
- Zero nowych sprite'ów. Wolno używać wyłącznie: `hero`, `wheel`, `bird1`, `bird2`, `ray`, `sun`, `tower`, plus rysowane kodem kleksy i trawę.
- Cały tekst widoczny dla gracza po polsku, tym samym tonem co istniejące opisy w `GAMES` — zwracanie się do gracza na „ty", krótkie zdania, bez żargonu.
- Nie zmieniać zachowania czterech istniejących gier, **z jednym wyjątkiem**: zadanie 7 celowo zmienia odświeżanie HUD-u w „Biegiem do wieży", żeby obie gry z licznikiem metrów zachowywały się tak samo. Poza tym jednym punktem `Run`, `Catch` i `Stack` zostają nietknięte.
- HUD z licznikiem metrów odświeża się **co 10 metrów**, nie co klatkę. Zapis do DOM sześćdziesiąt razy na sekundę dla liczby, która i tak zmienia się wolniej, jest marnotrawstwem. Zmiany punktów, serduszek i etapu odświeżają HUD natychmiast, bez progu.
- Korzystać z istniejących funkcji pomocniczych zamiast pisać własne: `clamp`, `sprite`, `grass`, `drawSun`, `drawHero`, `drawBird`, `drawRay`, `drawBlot`, `wheel`, `spark`, `say`, `showBanner`, `confetti`, `ouch`, `beep`, `setHud`, `endGame`, `towerBox`.
- Stałe lotu (nie zmieniać bez powodu): grawitacja `900`, siła wiatru `1800`, prędkość pionowa przycięta do `±420`, pozycja pozioma postaci `W * 0.26`.
- Układ współrzędnych: zwykły układ ekranu, `y` rośnie w dół, `h.y` to **stopy** postaci. Brak kamery i brak przesunięć `translate`.

---

### Task 1: Szkielet, piąty kafelek i sam lot

Rejestracja gry w silniku plus fizyka lotu ze ścianami. Po tym zadaniu da się latać po pustej kartce — bez przeszkód, bez punktów.

**Files:**
- Modify: `index.html` — CSS po `.pick.g4` (linia 64)
- Modify: `index.html` — `GAMES`, po wpisie `climb`
- Modify: `index.html` — nowa funkcja przed komentarzem `/* ---------- scena w tle menu ---------- */`
- Modify: `index.html` — nagłówek menu (linia 838)
- Modify: `index.html` — `startGame()` (linia 855)

**Interfaces:**
- Consumes: `GAMES`, `startGame()`, `setHud`, `endGame`, `towerBox`, `grass`, `drawSun`, `drawHero`, `wheel`, `sprite`, `keys`, `cv`, `ground`, `W`, `H`, `HERO_W`, `HERO_H`, `clamp`
- Produces: `Fly(mode)` zwracające `{ finish, start, key, tap, move, tint, update, draw }`; wewnątrz `h = {y, vy, hurt}`, `hold` (bool), `spin` (obrót wiatraczka)

- [ ] **Step 1: Dodać piąty kolor kafelka**

W `index.html` po linii z `.pick.g4` dopisać:

```css
.pick.g5{border-color:#7a4fc0;border-radius:19px 12px 20px 13px}
```

Fiolet, bo cztery pozostałe kolory (niebieski, czerwony, zielony, pomarańczowy) są już zajęte, a fiolet jest w zestawie flamastrów i czyta się na białym papierze.

- [ ] **Step 2: Poprawić nagłówek menu**

W `index.html` w linii 838 zamienić `Cztery gry` na `Pięć gier`:

Było:
```js
  panel('<h1>Kartka gier'+UNDER+'</h1><p>Cztery gry wycięte z jednego rysunku. W którą gramy?</p><div class="games">'+
```

Ma być:
```js
  panel('<h1>Kartka gier'+UNDER+'</h1><p>Pięć gier wyciętych z jednego rysunku. W którą gramy?</p><div class="games">'+
```

Zmienia się też końcówka: „gry wycięte" → „gier wyciętych".

- [ ] **Step 3: Dodać wpis `fly` do `GAMES`**

W `index.html` w obiekcie `GAMES`, po wpisie `climb` (przed zamykającym `};`), dopisać przecinek na końcu linii `climb` i nowy wpis:

```js
  fly:{name:'Na wiatraczku', short:'Trzymaj wiatraczek i leć do słońca',
    lead:'Dziewczynka wyjmuje wiatraczek z górnego piętra i trzyma go przed sobą. Dopóki trzymasz, wiatr ją unosi. Puścisz — opada. Trzeba przelecieć przez bazgroły aż do słońca.',
    extra:'Promyki w przerwach dają punkt. Wyżej czekają bazgroły, które lecą naprzeciw. Góra kartki zatrzymuje, trawa zabiera serduszko.',
    how:{normal:'Trzymasz spację, strzałkę w górę albo palec na kartce. Im dłużej trzymasz, tym wyżej lecisz.',
         easy:'Trzymasz spację albo palec na kartce. Bazgrołów nie ma, a uderzenia nic nie kosztują.'},
    modes:[['normal','Zwykła'],['easy','Łatwa']]}
```

- [ ] **Step 4: Dodać funkcję `Fly` z samą fizyką lotu**

W `index.html` wstawić przed linią `/* ---------- scena w tle menu ---------- */`:

```js
/* ================= gra 5: Na wiatraczku ================= */
function Fly(mode){
  const easy=mode==='easy';
  const GRAVF=900, LIFT=1800, VMAX=420;
  const SUFIT=HERO_H+38;   // 38 = 10 (wiatraczek nad glowa) + 22 (promien) + 6 marginesu
  const hx=()=>W*.26;
  const h={y:0,vy:0,hurt:0};
  let lives=3, level=1, score=0, dist=0, len=3200, v=easy?200:260;
  let hold=false, touch=false, spin=0, lastKrok=-1;

  h.y=ground*.55;

  function hudUp(){
    setHud('Punkty: '+score, easy?null:lives,
      'Etap '+level+', do słońca '+Math.max(0,Math.ceil((len-dist)/40))+' m');
  }
  const up=()=>{ touch=false; };
  function finish(){
    removeEventListener('pointerup',up); removeEventListener('pointercancel',up); removeEventListener('blur',up);
    endGame({title:'Koniec lotu',result:'Punkty: <b>'+score+'</b>',sub:'Etap '+level,
      score:easy?null:score});
  }
  return {
    finish:finish,
    start(){ hudUp(); addEventListener('pointerup',up); addEventListener('pointercancel',up); addEventListener('blur',up); },
    key(){},
    tap(){ touch=true; },
    move(){},
    tint(){ return Math.min(.85,dist/len*.85); },
    update(dt){
      hold = touch || !!(keys.Space||keys.ArrowUp||keys.KeyW);
      spin += dt*(hold?14:4);
      h.vy += (hold?(GRAVF-LIFT):GRAVF)*dt;
      h.vy = clamp(h.vy,-VMAX,VMAX);
      h.y += h.vy*dt;
      h.hurt = Math.max(0,h.hurt-dt);

      if(h.y<SUFIT){ h.y=SUFIT; if(h.vy<0) h.vy=0; }
      if(h.y>ground){ h.y=ground; if(h.vy>0) h.vy=-VMAX; }

      dist += v*dt;
      const krok=Math.floor(Math.max(0,(len-dist)/40)/10);
      if(krok!==lastKrok){ lastKrok=krok; hudUp(); }
    },
    draw(){
      const tb=towerBox(), tx=tb.x-dist;
      if(tx>-tb.w-20) sprite('tower',tx,tb.y,tb.w,tb.h);
      grass(dist,ground);
      drawSun(0);
      drawHero('hero',hx(),h.y,{hurt:h.hurt});
      wheel(hx(),h.y-HERO_H-10,22,spin);
    }
  };
}
```

Uwaga do `h.vy += (hold?(GRAVF-LIFT):GRAVF)*dt;` — przy trzymaniu wypadkowa to `900 - 1800 = -900`, czyli 900 px/s² w górę; przy puszczeniu `+900` w dół. Symetria jest celowa, żeby tor lotu dał się przewidzieć.

- [ ] **Step 5: Zarejestrować grę**

W `index.html` zamienić linię 855.

Było:
```js
  G=({catch:Catch,run:Run,stack:Stack,climb:Climb})[cfg.game](m);
```

Ma być:
```js
  G=({catch:Catch,run:Run,stack:Stack,climb:Climb,fly:Fly})[cfg.game](m);
```

- [ ] **Step 6: Weryfikacja w przeglądarce**

Wysokości lotu nie da się odczytać z konsoli — `h.y` siedzi w domknięciu, a
`window.__G` wystawia tylko metody. Dlatego punkty 5 i 6 sprawdza się **zrzutem
ekranu**, a skrypt służy tylko do przewinięcia gry o zadany czas.

Otworzyć `file:///E:/_my/cloude/_gierki/kartka-gier/index.html` w panelu podglądu,
wejść do gry i zrobić zrzut. Potem wkleić do konsoli:

```js
const G=window.__G;
for(let i=0;i<90;i++) G.update(1/60);   // 1,5 s bez trzymania
'opadla';
```

Zrobić zrzut — dziewczynka ma być niżej. Potem:

```js
const G=window.__G;
dispatchEvent(new KeyboardEvent('keydown',{code:'Space',bubbles:true}));
for(let i=0;i<90;i++) G.update(1/60);   // 1,5 s z trzymaniem
dispatchEvent(new KeyboardEvent('keyup',{code:'Space',bubbles:true}));
'wzniosla sie';
```

Zrobić zrzut — ma być wyżej. Powtórzyć oba bloki po trzy razy z rzędu, żeby
dojechać do samej trawy i do samej górnej krawędzi.

Sprawdzić:
1. Menu pokazuje **pięć** kafelków, piąty ma fioletową ramkę.
2. Nagłówek menu mówi „Pięć gier wyciętych z jednego rysunku".
3. Ekran opisu ma dwa tryby i tekst bez literówek.
4. HUD pokazuje `Punkty: 0`, trzy serduszka i `Etap 1, do słońca X m`, a licznik metrów **maleje** z każdą sekundą.
5. Bez trzymania dziewczynka opada aż do trawy i **odbija się od niej** — nie znika pod kartką. Odbicie jest zamierzone: spec każe odbijać, żeby postać nie przykleiła się do dołu.
6. Z trzymaniem wznosi się i zatrzymuje pod górną krawędzią. **Cały wiatraczek musi być widoczny** — sufit `HERO_H+38` uwzględnia kółko rysowane nad postacią (środek `HERO_H+10` nad stopami, promień 22). Gdyby sufit liczył samą postać, wiatraczek byłby ucięty.
7. Nad jej rękami kręci się wiatraczek, szybciej gdy trzymasz.
8. Wieża stoi na starcie i odjeżdża w lewo.
9. Cztery pozostałe gry nadal działają.
10. Konsola bez błędów.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add Na wiatraczku skeleton with hold-to-rise flight"
```

---

### Task 2: Bramki z kleksów i liczenie przelotów

Generator trasy, rysowanie słupków i punkt za każdą minietą bramkę. Zderzeń jeszcze nie ma — przez kleksy da się przelecieć.

**Files:**
- Modify: `index.html` — funkcja `Fly`

**Interfaces:**
- Consumes: `Fly` z zadania 1, `drawBlot`
- Produces: lista `objs` — bramki `{t:'gate', d, gap, cy, hit:false, passed:false}`; funkcja `build()`; funkcja `drawGate(o)`

- [ ] **Step 1: Dodać stan trasy**

W `Fly` zamienić linię ze stanem:

Było:
```js
  let lives=3, level=1, score=0, dist=0, len=3200, v=easy?200:260;
```

Ma być:
```js
  let lives=3, level=1, score=0, dist=0, len=0, v=0, objs=[];
```

- [ ] **Step 2: Dodać generator trasy**

W `Fly`, po funkcji `hudUp()`, dopisać:

```js
  function build(){
    v=(easy?200:260)+(level-1)*34;
    len=3200+level*600;
    objs=[];
    const gap=Math.max(150,(easy?300:240)-(level-1)*14);
    let d=700;
    while(d<len-400){
      const lo=gap/2+(SUFIT-HERO_H*.9)+20, hi=ground-gap/2-40;
      const cy=lo+Math.random()*Math.max(0,hi-lo);
      objs.push({t:'gate',d:d,gap:gap,cy:cy,hit:false,passed:false});
      d+=v*(1.4+Math.random()*.5);
    }
  }
```

- [ ] **Step 3: Wywołać generator przy tworzeniu gry**

W `Fly`, bezpośrednio po linii `h.y=ground*.55;`, dopisać:

```js
  build();
```

`build()` musi być wywołane po zdefiniowaniu funkcji, ale deklaracje `function` są wynoszone na górę zakresu, więc wywołanie w tym miejscu działa.

- [ ] **Step 4: Dodać rysowanie bramki**

W `Fly`, po `build()` (jako kolejna deklaracja funkcji, przed `return`), dopisać:

```js
  function drawGate(o){
    const sx=hx()+(o.d-dist);
    if(sx<-40||sx>W+40) return;
    const top=o.cy-o.gap/2, bot=o.cy+o.gap/2;
    for(let y=top-15;y>-30;y-=26)
      drawBlot({x:sx+Math.sin(y*.3+o.d)*5,y:y,r:15,seed:(o.d+y)%97});
    for(let y=bot+15;y<ground+22;y+=26)
      drawBlot({x:sx+Math.sin(y*.3+o.d)*5,y:y,r:15,seed:(o.d+y)%97});
  }
```

**Obie pętle muszą być zakotwiczone na krawędziach otworu, nie na krawędziach
kartki.** Gdyby górna pętla szła od `y=-12` w dół, jej ostatni kleks lądowałby
gdziekolwiek w przedziale `[top-26, top)` — zależnie od `cy` — i wchodziłby w
otwór raz o kilka, raz o kilkanaście pikseli. Rysowana przerwa byłaby wtedy
węższa niż ta, którą sprawdza kolizja w zadaniu 3, i to o losową wartość przy
każdej bramce.

Idąc od `top-15` w górę i od `bot+15` w dół, kleks wchodzi w otwór o jakieś trzy
piksele, **symetrycznie z obu stron**. To właściwa strona błędu: gracz widzi
odrobinę mniej miejsca, niż naprawdę ma, więc najwyżej ominie coś
niepotrzebnie. Odwrotny błąd — tusz kończący się przed krawędzią otworu —
oznaczałby ginięcie w pustce.

Kolumny kończą się poza kartką (`-30` u góry, `ground+22` u dołu), żeby słupek
nie miał widocznego końca.

- [ ] **Step 5: Liczyć minięte bramki**

W `Fly`, w `update(dt)`, bezpośrednio przed linią zaczynającą się od `const krok=`, wstawić:

```js
      for(const o of objs){
        const sx=hx()+(o.d-dist);
        if(!o.passed&&sx<hx()){ o.passed=true; score++; hudUp(); beep(620,900,.09,'triangle',.08); }
      }
```

Zdobycie punktu woła `hudUp()` **od razu**. Próg co 10 metrów dotyczy wyłącznie samego licznika odległości; punkty, serduszka i etap mają pojawiać się natychmiast.

- [ ] **Step 6: Narysować bramki**

W `Fly`, w `draw()`, bezpośrednio po `drawSun(0);`, wstawić:

```js
      for(const o of objs) drawGate(o);
```

- [ ] **Step 6b: Przeżyć zmianę rozmiaru kartki**

`cy` to bezwzględna pozycja na ekranie, a `ground` zmienia się przy zmianie
rozmiaru okna albo obróceniu telefonu (w pionie `H` waha się od 600 do 820).
Bez obsługi tej zmiany bramki zostałyby na starych wysokościach, a przy
mniejszej kartce otwory mogłyby wylądować pod trawą. `Run` nie ma tego
problemu, bo trzyma wysokości względem ziemi; `Fly` trzyma je bezwzględnie.

W `Fly` dopisać do stanu zapamiętaną wysokość ziemi:

```js
  let hold=false, touch=false, spin=0, lastKrok=-1, lastGround=ground;
```

I dodać metodę `resize` do zwracanego obiektu, zaraz po `move(){}`:

```js
    resize(){
      const k=ground/lastGround;
      if(k!==1){ for(const o of objs) o.cy*=k; h.y*=k; }
      lastGround=ground;
    },
```

Silnik aktualizuje `ground` **przed** wywołaniem `G.resize(oldW)`, więc wewnątrz
tej metody `ground` jest już nowe, a `lastGround` wciąż stare. `h.y` skaluje się
razem z bramkami, żeby dziewczynka nie przeskoczyła względem trasy. `gap`
zostaje bez zmian — przerwa ma być tak samo duża niezależnie od wielkości okna.

- [ ] **Step 7: Weryfikacja w przeglądarce**

Przeładować stronę (nawigacja na adres pliku) i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="fly"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const G=window.__G;
for(let i=0;i<900;i++) G.update(1/60);
({wynik:document.getElementById('score').textContent,
  hud:document.getElementById('level').textContent});
```

Sprawdzić:
1. Po 15 sekundach lotu `Punkty` są większe od zera i rosną dalej — bramki są mijane i liczone.
2. Na kartce widać pionowe słupki z kleksów z wyraźną przerwą.
3. Przerwa nigdy nie dotyka górnej krawędzi ani trawy — zawsze da się przelecieć.
4. Słupki nie mają widocznego końca u góry ani u dołu.
5. Licznik „do słońca" maleje.
6. Konsola bez błędów.

**Jeśli słupek wygląda jak sznur oddzielonych koralików, a nie jak ściana** — spec przewidział to jako ryzyko. Zmniejszyć krok pętli z `26` na `18` w obu pętlach `drawGate`, co zagęści kleksy. Jeśli to nie wystarczy, zgłosić to i zatrzymać się, zamiast kombinować dalej.

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "Add ink blot gates and gate scoring to Na wiatraczku"
```

---

### Task 3: Zderzenia, serduszka i trawa

Po tym zadaniu da się przegrać.

**Files:**
- Modify: `index.html` — funkcja `Fly`

**Interfaces:**
- Consumes: `Fly` z zadania 2, `ouch`
- Produces: funkcja `uderz()` zwracająca `true`, gdy gra się skończyła

- [ ] **Step 1: Dodać wspólną obsługę trafienia**

W `Fly`, po funkcji `drawGate`, dopisać:

```js
  function uderz(){
    if(h.hurt>0) return false;
    h.hurt=1.2; ouch();
    if(easy) return false;
    lives--; hudUp();
    if(lives<=0){ finish(); return true; }
    return false;
  }
```

- [ ] **Step 2: Karać dotknięcie trawy**

W `Fly`, w `update(dt)`, zamienić linię z trawą.

Było:
```js
      if(h.y>ground){ h.y=ground; if(h.vy>0) h.vy=-VMAX; }
```

Ma być:
```js
      if(h.y>ground){ h.y=ground; h.vy=-VMAX; if(uderz()) return; }
```

Odbicie jest ustawiane bezwarunkowo, żeby postać nie została przyklejona do dołu kartki i nie traciła serduszek seriami.

- [ ] **Step 3: Sprawdzać zderzenie z bramką**

W `Fly`, w `update(dt)`, zamienić pętlę liczącą przeloty.

Było:
```js
      for(const o of objs){
        const sx=hx()+(o.d-dist);
        if(!o.passed&&sx<hx()){ o.passed=true; score++; hudUp(); beep(620,900,.09,'triangle',.08); }
      }
```

Ma być:
```js
      for(const o of objs){
        const sx=hx()+(o.d-dist);
        if(!o.passed&&sx<hx()){ o.passed=true; score++; hudUp(); beep(620,900,.09,'triangle',.08); }
        if(!o.hit&&h.hurt<=0&&Math.abs(sx-hx())<28+HERO_W*.3){
          const gora=h.y-HERO_H*.9, dol=h.y;
          if(gora<o.cy-o.gap/2||dol>o.cy+o.gap/2){
            o.hit=true;
            if(uderz()) return;
          }
        }
      }
```

Każda bramka może trafić tylko raz — po trafieniu dostaje `hit` i przy kolejnych klatkach jest pomijana.

- [ ] **Step 4: Weryfikacja w przeglądarce**

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="fly"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const serca=()=>document.querySelectorAll('#lives span:not(.lost)').length;
const G=window.__G, slad=[];
let ost=serca();
for(let i=0;i<3600;i++){
  G.update(1/60);
  const s=serca();
  if(s!==ost){ slad.push({sekunda:+(i/60).toFixed(2), serca:s}); ost=s; }
  if(!v.hidden) break;
}
({slad, ekran:v.textContent.replace(/\s+/g,' ').slice(0,60)});
```

Postać nie jest sterowana, więc spadnie na trawę i będzie tracić serduszka na odbiciach i bramkach.

Sprawdzić:
1. Serduszka spadają 3 → 2 → 1 → 0.
2. **Przerwy między kolejnymi stratami nigdy nie są krótsze niż 1,20 s** — to dowód, że nietykalność działa. To jest najważniejszy punkt tej weryfikacji.
3. Po trzecim serduszku pojawia się ekran „Koniec lotu" z `Punkty:` i `Etap 1`.
4. Wynik można zapisać na listę najlepszych.
5. Konsola bez błędów.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Add collisions, hearts and the grass penalty to Na wiatraczku"
```

---

### Task 4: Dolot do słońca i kolejne etapy

**Files:**
- Modify: `index.html` — funkcja `Fly`

**Interfaces:**
- Consumes: `Fly` z zadania 3, `showBanner`, `confetti`
- Produces: pole `phase` o wartościach `'fly' | 'sun'`, licznik `pt`

- [ ] **Step 1: Dodać stan fazy**

W `Fly` rozszerzyć linię ze stanem:

Było:
```js
  let lives=3, level=1, score=0, dist=0, len=0, v=0, objs=[];
```

Ma być:
```js
  let lives=3, level=1, score=0, dist=0, len=0, v=0, objs=[], phase='fly', pt=0;
```

- [ ] **Step 2: Obsłużyć dolot i przejście etapu**

W `Fly`, w `update(dt)`, bezpośrednio po linii `h.hurt = Math.max(0,h.hurt-dt);`, wstawić:

```js
      if(phase==='sun'){
        h.vy=0; h.y=clamp(h.y,SUFIT,ground);
        pt+=dt;
        if(pt>1.4){ level++; dist=0; build(); phase='fly'; pt=0; showBanner('Etap '+level); hudUp(); }
        return;
      }
```

- [ ] **Step 3: Wykrywać metę**

W `Fly`, w `update(dt)`, rozszerzyć linię przesuwającą trasę. Zadanie 2 wstawiło
między `dist += v*dt;` a `hudUp();` pętlę po `objs`, więc te dwie linie **nie
sąsiadują już ze sobą** — zaczepiać się trzeba o samo `dist`.

Było:
```js
      dist += v*dt;
```

Ma być:
```js
      dist += v*dt;
      if(dist>=len){
        dist=len; phase='sun'; pt=0; score+=10;
        say('+10',hx(),h.y-HERO_H-20);
        showBanner('Jesteś u słońca!'); confetti(); hudUp();
        return;
      }
```

Sprawdzenie mety wypada przed pętlą po `objs`, co jest w porządku: po dolocie
gra i tak wychodzi z `update` przez `return`.

- [ ] **Step 4: Weryfikacja w przeglądarce**

Dolot do słońca przy etapie 1 wymaga `len = 3800` px przy `v = 260` px/s, czyli ok. 15 sekund. Postać musi przy tym przeżyć, więc skrypt trzyma wiatr co drugą klatkę, żeby utrzymać ją mniej więcej w połowie wysokości.

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="fly"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="mode"][data-mode="easy"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const G=window.__G, etapy=[];
let ost=document.getElementById('level').textContent;
for(let i=0;i<9000;i++){
  if(i%2===0) dispatchEvent(new KeyboardEvent('keydown',{code:'Space',bubbles:true}));
  else dispatchEvent(new KeyboardEvent('keyup',{code:'Space',bubbles:true}));
  G.update(1/60);
  const lv=document.getElementById('level').textContent;
  if(lv.split(',')[0]!==ost.split(',')[0]){ etapy.push({sekunda:+(i/60).toFixed(1), etap:lv}); ost=lv; }
  if(!v.hidden) break;
}
dispatchEvent(new KeyboardEvent('keyup',{code:'Space',bubbles:true}));
({etapy, wynik:document.getElementById('score').textContent});
```

Tryb łatwy jest użyty celowo: bez serduszek postać nie zginie po drodze, więc test mierzy wyłącznie dolot i przejście etapu.

Sprawdzić:
1. Pojawia się co najmniej jeden wpis z `Etap 2`, potem `Etap 3`.
2. Licznik „do słońca" startuje w każdym kolejnym etapie od **większej** liczby metrów — trasa się wydłuża (3800, 4400, 5000 px i dalej co 600).

   Uwaga: **nie** oczekuj, że kolejny etap potrwa dłużej w sekundach. Czas etapu
   to `len/v`, a rośnie tylko wtedy, gdy `len/v` jest poniżej `600/34 ≈ 17,6`.
   W trybie zwykłym tak jest (14,6 → 15,0 → 15,2 s, czyli etapy się wydłużają),
   ale w łatwym `len/v` startuje od 19,0 s i leciutko maleje (19,0 → 18,8 →
   18,7). To nie jest błąd: w trybie łatwym chodzi o spokojny lot bez końca, a
   różnica rzędu dwóch procent na etap jest niezauważalna. Spec obiecuje dłuższą
   trasę, nie dłuższy czas.
3. Punkty skaczą o 10 przy każdym dolocie.
4. Licznik „do słońca" zeruje się przy dolocie i zaczyna od nowa z większą liczbą.
5. Konsola bez błędów.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Add reaching the sun and stage progression to Na wiatraczku"
```

---

### Task 5: Promyki i bazgroły

**Files:**
- Modify: `index.html` — funkcja `Fly`

**Interfaces:**
- Consumes: `Fly` z zadania 4, `drawRay`, `RAY_A0`, `drawBird`, `spark`, `say`
- Produces: w `objs` dodatkowo promyki `{t:'ray', d, y, got:false}`; osobna lista `birds` — `{x, y, vx, k, ph}`

- [ ] **Step 1: Dodać listę bazgrołów**

W `Fly` rozszerzyć linię ze stanem:

```js
  let lives=3, level=1, score=0, dist=0, len=0, v=0, objs=[], phase='fly', pt=0, birds=[], nextBird=3;
```

- [ ] **Step 2: Umieszczać promyki w przerwach**

W `Fly`, w `build()`, bezpośrednio po `objs.push({t:'gate',...});`, wstawić:

```js
      if(Math.random()<.5) objs.push({t:'ray',d:d,y:cy,got:false});
```

- [ ] **Step 3: Zbierać promyki**

W `Fly`, w `update(dt)`, w pętli po `objs`, na jej początku wstawić obsługę promyka. Cała pętla ma po zmianie wyglądać tak:

```js
      for(const o of objs){
        const sx=hx()+(o.d-dist);
        if(o.t==='ray'){
          if(!o.got&&Math.hypot(sx-hx(),o.y-(h.y-HERO_H*.5))<48){
            o.got=true; score++; hudUp();
            spark(sx,o.y,'#ffd900',9); say('+1',sx,o.y-10,'#1b93dc');
            beep(700,1150,.1,'triangle',.1);
          }
          continue;
        }
        if(!o.passed&&sx<hx()){ o.passed=true; score++; hudUp(); beep(620,900,.09,'triangle',.08); }
        if(!o.hit&&h.hurt<=0&&Math.abs(sx-hx())<28+HERO_W*.3){
          const gora=h.y-HERO_H*.9, dol=h.y;
          if(gora<o.cy-o.gap/2||dol>o.cy+o.gap/2){
            o.hit=true;
            if(uderz()) return;
          }
        }
      }
```

- [ ] **Step 4: Dodać bazgroły**

W `Fly`, w `update(dt)`, bezpośrednio przed pętlą po `objs`, wstawić:

```js
      if(!easy&&level>=2){
        nextBird-=dt;
        if(nextBird<=0){
          birds.push({x:W+90,y:60+Math.random()*(ground-160),
            vx:-(v*.6+80),k:Math.random()<.5?'bird1':'bird2',ph:Math.random()*6});
          nextBird=Math.max(1.6,5-level*.4)*(.7+Math.random()*.6);
        }
        for(const b of birds) b.x+=b.vx*dt;
        birds=birds.filter(b=>b.x>-120);
        if(h.hurt<=0){
          const traf=birds.find(b=>Math.abs(b.x-hx())<52&&Math.abs(b.y-(h.y-HERO_H*.5))<46);
          if(traf){ traf.x=-9999; if(uderz()) return; }
        }
      }
```

- [ ] **Step 5: Narysować promyki i bazgroły**

W `Fly`, w `draw()`, zamienić linię rysującą bramki.

Było:
```js
      for(const o of objs) drawGate(o);
```

Ma być:
```js
      for(const o of objs){
        const sx=hx()+(o.d-dist);
        if(o.t==='ray'){ if(!o.got&&sx>-60&&sx<W+60) drawRay(sx,o.y,RAY_A0,false); }
        else drawGate(o);
      }
      for(const b of birds) drawBird(b.k,b.x,b.y,84,b.ph);
```

- [ ] **Step 5b: Przeskalować też promyki przy zmianie rozmiaru**

`resize()` powstał w zadaniu 2, gdy w `objs` były wyłącznie bramki, więc skaluje
`o.cy`. Promyki trzymają wysokość w `o.y`, a nie w `cy`. Bez poprawki po zmianie
rozmiaru kartki bramki przesuwają się, a promyki zostają na starych wysokościach
— **odrywają się od swoich otworów i mogą wylądować w tuszu**. Dodatkowo
`o.cy*=k` zapisuje `NaN` na każdym promyku.

W `Fly` zamienić ciało `resize()`.

Było:
```js
      if(k!==1){ for(const o of objs) o.cy*=k; h.y*=k; }
```

Ma być:
```js
      if(k!==1){ for(const o of objs){ if(o.t==='ray') o.y*=k; else o.cy*=k; } h.y*=k; }
```

- [ ] **Step 6: Weryfikacja w przeglądarce**

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="fly"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="mode"][data-mode="easy"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const G=window.__G;
const bramki=()=>parseInt(document.getElementById('score').textContent.replace(/\D/g,''),10);
for(let i=0;i<9000;i++){
  if(i%2===0) dispatchEvent(new KeyboardEvent('keydown',{code:'Space',bubbles:true}));
  else dispatchEvent(new KeyboardEvent('keyup',{code:'Space',bubbles:true}));
  G.update(1/60);
  if(!v.hidden) break;
}
dispatchEvent(new KeyboardEvent('keyup',{code:'Space',bubbles:true}));
({punkty:bramki(), etap:document.getElementById('level').textContent});
```

Sprawdzić:
1. W przerwach bramek widać żółte promyki, mniej więcej w co drugiej.
2. Przelot przez promyk daje `+1`, iskry i dźwięk, a promyk znika.
3. Punkty rosną szybciej niż sama liczba bramek — promyki się doliczają.
4. W trybie **zwykłym**, od etapu 2, z prawej nadlatują bazgroły; zderzenie zabiera serduszko.
5. W trybie **łatwym** bazgrołów nie ma nigdy, nawet po dolocie do słońca kilka razy.
6. Konsola bez błędów.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add collectible rays and scribble birds to Na wiatraczku"
```

---

### Task 6: Tryb łatwy, telefon, README i przegląd końcowy

Tryb łatwy jest już w dużej mierze zrobiony przez warunki `easy` z poprzednich zadań. To zadanie domyka ostatni brakujący element i sprawdza całość.

**Files:**
- Modify: `index.html` — funkcja `Fly`
- Modify: `README.md`

- [ ] **Step 1: Sprawdzić, czy tryb łatwy faktycznie się nie kończy**

W `Fly` nie ma już nic do dodania: `uderz()` w trybie łatwym nie odejmuje serduszek i nigdy nie wywołuje `finish()`, a `hudUp()` podaje `null` jako liczbę serduszek. Ten krok to weryfikacja, nie zmiana kodu.

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="fly"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="mode"][data-mode="easy"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const G=window.__G;
let koniec=false;
for(let i=0;i<60000;i++){ G.update(1/60); if(!v.hidden){ koniec=true; break; } }
({sekundGry:1000, graZakonczylaSie:koniec,
  serduszkaUkryte:document.getElementById('lives').hidden,
  wynik:document.getElementById('score').textContent,
  etap:document.getElementById('level').textContent});
```

Postać nie jest sterowana, więc przez cały czas odbija się od trawy — w trybie łatwym nie powinno jej to zaszkodzić.

Sprawdzić:
1. `graZakonczylaSie` jest `false` po 1000 sekundach gry.
2. `serduszkaUkryte` jest `true`.
3. Etap jest wyższy niż 1 — mimo odbijania się od trawy trasa jest pokonywana.
4. Konsola bez błędów.

Jeśli gra się zakończyła, znaczy, że któraś ścieżka trafienia omija warunek `easy` — znaleźć ją i poprawić, zanim przejdziesz dalej.

- [ ] **Step 2: Sprawdzić układ przy pięciu kafelkach**

Ustawić w panelu podglądu rozmiar `mobile` (375 × 812), nawigować na adres pliku na nowo i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,250));
const k=[...v.querySelectorAll('.pick')];
({kafelkow:k.length,
  rzedow:[...new Set(k.map(b=>Math.round(b.getBoundingClientRect().top)))].length,
  poziomePrzewijanie:document.documentElement.scrollWidth>document.documentElement.clientWidth,
  menuMiesciSie:v.scrollHeight<=v.clientHeight+1});
```

Sprawdzić:
1. Pięć kafelków, brak poziomego przewijania.
2. Jeśli `menuMiesciSie` jest `false`, menu wymaga przewijania — to dopuszczalne (`#veil` ma `overflow-y:auto`), ale trzeba sprawdzić wzrokowo, czy pierwszy kafelek jest widoczny bez przewijania. Jeśli nie, zmniejszyć `max-width` w `.games` z `512px` na `420px`, co zwęzi kafelki i skróci listę.

Potem przywrócić rozmiar `desktop` i powtórzyć pomiar — na szerokim ekranie pięć kafelków ma się układać 2 + 2 + 1 bez dziur.

- [ ] **Step 2b: Poprawić drobiazgi uzbierane w przeglądach**

Pięć małych zmian, każda zgłoszona w przeglądzie wcześniejszego zadania. Żadna
nie zmienia rozgrywki.

**a) Opisy sterowania kłamią.** Kod przyjmuje `keys.Space||keys.ArrowUp||keys.KeyW`
plus dotyk, a opisy wymieniają mniej. W `GAMES.fly` zamienić:

Było:
```js
    how:{normal:'Trzymasz spację, strzałkę w górę albo palec na kartce. Im dłużej trzymasz, tym wyżej lecisz.',
         easy:'Trzymasz spację albo palec na kartce. Bazgrołów nie ma, a uderzenia nic nie kosztują.'},
```

Ma być:
```js
    how:{normal:'Trzymasz spację, strzałkę w górę, W albo palec na kartce. Im dłużej trzymasz, tym wyżej lecisz.',
         easy:'Trzymasz spację, strzałkę w górę, W albo palec na kartce. Bazgrołów nie ma, a uderzenia nic nie kosztują.'},
```

**b) Opis nie zgadza się z rysunkiem.** `lead` mówi, że trzyma wiatraczek „przed
sobą", a sprite ma ręce uniesione i wiatraczek rysowany jest nad nimi. W
`GAMES.fly` zamienić w `lead` fragment:

Było: `i trzyma go przed sobą.`
Ma być: `i trzyma go w uniesionych rękach.`

**c) Niezmiennik `uderz()` nie jest nigdzie zapisany.** Trzy miejsca wywołania
polegają na tym, że po `true` trzeba natychmiast wyjść z `update`, a pilnuje
tego wyłącznie konwencja. Dopisać komentarz bezpośrednio nad `function uderz(){`:

```js
  // true = gra się właśnie skończyła; wywołujący MUSI natychmiast wyjść z update
```

**d) „+10" może wylądować na HUD-zie.** Przy suficie `h.y-HERO_H-20` wypada
około 18 px od góry, czyli wprost na liczniku punktów. W `update`, w bloku
dolotu, zamienić:

Było:
```js
        say('+10',hx(),h.y-HERO_H-20);
```

Ma być:
```js
        say('+10',hx(),Math.max(130,h.y-HERO_H-20));
```

Napis zostaje przy postaci, gdy leci nisko, a schodzi pod HUD, gdy jest pod
sufitem.

Dlaczego 130, a nie 70: `say()` nadaje napisowi `vy:-60` i nie tłumi go dla
tekstu, więc przez sekundę życia wznosi się o 60 px. Start na 70 kończyłby się
na 10 — czyli dokładnie na HUD-zie, tyle że w najbledszych klatkach. Próg musi
być ustawiony tak, żeby **koniec** lotu napisu był czysty, nie początek.

**e) Zebranie promyka jest ledwo widoczne.** Zgłoszone jako „czyta się, ale nie
jest głośne": iskry blade, „+1" tuż przy postaci. W `update`, w gałęzi promyka,
zamienić:

Było:
```js
            spark(sx,o.y,'#ffd900',9); say('+1',sx,o.y-10,'#1b93dc');
```

Ma być:
```js
            spark(sx,o.y,'#ffd900',14); say('+1',sx,o.y-30,'#1b93dc');
```

Po tych zmianach wejść do gry i sprawdzić wzrokowo: opisy obu trybów na ekranie
wyboru, zebranie promyka w trakcie etapu, oraz „+10" przy dolocie z postacią
dociśniętą do sufitu (trzymając wiatr przez cały czas).

- [ ] **Step 3: Uzupełnić README**

W `README.md` w sekcji `## Gry` dopisać po pozycji „Wieża w górę":

```markdown
- **Na wiatraczku** — trzymaj wiatraczek, żeby lecieć w górę, i dotrzyj do słońca.
```

Oraz w zdaniu otwierającym zamienić `cztery gry` na `pięć gier`:

Było:
```markdown
„Kartka gier" — cztery gry narysowane flamastrami na jednej kartce, w jednym
pliku HTML, bez zależności i bez budowania.
```

Ma być:
```markdown
„Kartka gier" — pięć gier narysowanych flamastrami na jednej kartce, w jednym
pliku HTML, bez zależności i bez budowania.
```

- [ ] **Step 3b: Poprawić nieaktualną listę metod w README**

Akapit „Jak to jest zbudowane" wymienia zestaw metod, który każda gra zwraca, a
pomija `resize` — mają je `Catch`, `Climb` i `Fly`.

Było:
```markdown
(`start`, `key`, `tap`, `move`, `update`, `draw`, `tint`, `finish`), a wspólny
```

Ma być:
```markdown
(`start`, `key`, `tap`, `move`, `update`, `draw`, `tint`, `finish`, a czasem
`resize`), a wspólny
```

- [ ] **Step 4: Przegląd końcowy wszystkich gier**

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
const doMenu=async()=>{ if(v.hidden) document.getElementById('pauseBtn').click();
  await new Promise(r=>setTimeout(r,150));
  (v.querySelector('[data-act="finish"]')||{click(){}}).click();
  await new Promise(r=>setTimeout(r,150));
  (v.querySelector('[data-act="menu"]')||{click(){}}).click();
  await new Promise(r=>setTimeout(r,200)); };
await doMenu();
const out={};
for(const g of ['catch','run','stack','climb','fly']){
  for(const tryb of ['normal','easy']){
    v.querySelector('[data-act="intro"][data-game="'+g+'"]').click();
    await new Promise(r=>setTimeout(r,150));
    const bt=v.querySelector('[data-act="mode"][data-mode="'+tryb+'"]');
    if(!bt){ out[g+'/'+tryb]='brak trybu'; await doMenu(); continue; }
    bt.click(); await new Promise(r=>setTimeout(r,150));
    v.querySelector('[data-act="start"]').click();
    await new Promise(r=>setTimeout(r,300));
    const G=window.__G;
    for(let i=0;i<600;i++){ if(i%40===0&&G.tap) G.tap(150); G.update(1/60); if(!v.hidden) break; }
    out[g+'/'+tryb]=document.getElementById('hud').hidden?'HUD UKRYTY':'ok ('+document.getElementById('score').textContent+')';
    await doMenu();
  }
}
out;
```

Sprawdzić:
1. Wszystkie dziesięć kombinacji zwraca `ok`.
2. Listy najlepszych wyników działają osobno dla każdej gry.
3. Przełączniki dźwięku i muzyki działają.
4. Konsola bez błędów przez całą sesję.
5. `git status` pokazuje tylko zamierzone zmiany.

- [ ] **Step 5: Commit**

```bash
git add index.html README.md
git commit -m "Finish Na wiatraczku: easy mode checks, phone layout and README"
```

- [ ] **Step 6: Sprawdzić, czy nasłuchy są zdejmowane**

`Fly` jako jedyna gra zakłada własne nasłuchy na `window`. Jeśli `finish()` ich
nie zdejmie, każde kolejne wejście do tej gry dokłada następny komplet, a stare
zostają na zawsze. Test polega na policzeniu, ile razy nasłuch się odpali.

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
const doMenu=async()=>{ if(v.hidden) document.getElementById('pauseBtn').click();
  await new Promise(r=>setTimeout(r,150));
  (v.querySelector('[data-act="finish"]')||{click(){}}).click();
  await new Promise(r=>setTimeout(r,150));
  (v.querySelector('[data-act="menu"]')||{click(){}}).click();
  await new Promise(r=>setTimeout(r,200)); };
let licznik=0;
addEventListener('pointerup',()=>licznik++);   // nasz własny, do porównania
await doMenu();
// wejdz i wyjdz z gry fly pieciokrotnie
for(let i=0;i<5;i++){
  v.querySelector('[data-act="intro"][data-game="fly"]').click();
  await new Promise(r=>setTimeout(r,150));
  v.querySelector('[data-act="start"]').click();
  await new Promise(r=>setTimeout(r,200));
  await doMenu();
}
// teraz wejdz do catch i sprawdz, czy nic nie wybucha
v.querySelector('[data-act="intro"][data-game="catch"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,200));
const przed=licznik;
for(let i=0;i<10;i++) dispatchEvent(new PointerEvent('pointerup',{bubbles:true}));
({naszNasluchOdpalilSie:licznik-przed, powinno:10,
  graDziala:!document.getElementById('hud').hidden});
```

Sprawdzić:
1. `naszNasluchOdpalilSie` wynosi dokładnie 10 — zdarzenia docierają normalnie.
2. `graDziala` jest `true` — `catch` chodzi mimo pięciu wcześniejszych wejść do `fly`.
3. **Konsola jest pusta.** Gdyby `finish()` nie zdejmował nasłuchów, pięć martwych kopii `up` nadal by żyło; same w sobie nie rzucają błędu, ale przy każdym `pointerup` ustawiałyby `touch=false` w pięciu zamkniętych grach, co jest wyciekiem pamięci.

Jeśli punkt 1 lub 2 zawiedzie, sprawdzić, czy `finish()` zawiera obie linie
`removeEventListener`.

- [ ] **Step 7: Commit, jeśli krok 6 wymusił poprawkę**

```bash
git add index.html
git commit -m "Remove the Fly pointer listeners on finish"
```

Jeśli krok 6 nie wykazał problemu, pominąć ten commit.

---

### Task 7: Ten sam próg HUD-u w „Biegiem do wieży"

„Na wiatraczku" i „Biegiem do wieży" to jedyne dwie gry z licznikiem metrów.
Po zadaniu 1 pierwsza odświeża HUD co 10 metrów, a druga nadal co klatkę. To
zadanie wyrównuje je, żeby zestaw zachowywał się spójnie.

**Uwaga, bez której zadanie wprowadzi błąd:** `Run` w dwóch miejscach zmienia
stan HUD-u, **nie wołając `hudUp()`** — liczy na to, że odświeżenie na końcu
`update` i tak nastąpi w tej samej klatce. Samo odcięcie tego odświeżenia
sprawiłoby, że utrata serduszka i zebranie promyka nie byłyby widoczne. Oba
miejsca trzeba naprawić **przed** założeniem progu.

**Files:**
- Modify: `index.html` — funkcja `Run`

**Interfaces:**
- Consumes: istniejąca funkcja `Run(mode)` i jej `hudUp()`
- Produces: nic — zmiana jest wewnętrzna dla `Run`

- [ ] **Step 1: Dodać stan progu**

W `Run` rozszerzyć linię ze stanem.

Było:
```js
  let lives=3,level=1,score=0,dist=0,len=0,v=0,objs=[],phase='run',pt=0;
```

Ma być:
```js
  let lives=3,level=1,score=0,dist=0,len=0,v=0,objs=[],phase='run',pt=0,lastKrok=-1;
```

- [ ] **Step 2: Odświeżać HUD przy zebraniu promyka**

W `Run`, w `update(dt)`, w gałęzi `if(o.t==='ray')`.

Było:
```js
          if(dx<46&&ry>top-14&&ry<feet){ o.gone=true; score++; spark(sx,ry,'#ffd900',8); beep(700,1150,.1,'triangle',.1); }
```

Ma być:
```js
          if(dx<46&&ry>top-14&&ry<feet){ o.gone=true; score++; hudUp(); spark(sx,ry,'#ffd900',8); beep(700,1150,.1,'triangle',.1); }
```

- [ ] **Step 3: Odświeżać HUD przy stracie serduszka**

W `Run`, w `update(dt)`, w gałęzi obsługującej trafienie.

Było:
```js
          if(hit){ o.hit=true; h.hurt=1.2; ouch(); if(!easy){ lives--; if(lives<=0){ hudUp(); finish(); return; } } }
```

Ma być:
```js
          if(hit){ o.hit=true; h.hurt=1.2; ouch(); if(!easy){ lives--; hudUp(); if(lives<=0){ finish(); return; } } }
```

`hudUp()` przeniesione przed sprawdzenie, więc pokrywa teraz **oba** przypadki:
stratę, po której gra trwa, i tę ostatnią.

- [ ] **Step 4: Założyć próg na odświeżanie z odległości**

W `Run`, na końcu `update(dt)`.

Było:
```js
      hudUp();
    },
```

Ma być:
```js
      const krok=Math.floor(Math.max(0,(len-dist)/40)/10);
      if(krok!==lastKrok){ lastKrok=krok; hudUp(); }
    },
```

- [ ] **Step 5: Weryfikacja w przeglądarce**

Przeładować stronę i wkleić:

```js
const v=document.getElementById('veil');
if(v.hidden) document.getElementById('pauseBtn').click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="finish"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
(v.querySelector('[data-act="menu"]')||{click(){}}).click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="intro"][data-game="run"]').click();
await new Promise(r=>setTimeout(r,150));
v.querySelector('[data-act="start"]').click();
await new Promise(r=>setTimeout(r,300));
const serca=()=>document.querySelectorAll('#lives span:not(.lost)').length;
const G=window.__G, slad=[], metry=new Set();
let ost=serca();
for(let i=0;i<3600;i++){
  G.update(1/60);
  metry.add(document.getElementById('level').textContent);
  const s=serca();
  if(s!==ost){ slad.push({sekunda:+(i/60).toFixed(2), serca:s}); ost=s; }
  if(!v.hidden) break;
}
({straty:slad, roznychNapisowHud:metry.size,
  ekran:v.textContent.replace(/\s+/g,' ').slice(0,60)});
```

Sprawdzić:
1. `straty` nie jest puste — serduszka ubywają i **widać to na HUD-zie natychmiast**, a nie z opóźnieniem. To jest sedno tego zadania: gdyby kroki 2 i 3 zostały pominięte, ta lista byłaby pusta mimo przegranej.
2. Gra kończy się ekranem „Koniec gry" po trzech stratach.
3. `roznychNapisowHud` jest wyraźnie mniejsze niż liczba klatek — licznik metrów faktycznie skacze progami, a nie tyka co klatkę.
4. Licznik „do wieży" nadal maleje i dochodzi do zera przy wieży.
5. Konsola bez błędów.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Throttle the metre counter in Biegiem do wieży to match Na wiatraczku"
```
