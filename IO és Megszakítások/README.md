# Számítógép architektúrák alapjai – IO és Megszakítások (3 tétel)

> **Források:** a 2026–27-es *Tételek_végleges.pdf* tételsor, az *Archi_merged.pdf* „I/O rendszer, megszakítások” fejezete (187–251. oldal, Kratochwill Dominik – Dr. Seebauer Márta anyaga alapján), valamint a *Fontos_abrak.pdf* kiemelt ábrái.

**Tartalomjegyzék**

1. [1. tétel – Megszakítás és kivételkezelés fogalma, okok, szintek; többszintű megszakítások; folyamat, prioritások, HW és SW kezelés](#1-tétel--megszakítás-és-kivételkezelés-fogalma-okok-szintek-többszintű-megszakítások-kezelése-a-megszakítási-folyamat-részfeladatai-prioritások-kezelése-megszakítások-hardveres-és-szoftveres-kezelése)
2. [2. tétel – Közvetlen memória-hozzáférés (DMA) fogalma, működése, blokkos és cikluslopásos átvitel](#2-tétel--közvetlen-memória-hozzáférés-dma-fogalma-működése-blokkos-és-cikluslopásos-átvitel)
3. [3. tétel – I/O eszközök kezelési módjai; programozott I/O, memóriában leképezett és különálló I/O címtér; I/O csatorna, I/O processzor](#3-tétel--io-eszközök-kezelési-módjai-programozott-io-fogalma-memóriában-leképezett-és-különálló-io-címtér-io-csatorna-io-processzor)

---

## 1. tétel – Megszakítás és kivételkezelés fogalma, okok, szintek. Többszintű megszakítások kezelése. A megszakítási folyamat részfeladatai, prioritások kezelése. Megszakítások hardveres és szoftveres kezelése.

### 1.1 A megszakítási rendszer célja, a megszakítás és a kivétel fogalma, okai

#### A megszakítási rendszer célja és működési elve

A processzornak (CPU) rugalmasan és gyorsan kell reagálnia mind a rajta futó program, mind a hozzá kapcsolódó külső eszközök által kiváltott eseményekre – erre szolgál a számítógép **megszakítási rendszere**.

Megszakítás bekövetkezésekor az éppen futó programról a **vezérlés ideiglenesen átadódik** egy másik programnak (**megszakítást kezelő program / kiszolgáló rutin**), amely lekezeli az eseményt:
1. egy vezérlésátadó jel a megszakítás konkrét okától függően meghatározza a szükséges kiszolgáló rutin kezdőcímét;
2. **hardver úton mentésre kerül** a megszakított programnak a megszakítás pillanatában fennálló legfontosabb állapotjellemző- és regiszterkészlete (**kontextusa**), hogy a program később folytatható legyen;
3. beállítódnak a megszakító rutin induló állapotjellemzői és regisztertartalmai;
4. a kiszolgáló rutin végén a **vezérlés visszakerül** a megszakított programra: az utasításszámláló (`PC`) új értéke a megszakított program soron következő utasításának címe lesz.

<p align="center"><img src="figs/megszakitas_elve.png" width="520" alt="A megszakítás alapelve: a CPU-n futó programról a vezérlés ideiglenesen átadódik a megszakítást kezelő programra"><br><em>A megszakítás elve: a futó program ideiglenes felfüggesztése, a kiszolgáló program lefuttatása, majd visszatérés a megszakítás helyére</em></p>

#### Megszakítások (interrupts) fogalma és okai / forrásai

**Megszakításoknak** a futó program végrehajtásával **nem közvetlen összefüggésben** álló (külső, aszinkron) okok miatt kialakult állapotokat nevezzük. Fő forrásai:

1. **Külső források** (külső eszközök által generált megszakító jelek):
   - összekapcsolt számítógépek esetén a másik gép jelzése,
   - a `Reset` gomb megnyomása.
2. **I/O források** (perifériák megszakításkérő jelzései):
   - egy I/O művelet (adatátvitel) befejeződésének jelzése,
   - üzenetközlést kezdeményező perifériák bevezető állapotjelzései.
3. **Géphibák** (automatikus hibafigyelő áramkörök jelzései alapján):
   - paritásellenőrzéssel feltárt adatátviteli vonalhibák,
   - CPU-regiszterek vagy az operatív memória hibái,
   - az energiaellátás és a hűtőrendszer zavarai (pl. tápfeszültség-kimaradás, túlmelegedés).

#### Kivételek (exceptions) fogalma és okai

**Kivételeknek** a futó program **utasítás-végrehajtása (vagy végrehajtásának megkísérlése) következményeként** a CPU-n belül kialakult állapotokat nevezzük. Fő okai:

1. **Memóriakezelési okok:**
   - lapváltási igény (*page fault* – a hivatkozott virtuális lap nincs az operatív tárban),
   - memóriavédelem megsértése (többfeladatos környezetben egymástól független programok adatainak védelme),
   - a tényleges tárkapacitás túlcímzése,
   - címzési/igazítási előírások megsértése (pl. ugróutasítás páratlan címre, szó-/bájthatárok megsértése),
   - veremtúlcsordulás (*stack overflow*).
2. **Aritmetikai–logikai műveleti okok:**
   - fixpontos (integer) vagy lebegőpontos számok túlcsordulása, illetve alulcsordulása,
   - nullával való osztás kísérlete,
   - definiálatlan (érvénytelen) műveleti kód (opkód).
3. **I/O hiba a program részéről:** nem létező I/O eszköz indításának kísérlete.

---

### 1.2 Az események csoportosítása; összevetés alprogramhívással és sínfoglalással

**A megszakítások és kivételek 5 csoportosítási szempontja:**

| Szempont | Kategóriák és jellemző példák |
| :--- | :--- |
| **1. Időzítés (szinkronitás)** | **Szinkron események:** ugyanazon program ugyanazon adatokkal való futtatásakor mindig pontosan ugyanott lépnek fel (kivételek, pl. integer túlcsordulás).<br>**Aszinkron események:** a programfutáshoz képest véletlenszerűen következnek be (pl. I/O megszakítások, hardverhibák). |
| **2. Fellépés helye az utasításciklusban** | **Utasítások végrehajtása *között*:** az éppen végrehajtott utasítás eredményeként állnak elő (túlcsordulás, *page fault*, tárvédelmi hiba); kezelésük rögtön az utasítás után indul, a továbbhaladás a kezelés sikerétől függ.<br>**Utasítások végrehajtása *közben*:** valamely utasítás futása alatt, azzal nem szinkronban lépnek fel (hardver-megszakítások); a CPU rendszerint még befejezi az aktuális utasítást, és csak utána kezdi a kiszolgálást. |
| **3. Felhasználói szándék** | **Explicit kért esemény:** pl. operációs rendszer szolgáltatásának meghívása (*syscall* / szoftveres megszakítás), nyomkövetés, utasítás-töréspont.<br>**Nem kért esemény:** pl. integer túlcsordulás, I/O megszakítás, hardverhiba. |
| **4. Program sorsa a kezelés után** | **A megszakított program folytatódik:** pl. I/O megszakítás, OS szolgáltatáshívás.<br>**A megszakított program befejeződik:** pl. súlyos hardverhiba esetén. |
| **5. Letilthatóság (maszkolhatóság)** | **Maszkolható:** a felhasználó/program által letiltható (pl. nyomkövetés, töréspont, egyes I/O egységek kérései).<br>**Nem maszkolható (`NMI`):** nem kapcsolható ki (pl. OS-szolgáltatás hívása, RAM paritáshiba, tápellátás-hiba, CPU-túlmelegedés). |

#### Az alprogramhívás és a megszakítás összehasonlítása

Bár megjelenési formájában mindkettő ideiglenes vezérlésátadás és visszatérés, alapvetően különböznek:

| Szempont | Alprogramhívás | Megszakítás |
| :--- | :--- | :--- |
| **Kapcsolat a futó programmal** | Az őt meghívó főprogram érdekében végez részfeladatot. | A megszakított program és a kiszolgáló rutin **egymástól teljesen független**. |
| **Bekövetkezés ideje** | A programkód alapján **előre látható** (determinisztikus). | Tipikusan **véletlenszerű** (aszinkron). |
| **Megvalósítás** | Teljes egészében **szoftveres** mechanizmus. | Kiszolgálásában **jelentős szerepet vállal a hardver** is. |

#### A sínfoglalás és a megszakítás közötti különbség

Mind a sínfoglalás (buszarbitráció), mind a megszakításkezelés ugyanazt a három kiválasztási alapelvet (*szoftveres lekérdezés, hardveres daisy chain, párhuzamos kiszolgálás*) használhatja, és mindkettő szorosan kapcsolódik a perifériákhoz, mégis **három lényeges ponton eltérnek**:
1. **Eltérő cél:** sínfoglalásnál az egységek a **megosztott sín használati jogáért** versengenek; megszakításnál a **processzort kérik fel**, hogy soron kívül futtassa le az eseményüket kezelő kiszolgáló programot.
2. **Eltérő kérő egységek köre:** sínt csak a sínen kommunikáló egységek (perifériák, DMA, CPU, memória) igényelhetnek; megszakítást/kivételt bővebb kör (pl. az ALU vagy a tápegység is) kiválthat.
3. **Eltérő hardver és vezérlővonalak:** a sínfoglalást a **sínvezérlő** irányítja a `BUS BUSY`, `BUS REQUEST` és `BUS GRANT` vonalakkal; a megszakítást a **megszakításvezérlő** kezeli az `INTR` (*Interrupt Request*) és `INTACK` (*Interrupt Acknowledge*) vonalakkal. *(Vektoros megszakításnál a két folyamat összekapcsolódhat: az egység előbb megszakítást kér, majd sínhasználatot kér a sínvezérlőtől, hogy a sínen átküldhesse a vektorát, illetve `READY` állapotban masterként lebonyolítsa az átvitelt.)*

---

### 1.3 Megszakítási szintek és többszintű megszakítások kezelése

#### Egyszintű megszakítási rendszerek

- Csak **egyetlen megszakítási szint** létezik: ha egy megszakítás kiszolgálása elkezdődött, **újabb megszakítás nem szakíthatja félbe** egészen addig, amíg a vezérlés vissza nem tér a normál processzor-állapotba.
- **Állapotmentés megvalósítása:**
  - vagy **két programállapot-regiszter (`PSW`)** van a CPU-ban (egy a normál, egy a megszakítási állapothoz),
  - vagy az operatív memóriában **ugyanaz az egyetlen főtárrekesz-pár** szolgál bármely forrás esetén a régi állapot (*Old PSW*) mentésére és az új (*New PSW*) betöltésére.
- *Példa (1 = legmagasabb, 2 = közepes, 3 = legalacsonyabb prioritás):* ha egyszerre beérkezik a `2`-es és `3`-as kérés, elindul a `2`-es; hiába érkezik közben a magasabb prioritású `1`-es kérés, meg kell várnia a `2`-es befejezését, és csak utána fut le `1`, majd `3` sorrendben:

<p align="center"><img src="figs/egyszintu_megszakitas.png" width="520" alt="Egyszintű megszakítási rendszer idődiagramja"><br><em>Egyszintű megszakítási rendszer: a 2-es kiszolgálása alatt érkező, magasabb prioritású 1-es kérésnek is várnia kell a 2-es végéig</em></p>

#### Többszintű megszakítási rendszerek és kezelési algoritmusaik

A **többszintű megszakítási rendszerben** minden egyes forráshoz (vagy forrásosztályhoz):
- **külön megszakítási szint** tartozik, és
- szintenként **saját programállapot-regiszter** a CPU-ban, vagy **külön rekeszpár az operatív tárban** az *Old PSW* és a *New PSW* tárolására.

<p align="center"><img src="figs/tobbszintu_megszakitas.png" width="540" alt="Többszintű megszakítási rendszer egymásba ágyazott kiszolgálási idődiagramja (Fontos_abrak.pdf)"><br><em>Többszintű megszakítási rendszer: a 2-es szinten futó kiszolgálót azonnal félbeszakítja a magasabb prioritású 1-es szintű kérés, majd az 1-es végeztével a 2-es folytatódik, végül a 3-as fut le (Fontos_abrak.pdf)</em></p>

**A többszintű kezelés két megvalósítási algoritmusa:**

1. **„Load PSW” visszatéréses algoritmus:**
   - A CPU az aktuálisnál **magasabb prioritásszintű engedélyezett** megszakításkérésre szinte azonnal reagál (egymásba ágyazott megszakítások), és mindig a legmagasabb prioritású kérést kezdi feldolgozni.
   - Megszakításkor az új `PSW` betöltésével **egy új maszkszó is aktiválódik**, így a további megszakítások engedélyezésére már ez az új maszkszó érvényes.
   - A kiszolgáló rutin végén a **`Load PSW`** utasítás mindig pontosan **annak a szintnek adja vissza a vezérlést, ahonnan a megszakítás történt**, így a függőben lévő kérések szigorúan fontossági sorrendben fejeződnek be.
2. **Deaktiváló utasításos, kiválasztó logikás algoritmus (pl. Videoton R-10):**
   - A kiválasztó logika megkeresi a pillanatnyi CPU-szintnél magasabb prioritású engedélyezett kérések közül a legmagasabbat, elmenti az aktuális állapotot a megszakított szint főtárterületére, és betölti az új szint állapotjellemzőit.
   - **Lényeges különbség:** az elfogadott kérés **jelző flip-flopja nem törlődik azonnal**, csak a kiszolgáló program legvégén, egy **speciális deaktiváló utasítás** hatására.
   - A deaktiváláskor a kiválasztó logika újra megvizsgálja a még aktív jelző flip-flopokat és az aktív maszkszót, kiválasztja a legmagasabb prioritású várakozó kérést (amely most már alacsonyabb szintű), és „megszakítást” hajt végre arra a szintre.
   - Hogy a normál (alapállapotú) program is visszakaphassa a vezérlést, **az alapállapotot a legalacsonyabb megszakítási szintként kezelik**, amelynek megszakításkérése **állandóan, nem törölhetően és nem maszkolhatóan** fennáll.

#### Forrásosztályokhoz rendelt szintek (pl. IBM 360, ESZR gépek)

Ha a megszakítási források száma nagyon nagy (akár száznál is több), minden egyes forráshoz külön hardverszintet rendelni túl drága lenne. Ezért gyakran **forrásosztályokhoz** rendelnek egy-egy közös megszakítási szintet.
- **Hátránya:** ha egy adott osztály szintjén már folyik egy megszakítás (pl. `2/b`) kiszolgálása, akkor egy **ugyanabba az osztályba tartozó**, de egyébként magasabb prioritású kérés (`2/a`) nem tudja félbeszakítani, hanem **várakozni kényszerül** a `2/b` befejeződéséig:

<p align="center"><img src="figs/tobbszintu_osztalyok.png" width="540" alt="Osztályokba szervezett többszintű megszakítási rendszer idődiagramja (IBM 360 / ESZR)"><br><em>Forrásosztályokhoz rendelt szintek: az 1/c megszakítja a 2/b-t, de az azonos (2-es) szintű, magasabb prioritású 2/a kérésnek meg kell várnia a 2/b befejezését</em></p>

---

### 1.4 A megszakítási folyamat részfeladatai: hardveres és szoftveres kezelés

#### A kiszolgálás 3 fázisa (előkészítés, hardveres és szoftveres feladatok)

1. **A megszakítás előkészítése (hardveres kézfogás):**
   - az igénylő egység aktiválja az **`INTR`** (*Interrupt Request*) vezérlővonalat;
   - a CPU a folyamatban lévő gépi utasítást még befejezi;
   - a következő **utasítás-töréspontban** a vezérlőegység (CU) érzékeli a kérést, és az **`INTACK`** (*Interrupt Acknowledge*) vonal aktiválásával nyugtázza az elfogadást, mire a kérő egység deaktiválja az `INTR` vonalat.
2. **A hardver által végzett feladatok:**
   - a futó programtól függetlenül, tisztán hardver úton **kimenti a veremtárolóba** (vagy kijelölt memóriaterületre) a folytatáshoz elengedhetetlen állapotinformációkat: az **utasításszámlálót (`PC`)** és az **állapotregisztereket (`PSW` / flagek)**;
   - **betölti a `PC`-be** a megszakítást kiszolgáló program első utasításának címét (és architektúrafüggően a kiszolgáló rutin kezdő állapotinformációit). *(A kiszolgáló lehet egyetlen közös program minden megszakításhoz, vagy külön rutin megszakítástípusonként.)*
3. **A szoftver (kiszolgáló rutin) által végzett feladatok:**
   - a rutin első utasításai **elmentik a veremtárolóba** a megszakított program általános célú **regisztertartalmait**;
   - ha közös kiszolgáló rutin fut (vagy egy típushoz több eszköz tartozik), szoftveresen **beazonosítja a megszakítást kérő egységet**;
   - elvégzi a **megszakítás tényleges kiszolgálását** (pl. I/O megszakításnál beolvassa az I/O port adatregiszterét, új parancsot küld, ellenőrzi a státuszregisztert);
   - a kiszolgálás végén (ha a hiba nem igényel rendszerleállítást) **visszatölti a veremtárolóból** a mentett regisztereket és állapotot, majd visszaadja a vezérlést a megszakított program következő utasításának.

#### Észlelés, nyilvántartás és maszkolás (engedélyezés/tiltás)

- **Fizikai érzékelés:** a hardver bemenete lehet **szintérzékeny** (adott feszültségszintre aktiválódik) vagy **élérzékeny** (felfutó/lefutó jelélre aktiválódik).
- **Nyilvántartás:** minden forráshoz egy jelző flip-flop tartozik, amelyek összessége a **megszakítási jelző (flag) regiszter** (a flip-flopok gyakran magukban a perifériákban helyezkednek el).
- **Programozható engedélyezés és tiltás (maszkolás):**
  - a CPU utasításkészlete lehetővé teszi egyes megszakítási vonalak szoftveres tiltását (maszkolását), és sok periféria státuszregiszterében is található *interrupt enable flag*;
  - forrásonként egy-egy **maszkbit** határozza meg az elfogadást (a tiltás jelentheti a kérés törlését vagy csak várakoztatását); a maszkbitek összessége a **maszkszó**, amelyet a **maszkregiszter** tárol (pl. IBM 360-nál a `PSW` része).
  - *Különleges esetek:* egyes kivételekhez nincs maszkbit (pl. definiálatlan opkód, privilegizált utasítás normál módban – mindig engedélyezettek); néha két maszk flip-flop tartozik egy forráshoz (mindkettőnek engedélyeznie kell); vagy több forrás osztozik egyetlen közös maszkon.
- **Nem maszkolható megszakítás (`NMI` – *Non-Maskable Interrupt Request*):** külön dedikált CPU-bemenet, amely **nem tiltható le** és azonnal kiszolgálandó. Kritikus rendszerhibákhoz kötik (pl. RAM paritáshiba, tápfeszültség-kimaradás – a tápegység kis energiatároló kapacitása még néhány másodpercig biztosítja a működést a szabályos leálláshoz).

<p align="center"><img src="figs/maszkolas_kivalaszto.png" width="540" alt="Jelző (flag) regiszter, aktív maszkregiszter és a kiválasztó logika kapcsolata"><br><em>Programozható engedélyezés és tiltás: a kiválasztó logika a jelzőregiszter, az aktív maszkregiszter és a jelenlegi megszakítási szint kódja alapján dönt a megszakítás indításáról</em></p>

---

### 1.5 Prioritások kezelése és a kérő eszköz azonosítási módszerei

Ha egyszerre több forrás kér kiszolgálást, az azonosítás mellett a kiszolgálási sorrendről is dönteni kell:
- **Prioritások nélküli rendszer:** beérkezési sorrendben szolgál ki; nagy hátránya, hogy az időérzékeny kérések megkéshetnek és **adatvesztés** léphet fel.
- **Prioritásos megszakítási rendszer:** minden forráshoz prioritást rendel.

**Prioritási csoportok (csökkenő sorrendben):**
1. **Védelmi rendszer megsértése és hardverhibák** (legmagasabb prioritás – csak ezek kezelése után van értelme folytatni a munkát).
2. **Kritikus időzítésű eszközök** (pl. karakteralapú kommunikációs illesztők, ahol gyors kiszolgálás hiányában felülíródik/elvész a beérkező adat).
3. **Teljesítményszempontok** (kiemelt prioritású felhasználó folyamatai, illetve nagy erőforrás-/memóriaigényű programok előnyben részesítése, hogy rövidebb ideig foglalják a rendszert a multiprogramozásban).

**Prioritás-eldöntési algoritmusok (rendszerint programozhatók):**
- **Fix prioritás:** időben állandó hozzárendelés; hátránya, hogy egy sűrűn kérő magas prioritású egység tartósan elnyomja (kiéhezteti) az alacsonyabb prioritásúakat.
- **Körbeforgó (*rotating*) prioritás:** azonos szintű csoporton belül a legutoljára kiszolgált forrás a prioritási sor végére kerül; hátránya, hogy egy sürgős kérés késve kerülhet sorra.
- **Speciális maszk:** lehetővé teszi bizonyos egységek jelzéseinek szelektív letiltását.

#### A kérő eszköz azonosítása és az arbitrálás megvalósítása (szoftveres és hardveres)

1. **Szoftver lekérdezéses (*software polling*) rendszer:**
   - Egy program (az operációs rendszer rutinja) sorban végigolvassa az eszközök állapotjelzőit, és elindítja a kérő eszköz kiszolgálóját. A **prioritást maga a lekérdezési sorrend** szabja meg. Olcsó (nem igényel külön hardvert), de **időrabló**.
2. **Hardver lekérdezéses (*hardware polling / daisy chain*) rendszer:**
   - Az egységeket prioritási sorrendben láncba fűzik (`U1` a legmagasabb, `Un` a legalacsonyabb).
   - Bármely egység kérhet a közös `INTR` vonalon; a CPU `INTACK` nyugtája sorosan halad végig a láncon: amelyik egységnek nincs kérése, továbbengedi, az első függő kéréssel rendelkező egység viszont **blokkolja (deaktiválja) az `INTACK` továbbterjedését**, és felteszi az adatsínre a **megszakítási vektorát**.
   - *Hátránya:* az `INTACK` jel sorosan, tehát **lassan terjed** az egységek között, és a prioritás huzalozott.

<p align="center"><img src="figs/daisy_chain_int.png" width="560" alt="Hardver lekérdezéses (daisy chain) megszakítási rendszer"><br><em>Hardver lekérdezéses (daisy chain) megszakítási rendszer: közös INTR vonal és sorosan felfűzött INTACK lánc</em></p>

3. **Párhuzamos kiszolgálású (*independent requesting*) rendszer:**
   - Minden egység saját `INTRi` és `INTACKi` vezetékkel csatlakozik egy központi **prioritásos arbitrálási áramkörhöz**, amely párhuzamosan fogadja a kéréseket és azonnal a legmagasabb prioritásút választja ki (a vonal a kiszolgáló kezdőcímét is kijelölheti). Nagyon gyors, de sok vezetéket igényel.

<p align="center"><img src="figs/parhuzamos_int.png" width="600" alt="Párhuzamos kiszolgálású (independent requesting) megszakítási rendszer"><br><em>Párhuzamos kiszolgálású megszakítási rendszer külön INTRi / INTACKi vonalakkal és prioritásos arbitráló áramkörrel</em></p>

4. **Prioritási csoportok kombinált szervezése (pl. PDP-11, Motorola 68000, Intel 8259A):**
   - A gyakorlatban a párhuzamos és a soros megoldást ötvözik: a csoportok között párhuzamos **prioritásos arbitrálási áramkör** dönt, az egyes csoportokon belül pedig *daisy chain* láncra fűzik az eszközöket.

<p align="center"><img src="figs/prioritasi_csoportok.png" width="540" alt="Prioritási csoportok kombinált (párhuzamos + daisy chain) szervezése"><br><em>Prioritási csoportok szervezése: csoportonként külön INTR/INTACK pár, csoporton belül daisy chain felfűzés</em></p>

5. **Vektoros megszakítás (*vectored interrupt*):**
   - A legáltalánosabban használt módszer: a kérő egység az `INTR` jelzés mellett a sínen átküld egy **megszakítási vektort**, így **kiküszöböli az időrabló lekérdezést**.
   - A vektor architektúrától függően lehet:
     - a kiszolgáló programot meghívó gépi utasítás vagy annak címe,
     - közvetlenül a kiszolgáló (szerviz-) program kezdőcíme,
     - egy **sorszám (index)**, amely a memóriabeli **megszakítási vektortáblában** mutatja meg a kiszolgáló rutin kezdőcímét *(vagy a CPU-ba épített tábla esetén: autovector interrupt)*,
     - egy **megszakítási csoport-azonosító** (ekkor csak az adott csoporton belül kell lekérdezni).
   - Mivel a hardveres megszakítási vonalak fix bejegyzésekhez vannak rendelve a vektortáblában, a **hardveres és a szoftveres eredetű megszakítások egységes módon** kezelhetők.

---

## 2. tétel – Közvetlen memória-hozzáférés (DMA) fogalma, működése, blokkos és cikluslopásos átvitel.

### 2.1 A közvetlen memória-hozzáférés (DMA) fogalma, célja és követelményei

Programozott és megszakításos I/O esetén minden egyes adatszó a processzoron keresztül vándorol az I/O port és a memória között, ami **nagy sebességű eszközöknél** (pl. háttértárak, hálózati vezérlők) és **nagy adattömegek átvitelekor** elfogadhatatlanul leterheli és lelassítja a CPU-t.

- **A DMA (*Direct Memory Access* – közvetlen tárhozzáférés) fogalma:** olyan adatátviteli mód, amelynél **a blokkátvitelt továbbra is a CPU kezdeményezi** (felparaméterezi), azonban magát az I/O egység és az operatív tár közötti adatmozgatást a **DMA-vezérlő a CPU további közreműködése (programvégrehajtása) nélkül**, önállóan irányítja.
- **Hardverkövetelmények** (szerény hardverbővítéssel az I/O vezérlőnek vagy külön DMA-vezérlőnek képesnek kell lennie):
  1. önálló **memóriacímek generálására**,
  2. közvetlen **adatátvitelre** a memóriasín felé és a memóriasínről,
  3. **sínigénylési és kiválasztási (arbitrációs) mechanizmus** kezelésére (`DMA REQUEST` / `DMA ACKNOWLEDGE`).
- **Előnye:** a szükséges megszakítások száma **nagyságrendekkel csökken** (szavankénti megszakítás helyett csak a teljes adatblokk végén keletkezik egyetlen megszakítás), így a CPU ideje felszabadul más programok végrehajtására.

---

### 2.2 A DMA felépítése, regiszterei, felparaméterezése és működése

<p align="center"><img src="figs/dma_mukodese.png" width="580" alt="A DMA felépítése és kapcsolata a CPU-val, valamint az operatív tárral (Fontos_abrak.pdf)"><br><em>A DMA működési vázlata: a CPU és a DMA-képes I/O egység közös cím- és adatsínen éri el az operatív tárat, a sínátadást a DMA REQUEST és DMA ACKNOWLEDGE vonalak vezérlik (Fontos_abrak.pdf)</em></p>

#### A DMA-egység fő részegységei és regiszterei

1. **`IODR` (*I/O Data Register* – adatregiszter):** az éppen átvitt adatszó ideiglenes tárolására szolgál.
2. **`IOAR` (*I/O Address Register* – címregiszter):** a memóriában a következőként olvasandó vagy írandó szó címét tartalmazza. Minden egyes szó átvitele után **automatikusan inkrementálódik** (+1 egységgel nő), így összefüggő memóriaterület érhető el.
3. **`DC` (*Data Counter* – adatszámláló regiszter):** a még hátralévő átviendő szavak (egységek) számát tárolja. Minden szó átvitele után **automatikusan dekrementálódik** (−1-gyel csökken) és nullára tesztelődik: amint `DC = 0`, az átvitel leáll.
4. **Vezérlőegység és vezérlővonalak:** a `DMA REQUEST` (sínkérés a CPU/sínvezérlő felé), a `DMA ACKNOWLEDGE` (sínátadás visszaigazolása), valamint a blokk végét jelző **megszakításkérő vonal** kezelése.

#### A DMA-vezérlő felparaméterezése és többcsatornás kialakítása

Indítás előtt a CPU (az operációs rendszeren keresztül) a következő paramétereket állíthatja be a DMA-vezérlőben:
- a művelet iránya (**írás** vagy **olvasás**),
- az érintett **I/O egység címe** (és pl. lemeznél a lemezbeli kezdőcím),
- a **memóriacím kezdőértéke** (`IOAR` kezdőérték),
- az átviendő adategységek mérete/jellege (**bájt, félszó, szó…**),
- az átviendő **egységek darabszáma** (`DC` blokkhossz),
- a **sínhasználat módja** (*blokkos* vagy *cikluslopásos*),
- a DMA-csatorna **prioritási értéke**,
- az **átviteli kapcsolat típusa**: *memória ↔ I/O eszköz*, *memória ↔ memória*, vagy *I/O eszköz ↔ I/O eszköz*.

**Többcsatornás DMA-vezérlő IC és az operációs rendszer szerepe:**
- A DMA-vezérlő logikáját egyetlen integrált áramkörbe (**DMA-vezérlő IC**) építik, amely **több DMA-csatornával** több perifériát is kiszolgál (csatornánként duplikált cím-, számláló- és vezérlőregiszterekkel, eltérő prioritásokkal).
- Amíg a DMA-átvitel zajlik, az átvitelt kérő felhasználói program várakozik, de az **operációs rendszer más futtatható programra kapcsolhatja a CPU-t**. Az átvitel végén a DMA beállítja állapotregiszterében a `READY` (kész) és hibajelző biteket, majd **megszakítást küld** a CPU-nak, mire az OS visszaadhatja a vezérlést az eredeti programnak.

<p align="center"><img src="figs/ketcsatornas_dma.png" width="440" alt="Kétperifériás (kétcsatornás) DMA-vezérlő lemezegységgel és nyomtatóval"><br><em>Két DMA-csatornával rendelkező vezérlő: külön regiszterkészlet és vezérlővonal tartozik a lemezegységhez és a nyomtatóhoz</em></p>

> **PC-s fejlődéstörténet (a diák alapján):** az első IBM PC-ben 1 db **Intel 8237A** (4 db 8 bites csatorna) működött; a PC AT-ben 2 db kaszkádba kötött Intel 8237A biztosított 4 db 8 bites bájt- és 3 db 16 bites szószervezésű ISA DMA-csatornát; PCI alaplapokon a PCI bridge/chipset emulálta ezt; a mai többmagos SoC processzorokban (pl. Intel Meteor Lake) pedig az integrált **`IOC` (*I/O Controller*) / `PCH`** közvetlenül a processzorlapkán vezérli az I/O-forgalmat.

---

### 2.3 Blokkos átvitel (*burst cycle mode*)

**Blokkos átvitelnél** a DMA-vezérlő a memóriasín megszerzése után egy hosszú adatblokk valamennyi szavát **egyetlen folyamatos, megszakítatlan sorozatban** viszi át a memória és a kijelölt I/O eszköz között, és csak a teljes blokk végeztével engedi el a sínt.

**A blokkos DMA-átvitel részletes menete:**

1. **Processzor oldal (előkészítés és indítás):**
   - a CPU megvizsgálja az I/O eszköz állapotjelzőjét, hogy tudja-e fogadni a kérelmet (ha nem, hibavizsgáló rutint indít a hiba okának feltárására);
   - kiadja az átviteli utasítást, és betölti a DMA-vezérlőbe a paramétereket (kezdőcím, blokkhossz, átvitel iránya);
   - elindítja a DMA-vezérlőt.
2. **DMA oldal (önálló blokkátvitel a CPU kihagyásával):**
   - *a sín megszerzése:* a DMA jelzi sínigényét (`BUS REQUEST`) → megvárja az aktuális sínciklus befejeződését → a sínvezérlő átadja a sínhasználati jogot (`BUS ACKNOWLEDGE`);
   - *adatátviteli ciklus:* a DMA kiadja a memóriacímet (`IOAR`) a címsínre és lebonyolítja az adatszó átvitelét az adatsínen → növeli a címet és csökkenti a számlálót (`DC`): amíg `DC ≠ 0`, folyamatosan címzi és viszi át a következő szavakat;
   - *befejezés:* amikor `DC = 0`, megszünteti a sínfoglaltságot, és **megszakítási kérelmet** küld a CPU-nak az átvitel végeztéről.
3. **Processzor oldal (lezárás):**
   - a CPU a megszakítás hatására ellenőrzi a DMA-vezérlő állapotregiszteréből az átvitel sikerességét, és lezárja a folyamatot.

---

### 2.4 Cikluslopásos átvitel (*cycle stealing*) és a két mód összehasonlítása

Ha az átviendő adatok **nem folyamatos blokkban** állnak rendelkezésre (a periféria a memóriasínnél lassabban állítja elő vagy fogadja az egyes szavakat), a DMA alkalmanként **csak egy-egy adatszó átvitelének idejére** foglalja le a memóriasínt. Ezt nevezzük **cikluslopásnak (*cycle stealing*)**, amely lényegében **a memóriasín időosztásos, közös használata a CPU-val**.

#### CPU-ciklusok átlapolása és a DMA-töréspontok

- Egy gépi utasításciklus több elemi **CPU- (gépi) ciklusra** bomlik (*utasítás-behívás / fetch → utasítás-dekódolás → operandus-behívás → végrehajtás / exec → eredmény tárolása*), amelyek közül **nem mindegyik használja a memóriasínt** (pl. dekódolás vagy belső ALU-művelet alatt a sín szabad).
- Ezért a CPU a memóriasín átengedése után is **folytathatja belső műveleteit**, vagyis a **CPU-műveletek és a DMA-átvitel időben átlapolódhatnak**.
- Míg normál programmegszakítás csak két utasítás között (**utasítástöréspontban**) fogadható el, addig a DMA sínkérésre a CPU **minden egyes memóriasínt használó CPU-ciklus végén, az ún. DMA-töréspontokban** képes válaszolni és átadni a sínt:

<p align="center"><img src="figs/cikluslopas_torespontok.png" width="560" alt="Utasításciklus, CPU-ciklusok, DMA-töréspontok és utasítástöréspontok"><br><em>DMA-töréspontok minden CPU-ciklus végén, szemben a ritkább utasítástöréspontokkal</em></p>

#### A cikluslopásos DMA-átvitel 5 lépése

1. **Felprogramozás:** a CPU két I/O utasítással betölti az `IOAR` (memóriarégió báziscíme) és a `DC` (átviendő egységek száma) kezdőértékét.
2. **Sínkérés egyetlen adategységre:** amikor a periféria készen áll egy szó átvitelére, aktiválja a **`DMA REQUEST`** vonalat. A CPU megvárja a **következő DMA-töréspontot**, lemond a cím- és adatsín vezérléséről, és aktiválja a **`DMA ACKNOWLEDGE`** vonalat. *(Ezek a memóriasín `BUS REQUEST` / `BUS ACKNOWLEDGE` jeleinek felelnek meg; több egyidejű DMA-kérés között prioritásos sínarbitráció dönt.)*
3. **Egyetlen adategység átvitele:** lezajlik a közvetlen szóátvitel az I/O egység és a memória között, majd `IOAR` inkrementálódik és `DC` dekrementálódik.
4. **A sín ideiglenes visszaadása a CPU-nak:** ha `DC ≠ 0`, de a periféria még nincs `READY` állapotban a következő adatra, felszabadítja a memóriasínt és deaktiválja a `DMA REQUEST` vonalat; a CPU deaktiválja a `DMA ACKNOWLEDGE` jelet és zavartalanul tovább használja a sínt a következő kérésig.
5. **Az átvitel lezárása:** amint `DC` nullára csökken, az I/O egység végleg elengedi a memóriasínt, és **megszakítást (*interrupt*)** küld a CPU-nak (amely leállíthatja az eszközt vagy új átvitelt indíthat).

#### Blokkos és cikluslopásos DMA összehasonlítása

| Szempont | Blokkos átvitel (*Burst mode*) | Cikluslopásos átvitel (*Cycle stealing*) |
| :--- | :--- | :--- |
| **Sínfoglalás időtartama** | A teljes adatblokk átviteléig folyamatos. | Alkalmanként csak **egy-egy sínciklus** (1 adategység). |
| **Átviteli sebesség** | Maximális (nincs szavankénti sínarbitrációs veszteség). | Kisebb (minden szónál sínkérés/visszaadás történik). |
| **Hatása a CPU működésére** | A CPU memóriasín-elérése a blokk végéig blokkolva van. | Minimális lassítás; a CPU belső ciklusai **átlapolódnak** az átvitellel. |
| **Tipikus alkalmazás** | Nagy sebességű blokkos eszközök (pl. merevlemez, SSD). | Közepes sebességű, adatot folyamatosan/egyesével adó eszközök (pl. adatgyűjtő, hangkártya). |

---

## 3. tétel – I/O eszközök kezelési módjai. Programozott I/O fogalma, memóriában leképezett és különálló I/O címtér. I/O csatorna, I/O processzor.

### 3.1 Az I/O rendszer feladata, problémái és az I/O portok felépítése

A számítógép részegységei közötti kommunikáció két fő csoportra oszlik: a *CPU–memória* forgalomra (utasítás- és operanduslehívás, eredmények visszaírása), valamint az **I/O műveletekre** (*CPU–periféria* és *memória–periféria* adatátvitel).

<p align="center"><img src="figs/io_rendszer.png" width="540" alt="CPU, operatív tár és I/O eszközök kapcsolata a közös buszrendszeren (Fontos_abrak.pdf)"><br><em>A számítógép fő egységeinek kapcsolata a közös buszrendszeren (Fontos_abrak.pdf)</em></p>

**Az I/O rendszer két alapvető tervezési problémája:**
1. az egyes perifériák és a CPU **nagyságrendekkel eltérő működési sebessége**,
2. az I/O eszközök **rendkívüli fizikai és működési változatossága**.

Ezeket a közös **sínrendszer**, a szabványosított **illesztő / eszközvezérlő egységek (I/O portok)**, valamint az operációs rendszer általánosított illesztőfelületei hidalják át.

#### Az I/O eszközvezérlő és az I/O port regiszterei

A CPU nem közvetlenül a mechanikus/fizikai perifériával, hanem az **I/O eszközvezérlőben kialakított I/O port regisztereivel** kommunikál:

<p align="center"><img src="figs/io_portok.png" width="560" alt="Különálló (CR, SR, DOR, DIR) és összevont (C/SR, DI/OR) regiszterekkel felépített I/O portok (Fontos_abrak.pdf)"><br><em>I/O portok felépítése: balra különálló parancs-, állapot-, adatkimeneti és adatbemeneti regiszterekkel; jobbra irány szerint összevont regiszterekkel (Fontos_abrak.pdf)</em></p>

- **`CR` (*Command / Control Register* – parancsregiszter):** a CPU által **írható**; az eszközvezérlőnek szánt utasításokat, üzemmódbeállításokat fogadja.
- **`SR` (*Status Register* – állapotregiszter):** a CPU által **olvasható**; a periféria aktuális állapotáról (pl. `READY`, foglalt, hiba) ad tájékoztatást.
- **`DOR` (*Data Output Register* – adatkimeneti regiszter):** a perifériára kiírandó adatot puffereli átmenetileg.
- **`DIR` (*Data Input Register* – adatbemeneti regiszter):** a perifériáról beérkezett adatot tárolja ideiglenesen a beolvasásig.
- *Összevont regiszteres változat (jobb oldali ábra):* az ellentétes irányú regiszterpárok ugyanazon portcím mögé vonhatók össze: **`C/SR`** (olvasáskor állapot-, íráskor parancsregiszter) és **`DI/OR`** (kétirányú adatregiszter).

---

### 3.2 Az I/O eszközök kezelési módjainak osztályozása

Az I/O adatátviteli módszereket aszerint csoportosítjuk, hogy az adatmozgatás a **CPU közvetlen részvételével** vagy a **CPU kiiktatásával** (autonóm hardvervezérlővel) zajlik-e:

1. **A CPU részvételével – Programozott I/O:**
   - **Feltétel nélküli, közvetlen (direkt)** adatátvitel
   - **Feltételes** adatátvitel:
     - *feltételes lekérdezéses* (*polled I/O* / *„wait for flag”*)
     - *megszakításos* (*interrupt-driven*) I/O-vezérlés
2. **A CPU kiiktatásával (közvetlen memória–periféria adatátvitel):**
   - **Közvetlen tárhozzáférés (DMA – *Direct Memory Access*)**
   - **Önálló, programozott adatátviteli csatorna** (*szelektor* és *multiplexor* csatorna)
   - **Speciális I/O processzor (IOP)**

---

### 3.3 A programozott I/O fogalma és megvalósítási módjai

**Programozott I/O** esetén minden I/O művelet **a CPU közvetlen vezérlése alatt** hajtódik végre: minden egyes adatszó átvitele egy-egy CPU-utasítás hatására, a processzor regiszterein (akkumulátorán) keresztül történik.

Megvalósítási szintje szerint lehet:
- **eszközszintű perifériakezelés:** az adott eszköz fizikai sajátosságaira szabott illesztés és utasításkészlet (kis szóhosszúságú mikroprocesszorokra, mikrokontrollerekre jellemző);
- **logikai szintű eszközkezelés:** általánosított, egységesített illesztési felületek biztosítása (PC/Pentium környezetben kizárólagos; a hardverrészleteket az operációs rendszer eltakarja).

#### 1. Feltétel nélküli, közvetlen (direkt) programozott adatátvitel
- **Alkalmazási feltétele:** a periféria mindig adatátvitelre kész állapotban van, így semmiféle szinkronizációra és sem előzetes, sem utólagos állapot-ellenőrzésre nincs szükség.
- **Tipikus példák:** LED kijelző működtetése, egyszerű érzékelők vagy kapcsolóállások beolvasása.
- **Hátránya:** különösen adatkiírásnál nincs visszajelzés az adat fogadásáról, ezért **adatvesztés** következhet be.

#### 2. Feltételes lekérdezéses adatátvitel (*polled I/O* vagy *„wait for flag”*)
- Az átvitel csak akkor indulhat, ha a periféria ismert készenléti (**`READY`**) állapotban van (ezt az I/O port állapotregiszterének egy jelzőbitje / flip-flopja mutatja).
- **A CPU 3 lépéses várakozó ciklusa:**
  1. az állapotinformáció beolvasása az állapotregiszterből (`WAIT: IN 1`);
  2. a `READY` bit tesztelése (`CPI READY`);
  3. ha az eszköz még nincs kész, visszaugrás az 1. lépésre (`JNZ WAIT`); ha kész, az adatszó tényleges beolvasása/kiírása (`IN 2`).
- **Hátránya:** a folyamatos ciklusbeli várakozás (*busy waiting*) **pazarolja a CPU számítási idejét**.

#### 3. Megszakításos I/O-vezérlés
- A CPU várakozási idejének minimalizálására az átvitel tényleges időpontját **maga a periféria jelzi megszakításkéréssel**.
- **Egy adatátvitel 7 lépéses folyamata:**
  1. az I/O cím alapján kiválasztódik az I/O port;
  2. a CPU beírja a kiszolgálási igényt a port parancsregiszterébe (`CR`), majd **más programot futtat tovább**;
  3. a periféria előállít és betölt egy adatszót az adatbemeneti regiszterbe (`DIR`);
  4. amint az adat készen áll, a periféria **megszakításkérést** küld a CPU-nak;
  5. a megszakításkiszolgáló rutin beolvassa az állapotregisztert (`SR`), amelynek `READY` bitje igazolja az adat meglétét;
  6. a CPU beolvassa az adatbemeneti regiszter tartalmát az akkumulátorba (pl. Intel `IN X` utasítás);
  7. a következő gépi utasítás (pl. `STORE` vagy `ADD`) eltárolja az akkumulátorból az adatot a memóriába vagy műveletet végez vele.

<p align="center"><img src="figs/adatatvitel_vegrehajtasa.png" width="460" alt="Kétutasításos adatátvitel az I/O port, a CPU akkumulátora és a memória között"><br><em>Programozott/megszakításos adatátvitel memória és I/O port között: minden adatszó két CPU-utasítással (pl. IN X + STORE, illetve LOAD + OUT X) a CPU akkumulátorán halad keresztül</em></p>

- **Értékelése:** a lekérdezéses módszernél sokkal kevesebb CPU-időt köt le, de az adat továbbra is a CPU-n halad át, így nagy sebességű blokkos eszközökhöz (pl. merevlemez) már nem elég gyors.

---

### 3.4 Különálló I/O címtér és memóriában leképezett I/O

A processzor az I/O portok regisztereit kétféle címtér-szervezéssel érheti el:

#### 1. Különálló (izolált) I/O címtér (*port-mapped / isolated I/O*)
- A CPU, a memória és az I/O egységek közös rendszersínen kommunikálnak, de a **memóriacímtér és az I/O címtér logikailag teljesen elkülönül**.
- Ugyanaz a fizikai címsín használható mindkét tér címzésére; megkülönböztetésükre külön vezérlőjelek szolgálnak: a memória-hozzáférést az **`MREQ`** (*Memory Request*), az I/O-port-hozzáférést az **`IORREQ`** (*I/O Request*) – vagy egy közös **`M/IO`** – vezérlővonal jelzi.
- Az I/O cím rendszerint **rövidebb**, mint a memóriacím (pl. 8 vagy 16 bit), és eléréséhez **külön dedikált I/O gépi utasítások** szükségesek (pl. Intel x86: `IN`, `OUT`).

<p align="center"><img src="figs/kulonallo_io_cimter.png" width="540" alt="Különálló memória- és I/O-címtér közös cím- és adatsínen M/IO vezérlővonallal"><br><em>Különálló I/O címtér: azonos cím- és adatsínen az M/IO (MREQ / IORREQ) vezérlőjel dönti el, hogy az operatív tár vagy egy I/O port van-e megszólítva</em></p>

#### 2. Memória címtérben leképezett I/O (*memory-mapped I/O – MMIO*)
- Lényege a **címtérmegosztás**: az egységes memóriacímtér egy kijelölt tartományát az I/O eszközök regiszterei (illetve kártyamemóriái) foglalják el, amelyet a CPU és a periféria közösen lát.
- Nincs szükség speciális I/O utasításokra: a CPU **közönséges memória-utasításokkal (`LOAD`, `STORE`, aritmetikai/logikai utasítások)** közvetlenül olvassa és írja a periféria regisztereit.
- Az ilyen egységek közvetlenül a memóriasínre csatlakoznak, így **akkora átviteli sebességet érhetnek el, amekkorát a memóriarendszer és a síncsatlakozás biztosít**.
- **Legtipikusabb példa:** a PC grafikus alrendszerének **képernyőmemóriája (*frame buffer*)**, amelyet a processzor közvetlenül memóriaterületként címez.

<p align="center"><img src="figs/memoria_lekepezett_io.png" width="520" alt="Memória címtérben leképezett I/O felépítése és sínkapcsolata"><br><em>Memóriában leképezett I/O: a perifériával kommunikáló címtartomány a processzor memóriacímterének része</em></p>

#### A két címzési mód összehasonlítása

| Szempont | Különálló I/O címtér | Memóriában leképezett I/O (MMIO) |
| :--- | :--- | :--- |
| **Címtér** | Önálló I/O címtér; a teljes memóriacímtér szabad marad a RAM-nak. | A memóriacímtér egy részét lefoglalja az I/O eszközök számára. |
| **Címhossz és dekódolás** | Rövidebb I/O címek → egyszerűbb címdekóder a kártyákon. | Teljes memóriacím-szélesség dekódolása szükséges. |
| **Vezérlővonalak** | Külön `MREQ` és `IORREQ` (vagy `M/IO`) megkülönböztető jel kell. | Egységes memória `READ` / `WRITE` vezérlőjelek elegendők. |
| **Használt utasítások** | Csak néhány speciális I/O utasítás (pl. `IN`, `OUT`). | A CPU **teljes memória-utasításkészlete** (`LOAD`, `STORE`, `ADD`, bitműveletek…). |
| **Sebesség és példa** | Hagyományos x86 I/O portok. | Memóriasín-sebességű elérés (pl. grafikus *frame buffer*, RISC gépek). |

---

### 3.5 Adatátviteli (I/O) csatorna és I/O processzor (IOP)

#### Közös alapelv és utasítástípusok

A központi egység és a sokféle periféria közötti nagy sebességkülönbség miatt nagy teljesítményű rendszerekben a részletes perifériakezelést **önálló, intelligens, programozható hardvermodulokra** bízzák. A CPU csupán egy magas szintű parancssorozatot ad át, a modul pedig a továbbiakban **autonóm módon** vezérli az I/O folyamatot, felszabadítva a CPU-t a szoftveres eszközkezelés alól.

A beviteli/kiviteli folyamatok irányítására **háromféle I/O utasítástípus** szolgál:
1. **vezérlőutasítások** (pl. fejpozicionálás, üzemmódváltás),
2. **periféria-állapot lekérdező utasítások**,
3. **adatátviteli utasítások** (olvasás/írás memória és periféria között).

#### 1. Adatátviteli csatorna (I/O csatorna)
- Saját, programozott vezérlővel rendelkező egység, amely a memóriában tárolt *csatornaprogram* irányítása alatt, a CPU-tól függetlenül bonyolítja az adatátvitelt a perifériák és az operatív tár között. Elsősorban **nagyszámítógépekre (*mainframe*)** jellemző; felfogható **egyszerűsített I/O processzorként**, amely kifejezetten az átvitel autonóm irányítására specializálódott.
- **Két fő típusa:**
  - **Szelektor csatorna:** egyszerre **egyetlen gyors periféria** (pl. mágneslemez-egység) dedikált, nagy sebességű blokkos kiszolgálását végzi.
  - **Multiplexor csatorna:** egyszerre **több lassú periféria** párhuzamos kiszolgálására képes **időosztásos** üzemmódban.

#### 2. I/O processzor (IOP)
- A csatorna továbbfejlesztése: a CPU-tól függetlenül működő, **saját utasításkészlettel** rendelkező specializált processzor, amely **saját perifériasínt** (I/O busz, PCI, AGP) vezérel.
- **Fő különbség a csatornához képest:** az IOP az adatátvitel puszta szervezésén túl **általános adatfeldolgozási képességekkel** (pl. karakterkód- és formátumkonverzió, hibafelismerés és -javítás, kicsomagolás/pufferelés) is rendelkezik.

<p align="center"><img src="figs/iop_mukodese.png" width="520" alt="Az I/O processzor (IOP), a CPU és a közös operatív tár együttműködése"><br><em>Az IOP működése: a CPU és az IOP közös operatív táron osztozik a rendszerbuszon keresztül, az IOP pedig külön I/O buszon vezérli a perifériákat</em></p>

**A CPU és az IOP együttműködése:**
- A CPU és az IOP **megosztva éri el a közös operatív tárat** a rendszerbuszon keresztül.
- Az operatív tár három funkcionális területet tart fenn:
  1. a **CPU saját programját**,
  2. az **IOP által végrehajtott önálló I/O programot**,
  3. egy közös **CPU–IOP kommunikációs régiót**, amelyen keresztül a két processzor **üzenetek formájában** cserél paramétereket (a CPU ide írja be például a végrehajtandó I/O program kezdőcímét és a használni kívánt periféria címét).
- A két processzort emellett **speciális közvetlen vezérlővonalak** is összekötik (figyelemfelhívás/megszakítás, valamint a DMA-hoz hasonló rendszersín-arbitrálás és sínfoglalás céljából).
