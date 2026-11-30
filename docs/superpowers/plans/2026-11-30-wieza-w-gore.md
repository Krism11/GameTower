# Wieża w górę — plan implementacji

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dodać czwartą grę do `index.html` — pionową wspinaczkę, w której ludzik odbija się automatycznie od pięter, a od dołu goni go cień.

**Architecture:** Nowa funkcja `Climb(mode)` zwracająca ten sam obiekt co `Catch`, `Run` i `Stack`. Kamera (`view`) i ścigacz (`chaseY`) to dwie niezależne wartości — ścigacz jest zawsze przycięty do dolnej krawędzi ekranu, dzięki czemu spadnięcie i dogonienie to jeden warunek przegranej, a tryb łatwy wyłącza ściganie przez ustawienie jego prędkości na zero.

**Tech Stack:** Czysty JavaScript w jednym pliku `index.html`, Canvas 2D, bez bibliotek i bez kroku budowania.

## Uwaga o testach

Projekt nie ma frameworku testowego, a kod gry jest w domknięciu wewnątrz `<script>` — nic nie jest eksportowane, więc testy jednostkowe wymagałyby przebudowy pliku. Spec to odrzucił. Zamiast cyklu TDD każde zadanie kończy się **weryfikacją w przeglądarce**: otwarciem strony w panelu podglądu i sprawdzeniem konkretnych, wypisanych warunków. Zadanie 1 dodaje hak `window.__G`, który daje dostęp do żywego obiektu gry, więc stan da się odczytać i wymusić z konsoli zamiast klikać na ślepo.

Adres do otwierania w panelu podglądu:
`file:///E:/_my/cloude/_gierki/kartka-gier/index.html`

Po każdej zmianie w pliku trzeba przeładować stronę (`navigate` na ten sam adres).

## Global Constraints

- Wszystko w jednym pliku `index.html`. Nie tworzyć nowych plików z kodem, nie dodawać zależności, nie wprowadzać kroku budowania.
- Zero nowych sprite'ów. Wolno używać wyłącznie: `hero`, `floor`, `wheel`, `ray`, `bird1`, `bird2`, `base`, `tower`, `sun`.
- Cały tekst widoczny dla gracza po polsku, tym samym tonem co istniejące opisy w `GAMES` — zwracanie się do gracza na „ty", krótkie zdania, bez żargonu.
- Nie zmieniać zachowania trzech istniejących gier.
- Korzystać z istniejących funkcji pomocniczych zamiast pisać własne: `clamp`, `plural`, `sprite`, `grass`, `drawSun`, `drawHero`, `drawBird`, `drawRay`, `wheel`, `spark`, `say`, `showBanner`, `ouch`, `beep`, `setHud`, `endGame`, `towerBox`.
- Stałe fizyki (nie zmieniać bez powodu): `GRAV = 1700`, `BOUNCE = -780`, `SPRING = -1300`, szerokość piętra `PW = 110`, odstęp pionowy 110–150 px.
- Układ współrzędnych: `y` rośnie w dół. `view` to współrzędna świata odpowiadająca górnej krawędzi ekranu. Pozycja ekranowa = `worldY - view`.

---

### Task 1: Szkielet gry i czwarty kafelek w menu

Rejestracja gry w silniku, żeby dało się ją wybrać i uruchomić. Gra na razie tylko rysuje tło i stojącego ludzika — to wystarczy, żeby sprawdzić, że menu, HUD, pauza i powrót do menu działają.

**Files:**
- Modify: `index.html` — CSS `.games` i `.pick.g3` (linie 60–63)
- Modify: `index.html` — `GAMES` (po linii 130)
- Modify: `index.html` — nowa funkcja przed komentarzem `/* ---------- scena w tle menu ---------- */` (linia 628)
- Modify: `index.html` — `startGame()` (linia 669)

**Interfaces:**
- Consumes: `GAMES`, `startGame()`, `setHud`, `endGame`, `towerBox`, `grass`, `drawSun`, `drawHero`, `sprite`, `SPR`, `img`, `ground`, `W`, `H`, `HERO_W`, `HERO_H`, `clamp`, `plural`
- Produces: `Climb(mode)` zwracające `{ finish, start, key, tap, move, tint, update, draw, resize }`; `window.__G` ustawiane w `startGame()`

- [ ] **Step 1: Poszerzyć CSS o czwarty kafelek**

W `index.html` zamienić linię 60 i dopisać regułę `.g4` po linii 63.

Było:
```css
.games{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-top:16px;max-width:760px}
```

Ma być:
```css
.games{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin-top:16px;max-width:512px}
```

