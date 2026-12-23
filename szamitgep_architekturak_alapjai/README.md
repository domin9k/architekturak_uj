# Számítógép-architektúrák alapjai – Jegyzet

Ez a jegyzet az **Óbudai Egyetem Alba Regia Kar (Mérnöki Intézet)** *Számítógép Architektúrák Alapjai – Alapfogalmak* című előadásanyaga alapján készült.

---

## 1. Digitális és analóg jelek. A digitalizáció szerepe és a számítógép fejlődési trendje

![Analóg és digitális jel](analog_digitalis_jel.png)

### Analóg és digitális jelek
* **Analóg jel:** időben és amplitúdóban **folytonos** (pl. hagyományos hanglemez / Vinyl).
* **Digitális jel:** időben és amplitúdóban **diszkrét** (pl. CD, bináris kódolt jelek).

### A digitalizáció lépései és szerepe
Az analóg jelet digitalizálhatjuk, melynek három fő lépése:
1. **Mintavételezés** (időbeli diszkretizálás)
2. **Kvantálás** (amplitúdóbeli diszkretizálás)
3. **Kódolás** (bináris számokkal való ábrázolás)

> **Fontos:** A digitalizáció során **minden esetben adatot veszítünk** (a folytonos jelből véges pontosságú közelítés lesz).

**A digitális ábrázolás előnyei:**
* Az adatok azonos eszközökkel **tárolhatók** és **feldolgozhatók**,
* feldolgozás és átvitel közben **titkosíthatók**,
* **hiba- és zajmentesen továbbíthatók**.

### A digitális elektronikus számítógép fogalma és fejlődése
* A digitális elektronikus számítógépet az különbözteti meg a számológéptől, hogy **tárolt programmal rendelkezik**.
* **Hardverből** (elektronikus alkatrészek rendszere) és **szoftverből** (a hardvert vezérlő kód) épül fel; a kettő egymás nélkül nem működik.
* **Firmware:** a hardverbe beégetett kód (a szoftver és hardver közötti réteg).
* **Kompromisszum:** minél több funkciót valósítunk meg hardveresen, annál nagyobb a számítási teljesítmény, viszont a hardver merev és nehezen módosítható.
* **Fejlődési trend:**
  `ENIAC (1946)` → `Mainframe-ek / Szuperszámítógépek (ILLIAC IV, Videoton R10)` → `Mikroprocesszor (Intel 4004, 1971)` → `IBM PC (1981), GUI (Windows)` → `LAN / WAN / Wi-Fi` → `Mobil eszközök` → `GRID és Cloud Computing`.

---

## 2. Az architektúra fogalma, hatszintű modellje (Tanenbaum), logikai és fizikai architektúra

### Az architektúra fogalma (Amdahl, 1964)
> *„A számítógép azon felépítése, amelyet egy alacsony szinten programokat fejlesztő szakembernek kell ismernie ahhoz, hogy korrekt programokat tudjon írni egy gépre.”*

* **Tartalmazza:** a regiszterek és memória deklarálását, az utasításkészletet, utasításszerkezetet, címzési módokat, utasításkódokat.
* **Nem tartalmazza:** az implementációt (tényleges hardverstruktúrát) és a megvalósítás módját (áramköri technológiát).

### Logikai és fizikai architektúra
Minden emberi alkotásnak két alapvető aspektusa van:
* **Logikai architektúra („Miért?”):** funkcionális specifikáció – mire lesz jó az alkotás, mi a feladata (adatot tárol, adatot továbbít, adatot dolgoz fel). A társadalmi igények határozzák meg.
* **Fizikai architektúra („Hogyan?”):** megvalósítás – hogyan válik az elméleti logikai architektúra kézzel foghatóvá.

### Az architektúra hatszintű modellje (Tanenbaum)

![Tanenbaum hatszintű modellje](tanenbaum_6szint.png)

| Szint | Elnevezés | Kategória | Kapcsolat az alatta lévő szinttel |
| :--- | :--- | :--- | :--- |
| **Level 5** | Probléma-orientált nyelvek szintje | Szoftver | Fordítás (*compiler*) |
| **Level 4** | Assembly nyelvi szint | Szoftver | Fordítás (*assembler*) |
| **Level 3** | Operációs rendszer gépi szintje | Szoftver | Részleges értelmezés (*OS*) |
| **Level 2** | **Utasításkészlet-architektúra (ISA)** | **Határvonal** | Értelmezés (*mikroprogram*) vagy közvetlen végrehajtás |
| **Level 1** | Mikroarchitektúra szint | Hardver | Hardver |
| **Level 0** | Digitális logikai szint | Hardver | – |

---

## 3. A Neumann számítási modell részletes ismertetése

![Neumann számítási modell állapottér](neumann_allapotter.png)

A **számítási modell** meghatározza a specifikációs eszközt (programozási nyelv) és a végrehajtó eszközt (számítógép-architektúra). Minden ma használt általános célú számítógép a **Neumann-modellre** épül (szuperskalár processzorokban kiegészülve az adatfolyam-modellel).

