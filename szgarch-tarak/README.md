# Számítógép architektúrák alapjai: Tárak (11 tétel)

Kidolgozás a 2026–27-es tételsor „Tárak” fejezetéhez, a „Tárak” előadásdiák alapján (Kratochwill Dominik, Dr. Seebauer Márta anyaga alapján). Az ábrák többsége az előadásdiákról származik (a Tanenbaum- és Sima-féle ábrák a diákon is forrásmegjelöléssel szerepelnek).

Az idézetblokkok (`>`) a diákban nem szereplő magyarázatokat, példákat és kiegészítéseket tartalmaznak általános szakmai ismeretekből, ezeket érdemes az előadásjegyzettel vagy a tankönyvvel összevetni. Az „Ellenőrizendő” blokkok olyan helyeket jelölnek, ahol a diák adatai pontatlannak vagy egymással ellentmondónak tűnnek.

**Tartalom**

1. [Virtuális tárkezelés: fogalma, módszerei, címszámítás, lapozás–szegmentálás, MMU](#1-tétel-virtuális-tárkezelés-fogalma-módszerei-a-virtuális-cím-kiszámítási-módja-a-lapozás-és-a-szegmentálás-összehasonlítása-mmu-feladatai)
2. [Lapozás: jellemzők, lapbetöltés, helyettesítés, lapcímszámítás](#2-tétel-lapozás-jellemzői-lapbetöltés-helyettesítési-eljárások-lapcím-kiszámítási-eljárások)
3. [Szegmentálás: jellemzők, megvalósítás, helyettesítés, szegmenscím-számítás](#3-tétel-szegmentálás-jellemzői-megvalósítása-szegmenshelyettesítési-eljárások-szegmenscím-kiszámítási-eljárások)
4. [Tárhierarchia, a tárak jellemzői és osztályozása](#4-tétel-a-számítógépekben-alkalmazott-tárhierarchia-a-tárak-jellemzői-és-osztályozási-szempontjai)
5. [Félvezető tárak, nem felejtő tárak, RAM-ok típusai és vezérlőjelei](#5-tétel-a-félvezető-tárak-általános-jellemzői-osztályozása-tipikus-alkalmazási-területei-nem-felejtő-tárak-a-ram-ok-típusai-vezérlőjelei)
6. [Gyorsítótárak: fogalma, hit/miss, osztályozás, betöltés, aktualizálás](#6-tétel-a-gyorsítótárak-fogalma-elve-értékelése-cache-hit-és-cache-miss-osztályozás-elhelyezkedés-és-tárolt-információ-szerint-betöltési-és-aktualizálási-algoritmusok)
7. [Cache paraméterei, többszintű cache, koherencia, helyettesítés](#7-tétel-a-gyorsítótárak-főbb-paraméterei-és-fejlődésük-többszintű-gyorsítótárak-cache-koherencia-fogalma-helyettesítési-algoritmusok)
8. [Asszociatív tárak](#8-tétel-az-asszociatív-tárak-jellemzői-belső-felépítése-és-alkalmazási-területei)
9. [DRAM-ok, SRAM, frissítés, tárbővítés](#9-tétel-a-dram-ok-paraméterei-és-típusai-fpm-sd-ram-ddr-evolúció-dram-ok-csatolása-a-processzorhoz-frissítési-módszerek-az-sram-általános-belső-felépítése-tárbővítési-módszerek)
10. [Tárvédelem](#10-tétel-tárvédelmi-módszerek-programok-és-adatok-védelme-a-hierarchikus-védelmi-szerkezet)
11. [Cache szervezési módok](#11-tétel-gyorsítótárak-alapvető-szervezési-módjai-teljesen-asszociatív-közvetlen-leképezésű-és-csoport-asszociatív-gyorsítótár)

---

## 1. tétel: Virtuális tárkezelés fogalma, módszerei. A virtuális cím kiszámítási módja. A lapozás és a szegmentálás összehasonlítása. MMU feladatai

### A virtuális tárkezelés fogalma és oka

**Oka:**

- az operatív tár **véges kapacitású**, nem növelhető olyan ütemben, ahogyan a programok és az adatok mérete növekszik;
- **gazdaságossági megfontolások**: a nagy mennyiségű adatot olcsó adathordozón célszerű tárolni.

A **virtuális (logikai) címtér** az, amit a programozó lát; a **valós (fizikai) címtér** a rendelkezésre álló megcímezhető memória. A kettő közötti **címleképezést (címfordítást)** a tárolókezelő rendszer, az **MMU (Memory Management Unit)** végzi: ez alakítja a virtuális címeket valós címekké.

<p align="center"><img src="figs/p49.png" width="460" alt="Virtuális (logikai) címtér → címleképezés → valós (fizikai) címtér"><br><em>Virtuális (logikai) címtér → címleképezés → valós (fizikai) címtér</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A virtuális tárkezelés lényege, hogy a programozó (és a program) a fizikai memóriánál nagyobb, egybefüggőnek látszó címtérben dolgozik, a rendszer pedig csak azt tartja az operatív tárban, amire éppen szükség van, a többit a háttértáron őrzi. Ez a **lokalitás elvén** működik: a programok rövid időn belül a címtér kis részét használják.
>
> A diák a tárolási alapfogalmaknál megkülönböztetik a **valós** és a **virtuális tárolókezelést**: valós kezelésnél a processzor címezhető tártartományát a címvezetékek száma határozza meg (n vezeték → 2ⁿ rekesz); virtuális kezelésnél a címtér a fizikainál nagyobb lehet.

### A virtuális tárkezelés módszerei

- **Lapozás:** a lapok **azonos és rögzített méretű** adatblokkok, általában **512 byte – 64 KB**.
- **Szegmentálás:** a szegmens olyan adatblokk, amelynek a **mérete nem rögzített**, választható, lehet átlapolható osztott felhasználás céljából.
- **Lapozásos szegmentálás:** szegmentáláskor a tár elaprózódik; a tár rugalmasabban kezelhető a **lapozási technika bevezetésével**.

A **szegmens-, illetve laptáblázatok** a következő adatokat tartalmazzák:

- a logikai blokk sorszáma,
- a blokk kezdőcíme az operatív tárban,
- a blokk mérete (szegmentált tárkezelésnél),
- hozzáférési jogok,
- állapotjelzők,
- a blokk háttértárbeli fizikai címe (sáv, szektor).

### A virtuális cím kiszámítási módja

A virtuális címzés **táblázatok alapján megvalósított egy- vagy többlépcsős indirekt címzés**. Az MMU a szegmens- és/vagy lapleíró táblázatok adataival alakítja át a virtuális címet fizikai címmé.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Lapozásnál** a virtuális cím két részből áll: **lapsorszám** és **relatív cím (lapon belüli eltolás)**. A laptáblázat a lapsorszámhoz lapkeret-sorszámot rendel, a fizikai cím pedig a **lapkeret sorszámának és a relatív címnek az összefűzése**. Példa: 32 bites virtuális cím, 4 KB-os lapok: 20 bit lapsorszám + 12 bit relatív cím; 30 bites fizikai cím (1 GB): 18 bit lapkeretszám + 12 bit relatív cím (ld. a 2. tétel ábráját).
>
> **Szegmentálásnál** a virtuális cím **szegmensszámból** és a szegmensen belüli **eltolásból** áll; a szegmenstáblázat adja a szegmens **kezdőcímét** (és hosszát), a fizikai cím a kezdőcím és az eltolás összege (hosszellenőrzéssel). A két módszer kombinációja a **lapozásos szegmentálás** (ld. a 3. tétel kétlépcsős és háromlépcsős számítása).
>
> **Lapcímfordító cache (TLB):** a táblázatok memóriában vannak, ezért minden címfordítás extra memóriahozzáférést jelentene; ezt a gyakran használt leírók gyorsítótárazásával (TLB) kerülik el (ld. az MMU feladatainál).

### A lapozás és a szegmentálás összehasonlítása

| Szempont | Lapozás | Szegmentálás |
| --- | --- | --- |
| Tudnia kell róla a programozónak? | Nem | Igen |
| Hány lineáris címtartomány létezik? | 1 | Sok |
| Meghaladja-e a virtuális címtartomány mérete a fizikai tartományt? | Igen | Igen |
| Könnyen kezelhetők-e a változó méretű táblák? | Nem | Igen |
| Miért alkalmazzák? | Nagy memória szimulálása | Több címtartomány biztosítása |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **További különbségek:** a lapozás fix méretű blokkokkal dolgozik, ezért **belső elaprózódás** keletkezik (a lap utolsó része kihasználatlan lehet); a szegmentálás változó méretű, logikai egységeket (eljárás, tömb, verem) kezel, ezért **külső elaprózódás** lép fel, amit összepréseléssel kell megszüntetni. A szegmens a programozó számára látható logikai egység, ezért alkalmas kód- és adatmegosztásra és védelemre; a lap csak fizikai szervezési egység.

### Az MMU feladatai

- A **virtuális címek átalakítása fizikai címekké** a szegmens- és/vagy lapleíró táblázatok adatainak felhasználásával.
- **TLB (Translation Lookaside Buffer) kezelése:** a leggyakrabban használt lapok adatait (descriptors) tartalmazza.
  - **TLB-találatnál (hit):** a virtuális lapcímet a fizikai lapcímmel helyettesíti, a védelmi jelzőket továbbítja a processzorhoz.
  - **TLB-tévesztésnél (miss):** az MMU előállítja a fizikai címet, a szükséges adatokat betölti a TLB-be, felszabadítva annak valamely sorát.
  - A TLB **64–1024 soros**, **teljesen asszociatív** vagy **2–4 utas csoport-asszociatív** szervezésű.
- **Tárvédelmi feladatok:** a memóriaterület védelme és a címzések helyességének ellenőrzése, a rendszerprogramok védelme a felhasználó beavatkozásaitól, a felhasználói taszkok egymástól elkülönítése, a tárolt adatokhoz történő hozzáférések ellenőrzése (ld. 10. tétel).

### Gyors összefoglaló

- Virtuális tárkezelés: a fizikai tárnál nagyobb, logikai címtér; az MMU végzi a címfordítást táblázatokkal.
- Módszerek: lapozás (fix méret), szegmentálás (változó méret), lapozásos szegmentálás.
- A lapozás a programozó számára átlátszó, a szegmentálás látható és több címtartományt ad.
- MMU: címfordítás (TLB-vel gyorsítva), védelem.

---

## 2. tétel: Lapozás jellemzői. Lapbetöltés, helyettesítési eljárások. Lapcím kiszámítási eljárások

### A lapozás jellemzői

- A lapok **azonos, rögzített méretűek** (általában 512 byte – 64 KB), az operatív tár ennek megfelelő **lapkeretekre** van osztva.
- **Az egyes lapok csak a lapkeretek által meghatározott helyre kerülhetnek.** A lapozás **egy összefüggő virtuális címteret** képez le.
- A lapozásról a programozónak nem kell tudnia (a programozó számára átlátszó).
- **Nagy lapkeretek esetén belső elaprózódás** jön létre. Kisebb lapkeretek választásánál csökken a vergődés esélye, viszont **kevésbé hatékony a lapok átvitele** a tár és a háttértároló között.

### Lapbetöltés

A lapbetöltés **felmerülő igény (demand fetching)** esetén történik. A hiányzó adat észlelése (**page fault**, laphiba) **lapváltási eljárást** indít el, az aktuális utasítás végrehajtása felfüggesztésre kerül. Az utasítás folytatására két lehetőség van:

- **az utasítás folytatása a felfüggesztési fázistól** (leggyakrabban az operandusok előkészítése): ebben az esetben az aktuális állapotjelzőket el kell menteni, majd folytatáskor vissza kell tölteni;
- **az utasítás újrakezdése a lapváltás után:** vissza kell állítani az utasítás megkezdése előtti állapotot, kevesebb állapotjelzőt kell elmenteni. **Ez a gyakrabban alkalmazott eljárás.**

Amennyiben **nincs üres lapkeret**, a felszabadítandó lapkeretet ki kell választani (helyettesítési eljárás).

### Lap-helyettesítési eljárások

- **véletlenszerű** választás,
- **legrégebben betöltött (FIFO)**,
- **legrégebbi, nem használt**,
- **adott idő alatt nem használt**,
- **legkevésbé használt (LFU)** lap cseréje.

- Az **aktuálisan használt lapok (munkahalmaz, working set)** a legutóbbi k memóriahivatkozásban használt lapok halmaza.
- Ha a **munkahalmaz nagyobb a rendelkezésre álló lapkeretek számánál**, a program folyamatosan laphibát generál, amit **vergődésnek (thrashing)** nevezünk.
- Ha az **eltávolítandó lapon nem történt változtatás**, nem kell a tartalmát visszaírni a háttértárolóra.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A „legrégebbi, nem használt” eljárás az **LRU (least recently used)**: azt a lapot cseréli, amelyet a legrégebben használtak. A „módosítás” megállapításához minden laptáblabejegyzésben van egy **módosítás (dirty) bit**, a használat nyomon követéséhez pedig egy **hivatkozás (referenced) bit**.
>
> **FIFO hibája:** a legrégebben betöltött lap lehet a leggyakrabban használt is (ezt a legrégebbi, nem használt / LRU elkerüli). **A lapméret kompromisszum:** kicsi lap → kisebb belső elaprózódás, kisebb vergődés, de nagyobb laptábla és több átvitel; nagy lap → kevesebb táblabejegyzés, hatékonyabb átvitel, de több belső elaprózódás.

### Lapcím kiszámítási eljárások

#### Egylépcsős lapcímszámítás

A 32 bites virtuális címből (virtuális címtér **4 GB**) a **20 bites lapsorszám** alapján az MMU a laptáblából kiolvassa az **18 bites lapkeret-sorszámot**; a fizikai cím a **lapkeret sorszámának és a 12 bites relatív címnek az összefűzésével** áll elő (fizikai címtér **1 GB**, 30 bit). A lapok és lapkeretek mérete 4 KB.

<p align="center"><img src="figs/p53.png" width="620" alt="Egylépcsős lapcímszámítás: a virtuális cím (32 bit) lapsorszámából (20) és relatív címéből (12) a laptábla segítségével áll elő a fizikai cím (30 bit)"><br><em>Egylépcsős lapcímszámítás: a virtuális cím (32 bit) lapsorszámából (20) és relatív címéből (12) a laptábla segítségével áll elő a fizikai cím (30 bit)</em></p>

A **laptáblázat mérete igen nagy**, ezért a háttértárolón kell elhelyezni; a leggyakrabban használt lapok adatait a **TLB** tartalmazza.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A példában a laptáblának 2²⁰ ≈ 1 millió bejegyzése van folyamatonként (4 bájtos bejegyzéssel ez 4 MB), ezért túl nagy ahhoz, hogy mindig a gyors tárban legyen. Erre ad megoldást a többlépcsős laptábla.

#### Kétlépcsős és háromlépcsős lapcímszámítás

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák a lapcím külön kétlépcsős és háromlépcsős számítását a **szegmentált** esetnél mutatják (ld. a 3. tétel ábráit). A **többlépcsős laptábla** elve általánosan:
>
> **Kétlépcsős:** a lapsorszám két részre bomlik (pl. 10 + 10 bit). Az első rész a **lapkönyvtárban (katalógus, felső szintű tábla)** kijelöli a megfelelő második szintű laptáblát, a második rész ebben a laptáblában a lapkeretet. Így csak a ténylegesen használt laptáblák kell a memóriában legyenek. Példa 32 bites címre, 4 KB-os lapra: 10 bit katalógusindex + 10 bit laptáblaindex + 12 bit relatív cím.
>
> **Háromlépcsős:** a nagyobb címterek (64 bit) esetén három (vagy több) szintű tábla; minden szint egy-egy indirekt lépés a memóriában.
>
> **Hátrány:** a címfordításhoz szintenként egy extra memóriahozzáférés kell (kétlépcsősnél 2, háromlépcsősnél 3 hozzáférés a tényleges adatelérés előtt), ezért a **TLB** nélkül lassú volna.

### Gyors összefoglaló

- Lapozás: fix méretű lapok és lapkeretek; belső elaprózódás; a programozó nem látja.
- Lapbetöltés igény szerint (page fault → lapváltás); az utasítás újrakezdése gyakoribb.
- Helyettesítés: véletlen, FIFO, legrégebbi nem használt (LRU), adott idő alatt nem használt, LFU; munkahalmaz; vergődés.
- Egylépcsős cím: lapsorszám → laptábla → lapkeretszám + relatív cím; TLB gyorsítja; többlépcsős táblák a nagy laptábla elkerülésére.

---

## 3. tétel: Szegmentálás jellemzői, megvalósítása. Szegmenshelyettesítési eljárások. Szegmenscím kiszámítási eljárások

### A szegmentálás jellemzői

A **szegmens** olyan logikai egység, amely

- a programozó számára **látható**,
- **külön címtartománnyal** rendelkezik (eljárás, tömb, verem stb.),
- **hossza változhat** a végrehajtás során.

A szegmentálás elősegíti a különböző programok közötti **kód- és adatmegosztást**.

### A szegmentálás megvalósítása

- **cseréléssel (swapping)**,
- **lapozással (paging)** (lapozásos szegmentálás).

<p align="center"><img src="figs/p55.png" width="260" alt="Szegmentálás: különböző méretű szegmensek a virtuális címtérben és az operatív tárban, külső elaprózódással"><br><em>Szegmentálás: különböző méretű szegmensek a virtuális címtérben és az operatív tárban, külső elaprózódással</em></p>

Cserénél a nem azonos szegmensméretek miatt idővel **külső elaprózódás** jön létre. Ezt **összepréseléssel (garbage collection)** szüntetik meg.

**Lapozásos szegmentálás:** a szegmenseket fix méretű lapokra osztjuk. Minden szegmenshez külön laptáblára van szükség, viszont nem kell egyszerre az egész szegmenst a memóriában tartani.

<p align="center"><img src="figs/p57.png" width="440" alt="Lapozásos szegmentálás (kétrészes MULTICS-cím: 18 bites szegmensszám, 6 bites lapszám, 10 bites eltolás a lapon belül; Tanenbaum)"><br><em>Lapozásos szegmentálás (kétrészes MULTICS-cím: 18 bites szegmensszám, 6 bites lapszám, 10 bites eltolás a lapon belül; Tanenbaum)</em></p>

### Szegmenshelyettesítési (elhelyezési) eljárások

A diák az alábbi négy eljárást tárgyalják:

| Eljárás | Működése |
| --- | --- |
| **Első szabad hely (first fit)** | A memória kezdetétől vizsgálva az új szegmenst az **első megfelelő üres helyre** helyezi el. Kis szegmensek esetén jól bevált eljárás. |
| **A következő szabad helyre (next fit)** | Az előzőleg elhelyezett szegmenst követő első szabad helyet választja. A memória **egyenletesebb kihasználtságára** törekszik. |
| **Legjobb illesztés (best fit)** | Megkeresi a **legkisebb** szabad helyet, amelyben a szegmens még elhelyezhető. **Nagyobb összefüggő tárterületeket** hoz létre. |
| **Legrosszabb illesztés (worst fit)** | A szegmenst úgy helyezi el, hogy a **lehető legnagyobb szabad terület** maradjon mellette. Cél a minél nagyobb összefüggő szabad területek biztosítása. |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Ezek az eljárások azt döntik el, **hová** kerüljön a betöltendő szegmens a szabad területek között (elhelyezési stratégiák). Ha egyik szabad rész sem elég nagy, **ki kell választani**, melyik szegmenst cseréljük ki: erre ugyanazok a módszerek alkalmasak, mint a lapoknál (FIFO, LRU, LFU, véletlen), ld. a 2. tételt. A best fit apró, használhatatlan szabad töredékeket hagy, a worst fit a nagy szabad blokkokat darabolja szét.

### Szegmenscím kiszámítási eljárások

#### Egylépcsős számítás szegmensregiszter felhasználásával

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák ezt a változatot külön nem rajzolják le. Elve: a virtuális cím **(szegmensregiszter, eltolás)** formában adott; a szegmensregiszter a szegmens **kezdőcímét (bázisát)** tartalmazza (esetleg a hosszát is). A fizikai cím = **szegmens kezdőcíme + eltolás**, ahol az eltolást a hosszhoz képest ellenőrizni kell (ha túllépi a szegmens hosszát, védelmi kivétel keletkezik). Egyszerű, gyors, mert egyetlen összeadás kell, de a szegmens egybefüggő fizikai területet kíván, ezért külső elaprózódás keletkezik. (Példa: a 8086 szegmensregiszterei.)

#### Kétlépcsős szegmentált lapcímszámítás

A diagram szerint a **virtuális címtér 64 TB** (14 bites szegmenssorszám + 32 bites virtuális cím), a **fizikai címtér 1 GB**, a lapok és lapkeretek 4 KB-osak. A számítás lépései:

1. A **szegmensregiszterekben** lévő **14 bites szegmenssorszám** (és a 2 bites állapotjelző) a **szegmenstáblából** kiválasztja a **szegmens kezdőcímét (32 bit)**.
2. A **32 bites virtuális cím** és a szegmens kezdőcímének **összege** adja a **32 bites lineáris virtuális címet**.
3. Ennek **20 bites lapsorszámát** a **laptábla** a **18 bites lapkeretsorszámra** képezi le.
4. A fizikai cím = lapkeretszám (18 bit) ‖ relatív cím (12 bit) = **30 bit** (1 GB).

<p align="center"><img src="figs/p59.png" width="620" alt="Kétlépcsős szegmentált lapcímszámítás: szegmensregiszter → szegmenstábla → laptábla → fizikai cím"><br><em>Kétlépcsős szegmentált lapcímszámítás: szegmensregiszter → szegmenstábla → laptábla → fizikai cím</em></p>

#### Háromlépcsős szegmentált lapcímszámítás

Az első két lépés ugyanaz (szegmensregiszter → szegmenstábla → 32 bites lineáris cím), de a laptáblázat is **két szintű**: a lineáris cím felső **10 bitje a lapkatalógus-táblában** (kat. tábla) kijelöli a megfelelő **laptáblázat kezdőcímét**, a következő **10 bit** ebben a laptáblázatban kiválasztja a **lapkeretsorszámot** (18 bit), amihez a **12 bites relatív címet** fűzve áll elő a 30 bites fizikai cím.

<p align="center"><img src="figs/p60.png" width="620" alt="Háromlépcsős szegmentált lapcímszámítás: szegmenstábla → lapkatalógus-tábla → laptáblázat → fizikai cím"><br><em>Háromlépcsős szegmentált lapcímszámítás: szegmenstábla → lapkatalógus-tábla → laptáblázat → fizikai cím</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Az ábra számai: 14 + 32 = 46 bit → 2⁴⁶ = 64 TB virtuális címtér; 10 + 10 + 12 = 32 bit lineáris cím; 18 + 12 = 30 bit → 2³⁰ = 1 GB fizikai címtér. Ez az Intel IA-32 szegmens- és lapozóegység működésének leegyszerűsített képe: a szegmensből lineáris cím lesz, majd a lapozás (kétszintű laptábla) fizikai címet ad.
>
> A háromlépcsős számítás a legtöbb táblahozzáférést igényli (szegmenstábla + katalógus + laptábla = 3 extra memóriahozzáférés), ezért a **TLB** itt a legfontosabb.

### Gyors összefoglaló

- Szegmens: változó méretű, a programozó számára látható logikai egység, külön címtartománnyal; kód- és adatmegosztást segít.
- Megvalósítás: cserével (külső elaprózódás → összepréselés) vagy lapozással.
- Elhelyezés: first fit, next fit, best fit, worst fit.
- Címszámítás: szegmensregiszter (bázis + eltolás); kétlépcsős: szegmenstábla + laptábla; háromlépcsős: szegmenstábla + lapkatalógus + laptáblázat.

---

## 4. tétel: A számítógépekben alkalmazott tárhierarchia. A tárak jellemzői és osztályozási szempontjai

### A tárhierarchia

A számítógépes rendszerben lényegi kérdés a **processzor adatokkal történő ellátása**. A tárolókat **kapacitásukkal, hozzáférési idejükkel, az egységnyi mennyiségű adat tárolásának költségével** és **megbízhatóságukkal** jellemezhetjük. Mivel ezek a tényezők egymással **feloldhatatlan ellentétben** állnak, kialakul a **tárhierarchia**.

<p align="center"><img src="figs/p02.png" width="440" alt="A Neumann-típusú számítógép általános felépítése: CPU (CU, ALU, regiszterek), operatív tár, I/O eszközök, buszrendszer"><br><em>A Neumann-típusú számítógép általános felépítése: CPU (CU, ALU, regiszterek), operatív tár, I/O eszközök, buszrendszer</em></p>

<p align="center"><img src="figs/p03.png" width="520" alt="A tárhierarchia piramisa: kapacitás-nagyságrend és elérési idő szintenként"><br><em>A tárhierarchia piramisa: kapacitás-nagyságrend és elérési idő szintenként</em></p>

| Szint | Kapacitás nagyságrend | Elérési idő |
| --- | --- | --- |
| Regiszter | byte | 10–20 · 10⁻⁹ s |
| Cache | MByte | 20–40 · 10⁻⁹ s |
| Operatív tár | GB | 20–100 · 10⁻⁹ s |
| Háttértár | TB | 10 · 10⁻³ s |
| Szalagos tároló / optikai lemez | TB | 300–500 · 10⁻³ s |

> **Ellenőrizendő a diákban**
>
> A diák a regiszterek elérési idejét 10–20 ns-nak adják meg; a mai processzorokban a regiszterelérés tipikusan 1 ns alatti (egy órajel). Az arányok (a szintek közti nagyságrendi különbség) a lényegesek.

### A tárhierarchia szintjei

- **Archiváló eszközök:** nagy mennyiségű adat **hosszú távú tárolása alacsony költséggel**. Mivel az adatok írása sorosan történik, használható **szalagos tároló (streamer)** is.
- **Háttértárak:** az adatokat a számítógép kikapcsolása után is megőrzik. Biztosítaniuk kell a gép működése közben az adatok megfelelő ütemben történő áttöltését az operatív tárba. Lehetnek **mágneses lemezegységek (HDD)** vagy **SSD** (Solid State Drive).
- **Operatív tár és regisztertár:** a CPU számára **közvetlenül elérhető**. Az operatív tár kapacitása lényegesen nagyobb, mint a regisztertáré. Leggyakrabban a processzor lapkáján kívül helyezkedik el, de a mobil eszközök megjelenésével kezd elterjedni a **PoP (Package-on-Package)** és az **in-Package** technológia.
- **Regiszterek:** a processzor lapkáján találhatók. A CPU tervezője törekszik minél nagyobb regisztertér létrehozására, mert ezzel **csökkenthető a CPU és az operatív tár közötti adatforgalom**.
- **Gyorsító (cache) tárak:** ennek gyorsítására vezették be őket; a felhasználó és a processzor számára **transzparensek**, a processzor a gyorsító tárat memóriatérnek látja. Elhelyezkedhet a CPU magban vagy azon kívül a lapkán; korábban a chipsetben vagy azon kívül is, ma már ez nem jellemző.

<p align="center"><img src="figs/p05.png" width="360" alt="A CPU lapkája és a memória elhelyezése: PoP / in-Package technológia (a diák szerint; Sima)"><br><em>A CPU lapkája és a memória elhelyezése: PoP / in-Package technológia (a diák szerint; Sima)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Miért hierarchia?** Nincs olyan tároló, amely egyszerre gyors, nagy és olcsó. A hierarchia a **lokalitási elvre** épít: ami most kell, nagy valószínűséggel közel van ahhoz, amit az előbb használtunk (időbeli lokalitás), vagy a szomszédos címen van (térbeli lokalitás). Ezért a gyors, kis tárban tartjuk a gyakran használt részt, így az átlagos elérési idő a gyors szint közelében marad, az átlagos költség pedig az olcsó szint közelében.
>
> **Gyakorlati példa:** egy PC-ben regiszter → L1/L2/L3 cache → DRAM operatív tár → SSD/HDD → archív (szalag, optikai lemez, felhő).

### Tárolási alapfogalmak

- Az adat legkisebb tárolási egysége a **bit** (0 vagy 1).
- A fizikailag egységként kezelhető legkisebb memóriaterület a **rekesz (location, cell)**, kapacitása leggyakrabban **1 byte = 8 bit**.
- A műveletvégzés során a számok ábrázolására 1 byte nem elegendő, ezért egy egységként **2–4–8 byte**-ot használ a processzor: ez a **szó**. A szó az adatnak nem fizikai, hanem **logikai** mértékegysége.
- **Bájtsorrend:** **nagy endián** – a bájtok sorrendje egy szóban megegyezik a címsorrenddel; **kis endián** – a bájtok sorrendje fordított.
- Minden rekesz **önálló és egyedi címmel** rendelkezik, amelyet szigorúan növekvő sorrendben rendelnek a tárhoz.
- A processzor **címezhető tártartományát a címvezetékek száma határozza meg**; a tárkezelés lehet **valós** vagy **virtuális**.

### Alapvető tárjellemzők

- **tárkapacitás** [bit vagy byte],
- **szószélesség:** egy tárművelettel elérhető bitek száma,
- **tárhozzáférési idő (t_acc):** az információkéréstől az adat megjelenéséig eltelt idő,
- **ciklusidő (t_c):** két azonos tárművelet között eltelt idő,
- **felvett teljesítmény** [W],
- **átviteli sebesség:** egységnyi idő alatt írható vagy olvasható bitek száma,
- **költséghatékonyság:** ár/bit,
- **megbízhatóság:** MTBF, rendelkezésre állás.

<p align="center"><img src="figs/p09.png" width="340" alt="A hozzáférési idő (t_acc) és a ciklusidő (t_c) értelmezése olvasási műveletnél"><br><em>A hozzáférési idő (t_acc) és a ciklusidő (t_c) értelmezése olvasási műveletnél</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A ciklusidő általában **hosszabb**, mint a hozzáférési idő, mert olvasás után a tárnak (pl. DRAM-nál visszaírás, SRAM-nál felkészülés) még regenerálódnia kell, mielőtt új művelet indulhat. **MTBF** = Mean Time Between Failures, a hibák közötti átlagos idő.

### A tárak osztályozása

| Szempont | Csoportok |
| --- | --- |
| **Alkalmazás szerint** | operatív tár; háttértár; speciális tár (puffer tárolók) |
| **Hozzáférés módja szerint** | közvetlen; soros; asszociatív (tartalom szerinti) |
| **Funkciója szerint** | írható/olvasható; csak olvasható |
| **A tápfeszültség kikapcsolása után** | felejtő; nem felejtő |
| **Tárolási elv szerint** | félvezető; mágneses; optikai |
| **Törlés szempontjából** | nem törölhető; törölhető: dinamikus (működés közben törölhető), statikus (működés közben nem törölhető) |

A **memóriamodulok** fizikai kiképzése is fejlődött: DIL, SIMM, DIMM, majd LPDDR, CUDIMM (Clocked, Unbuffered DDR5 DIMM) és LPCAMM2 modulok (a diák képekkel mutatják be őket, ferritgyűrűs RAM-modullal és SD-kártyákkal együtt).

### Gyors összefoglaló

- Tárhierarchia: regiszter → cache → operatív tár → háttértár → archív tár: balról jobbra nő a kapacitás és az elérési idő, csökken az ár/bit.
- Jellemzők: kapacitás, szószélesség, hozzáférési idő, ciklusidő, teljesítmény, átviteli sebesség, ár/bit, megbízhatóság.
- Osztályozás: alkalmazás, hozzáférés módja, funkció, felejtés, tárolási elv, törlés.

---

## 5. tétel: A félvezető tárak általános jellemzői, osztályozása, tipikus alkalmazási területei. Nem felejtő tárak. A RAM-ok típusai, vezérlőjelei

### A félvezető tárak általános jellemzői

- **mátrix szervezésűek**,
- **modulrendszerűek**,
- **nagy működési sebesség**,
- **kis méret**,
- **nincs benne mechanikus alkatrész**,
- **csekély teljesítményfelvétel**,
- **tömeges gyártás**,
- **kedvező ár**.

### A félvezető tárak osztályozása

<p align="center"><img src="figs/p11.png" width="440" alt="A félvezető tárak osztályozása: közvetlenül címezhető / tartalommal címezhető / blokkosan hozzáférhető; felejtő / nem felejtő; statikus / dinamikus"><br><em>A félvezető tárak osztályozása: közvetlenül címezhető / tartalommal címezhető / blokkosan hozzáférhető; felejtő / nem felejtő; statikus / dinamikus</em></p>

- **Hozzáférés szerint:** közvetlenül címezhető, tartalommal címezhető (asszociatív), blokkosan hozzáférhető.
- **Tápfeszültség nélkül:** felejtő (RAM), nem felejtő (ROM-család, Flash).
- **A felejtő tárak:** statikus (SRAM) és dinamikus (DRAM).

### Típusok és tipikus alkalmazási területeik

| Típus | Funkció | Törlés | Tápfeszültség nélkül | Tipikus alkalmazás |
| --- | --- | --- | --- | --- |
| **SRAM** | Olvasás/írás | Elektromos | Felejt | 2-es szintű gyorsítótár |
| **DRAM** | Olvasás/írás | Elektromos | Felejt | Operatív tár |
| **ROM** | Olvasás | Nem törölhető | Nem felejt | Fix programtár nagysorozatú berendezésekben |
| **PROM** | Olvasás | Nem törölhető | Nem felejt | Fix programtár kissorozatú berendezésekben |
| **EPROM** | Olvasás | UV fény | Nem felejt | Prototípusok |
| **EEPROM** | Olvasás | Elektromos | Nem felejt | Prototípusok |
| **Flash** | Olvasás/írás | Elektromos | Nem felejt | Cserélhető tár digitális eszközökhöz, SSD |

### Nem felejtő tárak

- **ROM (Read Only Memory):** programozása a gyártás során történik **fotómaszkos** eljárással. A maszk készítése drága, de nagy sorozatú gyártásnál költséghatékony. Tartalma **nem változtatható**.
- **PROM (Programmable ROM):** **egyszer programozható** elektromos úton, az adatmezőben a sorok és az oszlopok közötti kapcsolatok **kiégetésével**.
- **EPROM (Erasable PROM):** kvarcüveg ablakon át **ultraibolya fénnyel** az információtartalom törölhető úgy, hogy az összes bitet 1-re állítjuk. Prototípusoknál gazdaságosabb, mint a PROM; belső felépítése hasonlít az SRAM-hoz.
- **EEPROM (Electrical EPROM):** **impulzusokkal törölhető**, nincs szükség a tok kiszerelésére. Kapacitása az EPROM 1/64 része és kétszeres a hozzáférési ideje.
- **Flash memory:** **blokktörlést és újraírást** alkalmaz; megközelítően **10 ezer törlést** bírnak ki.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A Flash az EEPROM továbbfejlesztése: blokkonként törölhető, ezért olcsó és nagy kapacitású (SSD, pendrive, memóriakártya). A korlátozott törlésszám miatt a vezérlő **kopáskiegyenlítést (wear levelling)** végez.

### A RAM-ok típusai: SRAM és DRAM

A RAM (Random Access Memory) írható-olvasható, felejtő tár. Két alaptípusa a statikus és a dinamikus RAM; különbségük a tárolócella felépítésében van.

<p align="center"><img src="figs/p15.png" width="620" alt="A tárolócella megvalósítása: SRAM D-tároló (két inverteres cella) és DRAM töltéscsatolt tárolócella (kondenzátor; Tanenbaum)"><br><em>A tárolócella megvalósítása: SRAM D-tároló (két inverteres cella) és DRAM töltéscsatolt tárolócella (kondenzátor; Tanenbaum)</em></p>

**SRAM (Static RAM):**

- tartalmát a **tápfeszültség megszűnéséig megtartja** (nem kell frissíteni),
- **kis hozzáférési idő (15 ns)**,
- **drága**,
- real-time mikrokontrolleres rendszerekben jól használható, mert nem kell frissíteni,
- **harmadik szintű gyorsító tárnak is alkalmas**,
- a tároló cellát **D-tárolókkal** (flip-flop) valósítják meg, ami **nagy helyet foglal** a memórialapkán.

**DRAM (Dynamic RAM):**

- a **C kondenzátor töltés formájában** tárolja az adatot,
- tartalmát a kondenzátor **lassú kisülése** miatt elveszíti, ezért **frissíteni (refresh)** kell,
- **nagy kapacitású**,
- hozzáférési ideje **nagyobb**, mint a statikus RAM-é,
- **olcsóbb**, mint az azonos kapacitású SRAM,
- **olvasáskor a kondenzátor kisül**, eredeti tartalmát vissza kell írni; a C kis kapacitású és nem ideális, hamar elveszti a töltést, ezért rendszeresen frissíteni kell.

**SRAM-cella működése:** olvasáskor a **WL (word line)**-ra logikai 1 kerül; a bit értéke a **BL (bit line)**-ra, a negáltja a **BL̄**-ra; az érzékelő erősítők a BL és BL̄ **különbségét** figyelik. Íráskor a BL-t és BL̄-t a tárolni kívánt bit értékre **kényszerítjük**, a WL-re logikai 1 kerül, és a kényszerítés erősebb, mint az inverterek.

<p align="center"><img src="figs/p17a.png" width="300" alt="Olvasási ciklus egy várakozási (WAIT) állapottal és az időzítési paraméterek (Tanenbaum)"><br><em>Olvasási ciklus egy várakozási (WAIT) állapottal és az időzítési paraméterek (Tanenbaum)</em></p>

<p align="center"><img src="figs/p18a.png" width="420" alt="DRAM olvasási ciklus (READ CYCLE) időzítése (Tanenbaum)"><br><em>DRAM olvasási ciklus (READ CYCLE) időzítése (Tanenbaum)</em></p>

### A RAM-ok vezérlőjelei

| Jel | Jelentése |
| --- | --- |
| **CS** (Chip Select) | memóriamodulok kiválasztása, címszelektálás (a tároló lapka engedélyezése a memória bővítése céljából) |
| **WE** (Write Enable) / **RD** | adatok írásának/olvasásának kiválasztása, az adatátvitel irányának meghatározása |
| **OE** (Output Enable) | kimenet engedélyezése; tiltott állapotban a lapka **leválasztódik a buszról** (tri-state kimenet) |
| **RAS** (Row Address Strobe) | sorcím engedélyezése (DRAM) |
| **CAS** (Column Address Strobe) | oszlopcím engedélyezése (DRAM) |

<p align="center"><img src="figs/p16a.png" width="320" alt="SRAM (512K × 8, bájtszervezésű) és DRAM (4096K × 1, bitszervezésű) memórialapka kivezetései: A0–A18, D0–D7, CS, WE, OE, illetve RAS, CAS (Tanenbaum)"><br><em>SRAM (512K × 8, bájtszervezésű) és DRAM (4096K × 1, bitszervezésű) memórialapka kivezetései: A0–A18, D0–D7, CS, WE, OE, illetve RAS, CAS (Tanenbaum)</em></p>

Az SRAM jellemzően **bájtszervezésű** (pl. 512K × 8, 4 Mbit), a DRAM **bitszervezésű** (pl. 4096K × 1, 4 Mbit). A DRAM-ok moduljait (pl. a **32 MB-os SIMM** modul) a lapkák összefűzésével állítják elő.

<p align="center"><img src="figs/p16b.png" width="380" alt="32 MB-os SIMM memóriamodul: memórialapkák és csatlakozó (Tanenbaum)"><br><em>32 MB-os SIMM memóriamodul: memórialapkák és csatlakozó (Tanenbaum)</em></p>

### Gyors összefoglaló

- Félvezető tárak: mátrix szervezés, gyors, kis méret, nincs mozgó alkatrész, olcsó tömeggyártás.
- Nem felejtő: ROM (maszk), PROM (egyszer), EPROM (UV törlés), EEPROM (elektromos), Flash (blokktörlés, ~10 000 törlés).
- RAM: SRAM (D-tároló, gyors, drága, nem frissítendő, cache) és DRAM (kondenzátor, frissítendő, nagy kapacitás, operatív tár).
- Vezérlőjelek: CS, WE/RD, OE; DRAM-nál RAS és CAS.

---

## 6. tétel: A gyorsítótárak fogalma, elve, értékelése: cache-hit és cache-miss. Osztályozás elhelyezkedés és tárolt információ szerint. Betöltési és aktualizálási algoritmusok

### A gyorsítótár fogalma és célja

A számítógépes rendszer különböző egységeinek fejlődése **eltérő**, ezért közöttük nő a teljesítménykülönbség (gap): a diagram szerint a CPU teljesítménye évente kb. **+50%**, a RAM-é **+20%**, a HDD-é **+10%** nő. Ezt a problémát az egységek között alkalmazott **gyorsító tárakkal**, illetve a **virtuális tárkezelés** bevezetésével lehet megoldani.

<p align="center"><img src="figs/p30.png" width="380" alt="A számítógép egységeinek teljesítménynövekedése: CPU +50%/év, RAM +20%/év, HDD +10%/év"><br><em>A számítógép egységeinek teljesítménynövekedése: CPU +50%/év, RAM +20%/év, HDD +10%/év</em></p>

**Gyorsítótár (cache):** utasítások és adatok átmeneti tárolására szolgáló, **gyors működésű**, a **felhasználó számára nem elérhető** tár. **Cél** az adatforgalom gyorsítása:

- az **operatív tár és a háttértár** között,
- a **CPU és az operatív tár** között.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A cache a **lokalitási elvre** épül: a processzor az utasításokat és adatokat gyakran újra felhasználja (időbeli lokalitás), és a közeli címeket is használja (térbeli lokalitás). Ezért érdemes az operatív tár egy kis részét (blokkját) a gyors cache-ben tartani, és az adatátvitel a cache és a memória között ezért **mindig blokkos** (cache sor).

### Osztályozás

<p align="center"><img src="figs/p31.png" width="340" alt="A gyorsítótár elhelyezése: háttértár és operatív tár között; leválasztó (look-through) és mellérendelt (look-aside) kapcsolás CPU és operatív tár között"><br><em>A gyorsítótár elhelyezése: háttértár és operatív tár között; leválasztó (look-through) és mellérendelt (look-aside) kapcsolás CPU és operatív tár között</em></p>

**Az adatforgalom helye szerint:**

- operatív tár és háttértár között,
- CPU és operatív tár között: **leválasztó (look-through)** vagy **mellérendelt (look-aside)** megoldás.

**Elhelyezkedés szerint:**

- a **processzormagon belül** (privát),
- a processzormagon kívül (**megosztott, shared**).

**Tárolt információ szerint:**

- **csak adat**,
- **csak utasítások**,
- **adat és utasítások együtt**.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Look-through (leválasztó):** a CPU és a memória közé sorosan kerül a cache; a CPU csak a cache-sel áll kapcsolatban, a memóriát csak miss esetén éri el a cache. **Look-aside (mellérendelt):** a cache a rendszersínen a memóriával párhuzamosan van; a CPU egyszerre kéri a cache-t és a memóriát, hit esetén a memóriakérés megszakad. A look-through gyorsabb hit esetén és kíméli a buszt, de miss esetén lassabb; a look-aside egyszerűbb, miss esetén gyorsabb.

### Értékelés: cache-hit és cache-miss

A hatékonyságot a **találati arány (cache hit rate)** jellemzi, amit meghatároz a **cache mérete** és **szervezési módja**:

**h = találatok száma / összes tárhozfordulás száma**

A **találati hiba aránya (cache miss)**: **(1 − h) = max. 10%**.

<p align="center"><img src="figs/p34.png" width="380" alt="Adatmozgatás cache-hit és cache-miss esetén (CPU, cache tag- és adatrésze, címdekódoló, operatív tár)"><br><em>Adatmozgatás cache-hit és cache-miss esetén (CPU, cache tag- és adatrésze, címdekódoló, operatív tár)</em></p>

**Átlagos hozzáférési idő:**

**t_a = h · t_c + (1 − h) · t_miss**

ahol **t_c** a cache elérési ideje (≈ 25 ns), **t_miss** a blokk betöltési ideje a tárból (≈ 260 ns).

**Példa:** h = 0,95 esetén t_a = 0,95 · 25 + 0,05 · 260 = 23,75 + 13 = **36,75 ns**.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Cache-hit:** a keresett adat a cache-ben van, a CPU a cache-ből kapja (gyors). **Cache-miss:** az adat nincs a cache-ben, ezért a **teljes blokkot** be kell tölteni az operatív tárból a cache-be (ez az eltérés a hosszú t_miss), és csak utána (vagy ezzel párhuzamosan) kapja meg a CPU. A példa megmutatja, hogy már 5% hiba is jelentősen (kb. 47%-kal) rontja az átlagos elérési időt a tiszta cache-hithez (25 ns) képest, ezért fontos a magas találati arány.

### Betöltési algoritmusok (tartalom betöltése)

- **Aktuális igény felmerülésekor (demand fetching):** a keresett adat nincs a cache-ben, a blokk a cache-be töltődik. Párhuzamosan a processzor is megkapja az adatot. **Leggyakrabban alkalmazott eljárás.**
- **Következő blokk előkészítése (prefetching):** automatikusan előkészíti az olvasott után következő blokkot (**kis blokkméretek esetén** célszerű alkalmazni).
- **Szelektív előkészítés (selective fetching):** az írható adatokat a memóriában tartjuk, a cache-be csak olyan adatok kerülnek, amelyeket nem kell módosítani (bonyolult alkalmazni).

### Aktualizálási algoritmusok

**Adategyezőség (cache koherencia) biztosítása:** garantálni kell, hogy a processzor mindig **aktuális adattartalomhoz** fér hozzá. Három módszer: **azonnali átírás (write through)**, **visszaírás (write back)**, **egyszeri átírás (write once)**. Egyes processzorok esetén (PowerPC 601, i486) szoftver úton választható az átírásos vagy visszaírásos módszer egyike.

**Azonnali átírás (write through)**

A módosított byte **azonnal beírásra kerül az operatív tárba**, függetlenül attól, hogy a blokk a cache-ben van-e. Az átírás gyorsítható **1–2 blokkos puffer** használatával, amelyben sorban állnak a memóriába írandó byte-ok (**buffered write through**).

- **cache-hit esetén** a cache tartalma is aktualizálódik (write-hit);
- **cache-miss esetén:**
  - az átírást követi egy olvasási kísérlet (read-miss), amelynek eredményeként a blokk betöltődik a cache-be; a blokk betöltése után aktualizálja a cache-t és a memóriát is (**write through with write allocation**);
  - az átírást nem követi betöltés (**posted write through**). **Leggyakrabban ezt a módszert alkalmazzák.**

**Visszaírás (write back)**

- **cache-hit esetén** csak a cache tartalmát aktualizálja, az operatív tár tartalmát csak a **blokk cseréjekor** módosítja;
- **cache-miss esetén** csak az operatív tár tartalmát aktualizálja, vagy a blokkot beolvassa, utána aktualizálja, a visszaírás az operatív tárba csak a blokk cseréjekor történik (ez a gyakrabban alkalmazott eljárás).

**Hátránya:** a cache és az operatív tár tartalma **nem mindig egyezik meg**. **Előnye:** az átírás elmaradása miatt a működés gyorsabb, és **csökken a busz terheltsége**.

**Egyszeri átírás (write once)**

A módosított byte **első cache-be írásakor** az operatív tár tartalmát is módosítja a processzor, majd a továbbiakban már **csak a cache-ben** aktualizálja a tartalmat. Az operatív tár aktualizálása csak a blokk cseréjekor történik. **Előnye:** a busz terhelése kisebb, mint az átírásos módszernél; az operatív tár aktualizálási gyakorisága is megfelelő, gyakoribb, mint a visszaírásos módszernél.

| Módszer | Mikor kerül az adat a memóriába? | Előny | Hátrány |
| --- | --- | --- | --- |
| Write through | azonnal, minden íráskor | a memória mindig friss, egyszerű koherencia | nagy buszterhelés |
| Write back | csak a blokk cseréjekor | gyors, kisebb buszterhelés | a memória nem mindig friss |
| Write once | az első íráskor, utána csak csere esetén | kisebb buszterhelés, a memória gyakrabban friss | bonyolultabb |

### Gyors összefoglaló

- Cache: gyors, felhasználó számára nem látható tár, a CPU és az operatív tár közötti sebességkülönbség áthidalására; blokkos átvitel.
- Osztályozás: elhelyezés (privát / megosztott), kapcsolás (look-through / look-aside), tartalom (adat / utasítás / vegyes).
- Hatékonyság: h = találat / összes hozzáférés; t_a = h·t_c + (1−h)·t_miss.
- Betöltés: demand fetching (leggyakoribb), prefetching, selective fetching.
- Aktualizálás: write through, write back, write once.

---

## 7. tétel: A gyorsítótárak főbb paraméterei és fejlődésük. Többszintű gyorsítótárak. Cache koherencia fogalma. Helyettesítési algoritmusok

### A gyorsítótárak főbb paraméterei

- **cache kapacitás:** az elhelyezkedéstől és típustól függően általában **8 kB – 2 MB**,
- **blokkméret:** az operatív tár és a cache tár között egy egységben mozgatott adatmennyiség, **32 byte – 1 KB** (utasításoknál nagyobb, adatok esetében kisebb),
- **sorméret:** egy összehasonlítással kijelölhető adatmennyiség (általában a blokkal megegyező vagy annál kisebb),
- **helyettesítési algoritmus (replacement policy):** új blokk betöltésekor a kicserélhető blokk meghatározásának algoritmusa,
- **adat-aktualizálási módszer (write strategy):** a módosítandó adatok cache tárba és az operatív tárba írásának módszere,
- **adategyezőség biztosítása (coherency mechanism):** az operatív tár és a cache tár tartalmának egyezőségét biztosító módszer.

### Többszintű gyorsítótárak és fejlődésük

<p align="center"><img src="figs/p32.png" width="460" alt="Többszintű gyorsítótár-szervezés: processzorlapka (osztott L1 utasítás- és adat-cache, L2 cache), lapkán kívüli L3 cache, operatív tár (Tanenbaum)"><br><em>Többszintű gyorsítótár-szervezés: processzorlapka (osztott L1 utasítás- és adat-cache, L2 cache), lapkán kívüli L3 cache, operatív tár (Tanenbaum)</em></p>

- **1. szintű gyorsítótár (L1):** **szétválasztott** gyorsítótár: **L1-I** az utasításokat, **L1-D** az adatokat tárolja. A processzormagban helyezkedik el, mérete **16–64 KB**.
- **2. szintű gyorsítótár (L2):** a processzormagban vagy a lapkán található, általában **egyesített** (adatokat és utasításokat is tartalmaz). Jellemző mérete **512 KB – 1 MB**.
- **3. szintű gyorsítótár (L3):** a processzor lapkán vagy a chipsetben található, néhány MB **SRAM**-ot tartalmaz.
- **Inklúzió:** az **L1 teljes tartalma benne van az L2-ben**, és az **L2 teljes tartalma megtalálható az L3-ban**.

<p align="center"><img src="figs/p33.png" width="520" alt="Az Intel Meteor Lake processzor lapkájának elrendezése: a gyorsítótárak a lapka jelentős részét foglalják el (Sima)"><br><em>Az Intel Meteor Lake processzor lapkájának elrendezése: a gyorsítótárak a lapka jelentős részét foglalják el (Sima)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Fejlődés:** kezdetben a cache a processzoron kívül (alaplapon vagy a chipsetben) helyezkedett el, majd egyre több szint került a processzorlapkára, végül magába a processzormagba. A mai többmagos processzorokon a magonként privát L1 és L2 mellett a **megosztott L3** (LLC) szolgál a magok közötti adatmegosztásra. Az L3 mérete a mai processzorokban sok MB, az L1/L2 mérete is nőtt a diákon megadott tartományokhoz képest.
>
> **Miért több szint?** A kis L1 nagyon gyors (1–4 órajel), de gyakran téved; az L2 nagyobb és lassabb, az L3 még nagyobb. Így az L1-et elkerülők többsége az L2-ben talál adatot, és csak kevés hozzáférés jut el a lassú operatív tárig.

### Cache koherencia

**Cache koherencia:** a cache tár és az operatív tár megfeleltetett részei **tartalmának az egyezősége**.

**Probléma:**

- a processzor olyan beírási módszert alkalmaz, amely **csak időnként aktualizálja az operatív tár tartalmát**;
- az operatív tárat közben **más egység is olvashatja/módosíthatja**, pl. **DMA-n keresztül lebonyolított I/O művelet** során.

**Megoldások:**

- a buszon megjelenő címek ellenőrzése: **szaglászó cache (snooping cache)**,
- az adatátviteli művelet lebonyolítása a cache-en keresztül (**I/O through cache**),
- **többkapus cache tár** alkalmazása,
- **lapváltás** virtuális lapkezelésnél.

<p align="center"><img src="figs/p47.png" width="360" alt="Cache és DMA: az operatív tárat a DMA is módosíthatja, ezért a cache és a memória tartalma eltérhet (adategyezőség)"><br><em>Cache és DMA: az operatív tárat a DMA is módosíthatja, ezért a cache és a memória tartalma eltérhet (adategyezőség)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A **szaglászó (snooping)** cache figyeli a rendszersínt: ha egy másik busz-master (DMA, másik processzor) olyan címre ír, amely a saját cache-ében is megvan, akkor a saját példányt érvényteleníti (vagy frissíti). Többmagos rendszerekben ez a MESI-szerű koherenciaprotokollok alapja (a „Párhuzamos rendszerek” fejezetben).

### Helyettesítési algoritmusok

A gyorsítótárak hatékonyságát a hozzáférési idő mellett az határozza meg, **minél ritkábban kell a tartalmát cserélni**. Ez függ a cache kapacitásától és az alkalmazott helyettesítési stratégiától. A gyorsítótáraknál és a virtuális címzésű táraknál **hasonló helyettesítési eljárásokat** alkalmaznak:

- **Véletlenszerű (random):** a cserélendő blokkot egy **véletlenszám-generátor** által szolgáltatott sorszám jelöli ki (a rendszeróráját használják). Egyszerű eljárás, **leghatékonyabban a teljesen asszociatív** cache tárak esetében. Hátránya, hogy nem veszi figyelembe a blokkok tényleges használati gyakoriságát.
- **FIFO (first in first out):** a **legrégebben betöltött** blokkot cseréli ki. Egy **számlálóval** valósítják meg, amelynek tartalma a cserélendő blokkra mutat. Csoport-asszociatív tár esetén minden csoporthoz tartozik egy számláló. Egyszerű és olcsó megoldás, viszont nem garantált, hogy a legrégebben betöltött blokk a legkevésbé használt.
- **Legkevésbé használt (LFU, least frequently used):** a blokkok cseréjéhez **nyilvántartást kell vezetni** a blokkok használatáról.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A gyakorlatban gyakori még az **LRU (legrégebben használt)** eljárás, amely a lokalitási elv alapján azt a blokkot cseréli, amelyet a legrégebben használtak (a 2. tételben a „legrégebbi, nem használt” néven szerepel). A közvetlen leképezésű cache-nél nincs szükség helyettesítési algoritmusra, mert minden blokknak csak egy lehetséges helye van (ld. 11. tétel).

### Gyors összefoglaló

- Paraméterek: kapacitás (8 KB – 2 MB), blokkméret (32 B – 1 KB), sorméret, helyettesítési algoritmus, aktualizálási módszer, koherenciamechanizmus.
- L1 (osztott I/D, 16–64 KB), L2 (egyesített, 512 KB – 1 MB), L3 (néhány MB, SRAM); inklúzió L1 ⊂ L2 ⊂ L3.
- Koherencia: a cache és a memória tartalmának egyezése; megoldások: snooping, I/O through cache, többkapus cache, lapváltás.
- Helyettesítés: véletlen, FIFO, LFU (illetve LRU).

---

## 8. tétel: Az asszociatív tárak jellemzői, belső felépítése és alkalmazási területei

### Jellemzői

Az asszociatív tár (**CAM – Content Addressable Memory**) **tartalom szerint címezhető** tár: nem címmel, hanem a **keresett adat (kulcs)** egy részével érjük el a tartalmat, és a tár **egyszerre, párhuzamosan** hasonlítja össze a kulcsot az összes tárolt szóval.

### Belső felépítése

<p align="center"><img src="figs/p36.png" width="600" alt="Az asszociatív tár felépítése: kulcsregiszter, maszkregiszter, asszociatív tömb, találati regiszter, találati kiválasztó áramkör, kimeneti regiszter (Tanenbaum)"><br><em>Az asszociatív tár felépítése: kulcsregiszter, maszkregiszter, asszociatív tömb, találati regiszter, találati kiválasztó áramkör, kimeneti regiszter (Tanenbaum)</em></p>

Az ábra elemei:

- **Kulcsregiszter:** a keresett érték (a példában 1001).
- **Maszkregiszter:** megmondja, a kulcs mely bitjeit kell figyelembe venni az összehasonlításnál (a példában 1x0x: az „x” bitek nem számítanak).
- **Asszociatív tömb:** a tárolt szavak, a **dekóder** és az összehasonlító áramkörök.
- **Találati regiszter:** minden szóhoz egy bit, amely jelzi, hogy a szó egyezik-e a kulccsal (a példában több szó is egyezhet).
- **Találati kiválasztó áramkör:** több találat esetén kiválasztja az egyiket (vagy sorban adja ki őket).
- **Kimeneti regiszter:** a kiválasztott szó tartalma.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A cella felépítése bonyolultabb, mint a közönséges RAM-é: minden bitcellához **összehasonlító (XNOR) áramkör** tartozik, ezért az asszociatív tár **drága és nagy helyigényű**, kapacitása kicsi. Cserébe a keresés **egy lépésben** (konstans idő alatt) megtörténik, a szoftveres keresés (lineáris vagy bináris) helyett.

### Alkalmazási területei

Az asszociatív tárat **gyorsító tárak felépítésére** használják. (A cache tag-részének összehasonlítása a teljesen asszociatív és a csoport-asszociatív szervezésben ilyen asszociatív kereséssel történik, ld. 11. tétel.)

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Tipikus alkalmazások: **cache** (címke-összehasonlítás), a **TLB** (lapcímfordító gyorsító tár, ld. az 1. tétel: teljesen asszociatív vagy csoport-asszociatív szervezés), **hálózati útválasztók és kapcsolók** címtáblái (CAM, TCAM), adatbázis-gyorsítók, mintaillesztés.

### Gyors összefoglaló

- Asszociatív tár (CAM): tartalom szerint címezhető, párhuzamos keresés a kulcs és a maszk alapján.
- Felépítés: kulcs- és maszkregiszter, asszociatív tömb, találati regiszter, találatkiválasztó, kimeneti regiszter.
- Alkalmazás: gyorsító tárak (cache, TLB).

---

## 9. tétel: A DRAM-ok paraméterei és típusai (FPM, SD-RAM, DDR evolúció). DRAM-ok csatolása a processzorhoz. Frissítési módszerek. Az SRAM általános belső felépítése. Tárbővítési módszerek

### A DRAM belső felépítése és működése

<p align="center"><img src="figs/p19.png" width="460" alt="A DRAM belső felépítése: sor- és oszlopcím-puffer, sor- és oszlopdekóder, memóriamátrix, érzékelő erősítők, frissítési áramkörök, RAS/CAS vezérlés"><br><em>A DRAM belső felépítése: sor- és oszlopcím-puffer, sor- és oszlopdekóder, memóriamátrix, érzékelő erősítők, frissítési áramkörök, RAS/CAS vezérlés</em></p>

**Olvasás:**

- A **sorcím a RAS jelre** beíródik a sorcím pufferbe, a **sor kiválasztásra** kerül.
- Az **oszlopcím a CAS jel hatására** kiválasztja a sor megfelelő bitjét, ami a kimenetre kerül.

**Írás:**

- A cella kiválasztása ugyanúgy történik, mint az olvasásnál, de a **bejövő adat beírásra kerül** a megfelelő cellába.
- A kimenet lezárva marad.

**Frissítés:**

- A **RAS jelre beírásra kerül a frissítési cím**, az **egész sort frissíti**.
- A kimenet lezárva marad.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A DRAM-ban a cím **multiplexelt**: ugyanazokon a vezetékeken először a sor-, majd az oszlopcím érkezik (RAS, majd CAS), ezért a címvezetékek száma a felére csökken. Olvasásnál a teljes sort betölti az érzékelő erősítők sora, ebből választja ki a CAS az adott bitet; a sor tartalma a kondenzátorok kisülése miatt **visszaírásra** kerül.

### Frissítési módszerek

A DRAM-ok frissítése történhet:

- **belső frissítésű** tárakban (a lapka maga végzi),
- **külső logikával** (ez lehet a processzor is, pl. Z80).

- **Distributed Refresh (elosztott):** a tárat adott időközönként (a diák szerint „2 s”-onként) **kiolvassa, majd visszaírja**; a frissítések egyenletesen oszlanak el.
- **Burst Refresh (blokkos):** adott ideig (a diák szerint „2 s”) **egy blokkot kiolvas és visszaír**; a frissítés egyszerre, tömbben történik, ez alatt a tár nem elérhető.
- **Synchronous (Hidden) Refresh (rejtett):** akkor frissít, **amikor a processzor nem használja a memóriát** (az utasításciklus olyan fázisaiban, amikor nincs memóriahozzáférés, pl. dekódolás vagy végrehajtás).

<p align="center"><img src="figs/p20.png" width="380" alt="A három frissítési módszer: elosztott, blokkos, rejtett (az utasításciklus fázisaiban)"><br><em>A három frissítési módszer: elosztott, blokkos, rejtett (az utasításciklus fázisaiban)</em></p>

> **Ellenőrizendő a diákban**
>
> A diák az elosztott és a blokkos frissítésnél „2 s”-ot írnak. A DRAM frissítési periódusa tipikusan néhány **ms** (jellemzően 64 ms alatt minden sort frissíteni kell), ezért a „2 s” valószínűleg „2 ms”. Az előadáson egyeztesd.

### Az SRAM általános belső felépítése

<p align="center"><img src="figs/p14.png" width="380" alt="Az SRAM belső felépítése: címdekóder, D-tárolók mátrixa (szavak), CS/RD/OE vezérlés, háromállapotú kimenet (Tanenbaum)"><br><em>Az SRAM belső felépítése: címdekóder, D-tárolók mátrixa (szavak), CS/RD/OE vezérlés, háromállapotú kimenet (Tanenbaum)</em></p>

**SRAM – Static Random Access Memory:** statikus közvetlen elérésű tár. Az egyes rekeszek a **cím dekódolásával** érhetők el. A rekeszek írása és olvasása **teljes szószélességben** történik.

- **CS** – a tároló lapka engedélyezésére szolgál a **memória bővítése** céljából,
- **OE** – a **tri-state-es kimenet** engedélyezését végzi a buszra csatlakozás miatt,
- **RD** – az adatátvitel irányát határozza meg.

Statikus RAM esetében a tároló cellát **D-tárolókkal** valósítják meg, ami **nagy helyet foglal** a memórialapkán.

### Tárbővítési módszerek

A memória kapacitását a **szószélesség** és a **szavak (címek) számának** növelésével bővíthetjük. A diák az **SN9483** típusú, **16×4 bites** memórialapkával mutatják be (A0–A3 cím, Din0–3 adatbemenet, Dout0–3 adatkimenet, CS, WE):

- **Szószélesség növelése (16×16 bites blokk):** négy 16×4 bites lapka **párhuzamosan** kapcsolva; a **cím (A0–3), a CS és a WE közös**, az adatvonalak különbözőek (Din0–3, Din4–7, Din8–11, Din12–15, hasonlóan a kimenetek), így 4 × 4 = 16 bites szó áll elő.
- **Címtér növelése (64×4 bites blokk):** négy 16×4 bites lapka; az **A0–A3** közös a lapkákon, a két felső címbit (**A4, A5**) egy **dekóderre (DEC)** kerül, amely az **MREQ** jel mellett a négy lapka **CS0–CS3** kiválasztó jelét állítja elő; az adatvonalak (Din0–3, Dout0–3) közösek, a WE közös.

<p align="center"><img src="figs/p21.png" width="600" alt="Tárbővítés: 16×16 bites memóriablokk (szószélesség-bővítés) és 64×4 bites memóriablokk (címtér-bővítés dekóderrel)"><br><em>Tárbővítés: 16×16 bites memóriablokk (szószélesség-bővítés) és 64×4 bites memóriablokk (címtér-bővítés dekóderrel)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Általánosan: ha 1 lapka N szó × M bit, akkor **szószélesség-bővítéssel** (k lapka egymás mellett, közös cím és CS) k·M bites szót kapunk; **címtér-bővítéssel** (k lapka, dekóder a felső címbitekre) k·N szavat. A kettő kombinálható mátrix elrendezésben. A **MREQ (memory request)** jel jelzi, hogy a címsín memóriacímet tartalmaz.

### A DRAM-ok típusai

#### Lapmódú működés (Fast Page Mode)

A **lapmódú működésnél** a RAS jelre kiválasztott **sorban** több oszlopot is elérünk egymás után: a sorcím egyszer kerül beírásra, utána csak az **oszlopcím (CAS)** változik. Ez gyorsabb, mint minden hozzáféréshez új sor- és oszlopcímet küldeni.

<p align="center"><img src="figs/p23.png" width="480" alt="Lapmódú működés: RAS egyszer, a CAS ismételten, a címek és adatok váltakozva"><br><em>Lapmódú működés: RAS egyszer, a CAS ismételten, a címek és adatok váltakozva</em></p>

A lapmódú működést **három ok korlátozza:**

- elértük a **lap (sor) végét**,
- nem címfolytonosan olvassuk a memóriát,
- **tárfrissítés** miatt ki kell lépni a lapmódból.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A tételsorban szereplő **FPM (Fast Page Mode)** DRAM a diák lapmódú működésének felel meg. A továbbfejlesztett változata az **EDO (Extended Data Out)** DRAM, amely a CAS lezárása után is érvényesen tartja az adatot, ezzel további gyorsítást ad; ezt váltotta fel az SDRAM.

#### Aszinkron és szinkron DRAM (SDRAM)

- **Aszinkron működésű DRAM:** a **címet és a szükséges vezérlőjeleket a processzor adja ki**, a működést ezek ütemezik. Az aszinkron DRAM-oknál a CPU-nak folyamatosan ellenőriznie kellett, hogy a memória készen áll-e a következő műveletre.
- **Szinkron működésű DRAM – SDRAM:** a **címet a processzor, a szükséges vezérlőjeleket a memóriavezérlő** adja ki, a működés a **processzor órajeléhez szinkronizált**. Az SDRAM esetében a memóriavezérlő **előre tudja, mikor érkezik a következő parancs**, és mikor kell adatot szolgáltatnia.

<p align="center"><img src="figs/p24a.png" width="420" alt="Aszinkron működésű DRAM időzítése (Érvényes cím, Adat, Írás, Kész jelek)"><br><em>Aszinkron működésű DRAM időzítése (Érvényes cím, Adat, Írás, Kész jelek)</em></p>

<p align="center"><img src="figs/p24b.png" width="460" alt="Szinkron működésű DRAM (SDRAM) időzítése: órajelhez kötött működés"><br><em>Szinkron működésű DRAM (SDRAM) időzítése: órajelhez kötött működés</em></p>

#### SDRAM – DDR – DDR2 – DDR3 evolúció

Az **SDRAM** technológia annyira sikeresnek bizonyult, hogy alapjául szolgált a későbbi generációknak, amelyek ma is a számítógépek gerincét képezik: a **DDR SDRAM (Double Data Rate SDRAM)** családnak.

- A **DDR SDRAM** az SDRAM alapjaira épülve, de az **órajel mindkét élén (felfutó és lefutó élén is)** adatot továbbítva **duplázta meg az effektív adatátviteli sebességet**.
- Ezt követte a **DDR2, DDR3, DDR4** és a legújabb **DDR5**, amelyek mind a szinkronizált működés elvét viszik tovább, további optimalizációkkal (pl. **előtöltés, belső buszszélesség növelése, feszültség csökkentése**) javítva a teljesítményt és az energiahatékonyságot.

<p align="center"><img src="figs/p25.png" width="420" alt="Az SDR, DDR, DDR2 és DDR3 SDRAM működése az órajelhez képest: a DDR az órajel mindkét élén továbbít adatot"><br><em>Az SDR, DDR, DDR2 és DDR3 SDRAM működése az órajelhez képest: a DDR az órajel mindkét élén továbbít adatot</em></p>

<p align="center"><img src="figs/p26.png" width="600" alt="A DRAM típusok fejlődése: adatátviteli sebesség (MT/s) az évek függvényében; a DDR3/DDR4 kb. 8 év alatt, a DDR5 és az LPDDR4x/5x kb. 4 év alatt duplázza a sebességet (Sima)"><br><em>A DRAM típusok fejlődése: adatátviteli sebesség (MT/s) az évek függvényében; a DDR3/DDR4 kb. 8 év alatt, a DDR5 és az LPDDR4x/5x kb. 4 év alatt duplázza a sebességet (Sima)</em></p>

#### Az SDRAM család paraméterei

- **Frekvencia:** a másodpercenkénti adatátviteli műveletek száma, amit **effektív adatátviteli sebességben (MT/s)** mérnek.
- **Késleltetés (latency):** az az idő, amely a **memóriavezérlő parancsának kiadása és az adatok processzor számára való elérhetősége** között eltelik.
- A specifikációkban gyakran látható **CAS késleltetés (CL)** értéke csak a **ciklusok számát** adja meg, nem azok időtartamát. **Valós késleltetés (ns) = ciklusidő (ns) × ciklusok száma (CL).**
- A **DDR5** modulok a DDR4 egyetlen 64 bites csatornája helyett **két független 32 bites alcsatornát** használnak, ami a sávszélesség hatékonyabb kihasználását teszi lehetővé. Ezenkívül a DDR5 modulokba **integrált on-die ECC** (hibaellenőrző kód) és **on-module PMIC** (Power Management IC) chipek javítják az adatintegritást és a feszültségszabályozás hatékonyságát, csökkentve az alaplap terhelését.

<p align="center"><img src="figs/p27.png" width="620" alt="Az SDR, DDR, DDR2, DDR3, DDR4 és DDR5 paraméterei: belső órajel, adat/órajel, adatátviteli sebesség, burst hossz, bankszám, feszültség"><br><em>Az SDR, DDR, DDR2, DDR3, DDR4 és DDR5 paraméterei: belső órajel, adat/órajel, adatátviteli sebesség, burst hossz, bankszám, feszültség</em></p>

| Paraméter | SDR | DDR | DDR2 | DDR3 | DDR4 | DDR5 |
| --- | --- | --- | --- | --- | --- | --- |
| Belső órajel | 66–133 MHz | 133–200 MHz | 100–200 MHz | 100–200 MHz | 200–533 MHz | 300–450 MHz |
| Adat/órajel | 1 | 2 | 4 | 8 | 8 | 8 |
| Adatátviteli sebesség (MB/s) | 528–1064 | 2128–3200 | 3200–6400 | 6400–12800 | 12800–34112 | 38400–57600 |
| Burst hossz | 1–8 | 2–8 | 4–8 | 8 | 8 | 16 |
| Bankszám | 2–4 | 2–4 | 4–8 | 8 | 16 | 32 |
| Feszültség | 3,3 V | 2,5 V | 1,8 V | 1,5 V | 1,2 V | 1,1 V |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Példa a valós késleltetésre:** DDR4-3200 (az óra 1600 MHz, a ciklusidő 0,625 ns), CL = 16: 0,625 ns × 16 = **10 ns**. Egy DDR5-6400 modul (3200 MHz, 0,3125 ns) CL = 32 értékkel ugyanennyi: 0,3125 × 32 = 10 ns, tehát a nagyobb CL szám nem feltétlenül rosszabb késleltetést jelent.
>
> **Átlapolt tár-hozzáférés (interleaving):** a memóriát több **bankra** osztják, és a bankok hozzáférési idejét átlapolják: míg az egyik bank a következő adatot készíti elő, a másik már szolgáltat. Így a tárhozzáférés átlagosan gyorsabb, mint egyetlen bank esetén.

<p align="center"><img src="figs/p22a.png" width="460" alt="Átlapolt tár-hozzáférés (interleaving): SYSCLK, A0–A23, ALE, MEMR, RAS, CAS, MA0–9, Dout jelek időzítése (Tanenbaum)"><br><em>Átlapolt tár-hozzáférés (interleaving): SYSCLK, A0–A23, ALE, MEMR, RAS, CAS, MA0–9, Dout jelek időzítése (Tanenbaum)</em></p>

<p align="center"><img src="figs/p22b.png" width="400" alt="Memóriabankok alkalmazása az átlapolt hozzáférésnél"><br><em>Memóriabankok alkalmazása az átlapolt hozzáférésnél</em></p>

### A DRAM-ok csatolása a processzorhoz

A DRAM-ot a **memóriavezérlő** köti a processzorhoz (a diákon a Memory Controller Hub, MCH). A vezérlő állítja elő a **RAS, CAS, WE** jeleket, a **sorcímet és az oszlopcímet** (címmultiplexelés), kezeli a **frissítést**, és az SDRAM-nál az órajelhez szinkronizált parancsokat adja ki. A DDR memóriák **csatornákon** (DDR channel) keresztül kapcsolódnak, a diák ábráján többprocesszoros rendszerekben is látható ez a csatolás.

<p align="center"><img src="figs/p28.png" width="620" alt="DRAM csatlakoztatása a processzorokhoz: memóriavezérlő (MCH), DDR csatornák, FB-DIMM, I/O hub"><br><em>DRAM csatlakoztatása a processzorokhoz: memóriavezérlő (MCH), DDR csatornák, FB-DIMM, I/O hub</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A korábbi PC-kben a memóriavezérlő a **chipsetben** (északi híd) volt, ma a processzorlapkán van integrálva (integrált memóriavezérlő). Így a CPU–DRAM kapcsolat rövidebb és gyorsabb. **Kétcsatornás (dual channel)** működésnél két 64 bites csatornán át dolgozik a processzor, ez megkétszerezi a sávszélességet.

### Gyors összefoglaló

- DRAM: sor- és oszlopcím (RAS/CAS), olvasás után visszaírás, frissítés (elosztott, blokkos, rejtett).
- Típusok: aszinkron DRAM → lapmódú (FPM) → SDRAM → DDR → DDR2/3/4/5; a DDR mindkét órajélélen visz át adatot; DDR5: 2×32 bites alcsatorna, on-die ECC, PMIC.
- Paraméterek: frekvencia (MT/s), késleltetés (CL × ciklusidő), sávszélesség, burst hossz, bankszám, feszültség.
- SRAM: D-tárolók mátrixa, CS/OE/RD; tárbővítés: szószélesség (párhuzamos lapkák) és címtér (dekóder + CS).

---

## 10. tétel: Tárvédelmi módszerek. Programok és adatok védelme. A hierarchikus védelmi szerkezet

### Tárvédelmi módszerek

Az **MMU feladata** a címkiszámítás mellett a **tárvédelem** is:

- a **memóriaterület védelme**, a címzések helyességének ellenőrzése,
- a **rendszerprogramok védelme** a felhasználó beavatkozásaitól,
- a **felhasználói taszkok egymástól elkülönítése**,
- a tárolt adatokhoz történő **hozzáférések ellenőrzése**.

### Programok és felhasználói feladatok védelme

- **Hierarchikus rendszer (ring protect system):** szintekre (gyűrűkre) épülő védelem.
- **Nem hierarchikus rendszer (capability based protect system):** minden taszkhoz egy **táblát** rendelnek, amely meghatározza a taszknak azon **engedélyezett műveleteit, amely más taszkokat is érintenek**. **Nincs hardver megvalósítása**, csak az operációs rendszer működteti.

### A hierarchikus védelmi szerkezet

<p align="center"><img src="figs/p62.png" width="360" alt="Hierarchikus védelem: a kernel (0. szint), a rendszerhívások, az osztott könyvtárak és az alkalmazói programok szintjei; védelem a szintek és a taszkok között"><br><em>Hierarchikus védelem: a kernel (0. szint), a rendszerhívások, az osztott könyvtárak és az alkalmazói programok szintjei; védelem a szintek és a taszkok között</em></p>

- A **legmagasabb védelmi szinttel az operációs rendszer** rendelkezik. A **legalacsonyabb védelmi szintje a felhasználói programoknak** van.
- A programok más rutinokat csak **a saját védelmi szintjükön vagy magasabb szinten** hívhatnak.
- Az alacsonyabb szinteket és az azonos szinten futó többi taszkot csak **védelmi kapukon** keresztül érhetik el.
- A feldolgozó programok adatokat csak a **saját szintjükön, illetve alacsonyabb védelmi szinteken** érhetnek el.
- A **szintek közötti védelmet az egyes szintek veremtárolója**, a **feladatok közötti védelmet az egyes feladatok saját leíró (descriptor) táblája** biztosítja.
- A hierarchikus rendszer **előnye a hardver megvalósítás**, és az ebből származó **gyorsaság**. Ezt alkalmazzák például az **Intel processzorok**.

### Az adatok védelme

Az MMU szabályozza a szegmensekhez, illetve lapokhoz történő **hozzáférési jogokat**:

- **olvasási jog (read access)**,
- **írási jog (write access)**,
- **végrehajtási jog (execute access)**: csak programot tartalmazó laphoz vagy szegmenshez rendelhető.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A hozzáférési jogokat a lap- illetve szegmenstábla bejegyzése tárolja (védelmi bitek). Ha a program olyan műveletet próbál végezni, amelyre nincs joga (pl. írás csak olvasható lapra, vagy végrehajtás adatterületről), az MMU **védelmi kivételt** vált ki, és az operációs rendszer kezeli. A „végrehajtási jog” megakadályozza, hogy az adatterületre bevitt kódot futtassák (NX/DEP védelem).
>
> Intel processzorokon a védelmi gyűrűk 0–3 szintűek: a 0. szint a kernel, a 3. szint az alkalmazások; az ábra szintjei (0. kernel, 1. rendszerhívások, 2. osztott könyvtárak, 3. alkalmazói program) ezt a négyszintű szerkezetet mutatják.

### Gyors összefoglaló

- MMU: címkiszámítás + tárvédelem (memóriaterület, rendszerprogramok, taszkok elkülönítése, hozzáférés-ellenőrzés).
- Hierarchikus (gyűrűs, hardveres, gyors; Intel) és nem hierarchikus (capability alapú, csak OS) védelem.
- Hierarchia: a kernel a legmagasabb szint; hívás csak azonos/magasabb szintre, alacsonyabb szint csak védelmi kapun át; szintek között a veremtár, taszkok között a descriptor tábla véd.
- Adatvédelem: olvasási, írási, végrehajtási jog.

---

## 11. tétel: Gyorsítótárak alapvető szervezési módjai. Teljesen asszociatív, közvetlen leképezésű és csoport-asszociatív gyorsítótár

### Közös alapok az ábrák értelmezéséhez

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák egy **32 bites címet** és egy **256 soros** cache-t mutatnak. Egy sor (blokk) **4 szót** tartalmaz (0.–3. szó), minden szó 4 bájtos (a cím legalsó 2 bitje a szón belüli bájtot, a következő 2 bit a szót választja ki: 2 + 2 bit). Egy sor 16 bájt, a 256 soros cache tehát 4 KB adatot tárol. A **Tag** (címke) a blokk címének azon része, amely megmondja, melyik memóriablokk van éppen a sorban; a **V (valid)** bit jelzi, hogy a sor érvényes-e, a **D (dirty)** bit pedig azt, hogy a sort módosították (visszaírás szükséges).

### Teljesen asszociatív cache (fully associative)

A memória **bármely blokkja a cache bármely sorába** kerülhet. A cím így két részre bomlik: **28 bites címke (Tag)** + **2 bit szó** + **2 bit bájt** (28 + 2 + 2 = 32). A keresésnél a címkét az **összes sor Tag-jével** egyszerre (párhuzamosan) hasonlítják össze (asszociatív keresés).

<p align="center"><img src="figs/p37.png" width="560" alt="Teljesen asszociatív cache: a 28 bites címke (példa: 16831) az összes sor címkéjével összehasonlításra kerül"><br><em>Teljesen asszociatív cache: a 28 bites címke (példa: 16831) az összes sor címkéjével összehasonlításra kerül</em></p>

**Előnyei:** a legrugalmasabb elhelyezés, a legkisebb ütközési (konfliktus) hiba, a legjobb kihasználtság.

**Hátrányai:** minden sorhoz **külön összehasonlító áramkör** kell, ezért drága, nagy és lassabb a hardver; **helyettesítési algoritmus** szükséges (véletlen, FIFO, LFU/LRU). Kis cache-ekre (pl. TLB) alkalmazzák.

### Közvetlen leképezésű cache (direct mapped)

A memória minden blokkjának **pontosan egy** helye van a cache-ben. A cím részei: **20 bites címke (Tag)** + **8 bites sorindex** (256 sor) + **2 bit szó** + **2 bit bájt** (20 + 8 + 2 + 2 = 32). A **sorindex** kijelöli a cache sorát, ennek **Tag**-jét hasonlítják össze a cím címkéjével: egyezés (és V = 1) esetén találat.

<p align="center"><img src="figs/p38.png" width="560" alt="Közvetlen leképezésű cache: a sorindex (példa: 31) kijelöli a sort, amelynek címkéjét (168) egyetlen összehasonlítóval ellenőrzik"><br><em>Közvetlen leképezésű cache: a sorindex (példa: 31) kijelöli a sort, amelynek címkéjét (168) egyetlen összehasonlítóval ellenőrzik</em></p>

**Előnyei:** egyszerű, olcsó, gyors (egyetlen összehasonlítás), **nincs szükség helyettesítési algoritmusra**.

**Hátrányai:** ha két gyakran használt blokk ugyanarra a sorra képződik le, **folyamatosan kiszorítják egymást** (konfliktus-miss, „ping-pong” hatás), még ha a cache többi része üres is.

### Csoport-asszociatív cache (set associative)

A cache **csoportokra (set)** van osztva; a memóriablokk a **csoport bármelyik sorába** kerülhet, de csak az adott csoportba. A cím részei: **22 bites címke (Tag)** + **6 bites csoportindex** (64 csoport) + **2 bit szó** + **2 bit bájt** (22 + 6 + 2 + 2 = 32). A **csoportindex** kijelöli a csoportot, a csoport soraiban a címkét **párhuzamosan** keresik. A diagram szerint egy csoportban **4 sor** van (négyutas).

<p align="center"><img src="figs/p40.png" width="560" alt="Csoport-asszociatív cache: a csoportindex (példa: 31) kijelöli a csoportot, a csoport soraiban párhuzamos címke-összehasonlítás történik"><br><em>Csoport-asszociatív cache: a csoportindex (példa: 31) kijelöli a csoportot, a csoport soraiban párhuzamos címke-összehasonlítás történik</em></p>

**Előnye:** kompromisszum a két véglet között: kevesebb ütközés, mint a közvetlen leképezésnél, de jóval kevesebb összehasonlító kell, mint a teljesen asszociatívnál. **Hátránya:** a csoporton belül helyettesítési algoritmus szükséges (a FIFO-nál csoportonként egy számláló).

#### Kétutas közvetlen leképezésű cache

A diák a csoport-asszociatív cache egyik speciális esetét, a **kétutas** (2-way) szervezést külön is bemutatják: **két egymás melletti, közvetlen leképezésű cache tár** (két „út”), ugyanazzal a sorindexszel. A cím alapján mindkét útban kiolvassák a megfelelő sort és **egyszerre** összehasonlítják a címkéket; az egyezés esetén egy **multiplexer** kiválasztja a találatot adó út adatát.

<p align="center"><img src="figs/p39.png" width="600" alt="Kétutas csoport-asszociatív cache: két út, két címke-összehasonlítás, a találatot adó út adatát a multiplexer választja ki"><br><em>Kétutas csoport-asszociatív cache: két út, két címke-összehasonlítás, a találatot adó út adatát a multiplexer választja ki</em></p>

> **Ellenőrizendő a diákban**
>
> A kétutas ábrán a cím mezői: 1 + 19 + 8 + 2 + 2 bit (a címke 19 bit + az ábra szerinti 1 bit). Mivel a két út együtt is 256 soros, az összesen 32 bit kiadódik. A pontos értelmezésre (a plusz 1 bit szerepére) érdemes az előadáson rákérdezni.

### Összehasonlítás

| Szervezés | Hány helyre kerülhet egy blokk? | Címke | Index | Összehasonlítók | Helyettesítés |
| --- | --- | --- | --- | --- | --- |
| Teljesen asszociatív | bármelyik sorba | 28 bit | – | minden sorhoz | kell |
| Közvetlen leképezésű | pontosan egy sorba | 20 bit | 8 bit (256 sor) | 1 | nem kell |
| Csoport-asszociatív (4-utas) | a csoport 4 sorának bármelyikébe | 22 bit | 6 bit (64 csoport) | 4 | csoporton belül kell |

A cím minden esetben 32 bit, ebből 2 bit a szón belüli bájt, 2 bit a szó (blokkon belül).

### Gyors összefoglaló

- Teljesen asszociatív: bármely blokk bárhová, csak címke (28 bit); drága, nincs konfliktus.
- Közvetlen leképezésű: egy blokk egy helyre, címke 20 + index 8; egyszerű, gyors, de konfliktusra hajlamos.
- Csoport-asszociatív: egy csoporton belül bárhová, címke 22 + csoportindex 6; kompromisszum; a kétutas változat két közvetlen leképezésű cache párhuzamosan.