Powód zmiany `max-width`: przy 760 px cztery kafelki po 240 px układają się 3 + 1, co wygląda niechlujnie. Przy 512 px układają się 2 × 2.

Po linii z `.pick.g3` dopisać:
```css
.pick.g4{border-color:#e8a21c;border-radius:12px 19px 14px 20px}
```

Kolor `#e8a21c` zamiast `var(--marker-yellow)` (`#ffe62b`), bo żółty flamaster na białej kartce jest nieczytelny jako ramka. To ten sam żółty przyciemniony do kontrastu.

- [ ] **Step 2: Dodać wpis `climb` do `GAMES`**

W `index.html` w obiekcie `GAMES` po wpisie `stack` (linia 130, przed zamykającym `};`) dopisać przecinek na końcu linii `stack` i nowy wpis:

```js
  climb:{name:'Wieża w górę', short:'Wskakuj z piętra na piętro, byle wyżej',
    lead:'Ludzik odbija się sam od każdego piętra, a Ty prowadzisz go w lewo i w prawo. Od dołu pełznie cień i nie wolno dać się w nim zamknąć. Im wyżej, tym szybciej cień goni.',
    extra:'Promyki nad piętrami dają punkt, a wiatraczek wyrzuca wysoko w górę. Wyżej czekają ptaki, kruche piętra i takie, które jeżdżą w bok.',
    how:{normal:'Prowadzisz ludzika strzałkami, A i D, palcem albo myszką. Skakać nie musisz — odbija się sam.',
         easy:'Prowadzisz ludzika strzałkami, palcem albo myszką. Cienia nie ma, a gdy spadniesz, wracasz na ostatnie piętro.'},
    modes:[['normal','Zwykła'],['easy','Łatwa']]}
```

- [ ] **Step 3: Dodać szkielet funkcji `Climb`**

W `index.html` wstawić przed linią `/* ---------- scena w tle menu ---------- */` (linia 628):

```js
/* ================= gra 4: Wieża w górę ================= */
function Climb(mode){
  const easy=mode==='easy';
  const PW=110, PH=PW*SPR.floor.h/SPR.floor.w;
  const BW0=140, BH0=BW0*SPR.base.h/SPR.base.w;
  const GRAV=1700, BOUNCE=-780, SPRING=-1300;
  const startY=()=>ground+4-BH0;
  const h={x:W/2,y:startY(),vy:0,face:1,hurt:0,target:null};
  let view=0, floors=0, score=0, lives=3, level=1;

  function hudUp(){ setHud('Punkty: '+score, easy?null:lives, 'Etap '+level); }
  function finish(){
    endGame({title:'Koniec wspinaczki',result:'Punkty: <b>'+score+'</b>',
      sub:'Wysokość: '+floors+' '+plural(floors,'piętro','piętra','pięter'),
      score:easy?null:score});
  }
  return {
    finish:finish,
    start(){ hudUp(); },
    key(){},
    tap(x){ h.target=clamp(x,HERO_W/2,W-HERO_W/2); },
    move(x){ this.tap(x); },
    resize(oldW){ const k=W/oldW; h.x*=k; h.y=startY(); h.target=null; },
    tint(){ return Math.min(1,floors/120); },
    update(dt){
      let dir=0;
      if(keys.ArrowRight||keys.KeyD) dir=1;
      else if(keys.ArrowLeft||keys.KeyA) dir=-1;
      if(dir!==0) h.target=null;
      else if(h.target!==null){ const d=h.target-h.x; if(Math.abs(d)>3) dir=Math.sign(d)*Math.min(1,Math.abs(d)/(SPEED*dt)); }
      h.x=clamp(h.x+dir*SPEED*dt,HERO_W/2,W-HERO_W/2);
      if(dir) h.face=dir>0?1:-1;
    },
    draw(){
      ctx.save(); ctx.translate(0,-view);
      const tb=towerBox(); sprite('tower',tb.x,tb.y,tb.w,tb.h);
      grass(0,ground);
      ctx.drawImage(img.base,W/2-BW0/2,ground+4-BH0,BW0,BH0);
      drawHero('hero',h.x,h.y,{flip:h.face<0});
      ctx.restore();
      drawSun(0);
    }
  };
}
```

Dojazd do celu (`h.target`) używa tego samego wzoru co „Łap promyki": ludzik dojeżdża do punktu wskazanego palcem z prędkością `SPEED`, ale nie przestrzeliwuje go, bo w ostatniej klatce krok jest skracany proporcjonalnie do pozostałego dystansu.

- [ ] **Step 4: Zarejestrować grę i dodać hak do weryfikacji**