### Alapfogalmak
* **Adat:** az információ legkisebb, önmagában nem értelmezett egysége (kódolt jel, szimbólum, mintázat).
* **Információ:** egymással relációba és kontextusba helyezett adatok összessége, amely csökkenti a bizonytalanságot (entrópiát).
* **Változó:** nevesített adatelem a programozási nyelvekben. A fordítóprogram memória- vagy regisztercímeket rendel hozzájuk.
* **Vezérlési, adat- és állapottér:**
  * **Vezérlési tér:** a program utasításainak sorozata.
  * **Adat tér:** az input és output adatok, változók.
  * **Állapot tér:** a `PC` (utasításszámláló regiszter) és az állapotjelzők (*flag*-ek).

### A Neumann számítási modell mint véges automata
A Neumann-modell **állapot-átmenet szemantikát** követ, így olyan **véges automatának** tekinthető, amelynek pillanatnyi állapotát három dolog határozza meg:
1. az **összes deklarált változó** aktuális értéke,
2. az **utasításszámláló regiszter (`PC`)** aktuális értéke,
3. minden, a számítás szempontjából lényeges **állapotjelző (`flag`)** aktuális értéke.

Minden utasítás lehívása után a `PC` inkrementálódik, a végrehajtás végén pedig az eredmény az adattérbe íródik, és az értékétől függően frissülnek az **állapotjelzők** (ez teszi lehetővé a feltételes elágazásokat).

### Többszörös értékadás és hátránya
* A Neumann-modellben a **többszörös értékadás megengedett**: egy változó a program futása során új értékeket kaphat (pl. ciklusváltozó: `a = 0; do { a = a + 1; } while(true);`).
* **Hátránya:** a változók aktuális értéke **múltérzékeny** (nem hivatkozás-független). Az érték függ attól, hogy eddig mely utasítások futottak le, és egy ciklus hányadik iterációjában hivatkozunk rá – ez megnehezíti a párhuzamosítást és a programhelyesség bizonyítását.

---

## 4. A mikroarchitektúra fogalma és a hagyományos szekvenciális mikroarchitektúra

![Szekvenciális mikroarchitektúra](szekvencialis_mikroarchitektura.png)

A **CPU belső architektúráját mikroarchitektúrának**, míg a processzor külső környezetét (memória, I/O, busz) **makroarchitektúrának** nevezzük.

### A szekvenciális mikroarchitektúra fő elemei
* **CU (Control Unit – vezérlőegység):** a programvezérlő rész; utasításokat hív le, dekódol és vezérlőjeleket generál.
* **ALU (Arithmetical Logical Unit – műveleti egység):** az adatfeldolgozó rész; elvégzi az aritmetikai és logikai műveleteket ($B = f(A)$).
* **Regiszterek:** a CPU-n belüli leggyorsabb tárolóelemek:
  * **Általános célú regiszterek:** operandusok, részeredmények tárolása.
  * **Speciális regiszterek:** pl. utasításszámláló (`PC`), utasításregiszter (`IR`), állapotregiszter (`Flags`), veremmutató (`SP`).
* **Adatút és vezérlőjelek:** az ALU, a regiszterek és a rendszerbusz (adat-, cím- és vezérlőbusz) közötti belső összeköttetés, amelyet a CU vezérlőjelei irányítanak.

---

## 5. Utasításszintű architektúra (ISA – Instruction Set Architecture)

Az **ISA** az, ami a gépi szintű programozónak a számítógépből látszik. **Ez a szint (Level 2) választja el a szoftvert a hardvertől.**

### Jellemzői
* A fordítóprogram kimenete (eltekintve az operációs rendszer hívásoktól és a szimbolikus assemblytől).
* **Kompatibilitás:** két különböző felépítésű processzor akkor kompatibilis egymással, ha **ISA szinten megegyeznek**.
* Tartalmazza az utasításkészletet, a regisztermodellt, a címzési módokat, az adattípusokat és a memóriamodellt.

### A számítógép üzemmódjai ISA szinten
1. **Kernel mód:** az operációs rendszer futtatására szolgál; **minden utasítás** végrehajtható.
2. **Felhasználói mód:** felhasználói programok futtatására szolgál; **nem engedélyezi bizonyos érzékeny (privilegizált) utasítások** végrehajtását a rendszer védelme érdekében.

### Az adatmanipulációs fa jelentősége és szintjei
Az adatfeldolgozási feladat a legmagasabb szintű absztrakciótól a tényleges fizikai végrehajtásig rétegekbe szerveződik:
`Feladat` → `Algoritmus` → `Művelet` → `Programozási nyelv` → `Utasítás` → `Program` (`Input adatok` → `Output adatok`).

---
*Készült az Óbudai Egyetem Alba Regia Kar előadásanyaga (Kratochwill Dominik; Dr. Seebauer Márta anyaga) alapján.*