W `index.html` w `startGame()` zamienić linię 669.

Było:
```js
  G=({catch:Catch,run:Run,stack:Stack})[cfg.game](m);
```

Ma być:
```js
  G=({catch:Catch,run:Run,stack:Stack,climb:Climb})[cfg.game](m);
  window.__G=G;
```

`window.__G` zostaje w kodzie na stałe — to jedna linia, która nie zmienia zachowania gry, a pozwala podejrzeć jej stan w konsoli przy każdej późniejszej zmianie.

- [ ] **Step 5: Weryfikacja w przeglądarce**

Otworzyć `file:///E:/_my/cloude/_gierki/kartka-gier/index.html` w panelu podglądu.

Sprawdzić:
1. Menu pokazuje **cztery** kafelki, ułożone 2 × 2, czwarty ma pomarańczową ramkę.
2. Kliknięcie „Wieża w górę" otwiera ekran opisu z dwoma trybami („Zwykła", „Łatwa") i tekstem bez literówek.
3. „Zacznij grę" uruchamia grę: widać wieżę w tle, trawę, blok u dołu i ludzika stojącego na bloku.
4. HUD pokazuje `Punkty: 0`, trzy pełne serduszka i `Etap 1`.
5. Strzałki w lewo i w prawo oraz przeciąganie palcem przesuwają ludzika; zatrzymuje się na krawędziach kartki.
6. „Pauza" zatrzymuje grę, „Graj dalej" wznawia, „Zakończ grę" pokazuje ekran końcowy z `Punkty: 0` i `Wysokość: 0 pięter`.
7. W konsoli `typeof window.__G.update` zwraca `"function"`.
8. Trzy pozostałe gry nadal się uruchamiają i działają.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Add Wieża w górę game skeleton and fourth menu tile"
```

---

### Task 2: Piętra, odbijanie i kamera

Rdzeń rozgrywki: generator pięter, odbicia i kamera podążająca za ludzikiem. Po tym zadaniu da się już wspinać, choć nie da się jeszcze przegrać.

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 1, `SPEED`, `img.floor`, `SPR.floor`, `beep`, `spark`
- Produces: w obiekcie gry pola `plats` (lista pięter), `view`, `floors`; każde piętro to `{x, y, bx, k, ph, gone, scored, spring}`

- [ ] **Step 1: Dodać stan pięter**

W `Climb`, w linii z `let view=0, floors=0, ...`, rozszerzyć o listę pięter i wskaźnik najwyższego:

```js
  let view=0, floors=0, score=0, lives=3, level=1;
  let plats=[], top=startY(), lastP=null;
```

- [ ] **Step 2: Dodać generator pięter**

W `Climb`, po funkcji `finish()`, dopisać:

```js
  const HOP=2*Math.abs(BOUNCE)/GRAV;
  function addPlat(){
    const y=top-(110+Math.random()*40);
    const reach=SPEED*HOP*.8;
    const prev=plats.length?plats[plats.length-1]:{x:W/2-PW/2};
    const lo=Math.max(6,prev.x-reach), hi=Math.min(W-PW-6,prev.x+reach);
    const x=lo+Math.random()*Math.max(0,hi-lo);
    const p={x:x,bx:x,y:y,k:'normal',ph:Math.random()*6,gone:false,scored:false,spring:false};
    if(Math.random()<1/12) p.spring=true;
    plats.push(p); top=y;
    return p;
  }
```

`HOP` to czas pełnego wyskoku (ok. 0,92 s). `reach` to dystans, jaki ludzik pokona w bok w tym czasie, pomnożony przez 0,8 dla zapasu — dzięki temu każde następne piętro jest osiągalne.

- [ ] **Step 3: Dodać odbijanie i kamerę do `update`**

W `Climb` zamienić całe ciało `update(dt)` na:

```js
    update(dt){
      while(top>view-200) addPlat();

      let dir=0;
      if(keys.ArrowRight||keys.KeyD) dir=1;
      else if(keys.ArrowLeft||keys.KeyA) dir=-1;
      if(dir!==0) h.target=null;
      else if(h.target!==null){ const d=h.target-h.x; if(Math.abs(d)>3) dir=Math.sign(d)*Math.min(1,Math.abs(d)/(SPEED*dt)); }
      h.x=clamp(h.x+dir*SPEED*dt,HERO_W/2,W-HERO_W/2);
      if(dir) h.face=dir>0?1:-1;

      const prevY=h.y;
      h.vy+=GRAV*dt; h.y+=h.vy*dt;

      if(h.vy>0){
        if(h.y>=startY()&&prevY<=startY()+40){ h.y=startY(); h.vy=BOUNCE; }
        else for(const p of plats){
          if(p.gone) continue;
          if(prevY<=p.y&&h.y>=p.y&&h.x>p.x-6&&h.x<p.x+PW+6){
            h.y=p.y; h.vy=p.spring?SPRING:BOUNCE; lastP=p;
            beep(p.spring?300:420,p.spring?900:640,.1,'sine',.05);
            if(p.spring) spark(p.x+PW/2,p.y,'#1b93dc',10);
            if(!p.scored){ p.scored=true; floors++; score++; hudUp(); }
            break;
          }
        }
      }

      view=Math.min(view,h.y-H*.4);
      plats=plats.filter(p=>p.y<view+H+400);
    },
```

Kolejność ma znaczenie: odbicie liczone jest przez porównanie pozycji przed ruchem (`prevY`) i po nim, więc ludzik nie przeskoczy cienkiego piętra przy dużej prędkości. Warunek `h.vy>0` sprawia, że piętro da się minąć od spodu.

- [ ] **Step 4: Narysować piętra**

W `Climb` dopisać funkcję rysującą piętro — po `addPlat()`:

```js
  function drawPlat(p){
    ctx.drawImage(img.floor,p.x,p.y,PW,PH);
    ctx.strokeStyle='#1f8a3a'; ctx.lineWidth=1.5; ctx.strokeRect(p.x,p.y,PW,PH);
    if(p.spring) wheel(p.x+PW/2,p.y-16,15,T*5);
  }
```

W `draw()` wstawić rysowanie pięter między `ctx.drawImage(img.base, ...)` a `drawHero(...)`:

```js
      for(const p of plats){ if(!p.gone) drawPlat(p); }
```

- [ ] **Step 5: Poprawić `resize`**

W `Climb` zamienić `resize`:

```js
    resize(oldW){
      const k=W/oldW;
      h.x*=k; h.target=null;
      for(const p of plats){ p.x*=k; p.bx*=k; }
    },
```

Usunięte zostało `h.y=startY()` — po dodaniu wspinaczki zerowanie wysokości przy zmianie rozmiaru okna zrzucałoby gracza na dół.

- [ ] **Step 6: Weryfikacja w przeglądarce**

Przeładować stronę i uruchomić „Wieża w górę" w trybie zwykłym.

Sprawdzić:
1. Ludzik odbija się od bloku u dołu i sam wraca w górę — nie trzeba nic naciskać.
2. Prowadząc go w bok, da się trafić na pierwsze piętro i odbić od niego.
3. Licznik `Punkty` rośnie o 1 przy każdym **nowym** piętrze, ale nie rośnie przy powtórnym odbiciu od tego samego.
4. Kamera rusza w górę dopiero, gdy ludzik wyjdzie ponad ok. 40% wysokości kartki, i nigdy nie wraca w dół.
5. Piętra pojawiają się nad ekranem, zanim gracz tam dotrze — nigdy nie widać pustki na górze.
6. Da się przelecieć przez piętro od spodu, nie odbijając się od niego.
7. Co kilkanaście pięter trafia się piętro z wiatraczkiem, a odbicie od niego wyrzuca wyraźnie wyżej niż zwykłe.
8. W konsoli `window.__G` i wywołanie `window.__G.update` nie rzucają błędu; konsola jest wolna od błędów.
9. Zmiana szerokości okna w trakcie gry nie zrzuca ludzika na dół ani nie wyrzuca pięter poza kartkę.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add platform generation, bouncing and camera to Wieża w górę"
```

---

### Task 3: Cień, etapy i przegrywanie

Po tym zadaniu gra ma pełną pętlę: da się przegrać, wynik trafia na listę najlepszych, a etapy się zmieniają.

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 2, `showBanner`, `ouch`, `T`
- Produces: pole `chaseY` (współrzędna świata górnej krawędzi cienia), zmienna `level` rosnąca co 25 pięter

- [ ] **Step 1: Dodać stan ścigacza**

W `Climb` rozszerzyć linię ze stanem:

```js
  let plats=[], top=startY(), lastP=null, chaseY=H;
```

- [ ] **Step 2: Dodać przeliczanie etapu i cienia do `update`**

W `Climb`, w `update(dt)`, bezpośrednio po linii `view=Math.min(view,h.y-H*.4);` wstawić:

```js
      const nl=1+Math.floor(floors/25);
      if(nl!==level){ level=nl; showBanner('Etap '+level); hudUp(); }

      const sp=(easy||floors<3)?0:(40+(level-1)*18);
      chaseY=Math.min(chaseY-sp*dt,view+H);

      if(h.y>chaseY){ ouch(); finish(); return; }
```

Przycięcie `chaseY` do `view+H` sprawia, że cień nigdy nie schodzi poniżej dolnej krawędzi kartki. Dzięki temu warunek `h.y>chaseY` obsługuje jednocześnie dogonienie przez cień i zwykłe spadnięcie poza ekran — zanim cień wystartuje (`sp` równe zero), leży dokładnie na dolnej krawędzi.

- [ ] **Step 3: Narysować cień**

W `Climb` dopisać po `drawPlat`:

```js
  function drawShadow(){
    const sy=chaseY-view;
    if(sy>=H) return;
    const bob=reduced?0:Math.sin(T*1.3)*3;
    ctx.save();
    ctx.fillStyle='rgba(28,34,40,.42)';
    ctx.beginPath(); ctx.moveTo(0,H+2);
    for(let x=0;x<=W;x+=24) ctx.lineTo(x,sy+bob+Math.sin((x+T*40)/70)*5);
    ctx.lineTo(W,H+2); ctx.closePath(); ctx.fill();
    ctx.restore();
  }
```

W `draw()` dopisać wywołanie **po** `drawSun(0);`, jako ostatnią linię — cień rysowany jest w układzie ekranu, nie świata, więc musi być poza `ctx.translate`:

```js
      drawShadow();
    }
```

- [ ] **Step 4: Weryfikacja w przeglądarce**

Przeładować stronę, uruchomić tryb zwykły.

Sprawdzić:
1. Przez pierwsze trzy piętra cienia nie widać.
2. Po trzecim piętrze cień wypełza od dołu i powoli rośnie.
3. Stanie w miejscu kończy się dogonieniem: dźwięk porażki i ekran „Koniec wspinaczki" z `Punkty:` i `Wysokość: N pięter`, z poprawną odmianą („1 piętro", „2 piętra", „5 pięter").
4. Celowe zejście z piętra w bok, poza ekran, kończy grę tak samo.
5. Wynik można zapisać pod imieniem i pojawia się na liście najlepszych dla tej gry.
6. Po 25 piętrach leci baner „Etap 2", a HUD pokazuje `Etap 2`; cień zauważalnie przyspiesza.
7. Kartka stopniowo ciemnieje w miarę wspinaczki.
8. Konsola bez błędów.

Punkty 6 i 7 wymagają 25 pięter, co przy ręcznym graniu trwa. Żeby je sprawdzić szybko, **tymczasowo** zmienić w `update(dt)` dzielnik:

```js
      const nl=1+Math.floor(floors/3);
```

sprawdzić baner, HUD i przyspieszenie cienia na progach 3, 6 i 9 pięter, a potem **przywrócić 25** przed commitem. `showBanner` i pozostałe funkcje pomocnicze siedzą w domknięciu i nie są dostępne z konsoli — zmiana dzielnika to jedyny sposób, żeby sprawdzić ten próg bez grania.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Add chasing shadow, stage progression and loss condition to Wieża w górę"
```

---

### Task 4: Promyki do zbierania

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 3, `drawRay`, `RAY_A0`, `spark`, `say`, `beep`
- Produces: lista `rays` — elementy `{x, y, got}`

- [ ] **Step 1: Dodać listę promyków**

W `Climb` rozszerzyć linię ze stanem:

```js
  let plats=[], top=startY(), lastP=null, chaseY=H, rays=[];
```

- [ ] **Step 2: Umieszczać promyki przy generowaniu pięter**

W `addPlat()`, przed `return p;`, dopisać:

```js
    if(!p.spring&&Math.random()<.45) rays.push({x:x+PW/2,y:y-54,got:false});
```

Promyk nigdy nie trafia na piętro z wiatraczkiem, żeby nie zasłaniać trampoliny.

- [ ] **Step 3: Dodać zbieranie do `update`**

W `update(dt)`, bezpośrednio przed `view=Math.min(view,h.y-H*.4);`, wstawić:

```js
      for(const r of rays){
        if(r.got) continue;
        if(Math.hypot(r.x-h.x,r.y-(h.y-HERO_H*.55))<52){
          r.got=true; score++; hudUp();
          spark(r.x,r.y,'#ffd900',9); say('+1',r.x,r.y-10,'#1b93dc');
          beep(700,1150,.1,'triangle',.1);
        }
      }
```

- [ ] **Step 4: Sprzątać zebrane i minięte promyki**

W `update(dt)` zamienić linię sprzątającą piętra na dwie:

```js
      plats=plats.filter(p=>p.y<view+H+400);
      rays=rays.filter(r=>!r.got&&r.y<view+H+400);
```

- [ ] **Step 5: Narysować promyki**

W `draw()`, między pętlą rysującą piętra a `drawHero(...)`, wstawić:

```js
      for(const r of rays) drawRay(r.x,r.y,RAY_A0,false);
```

- [ ] **Step 6: Weryfikacja w przeglądarce**

Sprawdzić:
1. Nad mniej więcej połową pięter unoszą się promyki.
2. Nad piętrem z wiatraczkiem promyka nigdy nie ma.
3. Dotknięcie promyka daje `+1`, iskry, dźwięk i podnosi `Punkty`.
4. Zebranego promyka nie da się zebrać drugi raz.
5. Po kilku minutach wspinaczki gra nadal chodzi płynnie — listy `rays` i `plats` są sprzątane, więc nic nie narasta.
6. Konsola bez błędów.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add collectible rays to Wieża w górę"
```

---

### Task 5: Ptaki i serduszka

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 4, `drawBird`, `ouch`
- Produces: lista `birds` — elementy `{x, y, v, k, ph}`

- [ ] **Step 1: Dodać stan ptaków**

W `Climb` rozszerzyć linię ze stanem:

```js
  let plats=[], top=startY(), lastP=null, chaseY=H, rays=[], birds=[], nextBird=3;
```

- [ ] **Step 2: Dodać ptaki do `update`**

W `update(dt)`, bezpośrednio przed blokiem zbierania promyków, wstawić:

```js
      if(!easy&&level>=2){
        nextBird-=dt;
        if(nextBird<=0){
          const d=Math.random()<.5?1:-1;
          birds.push({x:d>0?-90:W+90,y:view+70+Math.random()*(H-220),
            v:d*(90+Math.random()*70+level*10),
            k:Math.random()<.5?'bird1':'bird2',ph:Math.random()*6});
          nextBird=Math.max(1.8,6-level*.5)*(.7+Math.random()*.6);
        }
        for(const b of birds) b.x+=b.v*dt;
        birds=birds.filter(b=>b.x>-160&&b.x<W+160&&b.y<view+H+200);
        if(h.hurt<=0){
          const hit=birds.find(b=>Math.abs(b.x-h.x)<52&&Math.abs(b.y-(h.y-HERO_H*.5))<46);
          if(hit){
            const push=h.x<hit.x?-60:60;
            hit.y=view+H+9999;
            h.hurt=1.2; h.vy=BOUNCE*.5;
            h.x=clamp(h.x+push,HERO_W/2,W-HERO_W/2);
            ouch(); lives--; hudUp();
            if(lives<=0){ finish(); return; }
          }
        }
      }
      h.hurt=Math.max(0,h.hurt-dt);
```

Kierunek odepchnięcia (`push`) liczony jest **przed** usunięciem ptaka, bo zepchnięcie go poza ekran przez `hit.y` psuje porównanie `h.x<hit.x`.

- [ ] **Step 3: Narysować ptaki**

W `draw()`, bezpośrednio przed `drawHero(...)`, wstawić:

```js
      for(const b of birds) drawBird(b.k,b.x,b.y,84,b.ph);
```

- [ ] **Step 4: Przekazać `hurt` do rysowania ludzika**

W `draw()` zamienić wywołanie `drawHero`:

```js
      drawHero('hero',h.x,h.y,{flip:h.face<0,hurt:h.hurt});
```

`drawHero` sam miga postacią, gdy `hurt > 0` — to ten sam efekt co w „Biegiem do wieży".

- [ ] **Step 5: Weryfikacja w przeglądarce**

Sprawdzić:
1. Na etapie 1 ptaków nie ma.
2. Od etapu 2 ptaki przelatują w poprzek kartki w obie strony.
3. Zderzenie zabiera jedno serduszko, odpycha ludzika w bok i wytrąca go w dół.
4. Przez ok. 1,2 s po zderzeniu ludzik miga i kolejne zderzenia nic nie robią.
5. Po stracie trzeciego serduszka gra się kończy.
6. W trybie łatwym ptaków nie ma w ogóle (do pełnego sprawdzenia po zadaniu 7).
7. Konsola bez błędów.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Add birds and hearts to Wieża w górę"
```

---

### Task 6: Kruche i ruchome piętra

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 5
- Produces: pole `k` piętra przyjmuje wartości `'normal' | 'crumble' | 'move'`; lista `crumbs` — elementy `{x, y, vy, rot, vr}`

- [ ] **Step 1: Dodać listę rozsypanych pięter**

W `Climb` rozszerzyć linię ze stanem:

```js
  let plats=[], top=startY(), lastP=null, chaseY=H, rays=[], birds=[], nextBird=3, crumbs=[];
```

- [ ] **Step 2: Losować typ piętra w `addPlat`**

W `addPlat()`, bezpośrednio po linii tworzącej `const p={...}`, wstawić:

```js
    const r=Math.random();
    if(level>=3&&r<.18) p.k='crumble';
    else if(level>=4&&r<.36) p.k='move';
```

Kruche i ruchome nie trafiają się jednocześnie na tym samym piętrze, bo gałęzie się wykluczają.

- [ ] **Step 3: Rozsypywać kruche piętro przy odbiciu**

W `update(dt)`, w pętli odbić, bezpośrednio po `if(!p.scored){ ... }`, wstawić:

```js
            if(p.k==='crumble'){
              p.gone=true;
              crumbs.push({x:p.x,y:p.y,vy:0,rot:0,vr:(Math.random()-.5)*5});
            }
```

- [ ] **Step 4: Poruszać ruchomymi piętrami i sprzątać rozsypane**

W `update(dt)`, bezpośrednio po `while(top>view-200) addPlat();`, wstawić:

```js
      for(const p of plats){
        if(p.k==='move') p.x=clamp(p.bx+Math.sin(T*(1.1+level*.12)+p.ph)*(W*.25),6,W-PW-6);
      }
      for(const c of crumbs){ c.vy+=1500*dt; c.y+=c.vy*dt; c.rot+=c.vr*dt; }
      crumbs=crumbs.filter(c=>c.y<view+H+400);
```

- [ ] **Step 5: Narysować oba typy**

W `Climb` zamienić `drawPlat` na:

```js
  function drawPlat(p){
    ctx.drawImage(img.floor,p.x,p.y,PW,PH);
    if(p.k==='crumble'){
      ctx.save(); ctx.strokeStyle='#e2232c'; ctx.lineWidth=2.5;
      ctx.setLineDash([7,6]); ctx.strokeRect(p.x,p.y,PW,PH); ctx.restore();
    } else {
      ctx.strokeStyle='#1f8a3a'; ctx.lineWidth=1.5; ctx.strokeRect(p.x,p.y,PW,PH);
    }
    if(p.spring) wheel(p.x+PW/2,p.y-16,15,T*5);
  }
```

W `draw()`, bezpośrednio po pętli rysującej piętra, wstawić rysowanie spadających kawałków:

```js
      for(const c of crumbs){
        ctx.save(); ctx.translate(c.x+PW/2,c.y+PH/2); ctx.rotate(c.rot);
        ctx.drawImage(img.floor,-PW/2,-PH/2,PW,PH);
        ctx.restore();
      }
```

- [ ] **Step 6: Weryfikacja w przeglądarce**

Sprawdzić:
1. Do etapu 2 wszystkie piętra są zwykłe.
2. Od etapu 3 część pięter ma czerwony przerywany kontur — widać to **zanim** się na nie wskoczy.
3. Odbicie od kruchego piętra działa normalnie, ale piętro natychmiast znika i spada, obracając się.
4. Od etapu 4 część pięter jeździ w lewo i w prawo i nie wyjeżdża poza kartkę.
5. Da się odbić od jadącego piętra.
6. Konsola bez błędów, gra nie zwalnia po dłuższej wspinaczce.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Add crumbling and moving platforms to Wieża w górę"
```

---

### Task 7: Tryb łatwy

**Files:**
- Modify: `index.html` — funkcja `Climb`

**Interfaces:**
- Consumes: `Climb` z zadania 6

- [ ] **Step 1: Zastąpić przegraną cofaniem w trybie łatwym**

W `update(dt)` zamienić linię kończącą grę:

Było:
```js
      if(h.y>chaseY){ ouch(); finish(); return; }
```

Ma być:
```js
      if(h.y>chaseY){
        if(!easy){ ouch(); finish(); return; }
        const p=(lastP&&!lastP.gone)?lastP:plats.find(q=>!q.gone);
        if(p){ h.x=p.x+PW/2; h.y=p.y; }
        else { h.x=W/2; h.y=startY(); }
        h.vy=BOUNCE; h.target=null;
        view=Math.min(view,h.y-H*.4);
      }
```

W trybie łatwym `sp` wynosi zero, więc `chaseY` zawsze leży na dolnej krawędzi kartki — warunek wyzwala się dokładnie wtedy, gdy ludzik spadnie poza ekran. Wtedy wraca na ostatnie piętro, od którego się odbił; jeśli to piętro było kruche i zdążyło się rozsypać, ląduje na najniższym istniejącym.

- [ ] **Step 2: Weryfikacja w przeglądarce**

Uruchomić „Wieża w górę" w trybie **Łatwa**.

Sprawdzić:
1. HUD nie pokazuje serduszek.
2. Cienia nie ma w ogóle, niezależnie od wysokości.
3. Ptaki nie pojawiają się nigdy, nawet po 25 piętrach.
4. Spadnięcie poza dolną krawędź przenosi ludzika na ostatnie zdobyte piętro i wspinaczka trwa dalej — żadnego ekranu końcowego.
5. Spadnięcie po rozsypaniu kruchego piętra też działa: ludzik ląduje niżej, gra się nie kończy.
6. Etapy nadal lecą co 25 pięter, a kruche i ruchome piętra pojawiają się na etapach 3 i 4.
7. Jedyne wyjście to „Pauza" → „Zakończ grę"; wynik z trybu łatwego **nie** trafia na listę najlepszych.
8. Konsola bez błędów.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "Add easy mode to Wieża w górę"
```

---

### Task 8: Przegląd końcowy, telefon i README

**Files:**
- Modify: `index.html` — ewentualne poprawki po przestrojeniu
- Modify: `README.md`

- [ ] **Step 1: Sprawdzić grę przy szerokości telefonu**

Ustawić w panelu podglądu rozmiar `mobile` (375 × 812) i przeładować stronę.

Sprawdzić:
1. Menu z czterema kafelkami mieści się bez poziomego przewijania.
2. Kartka jest wąska (`W = 450`) i piętra nadal są osiągalne — przy wąskiej kartce `reach` jest duży względem szerokości, więc piętra nie powinny się kleić do krawędzi.
3. Prowadzenie palcem działa płynnie, bez przypadkowych skoków ludzika.
4. Przycisk „Skok" **nie** pojawia się w tej grze.
5. Cień jest czytelny i widać, ile zostało zapasu.

Po sprawdzeniu przywrócić rozmiar `desktop`.

- [ ] **Step 2: Przestroić dwie wartości ze specu**

Spec oznaczył dwie wartości jako zgadnięte. Zagrać kilka partii i zdecydować:

- **25 pięter na etap** — jeśli pierwsze ptaki pojawiają się zbyt późno (powyżej ok. 40 s), zmienić dzielnik w `const nl=1+Math.floor(floors/25);` na 15 lub 20.
- **Zatrzymywanie na krawędziach** — jeśli gra jest przez to frustrująca, rozważyć przechodzenie na drugą stronę. Zmiana polega na zastąpieniu `clamp` w ruchu poziomym zawijaniem; **nie** wprowadzać jej bez zagrania, bo zmienia charakter gry.

Jeśli któraś wartość się zmieni, dopisać wynik decyzji do sekcji „Do przestrojenia po zagraniu" w `docs/superpowers/specs/2026-11-30-wieza-w-gore-design.md`.

- [ ] **Step 3: Uzupełnić README**

Zastąpić zawartość `README.md`:

```markdown
# GameTower

„Kartka gier" — cztery gry narysowane flamastrami na jednej kartce, w jednym
pliku HTML, bez zależności i bez budowania.

**Zagraj:** https://krism11.github.io/GameTower/

## Gry

- **Łap promyki** — ludzik łapie promienie słońca. Tryb dla dwojga na jednej klawiaturze.
- **Biegiem do wieży** — skacz nad przeszkodami i dobiegnij do drzwi.
- **Najwyższa wieża** — upuszczaj piętra równo jedno na drugie.
- **Wieża w górę** — wspinaj się z piętra na piętro, zanim dogoni cię cień.

Każda gra ma tryb łatwy: wolniejszy i bez przegrywania.

## Uruchomienie lokalnie

Otwórz `index.html` w przeglądarce. To wszystko — grafika jest osadzona w pliku,
więc działa też z pendrive'a i bez internetu (poza fontem z Google Fonts).
```

- [ ] **Step 4: Weryfikacja końcowa**

Przeładować stronę i przejść całość:
1. Wszystkie cztery gry uruchamiają się i kończą poprawnie.
2. Listy najlepszych wyników działają osobno dla każdej gry.
3. Przełączniki dźwięku i muzyki działają.
4. Konsola bez błędów przez całą sesję.
5. `git status` pokazuje tylko zamierzone zmiany.

- [ ] **Step 5: Commit i push**

```bash
git add index.html README.md docs
git commit -m "Tune Wieża w górę and document the fourth game"
git push origin main
```

Po wypchnięciu sprawdzić, że https://krism11.github.io/GameTower/ pokazuje cztery gry (GitHub Pages aktualizuje się do ok. 2 minut).
