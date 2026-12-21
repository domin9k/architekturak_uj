# Számítógép architektúrák alapjai – ILP (7 tétel)

> **Források:** a 2026–27-es *Tételek_végleges.pdf* tételsor, az *Archi_merged.pdf* „Utasításszintű párhuzamos processzorok – Futószalag” fejezete (359–420. oldal, Kratochwill Dominik – Dr. Seebauer Márta és prof. Dr. Sima Dezső ábrái/anyaga alapján), valamint a *Fontos_abrak.pdf* kiemelt ábrái.

**Tartalomjegyzék**

1. [1. tétel – Utasítás szintű párhuzamosítás. Adat-, vezérlés- és erőforrás-függőségek](#1-tétel--utasítás-szintű-párhuzamosítás-adat--vezérlés--és-erőforrás-függőségek)
2. [2. tétel – Regiszterátnevezés, nyilvántartása, folyamata és az átnevező pufferek megvalósítása (ART, ÁPT, ROB, DRIS)](#2-tétel--regiszterátnevezés-az-átnevezések-nyilvántartási-módja-az-átnevezés-folyamata-kibocsátáshoz-és-kiküldéshez-kötött-operandus-behívás-esetén-átnevező-pufferek-megvalósítása-összevont-és-külön-átnevező-regisztertár-rob-és-dris)
3. [3. tétel – Műveleti függőség, késleltetés, várakoztatás; behívási függőség, késleltetés, várakoztatás; ismétlési késleltetés](#3-tétel--műveleti-függőség-műveleti-késleltetés-műveleti-várakoztatás-behívási-függőség-behívási-késleltetés-behívási-várakoztatás-ismétlési-késleltetés)
4. [4. tétel – Kibocsátási ráta és politika; blokkoló és várakoztatott kibocsátás; kibocsátás és kiküldés; várakoztató állomások; operandus-behívás](#4-tétel--kibocsátási-ráta-és-kibocsátási-politika-blokkoló-és-várakoztatott-kibocsátás-utasítások-várakoztatása-kibocsátás-és-kiküldés-a-várakoztató-állomások-típusai-kibocsátáshoz-és-kiküldéshez-kötött-operandus-behívás)
5. [5. tétel – Elágazástípusok, Grohorski statisztikai becslései, spekulatív elágazás-feldolgozás és elágazás-becslési módszerek](#5-tétel--elágazástípusok-grohorski-elágazás-statisztikai-becslései-spekulatív-elágazás-feldolgozás-elágazás-becslési-módszerek-rögzített-statikus-és-dinamikus-becslés)
6. [6. tétel – Az utasítások párhuzamos végrehajtása és befejeződése. Processzor és memória konzisztencia. ROB használata](#6-tétel--az-utasítások-párhuzamos-végrehajtása-és-befejeződése-processzor-és-memória-konzisztencia-rob-használata-a-soros-konzisztencia-megőrzésére)
7. [7. tétel – Szuperskalár processzorok megjelenése, fejlődése, jellemzői, főbb feladatai; párhuzamos dekódolás és elődekódolás](#7-tétel--szuperskalár-processzorok-megjelenésük-fejlődésük-főbb-jellemzőik-a-szuperskalár-feldolgozás-főbb-feladatai-párhuzamos-dekódolás-az-elődekódolás-jelentősége)

---

## 1. tétel – Utasítás szintű párhuzamosítás. Adat-, vezérlés- és erőforrás-függőségek.

### 1.1 Az utasításszintű párhuzamosítás (ILP) fogalma és helye az architektúrák között

A párhuzamos számítógép-architektúrák modern osztályozásában két fő ágat különböztetünk meg: az **adatpárhuzamos (`SIMD`:** vektor- és tömbprocesszorok) és a **funkcionálisan párhuzamos architektúrákat**. A funkcionális párhuzamosság három szemcsézettségi szinten hasznosítható:
1. **Utasításszinten párhuzamos architektúrák (`ILP` – *Instruction-Level Parallelism*):** finom szemcsézettségű párhuzamosság, amelyet közvetlenül a processzor architektúrája/mikroarchitektúrája (és a fordítóprogram) hasznosít.
2. **Szálszinten párhuzamos architektúrák (*TLP*):** közepes szemcsézettség (többszálas és többmagos processzorok).
3. **Folyamatszinten párhuzamos architektúrák (`MIMD`):** durva/közepes szemcsézettség (multiprocesszorok és multiszámítógépek).

<p align="center"><img src="figs/parhuzamos_osztalyozas.png" width="660" alt="A párhuzamos számítógép-architektúrák modern osztályozása"><br><em>A párhuzamos számítógép-architektúrák modern osztályozása: az ILP három alcsoportja a futószalag, a VLIW és a szuperskalár processzor</em></p>

#### Az ILP lényege, feltétele és három fő géposztálya

Az **utasításszintű párhuzamosítás (`ILP`)** során egy hagyományos, sorosan megírt program egymást követő gépi utasításainak **átlapolt, illetve párhuzamos végrehajtása az ISA-szint alatt, a mikroarchitektúra szintjén** (egyetlen CPU-magon belül) valósul meg, az utasítások szükség szerinti átrendezésével a számítási teljesítmény növelése érdekében. *(Kivétel a `VLIW`, ahol a párhuzamos utasításcsomagok összeállítását statikusan a fordítóprogram végzi.)*

- **Alapvető feltétel:** a párhuzamosítás és átrendezés ellenére **a program eredeti logikája (soros konzisztenciája) nem sérülhet** – az eredménynek meg kell egyeznie a soros végrehajtás eredményével.

**Az ILP architektúrák három fő osztálya:**
1. **Futószalag (*pipeline*) processzorok:** az utasítás-végrehajtást részfeladatokra (pl. `F` – behívás, `D` – dekódolás, `E` – végrehajtás, `WB` – eredménybeírás) bontják, és az egymást követő utasítások fázisait **időben átlapolva** hajtják végre (ideális esetben ciklusonként 1 utasítás fejeződik be, szemben a tisztán skalár feldolgozás $k$ ciklus/utasítás sebességével).
2. **`VLIW` (*Very Long Instruction Word*) processzorok:** több párhuzamos végrehajtó egységgel dolgoznak, de a párhuzamos végrehajtást **statikus ütemezéssel** (fordítási időben a fordítóprogram által összeállított hosszú utasításszavakkal) oldják meg.
3. **Szuperskalár processzorok:** ciklusonként több utasítást bocsátanak ki és hajtanak végre párhuzamosan, **dinamikus (futásidejű, hardveres) ütemezéssel**.

<p align="center"><img src="figs/atlapolas.png" width="560" alt="Átlapolt (alapfutószalagos) és skalár utasításfeldolgozás összehasonlítása (Fontos_abrak.pdf)"><br><em>Átlapolt végrehajtás 4 fokozatú (F, D, E, WB) alapfutószalagon a hagyományos skalár feldolgozással összevetve (Fontos_abrak.pdf)</em></p>

---

### 1.2 A párhuzamos feldolgozást korlátozó függőségek

Az utasítások párhuzamos vagy átlapolt végrehajtásának alapvető korlátját a **függőségek** jelentik, amelyek három fő csoportba sorolhatók:
1. **adatfüggőségek** (egy utasítás olyan operandusra hivatkozik, amelyet egy korábbi utasítás használ vagy állít elő),
2. **vezérlési függőségek** (a következőként végrehajtandó utasítás egy elágazási feltétel kiértékelésétől függ),
3. **erőforrás-függőségek** (több utasítás egyidejűleg ugyanazt a hardvereszközt / végrehajtó egységet igényli).

---

### 1.3 Adatfüggőségek és osztályozásuk

**Adatfüggőségről** akkor beszélünk, ha ugyanannak a programnak két egymást követő utasítása **ugyanazt a regiszter- vagy memória-operandust** használja – **kivéve** azt az esetet, amikor az operandus mindkét utasításban csupán *forrásoperandusként* szerepel (két egymást követő olvasás – `RAR` – nem okoz függőséget).

<p align="center"><img src="figs/adatfuggosegek_osztalyozasa.png" width="580" alt="Az adatfüggőségek osztályozása jellegük és az operandus típusa szerint"><br><em>Az adatfüggőségek teljes osztályozása jellegük (lineáris sorozatban vs. ciklusmenetek között) és az érintett operandus típusa (regiszter vagy memória) szerint</em></p>

#### A) Lineáris utasítássorozatban fellépő adatfüggőségek

Legyen $i_k$ a programsorrendben korábbi, $i_l$ pedig a későbbi utasítás:

1. **`RAW` (*Read After Write* – írást követő olvasás, folyamatfüggőség):**
   - Az $i_l$ utasítás **forrásoperandusként** használja azt az adatot, amelyet a megelőző $i_k$ utasítás állít elő céloperandusként.
   - Ez **valódi adatfüggőség**, mert a program adatáramlásából fakad, így **nem szüntethető meg** (legfeljebb a várakoztatási ideje csökkenthető adat-visszacsatolással és átütemezéssel).
   - Két alfaja van aszerint, hogyan áll elő a várt adat:
     - **Behívási függőség:** a szükséges operandust előbb memóriából/gyorsítótárból kell betölteni:
       ```text
       i1:  load  r1, a        // r1 ← (a)
       i2:  add   r2, r1, r1   // r2 ← (r1) + (r1)
       ```
     - **Műveleti függőség:** a szükséges operandust a megelőző utasítás aritmetikai–logikai művelet eredményeként állítja elő:
       ```text
       i1:  mul   r1, r4, r5   // r1 ← (r4) * (r5)
       i2:  add   r2, r1, r1   // r2 ← (r1) + (r1)
       ```

2. **`WAR` (*Write After Read* – olvasást követő írás, ellenfüggőség):**
   - A későbbi $i_l$ utasítás eredményét ugyanarra a regiszter-/memóriahelyre kell beírni, amelyet a korábbi $i_k$ utasítás még **forrásoperandusként** olvas. Sorrenden kívüli végrehajtásnál $i_l$ nem írhatja felül az operandust, mielőtt $i_k$ beolvasta volna!
   - Ez **álfüggőség (névfüggőség)**, mert kizárólag ugyanazon tárolónév újrahasznosítása okozza, és **regiszterátnevezéssel megszüntethető** ($i_l$ célregiszterét egy szabad átnevező regiszterre, pl. `r36`-ra cserélve):
     ```text
     Eredeti (WAR):                 Regiszterátnevezés után (független):
     i1:  mul  r1, r2, r3           i1:  mul  r1,  r2, r3
     i2:  add  r2, r4, r5           i2:  add  r36, r4, r5
     ```

3. **`WAW` (*Write After Write* – írást követő írás, kimeneti függőség):**
   - Mind a korábbi $i_k$, mind a későbbi $i_l$ utasítás **ugyanarra a célhelyre** írja eredményét. Ha a gyorsabb $i_l$ előbb fejeződne be és a lassabb $i_k$ később írná felül a regisztert, a későbbi utasításokra nézve hibás (régi) érték maradna benne.
   - Ez is **álfüggőség**, amely **regiszterátnevezéssel teljesen megszüntethető**:
     ```text
     Eredeti (WAW):                 Regiszterátnevezés után (független):
     i1:  mul  r1, r2, r3           i1:  mul  r1,  r2, r3
     i2:  add  r1, r4, r5           i2:  add  r36, r4, r5
     ```

#### B) Ciklusokban fellépő adatfüggőség – Ismétlési függőség

**Ismétlési (*recurrence / loop-carried*) függőségről** akkor beszélünk, ha egy ciklusmag valamely utasítása olyan értékre hivatkozik, amelyet **egy korábbi ciklusmenetben** számított ki a program:

```fortran
do i = 2, n
    x(i) = a(i) * x(i-1) + b
enddo
```

- Az ismétlési függőség **$k$-ad rendű**, ha az utasítás a megelőző $k$ ciklusmenetben előállított értékekre hivatkozik:
  $$x(i) = f\bigl(a(i),\, x(i-1),\, x(i-2),\, \dots,\, x(i-k)\bigr)$$
- A gyakorlatban leggyakoribb az **elsőrendű lineáris ismétlési függőség** ($k=1$). Jelentősége, hogy vektorprocesszoroknál megakadályozhatja a ciklusok vektorizálását, ILP processzoroknál pedig korlátozza a ciklusmenetek átlapolását (szoftveres futószalag-ütemezést).

---

### 1.4 Vezérlési és erőforrás-függőségek

#### Vezérlési függőségek
Minden **feltételes elágazás, feltételes szubrutinhívás és feltételes ugrás** a logikailag utána következő utasítások végrehajtását függővé teszi a feltétel kiértékelésének eredményétől:

```text
        mul   r1, r2, r3
        jz    zproc          // ha az eredmény 0, ugrás zproc-ra
        sub   r4, r1, r1     // csak akkor hajtandó végre, ha Z = 0
zproc:  load  r1, x          // célutasítás, ha Z = 1
```

Amíg a feltétel és az ugrási célcím nem ismert, a processzor nem tudja biztosan, melyik ágon kell folytatni a behívást – ezért a sűrűn előforduló feltételes elágazások komoly teljesítménykorlátot jelentenek az ILP processzorok számára (kezelésükre spekulatív elágazásbecslést alkalmaznak, lásd 5. tétel).

#### Erőforrás-függőségek (struktúrafüggőségek)
Két utasítás akkor áll egymással **erőforrás-függőségben**, ha a párhuzamos végrehajtásukhoz **ugyanarra a hardvereszközre – végrehajtó egységre (`VE`)** (vagy sínre, regisztertár-portra) lenne szükségük:

```text
div   r1, r2, r3
div   r4, r2, r5
```

Ha csak egyetlen osztó egység áll rendelkezésre (vagy az nem teljesen futószalagosított), a lefoglalt `VE` csak az utasítás típusától függő **ismétlési késleltetés** letelte után képes fogadni a következő utasítást. Az erőforrás-függőségek a végrehajtó egységek többszörözésével és teljes futószalagosításával mérsékelhetők.

---

## 2. tétel – Regiszterátnevezés. Az átnevezések nyilvántartási módja. Az átnevezés folyamata kibocsátáshoz és kiküldéshez kötött operandus-behívás esetén. Átnevező pufferek megvalósítása: összevont és külön átnevező regisztertár, ROB és DRIS.

### 2.1 A regiszterátnevezés célja, alapelve és fajtái

- **Célja:** az **ál-adatfüggőségek (`WAR` és `WAW`) megszüntetése** azáltal, hogy a célregiszter minden újabb felülírásához egy-egy új, szabad fizikai **átnevező regisztert (átnevezőpuffert)** rendel a processzor, majd az ezt olvasó későbbi utasítások forráshivatkozásait is erre az új regiszterre irányítja át.
- **Háromoperandusú belső alak:** kétoperandusú ISA-utasításoknál (pl. x86) az átnevezés háromoperandusú belső formát feltételez:
  - eredeti: `ad r1, r2` $\quad\Rightarrow\quad r_1 \leftarrow (r_1) + (r_2)$
  - átnevezve: `ad r1, r2, r11` $\quad\Rightarrow\quad r_{11} \leftarrow (r_1) + (r_2)$
- **Megvalósítási módok:**
  1. **Statikus regiszterátnevezés:** fordítási időben az optimalizáló fordítóprogram végzi (korlátja az ISA-ban látható architekturális regiszterek véges száma és a futásidejű elágazások bizonytalansága).
  2. **Dinamikus regiszterátnevezés:** futásidőben maga a szuperskalár processzor végzi el hardveresen (jelentős mikroarchitekturális hardverráfordítást igényel, viszont a programozó elől rejtett, nagy számú átnevező regisztert használhat, és a dinamikus elágazásokon átívelve is működik).
- **Átnevezési ráta:** az egy ciklusban átnevezhető utasítások száma **megegyezik a processzor kibocsátási rátájával**.

---

### 2.2 Az átnevezések nyilvántartási módjai

Ahhoz, hogy a következő utasítások megtalálják, melyik átnevezőpufferben van egy-egy architekturális regiszter legfrissebb értéke, kétféle hardveres nyilvántartási módszert alkalmaznak:

<p align="center"><img src="figs/atnevezes_nyilvantartas.png" width="660" alt="Az átnevezések nyilvántartása átnevezőpufferekben (asszociatív kereséssel) és leképezőtáblában"><br><em>Az átnevezések két nyilvántartási módja: balra közvetlenül az átnevezőpufferekben asszociatív kereséssel, jobbra külön leképezőtáblával</em></p>

| Jellemző | 1. Nyilvántartás közvetlenül az átnevezőpufferekben | 2. Nyilvántartás leképezőtáblában (*Map Table*) |
| :--- | :--- | :--- |
| **Felépítés / mezők** | Minden pufferbejegyzés tartalmazza: *Érvényes hozzárendelés bit*, *Célregiszter-azonosító*, *Érték*, *Érvényes érték bit*, ***Legutolsó bit***. | Az architekturális regiszterszámmal indexelt tábla tárolja: *Érvényes hozzárendelés bit* + *ÁP-index*; külön áll az `Átnevezőpufferek` tára (*Érték*, *Érv. érték*). |
| **Hozzárendelés egyedisége** | Egy architekturális regiszterhez **egyszerre több átnevezőpuffer** is tartozhat; a legfrissebb példányt a **`Legutolsó bit = 1`** jelöli. | A leképezőtábla **egyértelmű hozzárendelést** ad: minden architekturális regiszterhez csak az aktuális (egyetlen) átnevezőpuffer indexét mutatja. |
| **Forrásoperandus kikeresése** | **Tartalom szerinti (asszociatív) keresést** igényel a *Célregiszter-azonosító* és a *Legutolsó bit* mezőkre. | Gyors, **közvetlen indexelés** az architekturális regiszterszámmal (nincs asszociatív keresés). |

---

### 2.3 Az átnevezés folyamata a két operandus-behívási politika esetén

A regiszterátnevezés pontos lépései attól függnek, hogy a processzor **kibocsátáskor** vagy csak **kiküldéskor** olvassa-e ki a forrásoperandusok értékeit.

#### A) Az átnevezés folyamata *kibocsátáshoz kötött* operandus-behívás esetén

<p align="center"><img src="figs/atnevezes_kibocsataskor.png" width="460" alt="Regiszterátnevezés folyamata kibocsátáshoz kötött operandus-behívásnál"><br><em>Regiszterátnevezés kibocsátáshoz kötött operandus-behívásnál: a VÁ-ba már kibocsátáskor bekerülnek az elérhető operandusértékek (Op1, Op2) vagy a még hiányzó átnevezőpuffer-indexek</em></p>

1. **Utasítások kibocsátásakor:**
   - **Célregiszter átnevezése:** a processzor lefoglal egy szabad bejegyzést az átnevezőpuffer-tárban (`ÁPT`), bejegyzi a célregisztert (`Érv. hozzárendelés = 1`, `Érv. érték = 0`, `Legutolsó bit = 1`; a célregiszter esetleges korábbi pufferének `Legutolsó bit`-jét `0`-ra törli, illetve frissíti a leképezőtáblát).
   - **Forrásoperandusok átnevezésének ellenőrzése és beolvasása:**
     - ha a forrásregiszter nincs átnevezve, értékét az **architekturális regisztertárból (`ART`)** olvassa be a várakoztató állomásba (`VÁ`, `V = 1`);
     - ha át van nevezve és a legutolsó átnevezőpufferben az eredmény már elkészült (`Érv. érték = 1`), az **értéket az `ÁPT`-ből** olvassa be a `VÁ`-ba (`V = 1`);
     - ha az átnevezett pufferben az érték még **nem áll rendelkezésre** (`Érv. érték = 0`), akkor az érték helyett **az átnevező regiszter sorszáma (indexe)** és **`V = 0` érvényességi bit** kerül a `VÁ` operandusmezőjébe.
2. **A művelet elvégzése után (amikor a `VE` elkészül):**
   - **`VÁ` frissítése:** az előállított eredményt közvetlenül beírja a `VÁ`-k mindazon operandusmezőibe, amelyek erre az átnevezőpuffer-indexre vártak, és `V`-bitjüket `1`-be állítja;
   - **`ÁPT` frissítése:** az eredmény bekerül a kijelölt átnevezőpufferbe, és annak `Érv. érték` bitje `1`-re vált.
3. **A nem használt átnevezőpufferek visszanyerése (felszabadítása):**
   - a soros konzisztencia megtartásához az eredményeket a processzor **szigorúan programsorrendben** írja át az `ÁPT`-ből az `ART`-be;
   - egy puffer akkor szabadítható fel (`Érv. hozzárendelés ← 0`, végmutató továbbléptetése), amikor az utasítás befejeződött (értéke átkerült az `ART`-be), és az adott architekturális regisztert egy későbbi utasítás már újra átnevezte.

> **Működési példa a diákról (`mul r2, r0, r1` → `ad r3, r1, r2` → `sub r2, r0, r1`):**
> - `mul r2, r0, r1`: `r2` megkapja a `3`-as szabad átnevező regisztert (`Érv. érték = 0, Legutolsó = 1`), `r0` és `r1` érvényes értékei (`0` és `10`) bekerülnek a `VÁ`-ba.
> - `ad r3, r1, r2` (`RAW` függőség `r2`-n): `r3` új átnevező regisztert kap (`4`), `r1=10` érvényesként behívható, `r2` viszont még nem készült el, így a `VÁ`-ba a **`3`-as átnevezőpuffer-azonosító** és `V=0` kerül.
> - `sub r2, r0, r1` (`WAW` álfüggőség `r2`-n!): `r2` **újabb átnevező regisztert kap (`5`)**, annak `Legutolsó bit`-je `1` lesz, míg a `3`-as bejegyzés `Legutolsó bit`-je `0`-ra vált – így a `mul` később elkészülő eredménye a `3`-as pufferbe (és az `ad` utasításhoz) kerül, nem keveredik össze a `sub` eredményével!

#### B) Az átnevezés folyamata *kiküldéshez kötött* operandus-behívás esetén

<p align="center"><img src="figs/atnevezes_kikuldeskor.png" width="460" alt="Regiszterátnevezés folyamata kiküldéshez kötött operandus-behívásnál"><br><em>Regiszterátnevezés kiküldéshez kötött operandus-behívásnál: a VÁ csak rövid átnevezett regiszterazonosítókat (Rc', Rf1', Rf2') tárol, az értékek beolvasása kiküldéskor történik</em></p>

1. **Utasítások kibocsátásakor:**
   - a célregiszter átnevezése ($R_c \to R_c'$),
   - a forrásoperandusok átnevezése a leképezőtáblával ($R_{f1}, R_{f2} \to R_{f1}', R_{f2}'$),
   - a `VÁ`-ba **csak a műveleti kód (`OC`) és a rövid átnevezett regiszterazonosítók** ($R_c', R_{f1}', R_{f2}'$) íródnak be (értékek még nem!).
2. **Utasítások kiküldésekor:**
   - az `ÁP` / `ART` érvényességi bitjei alapján a végrehajthatóság vizsgálata (rendelkezésre áll-e mindkét forrásoperandus),
   - a kész forrásoperandusok (`Op1`, `Op2`) beolvasása közvetlenül a `VE` bemenetére.
3. **A művelet elvégzése után:**
   - kizárólag az **`ÁPT` frissítése** történik meg (a `VÁ`-kat nem kell értékekkel frissíteni!).
4. **A nem használt átnevezőpufferek visszanyerése:**
   - a puffer akkor szabadítható fel, ha már **pontosan annyiszor olvasták ki**, ahány függő utasításban forrásként szerepelt – ennek követésére minden pufferhez **használati számlálót** alkalmaznak.

---

### 2.4 Átnevező pufferek megvalósítási módjai

Az átnevezőpufferek és az architekturális regisztertár (`ART`) fizikai elhelyezése szerint **négy megvalósítási módot** különböztetünk meg:

<p align="center"><img src="figs/atnevezopufferek_megvalositasa.png" width="660" alt="Az átnevező pufferek négy megvalósítási módja: összevont regisztertár, külön átnevező regisztertár, ROB és DRIS"><br><em>Az átnevezőpufferek négy megvalósítási módja és jellemző processzorpéldái</em></p>

1. **Összevont architekturális és átnevező regisztertár:**
   - Az architekturális és az átnevező regiszterek **egyetlen közös fizikai regisztertárban** helyezkednek el (pl. 32 architekturális regiszterhez 64 fizikai regiszter tartozik); a leképezőtábla tartja nyilván, mely fizikai regiszterek felelnek meg éppen az architekturális regisztereknek.
   - *Előnye:* az utasítás befejezésekor **nem kell adatot másolni** az átnevezőpufferből az `ART`-be, csupán a leképezés állapotát kell véglegesíteni. *(Példák: IBM Power1/Power2, Sparc64, MIPS R10000, Nx586.)*
2. **Külön átnevező regisztertár (`ÁPT` + `ART`):**
   - Az átnevező regisztertár fizikailag elkülönül az `ART`-tól: a spekulatív/ideiglenes eredmények az `ÁPT`-be kerülnek, majd az utasítás sorrendhelyes befejezésekor átmásolódnak az `ART`-be. *(Példák: PowerPC 603, 604, 620.)*
3. **Az átnevezőpufferek megvalósítása a `ROB`-ban (*Reorder Buffer* – átrendező puffer):**
   - Az átrendező puffer (`ROB`) minden egyes sora egyúttal átnevezőpufferként is működik: kibocsátáskor minden utasítás kap egy `ROB`-bejegyzést, ide íródik be a művelet eredménye, majd a `ROB` végmutatójánál innen íródik ki programsorrendben az `ART`-be. *(Példák: Intel Pentium Pro, Am29000 superscalar, Cyrix M1.)*
4. **Az átnevezőpufferek megvalósítása `DRIS`-ben (*Deferred Scheduling, Register Renaming, Instruction Shelving*):**
   - A `DRIS` (*halasztott ütemezés, regiszterátnevezés és utasításvárakoztatás*) egy **egyetlen közös, kombinált pufferstruktúra** az `ART` mellett, amely egyszerre látja el a **várakoztató állomások (`VÁ`)**, az **átnevezőpufferek** és az **átrendező puffer (`ROB`)** feladatát. *(Példák: Metaflow Lightning, AMD K6.)*

---

## 3. tétel – Műveleti függőség, műveleti késleltetés, műveleti várakoztatás. Behívási függőség, behívási késleltetés, behívási várakoztatás. Ismétlési késleltetés.

### 3.1 Futószalag-ciklusok és a valódi (`RAW`) adatfüggőség következményei

Egy tipikus fixpontos futószalag négy alapciklusra épül:
1. **Utasítás-behívási ciklus (`F`):** utasítások behívása az L1 utasítás-gyorsítótárból az utasításpufferbe.
2. **Dekódolási ciklus (`D`):** az utasítás dekódolása és a hivatkozott forrásoperandusok kiolvasása a regisztertárból.
3. **Végrehajtási ciklus (`E`):** az adatművelet elvégzése – egyszerű összeadó vagy logikai egység esetén **1 ciklus**, összetett műveleteknél (szorzás, osztás, lebegőpontos műveletek) **több ciklus**.
4. **Beírási ciklus (`WB`):** az eredmény beírása a regisztertárba (illetve elválasztó regisztereken keresztül közvetlen visszacsatolása a végrehajtó fokozat bemenetére).

A valódi (`RAW`) adatfüggőség két alapesete – a **műveleti függőség** és a **behívási függőség** – kényszerű várakozási ciklusokat (buborékokat) okozhat a futószalagon.

---

### 3.2 Műveleti függőség, műveleti késleltetés és műveleti várakoztatás

- **Műveleti függőség:** olyan valódi (`RAW`) adatfüggőség, amelynél egy utasítás által igényelt forrásoperandust egy megelőző utasítás **aritmetikai–logikai művelet eredményeként** állít elő:
  ```text
  i1:  mul  r1, r4, r5   // r1 előállítása több ciklusos művelettel
  i2:  add  r2, r1, r1   // r1-et már bemenetként használná
  ```
- **Műveleti késleltetés (*operational latency*):** az az idő (órajelciklusokban mérve), amelynek egy műveleti utasítás kibocsátása (végrehajtási fázisának kezdete) után el kell telnie ahhoz, hogy az általa előállított eredmény az őt követő, vele műveleti függőségben álló utasítás számára **bemenő adatként rendelkezésre álljon**.
  - Adat-visszacsatolást (*forwarding*) alkalmazó futószalagnál egy utasítás műveleti késleltetését **a futószalag végrehajtási fázisának hossza** határozza meg (pl. a PowerPC 603 lebegőpontos futószalagjánál a `Szorzás → Összeadás → Kerekítés` végrehajtási fázis 3 ciklus hosszú, így a műveleti késleltetés 3 ciklus).
  - **Ha a műveleti késleltetés 1 ciklus** (pl. egyszerű fixpontos ALU-összeadás adat-visszacsatolással), akkor a közvetlenül utána következő függő utasítás **várakoztatás nélkül** végrehajtható!
- **Műveleti várakoztatás (*operational stall*):** az az idő (üres ciklusok száma), amennyit egy műveleti függőségben álló utasításnak **várakoznia kell a futószalagon** az őt közvetlenül megelőző műveleti utasítás eredményére. Értéke mindig **egy ciklussal kisebb, mint a műveleti késleltetés**:

$$T_{\text{műveleti várakoztatás}} = T_{\text{műveleti késleltetés}} - 1\text{ ciklus}$$

*(Például 1 ciklusos késleltetésnél $1 - 1 = 0$ ciklus; a PowerPC 603 3 ciklusos FP-késleltetésénél $3 - 1 = 2$ ciklus várakoztatás szükséges.)*

<p align="center"><img src="figs/powerpc_kesleltetes.png" width="600" alt="A PowerPC 603 lebegőpontos futószalag ciklusai és a 3 ciklusos műveleti késleltetés"><br><em>A PowerPC 603 lebegőpontos futószalagja: adat-visszacsatolás mellett a műveleti késleltetést a végrehajtási fázis (Szorzás – Összeadás – Kerekítés, 3 ciklus) hossza szabja meg</em></p>

---

### 3.3 Behívási függőség, behívási késleltetés és behívási várakoztatás

- **Behívási függőség (*load-use dependency*):** olyan valódi (`RAW`) adatfüggőség, amelynél a keresett forrásoperandust előbb egy **adatbehívó (`LOAD`) utasításnak kell betöltenie a memóriából / adat-gyorsítótárból** a regiszterbe, hogy a rákövetkező műveleti utasítás végrehajtható legyen:
  ```text
  i1:  load  r1, a        // adat betöltése memóriából/adat-cache-ből
  i2:  add   r2, r1, r1   // behívási függőség r1-en
  ```
- **Behívási késleltetés (*load latency*):** az az idő (ciklusokban), amelynek egy adatbehívási utasítás kibocsátása után el kell telnie ahhoz, hogy a behívott adat az őt követő, vele behívási függőségben álló műveleti utasítás számára bemenő operandusként rendelkezésre álljon. *(L1 adat-cache találatnál tipikusan 2 ciklus – 1 ciklus címkiszámítás + 1 ciklus gyorsítótár-olvasás –, cache-hiba esetén viszont sok ciklus.)* Ha a behívási késleltetés 1 ciklus, nincs szükség várakoztatásra.
- **Behívási várakoztatás (*load-use stall*):** az az idő, amennyit egy adatbehívó utasítást közvetlenül követő, vele behívási függőségben álló műveleti utasításnak várakoznia kell a futószalagon. Értéke szintén **egy ciklussal kevesebb, mint a behívási késleltetés**:

$$T_{\text{behívási várakoztatás}} = T_{\text{behívási késleltetés}} - 1\text{ ciklus}$$

*(Tipikus 2 ciklusos L1 cache-behívási késleltetésnél $2 - 1 = 1$ ciklus várakoztatás – ún. load delay slot – lép fel, amelyet a fordító vagy a sorrenden kívüli ütemező független utasítás közbeiktatásával igyekszik kitölteni.)*

#### Az adat-visszacsatolás (*forwarding / bypassing*) szerepe

Adat-visszacsatolás nélkül a függő utasításnak meg kellene várnia, amíg az előző utasítás a `WB` fokozatban beírja az eredményt a regisztertárba. **Adat-visszacsatolással** a `VE` kimenetét, illetve az adat-gyorsítótár kimenetét közvetlenül visszavezetik a saját és a többi `VE` bemenetére, így a `RAW` függőség miatti várakoztatás elkerülhető (1 ciklusos ALU-műveletnél 0-ra csökken) vagy legalább 1–2 ciklussal lerövidíthető. Ára: kiegészítő visszacsatoló adatsínek, bővített bemeneti multiplexerek és bonyolultabb vezérlőegység.

<p align="center"><img src="figs/adat_visszacsatolas.png" width="560" alt="Adat-visszacsatolás műveleti függőség és behívási függőség esetén"><br><em>Adat-visszacsatolás: balra a VE kimenetéről közvetlenül a VE bemenetére (műveleti függőségnél), jobbra az adat-gyorsítótár kimenetéről közvetlenül a VE bemenetére (behívási függőségnél)</em></p>

---

### 3.4 Ismétlési késleltetés (*repetition latency / initiation interval*)

- **Fogalma:** az a minimális idő (órajelciklusok száma), amelynek el kell telnie **ugyanazon végrehajtó egységre (`VE`) / futószalagra küldött két egymást követő (egymástól akár adatilag teljesen független!) azonos típusú művelet indítása között**. Az ismétlési késleltetés az **erőforrás-függőséggel** kapcsolatos jellemző (pl. `div r1, r2, r3` után hány ciklussal fogadhatja ugyanaz az osztó a `div r4, r2, r5` utasítást).
- **Kapcsolata a futószalag-fokozatok kialakításával (soros vs. ciklikus műveletvégzés):**
  - **Szigorúan soros kialakítású (teljesen futószalagosított) végrehajtó egység:** minden fokozatban 1 ciklust tölt az utasítás, majd továbblép a következő fokozatba → az **ismétlési késleltetés = 1 ciklus** (minden órajelben új utasítás indítható, még akkor is, ha a műveleti késleltetés 3–4 ciklus!).
  - **Ciklikus (iteratív) műveletvégzésű egység:** bonyolult, ritkább műveleteknél (pl. szorzás, osztás) a hardverráfordítás csökkentése érdekében nem építenek ki minden lépéshez külön fokozatot, hanem **ugyanazon fokozaton többször megismétlik (iterálják) a részműveleteket**. Ekkor az adott fokozat az iterációk végéig foglalt marad, így **megnő a futószalag ismétlési késleltetése** (pl. 8–20 ciklus, gyakran megegyezik a műveleti késleltetéssel).

<p align="center"><img src="figs/fokozatok_sorrendje.png" width="540" alt="Soros és ciklikus műveletvégzésű futószalagok"><br><em>Soros és ciklikus műveletvégzés: a ciklikus (iteratív) fokozat hardvert takarít meg, de megnöveli az ismétlési késleltetést</em></p>

#### A három késleltetés-fogalom összefoglalása

| Jellemző | Műveleti késleltetés | Behívási késleltetés | Ismétlési késleltetés |
| :--- | :--- | :--- | :--- |
| **Melyik függőséghez kötődik?** | `RAW` – műveleti adatfüggőség | `RAW` – behívási (`LOAD`) adatfüggőség | Erőforrás-függőség (azonos `VE`) |
| **Mit mér?** | Művelet indításától az eredmény felhasználhatóságáig eltelt idő | `LOAD` indításától a betöltött adat felhasználhatóságáig eltelt idő | Két egymást követő művelet indítása közti min. idő ugyanazon a `VE`-n |
| **Okozott várakoztatás** | $\text{Késleltetés} - 1$ ciklus (függő utasításra) | $\text{Késleltetés} - 1$ ciklus (függő utasításra) | Független azonos típusú utasítást is feltart az erőforrás felszabadulásáig |
| **Tipikus érték** | Fixpontos ALU: `1`; Szorzó/FP: `3–5+` ciklus | L1 cache találatnál: `2` ciklus | Teljes futószalagnál: `1`; iteratív osztónál: `10–30+` ciklus |

---

## 4. tétel – Kibocsátási ráta és kibocsátási politika: Blokkoló és várakoztatott kibocsátás. Utasítások várakoztatása, kibocsátás és kiküldés. A várakoztató állomások típusai. Kibocsátáshoz és kiküldéshez kötött operandus-behívás.

### 4.1 Kibocsátási ráta és kibocsátási politika

- **Kibocsátási ráta:** az egy órajelciklus alatt maximálisan kibocsátható utasítások száma (felső korlátot szab az elérhető `IPC` – *Instructions Per Cycle* – értéknek).
- **Kibocsátási politika:** azon mikroarchitekturális döntések összessége, amelyekkel a processzor a függőségek miatti kibocsátási blokkolódásokat kezeli:
  1. **Feloldatlan vezérlésfüggőségek kezelése:** *blokkoló elágazás-kezelés* (a kibocsátás felfüggesztése a feltétel előállításáig) vagy *spekulatív elágazás-kezelés* (becsült ágon feltételes továbbhaladás).
  2. **Ál-adatfüggőségek (`WAR`, `WAW`) kezelése:** érintetlenül hagyás vagy *regiszterátnevezés*.
  3. **Valódi adatfüggőségek (`RAW`) és erőforrás-függőségek kezelése:** **blokkoló (direkt) kibocsátás** vagy **várakoztatott (indirekt) kibocsátás**.

---

### 4.2 Blokkoló (direkt) kibocsátás

**Blokkoló kibocsátásnál** nincsenek várakoztató pufferek: a dekódoló/ellenőrző egység az utasításpuffer végén kijelölt **kibocsátási ablakból** az utasításokat **közvetlenül a végrehajtó egységeknek (`VE0 … VEn-1`)** bocsátja ki. Ha egy utasítás adat- vagy eszközfüggőség miatt nem hajtható végre, blokkolja a kibocsátást.

<p align="center"><img src="figs/blokkolo_kibocsatas.png" width="480" alt="Blokkoló (direkt) kibocsátás felépítése"><br><em>Blokkoló kibocsátás: az utasítások a kibocsátási ablakból közvetlenül a VE-khez kerülnek, a függő utasítások megakasztják a kibocsátást</em></p>

**A kibocsátási blokkolódások mérséklésének két tervezési dimenziója:**

1. **Kibocsátási sorrend:**
   - **Sorrendben történő (*In-Order*) kibocsátás:** az utasítások szigorúan a tárgykód sorrendjében bocsáthatók ki; ha a kibocsátási ablakban egy függő utasítás (`b`) elakad, a mögötte álló független utasítás (`c`) sem bocsátható ki. *(Egyszerű hardver; a legtöbb szuperskalár processzor a kibocsátási fokozatban ezt használja.)*
   - **Sorrenden kívüli (*Out-of-Order*) kibocsátás:** a processzor a blokkolt `b` utasítást megkerülve kibocsáthatja az ablakban utána következő független `c` utasítást. *(Pl. Motorola MC 88110, PowerPC 601.)*

<p align="center"><img src="figs/kibocsatasi_sorrend.png" width="660" alt="Sorrendben történő (In-Order) és sorrenden kívüli (Out-of-Order) kibocsátás"><br><em>Kibocsátási sorrend: In-Order esetben a függő b utasítás feltartja a független c-t; Out-of-Order esetben a és c egyaránt kibocsátható</em></p>

2. **Az utasítás-kibocsátás illesztése (ablakkezelés):**
   - **Illesztett kibocsátás (rögzített ablak):** új utasításcsoport csak akkor léphet be a kibocsátási ablakba, ha az aktuális ablak **összes** utasítása ki lett bocsátva (elsőgenerációs és utasításvárakoztatást alkalmazó szuperskalár processzorok).
   - **Illesztetlen kibocsátás (csúszó ablak):** az ablak minden ciklusban pontosan annyi pozícióval csúszik előre, ahány utasítást az előző ciklusban sikerült kibocsátani, így az ablak mindig tele van vizsgálható utasításokkal (várakoztatást nem alkalmazó második generációs szuperskalárok, bonyolultabb léptető/útválasztó hálózattal).

<p align="center"><img src="figs/kibocsatas_illesztese.png" width="620" alt="Illesztett (rögzített ablakos) és illesztetlen (csúszó ablakos) utasítás-kibocsátás"><br><em>Illesztett (rögzített ablakos) és illesztetlen (csúszó ablakos) kibocsátás összehasonlítása: csúszó ablakkal 3 ciklus alatt több utasítás bocsátható ki</em></p>

---

### 4.3 Várakoztatott (indirekt) kibocsátás: kibocsátás (*issue*) és kiküldés (*dispatch*)

A modern szuperskalár processzorok **utasításvárakoztatást (*instruction shelving*)** alkalmaznak: a dekódoló és a végrehajtó egységek közé **várakoztató puffereket (várakoztató állomásokat – `VÁ`, *Reservation Stations*)** építenek be. Ezzel a folyamat két külön fázisra válik szét:

<p align="center"><img src="figs/utasitasok_varakoztatasa.png" width="480" alt="Várakoztatott kibocsátás: Kibocsátás a várakoztató pufferekbe és Kiküldés a végrehajtó egységekhez"><br><em>Várakoztatott kibocsátás: szétválik a várakoztató pufferekbe történő kibocsátás (Issue) és a végrehajtó egységekhez történő kiküldés (Dispatch)</em></p>

1. **Kibocsátás (*Issue*):** a processzor a dekódolt (és regiszterátnevezésen, spekulatív elágazásbecslésen átesett) utasításokat **a `RAW` adatfüggőségek és a `VE`-foglaltság vizsgálata nélkül** programsorrendben beírja a várakoztató pufferekbe. A kibocsátás csak akkor akad el, ha megteltek a várakoztató pufferek (vagy a `ROB`).
2. **Kiküldés (*Dispatch*):** az utasítások a várakoztató pufferben várakoznak mindaddig, amíg az előző utasítások lefutása révén **minden forrásoperandusuk elő nem áll, és a szükséges `VE` szabaddá nem válik** (**adatfolyam – *dataflow* – számítási modell**). Ekkor a kiküldő logika továbbítja a végrehajtható utasítást a `VE`-hez; a végén a soros konzisztenciát a `ROB` állítja helyre.

**A várakoztatás és a kiküldés főbb jellemzői:**
- **Hatókör:** *részleges* (csak egyes utasítástípusokra, pl. FP, elágazás, tárolás – korai gépek) vagy *teljes* (minden utasítástípusra – mai szuperskalárok).
- **Puffer megvalósítása:** önálló *várakoztató állomás (`VÁ`)* (leggyakoribb) vagy átrendezéssel és átnevezéssel egyesített *kombinált puffer (`DRIS`)*.
- **Kiküldési politika:** tartalmazza a *kiválasztási szabályt* (mely utasítások operandusai állnak készen), a *döntési szabályt* (több kész utasítás közül melyik kapja a szabad `VE`-t, pl. a legrégebbi), és a *kiküldési sorrendet* (sorrend szerinti, részben sorrenden kívüli, vagy **teljesen sorrenden kívüli kiküldés** – a `VÁ` minden bejegyzését vizsgálja, a legmodernebb processzorok ezt használják, ami *gyenge processzorkonzisztenciát* eredményez).
- **Kiküldési ráta és üres `VÁ` kezelése:** a **kiküldési ráta nagyobb, mint a kibocsátási ráta**, hogy a függőség feloldódása után a feltorlódott utasítások gyorsan kiürülhessenek; ha pedig a `VÁ` üres és az utasítás azonnal végrehajtható, *kikerülési (bypass)* útvonallal a `VÁ` késleltetése megspórolható.

---

### 4.4 A várakoztató állomások (`VÁ`) típusai

A várakoztató állomások és a végrehajtó egységek összerendelése szerint **három típust** különböztetünk meg:

<p align="center"><img src="figs/varakoztato_allomasok_tipusai.png" width="620" alt="A várakoztató állomások három típusa: egyedi, csoportos és központi várakoztató állomás"><br><em>Egyedi, csoportos és központi várakoztató állomások felépítése és jellemző processzorpéldái</em></p>

| Típus | Felépítés és kiküldési ráta | Előnyök / hátrányok | Jellemző processzorok |
| :--- | :--- | :--- | :--- |
| **1. Egyedi `VÁ`** | Minden egyes `VE` előtt külön, saját várakoztató állomás áll (`1 utasítás/ciklus` kiküldés `VE`-nként). | Egyszerű, kis portszámú hardver; de rosszabb a helykihasználás (egyik `VÁ` betelhet, míg a másik üres), és az utasítást már kibocsátáskor konkrét `VE`-hez kell kötni. | *IBM Power1, PowerPC 603/604/620, AMD K5* |
| **2. Csoportos `VÁ`** | Azonos funkciójú `VE`-k egy-egy csoportja (pl. összes fixpontos ALU, összes FP egység) közös `VÁ`-n osztozik (`több utasítás/ciklus`). | Jó kompromisszum: csoporton belül dinamikus terheléselosztás és jobb pufferkihasználtság, kezelhető hardverbonyolultság mellett. | *IBM Power2, MIPS R10000, Sparc64* |
| **3. Központi `VÁ`** | Valamennyi `VE` előtt egyetlen közös, nagy várakoztató állomás helyezkedik el (`több utasítás/ciklus`). | Legjobb tárkihasználtság és maximális rugalmasság; de sok be- és kimeneti portot, valamint bonyolult kiválasztó logikát igényel. | *Intel Pentium Pro* |

---

### 4.5 Kibocsátáshoz és kiküldéshez kötött operandus-behívás

#### 1. Kibocsátáshoz kötött operandus-behívási politika
- A processzor már **kibocsátáskor** ellenőrzi és kiolvassa az elérhető forrásoperandusokat a regisztertárból, így **a várakoztató állomások magukat a (hosszú, 32/64 bites) operandusértékeket tárolják** (`OC | Rc | Op1 | V1 | Op2 | V2`).
- **Működése érvényességi (`V`) bitekkel (*scoreboarding*):**
  1. *Kibocsátáskor:* a célregiszter `V`-bitje `0`-ba állítódik a regisztertárban. Amelyik forrásregiszter érvényes (`V=1`), annak **értéke** és `V=1` kerül a `VÁ`-ba; amelyik még nem áll rendelkezésre (`V=0`), ott az operandusmezőbe a **regiszter azonosítója** és `V=0` kerül.
  2. *Végrehajtás után (`VÁ`-frissítés):* a `VE` az elkészült eredmény kíséretében kiküldi a célregiszter azonosítóját az összes `VÁ`-nak, asszociatív összehasonlítással minden egyező azonosítót **felülír az eredmény értékével**, és a hozzájuk tartozó `V`-bitet (valamint a regisztertár/átnevezőpuffer `V`-bitjét) `1`-be állítja.

<p align="center"><img src="figs/kibocsatashoz_kotott_behivas.png" width="480" alt="Kibocsátáshoz kötött operandus-behívási politika felépítése"><br><em>Kibocsátáshoz kötött operandus-behívás: a regisztertár a VÁ-k előtt helyezkedik el, a VE-k eredményei visszacsatolódnak a VÁ-kba is</em></p>

#### 2. Kiküldéshez kötött operandus-behívási politika
- A várakoztató állomások a hosszú operandusértékek helyett **csak rövid regiszterazonosítókat** tárolnak (`OC | Rd | Rs1 | Rs2`), és a processzor csak **kiküldéskor** (amikor a regisztertár érvényességi bitjei szerint mindkét forrás elkészült) olvassa ki az operandusértékeket a regisztertárból közvetlenül a `VE`-k bemenetére.
- **Előnye:** sokkal keskenyebb és egyszerűbb `VÁ`-k, nincs szükség kibocsátáskori operandus-kiolvasásra és a `VÁ`-k költséges asszociatív eredmény-frissítésére. **Hátránya:** a regisztertárnak a kiküldési rátához igazodó, sok olvasási porttal kell rendelkeznie.

<p align="center"><img src="figs/kikuldeshez_kotott_behivas.png" width="520" alt="Kiküldéshez kötött operandus-behívási politika felépítése"><br><em>Kiküldéshez kötött operandus-behívás: a VÁ-k csak azonosítókat tárolnak, a regisztertár olvasása kiküldéskor, a VÁ és a VE között történik</em></p>

| Szempont | Kibocsátáshoz kötött operandus-behívás | Kiküldéshez kötött operandus-behívás |
| :--- | :--- | :--- |
| **Mit tárol a `VÁ`?** | Hosszú (32/64/128 bites) **operandusértékeket** + `V`-biteket. | Csak rövid (5–8 bites) **regiszterazonosítókat**. |
| **Mikor olvas a regisztertárból?** | **Kibocsátáskor** (hiányzó adatnál a `VE` frissíti a `VÁ`-t). | **Kiküldéskor** (amikor minden forrásregiszter érvényes). |
| **Végrehajthatóság ellenőrzése** | A `VÁ`-ban tárolt `V1, V2` érvényességi bitek alapján. | A regisztertár (`ÁPT`/`ART`) érvényességi bitjei alapján. |
| **`VÁ`-frissítés végrehajtás után** | Szükséges (asszociatív keresés és értékbeírás minden `VÁ`-ban). | **Nincs rá szükség** (csak a regisztertár / `ÁPT` frissül). |

---

## 5. tétel – Elágazástípusok. Grohorski elágazás-statisztikai becslései. Spekulatív elágazás-feldolgozás. Elágazás-becslési módszerek: rögzített, statikus és dinamikus becslés.

### 5.1 Elágazástípusok

A vezérlésátadó (elágazó) utasításokat két fő csoportba és öt altípusba soroljuk:

<p align="center"><img src="figs/elagazas_tipusok.png" width="620" alt="Az elágazások osztályozása és értelmezése (Alpha és PowerPC példákkal)"><br><em>Elágazástípusok: feltétlen és feltételes elágazások alcsoportjai, példákkal és működési értelmezéssel</em></p>

1. **Feltétlen (feltétel nélküli) elágazások** – a vezérlésátadás minden esetben bekövetkezik:
   - **Egyszerű feltétel nélküli elágazás (ugrás):** közvetlen ugrás a megadott `ta` célcímre (pl. Alpha `BR ta`, PowerPC `b ta`).
   - **Szubrutinhívás:** elágazás a célcímre, miközben a visszatérési cím (`PC`) elmentésre kerül regiszterbe vagy verembe (pl. `BSR ta`, `bl ta`).
   - **Visszatérés a szubrutinból:** ugrás a híváskor elmentett `PC`-értékre (pl. `RET`, `bclr`).
2. **Feltételes elágazások** – ha a vizsgált feltétel teljesül, elágazás történik a célcímre, ellenkező esetben a végrehajtás sorosan folytatódik (`NOP`-ként viselkedik):
   - **Cikluszáró feltételes elágazás:** ciklusszámláló módosításához/vizsgálatához kötött **visszaugrás** a ciklus elejére (pl. `BLT R1, ta`, `bdnz ta`).
   - **Egyéb (más) feltételes elágazás:** általános feltételvizsgálathoz (`if–else`, esetválasztás) tartozó **előre- vagy visszaugrás** (pl. `BNE R1, ta`, `bne ta`).

---

### 5.2 Az elágazási probléma és Grohorski elágazás-statisztikai becslései

#### Az elágazási probléma és az átlagos ciklusveszteség
- Minden elágazás rontja a futószalagos végrehajtás hatékonyságát, mivel az elágazási feltétel és a célcím kiszámításáig a processzor nem tudja biztosan, mely utasításokat hívja be; szuperskalár processzoroknál ráadásul az elágazások közti lineáris **alapblokkok** nagyon rövid idő (1–2 ciklus) alatt lefutnak.
- Az elágazás feldolgozása alatt a futószalagban keletkező üres ciklusokat **elágazási résnek** nevezzük, amely **elágazási ciklusveszteséget ($P$)** okoz.
- **Döntési modell:** ha az elágazás bekövetkezésének (*taken*) valószínűsége $f_e$, a soros folytatás (*not taken*) valószínűsége $f_s = 1 - f_e$, az elágazó ágon fellépő üres ciklusok száma $P_e$, a soros ágon pedig $P_s$, akkor **egy elágazás átlagos ciklusvesztesége**:

$$P = f_e \cdot P_e + f_s \cdot P_s$$

#### Grohorski elágazás-statisztikai becslései

<p align="center"><img src="figs/grohorski_becsles.png" width="520" alt="Grohorski elágazás-statisztikai becslései"><br><em>Grohorski statisztikai modellje: az összes elágazó utasítás kb. 5/6 részében ténylegesen bekövetkezik az ugrás, és csak kb. 1/6 részében folytatódik sorosan a program</em></p>

Grohorski tipikus általános célú programokra vonatkozó mérései szerint az összes elágazó utasítás három közel egyenlő ($\approx 1/3 - 1/3 - 1/3$) részre oszlik:
1. **Feltétlen elágazások** (egyszerű ugrás + szubrutinhívás + visszatérés): **$\approx 1/3$** → mindig elágaznak ($\mathbf{1/3}$).
2. **Cikluszáró feltételes elágazások:** **$\approx 1/3$** → egy $n$ iterációs ciklus első $(n-1)$ lefutásában mindig visszaugranak, és csak az utolsóban nem, így döntő többségben elágaznak ($\mathbf{\approx 1/3}$).
3. **Más (egyéb) feltételes elágazások:** **$\approx 1/3$** → nagyjából fele-fele arányban ágaznak el ($\mathbf{\approx 1/6}$) vagy folytatódnak sorosan ($\mathbf{\approx 1/6}$).

**Összesítve:**
- **Az elágazás ténylegesen bekövetkezik (*taken*):** $f_e \approx \frac{1}{3} + \frac{1}{3} + \frac{1}{6} = \mathbf{\frac{5}{6}} \approx 83{,}3\%$
- **Soros folytatás (*not taken*):** $f_s \approx \mathbf{\frac{1}{6}} \approx 16{,}7\%$

*(Korai RISC gépekben az elágazási rést **késleltetett elágazással – delayed branch** próbálták hasznosítani, az elágazás mögötti résbe egy független utasítást ütemezve, ez azonban módosítja a végrehajtás szemantikáját, bonyolítja a megszakításkezelést, kiegészítő hardvert kíván, és széles szuperskalár gépekben nem skálázható.)*

---

### 5.3 Spekulatív elágazás-feldolgozás és elágazás-becslési módszerek

#### A spekulatív elágazás-feldolgozás lényege
Blokkoló elágazáskezelésnél a kibocsátást a feltétel előállításáig fel kellene függeszteni, ami elfogadhatatlan veszteséget okozna. **Spekulatív elágazás-kezelésnél** a processzor **megbecsüli az elágazás irányát (és célcímét)**, majd a kiválasztott ágon **feltételesen (spekulatívan)** tovább folytatja az utasítások behívását, kibocsátását és végrehajtását:
- a spekulatív utasítások eredményei az átrendező pufferbe (`ROB` / átnevezőpufferek) kerülnek, az architekturális állapotot (`ART`, memória) még nem módosítják;
- **helyes becslés esetén** a végrehajtás ciklusveszteség nélkül halad tovább, és az eredmények véglegesítődnek;
- **téves becslés (*misprediction*) esetén** a processzor törli (*flush*) a hibás ágon kibocsátott spekulatív utasításokat a `ROB`-ból és a futószalagból, visszaállítja a regiszterleképezést, és a helyes ágon indítja újra a behívást.

#### Elágazás-becslési módszerek: rögzített, statikus és dinamikus becslés

<p align="center"><img src="figs/elagazas_becsles_fa.png" width="680" alt="Az elágazásbecslési módszerek osztályozása és jellemző processzorpéldái"><br><em>Az elágazás-becslési módszerek teljes osztályozási fája: rögzített, statikus és dinamikus (explicit, illetve implicit BTAC/BTIC) becslések</em></p>

1. **Rögzített becslés (*fixed prediction*):** a hardver minden feltételes elágazásnál állandóan ugyanazt az irányt feltételezi:
   - **Mindig sorosan folytatódik (*always not taken*):** a legkönnyebben megvalósítható (a soron következő utasítások már a behívási pufferben vannak), de a Grohorski-statisztika miatt sokszor téved *(pl. Intel 80486, SuperSparc, MIPS R4000, Power1/Power2)*.
   - **Mindig elágazik (*always taken*):** lényegesen nagyobb találati arányú, de a célcímet korán ki kell számítani *(pl. Motorola MC 68040)*.

2. **Statikus becslés** *(valódi becslés, de futásidejű történet nélkül – egy adott utasításra a program futása során mindig ugyanazt adja)*:
   - **Az elágazás irányán alapuló (*BTFN – Backward Taken, Forward Not taken*):** a negatív címeltolású **hátraugrásokat** (cikluszáró elágazásokat) *elágazónak*, a pozitív eltolású **előreugrásokat** *sorosan folytatódónak* becsüli *(pl. PowerPC 601)*.
   - **Műveleti kódon (opkódon) alapuló:** az elágazási utasítás típusa határozza meg a becslést *(pl. PowerPC 601)*.
   - **Fordítóprogramtól irányított:** a fordítóprogram statikus elemzés vagy futási profil alapján egy **jóslóbitet (*hint bit*)** állít be az utasításkódban *(pl. PowerPC 601, PowerPC 603)*.

3. **Dinamikus becslés** *(futásidőben a processzor az egyes elágazások tényleges múltbeli viselkedése – előélete – alapján adaptívan módosítja a becslést)*:
   - **Explicit dinamikus becslés** (állapotbitekkel a `BHT` – *Branch History Table* – táblában vagy az utasítás-gyorsítótár soraiban):
     - **1 bites becslés:** egyetlen bit tárolja, hogy az elágazás legutóbb bekövetkezett-e *(hátránya: egymásba ágyazott belső ciklusnál a kilépéskor és az újrabelépéskor is téved, azaz kétszer hibázik; pl. MIPS R8000)*.
     - **2 bites (telítődő számlálós) becslés:** 4 állapotú véges automata (*erősen elágazik, gyengén elágazik, gyengén nem ágazik el, erősen nem ágazik el*) – csak **két egymást követő tévesztés után** vált előrejelzést, így ciklusok végén csak egyszer hibázik (~90%+ találati arány; *pl. Intel Pentium, MC 68060, UltraSparc, MIPS R10000, PowerPC 604/620*).
     - **3 bites / korrelációs és kétágú történetalapú becslések:** még finomabb hiszterézist vagy globális/lokális elágazástörténetet használnak.
   - **Implicit dinamikus becslés** (a becslés magában a célcím- vagy célutasítás-gyorsítótárban való jelenléten alapul – csak a ténylegesen elágazó utasítások kerülnek be a pufferbe, így találat esetén a processzor *elágazást* jósol és **azonnal, címkiszámítás nélkül** megkapja a folytatást!):
     - **`BTAC` (*Branch Target Address Cache* – elágazási címpuffer / `BTB`):** az elágazó utasítás címéhez a legutóbbi **ugrási célcímet** tárolja *(pl. Pentium, PowerPC 604/620)*.
     - **`BTIC` (*Branch Target Instruction Cache* – célutasítás-puffer):** a célcím helyett közvetlenül **a célcímen elhelyezkedő első néhány gépi utasítást** tárolja, megspórolva az I-cache olvasási ciklusát is *(pl. PowerPC 604/620)*.

---

## 6. tétel – Az utasítások párhuzamos végrehajtása és befejeződése. Processzor és memória konzisztencia. ROB használata a soros konzisztencia megőrzésére.

### 6.1 Az utasítások párhuzamos végrehajtása: „véget ért” és „befejeződött” állapot

Párhuzamosan működő végrehajtó egységek (`VE`-k) alkalmazásakor az egyes műveletek eltérő végrehajtási ideje miatt (pl. egy többciklusos `div` mellett egy későbbi 1 ciklusos `add` hamarabb lefut) **az eredmények sorrenden kívül (*out-of-order*) állhatnak elő** – még akkor is, ha az utasításokat a processzor eredetileg programsorrendben bocsátotta ki. Ezért a végrehajtás végét két külön fogalomra bontjuk:

1. **Az utasítás végrehajtása *véget ért* (*finished*):**
   - a `VE` elvégezte a műveletet és előállította az eredményt (amely továbbadható a várakozó függő utasításoknak),
   - **de** a processzor az eredményt **még nem írta be véglegesen az architekturális regisztertárba (`ART`)** (vagy a memóriába), és **a programállapot-bitek (flagek) felülírása sem történt meg**.
2. **Az utasítás végrehajtása *befejeződött* (*completed / committed / retired*):**
   - a processzor az eredményt **véglegesen eltárolta az `ART`-be** (illetve a memóriába), és **módosította az állapotbiteket**;
   - `ROB` alkalmazásakor ez akkor következik be, amikor a `ROB` a legidősebb (végmutató által jelölt) bejegyzéséből **kiírja** az utasítást.

---

### 6.2 A soros konzisztencia: processzor- és memóriakonzisztencia

A párhuzamos végrehajtás során sem sérülhet a program logikai integritása: a program látható állapotát az eredmények csak a soros végrehajtásnak megfelelő módon módosíthatják – ezt nevezzük **soros konzisztenciának**.

<p align="center"><img src="figs/soros_konzisztencia_fa.png" width="580" alt="A soros konzisztencia ágai: processzorkonzisztencia, tárkonzisztencia és kivételkezelési konzisztencia"><br><em>A soros konzisztencia három részterülete: processzorkonzisztencia, memória- (tár-) konzisztencia és a kivételkezelés konzisztenciája</em></p>

#### 1. Processzorkonzisztencia (az utasítás-végrehajtás soros konzisztenciája)
- **Erős processzorkonzisztencia:** az utasítások szigorúan a program eredeti sorrendjében hajtódnak végre és fejeződnek be. A függőségek miatti blokkolódások és a `VE`-k eltérő késleltetése miatt erősen visszafogja a teljesítményt.
- **Gyenge processzorkonzisztencia:** az utasítások a valódi függőségek tiszteletben tartásával **soron kívül (*out-of-order*) is végrehajthatók**, amíg a program logikája nem sérül; a soron kívül *véget ért* utasításokat az átrendező puffer (**`ROB`**) rendezi vissza az eredeti programsorrendbe a *befejezéskor*.

#### 2. Memória- (tár-) konzisztencia (a memória-hozzáférések soros konzisztenciája)
- **Erős memóriakonzisztencia:** a memóriára vonatkozó behívási (`LOAD`) és visszaírási (`STORE`) műveleteket szigorúan a program eredeti sorrendjében hajtják végre (gyenge processzorkonzisztencia esetén a helyes visszaírási sorrendet a `ROB` állítja elő).
- **Gyenge memóriakonzisztencia:** a memóriabeli behívási és visszaírási műveletek **soron kívül is végrehajthatók**, feltéve, hogy nem hivatkoznak ugyanarra a memóriacímre (a program logikája nem sérül). Különösen nagy előnye, hogy **az adatbehívó (`LOAD`) utasítások előresorolása** jelentősen csökkenti a behívási `RAW` függőségből (és az elágazási résből) fakadó késleltetést.

*(Történetileg a soros konzisztenciát korai koprocesszoros gépekben szoftveres beírás-vezérléssel, kétfutószalagos – 1 fixpontos + 1 FP – gépekben a rövidebb futószalag megnyújtásával oldották meg; kettőnél több futószalagos szuperskalár processzorokban viszont általánosan az **utasítás-átrendezést (`ROB`)** alkalmazzák.)*

---

### 6.3 A `ROB` (*Reorder Buffer*) használata a soros konzisztencia megőrzésére

A **`ROB` (*Reorder Buffer* – átrendező puffer)** párhuzamosan és sorrenden kívül működő végrehajtó egységek mellett biztosítja az utasítás-befejezés soros konzisztenciáját.

<p align="center"><img src="figs/rob_korpuffer.png" width="520" alt="A ROB (Reorder Buffer) körpuffer felépítése kezdet- és végmutatóval"><br><em>A ROB működése körpufferként: kibocsátáskor a kezdetmutatónál sorrendben kerülnek be az utasítások, befejezéskor a végmutatónál szigorúan programsorrendben íródnak ki</em></p>

#### A `ROB` felépítése és működése
- Egy **kezdetmutatóval** és egy **végmutatóval** rendelkező hardveres **körpuffer (FIFO gyűrű)**:
  - **Kezdetmutató:** az első szabad bejegyzésre mutat – kibocsátáskor az egymást követő utasítások **szigorúan a program eredeti sorrendjében** kerülnek be az egymás utáni `ROB`-helyekre.
  - **Aktív bejegyzések állapotai:** minden bejegyzés nyilvántartja az utasítás pillanatnyi állapotát – *(k) kibocsátott*, *(v) végrehajtás alatt*, *(b) végrehajtása véget ért* –, továbbá az elkészült eredményt, a célazonosítót és a speciális állapot-/kivételjelzőket.
  - **Végmutató:** a legkorábban kibocsátott, következőként kiírható utasításra mutat. **Egy utasítás csak akkor írható ki** (befejezés: eredmény beírása az `ART`-be és a memóriába, állapotbitek módosítása), **ha a saját műveletének végrehajtása már véget ért, ÉS a processzor a `ROB`-ból már minden megelőző utasítást kiírt**.

#### A `ROB` további kulcsfeladatai és tervezési tere
Speciális állapotjelző bitek bevezetésével a `ROB` három további feladatot is egységesen megold:
1. **Spekulatív elágazás-kezelés támogatása:** téves elágazásbecsléskor a hibás elágazás utáni `ROB`-bejegyzések egyszerűen törölhetők, mielőtt bármit visszaírtak volna az `ART`-be vagy a tárba.
2. **Spekulatív adatbehívás támogatása.**
3. **Pontos (*precise*) megszakítás- és kivételkezelés:**
   - *Pontatlan megszakításkezelésnél* (kezdeti szuperskalárok) a kivételt soron kívül azonnal kezelték, így bonyolult helyreállító rutinok kellettek.
   - *Pontos megszakításkezelésnél* (fejlett szuperskalárok) a fellépő kivétel/megszakítás **jelzőbitje bekerül az adott utasítás `ROB`-bejegyzésébe**, de a kivételkezelés csak akkor indul el, **amikor a `ROB` végmutatója eléri és kiírná ezt az utasítást** – ekkor az állapottér pontosan a soros programfutásnak megfelelő ponton áll!
- *(Kiegészítés: szimultán többszálú – SMT / Intel Hyper-Threading – magokban a visszaírás előtt szintén a `ROB` válogatja szét és véglegesíti a két szál adatait.)*

**A `ROB` tervezési paraméterei:**
- **Alapfeladata:** csak átrendezés; átrendezés + regiszterátnevezés; vagy átrendezés + átnevezés + várakoztatás (`DRIS`).
- **Kapacitása:** a végrehajtási ablakban egyszerre aktív utasítások számától függ (klasszikusan 16–64, modern magokban több száz bejegyzés).
- **Kiírási ráta:** a ciklusonként maximálisan befejezhető utasítások száma – **nagyobbnak kell lennie, mint a kibocsátási ráta**, hogy egy hosszú művelet végeztével a mögötte már elkészült utasítások torlódás nélkül kiírhatók legyenek.

---

## 7. tétel – Szuperskalár processzorok. Megjelenésük, fejlődésük, főbb jellemzőik. A szuperskalár feldolgozás főbb feladatai. Párhuzamos dekódolás. Az elődekódolás jelentősége.

### 7.1 A szuperskalár processzorok fogalma, megjelenésük, fejlődésük és főbb jellemzőik

A **szuperskalár processzorok** olyan utasításszinten párhuzamos (`ILP`) processzorok, amelyek egyetlen órajelciklus alatt **egynél több utasítást képesek párhuzamosan behívni, dekódolni, kibocsátani, több végrehajtó egységen párhuzamosan végrehajtani és befejezni** ($\text{IPC} > 1$), miközben a hagyományos soros gépi kódot **dinamikus (futásidejű hardveres) ütemezéssel**, a soros konzisztencia megőrzése mellett futtatják.

#### Megjelenésük és fejlődésük
- **Előzmény:** az egyetlen többfunkciós *mesterfutószalaggal* dolgozó skalár RISC és CISC processzorok (pl. Intel 80486, MIPS R4000), amelyek elméleti csúcsteljesítménye legfeljebb $1\text{ utasítás/ciklus}$ ($\text{IPC} \le 1$).
- **Megjelenés – 1. generációs szuperskalár processzorok (1990-es évek eleje):**
  - Két többfunkciós mesterfutószalag vagy néhány korlátozott futószalag bevezetése (pl. *IBM Power1 [1990], SuperSparc [1992], Intel Pentium [1993 – U és V fixpontos mesterfutószalag + FP futószalag], PowerPC 601 [1993], MC 88110*).
  - Jellemzően még blokkoló és illesztett (rögzített ablakos) kibocsátást, rögzített vagy statikus elágazásbecslést és korlátozott konzisztenciamegőrzést alkalmaztak.
- **2. és újabb generációs (dinamikus, sorrenden kívüli / Out-of-Order) szuperskalár processzorok (1990-es évek közepétől napjainkig):**
  - **Dedikált futószalagok elterjedése:** a mesterfutószalagok helyett külön-külön specializált futószalagok és végrehajtó egységek dolgoznak az egyes utasítástípusokhoz (*fixpontos, lebegőpontos/vektoros SIMD, vezérlésátadó/elágazás, adatbehívó/tároló* – ez a meghatározó fejlődési trend!).
  - **Fejlett dinamikus technikák:** elődekódolás (CISC $\to$ RISC mikroműveletek, $\mu\text{op}$-cache), várakoztatott kibocsátás (várakoztató állomások / `DRIS`), dinamikus regiszterátnevezés, 2+ bites dinamikus spekulatív elágazásbecslés (`BTAC`/`BTIC`), valamint `ROB`-alapú soros konzisztencia és pontos megszakításkezelés *(pl. PowerPC 603/604/620, Intel Pentium Pro [1995], MIPS R10000 [1996], AMD K5/K6, modern Intel Core / AMD Zen / ARM Cortex-A sorozat)*.
  - **Modern kiterjesztések:** a szuperskalár szélesség növelése (4–12 széles magok), a szabad `VE`-kapacitást kihasználó szimultán többszálúság (**SMT / Hyper-Threading**), valamint heterogén többmagos felépítés (pl. ARM *big.LITTLE*: keskenyebb, 2 széles *In-Order* Cortex-A7 magok + széles, *Out-of-Order* Cortex-A15 magok).

<p align="center"><img src="figs/futoszalagok_szama.png" width="640" alt="Mesterfutószalagok és utasítástípusonként dedikált futószalagok fejlődési trendje"><br><em>Fejlődési trend: az egyetlen mesterfutószalagos skalár processzortól a két mesterfutószalagon át az utasítástípusonként dedikált futószalagokkal épített szuperskalár processzorokig</em></p>

#### Főbb jellemzőik összefoglalva
- Több párhuzamos dekóder, több különböző típusú és párhuzamosított végrehajtó egység (`VE`), nagy sávszélességű gyorsítótárak és többportos regisztertárak.
- **Szinkron (órajelvezérelt) futószalag-időzítés** (minden kereskedelmi processzor ilyen; az önszinkronizáló aszinkron futószalag csak kísérleti szinten létezik).
- Magas hardverkomplexitás a függőségvizsgálat, az átnevezés, az elágazásbecslés és az átrendezés (`ROB`) miatt, cserébe teljes bináris kompatibilitás a meglévő soros programokkal.

---

### 7.2 A szuperskalár feldolgozás öt fő feladata

Egy korszerű szuperskalár processzor két nagy funkcionális részre – az utasításellátó **Front-end** és a végrehajtó/véglegesítő **Back-end** egységre – tagolódik, amelyekben a feldolgozás **öt fő feladatot** foglal magában:

<p align="center"><img src="figs/szuperskalar_feladatok.png" width="680" alt="A szuperskalár feldolgozás öt jellemző feladata egy Front-end / Back-end (ARM Cortex-A15) futószalagon"><br><em>A szuperskalár feldolgozás öt alapfeladata és elhelyezkedésük a Front-end és a Back-end fokozatokban</em></p>

1. **Párhuzamos dekódolás** *(Front-end: ciklusonként több utasítás egyidejű behívása, elődekódolása és dekódolása, elágazásbecsléssel támogatva)*.
2. **Szuperskalár utasítás-kibocsátás** *(regiszterátnevezés az álfüggőségek feloldására, majd több utasítás egyidejű kibocsátása a várakoztató sorokba / várakoztató állomásokba)*.
3. **Párhuzamos utasítás-végrehajtás** *(Back-end: sorrenden kívüli kiküldés és párhuzamos végrehajtás a dedikált fixpontos, szorzó, lebegőpontos/vektoros, elágazáskezelő és Load/Store egységeken)*.
4. **A végrehajtás soros konzisztenciájának megőrzése** *(a soron kívül elkészült eredmények programsorrendű visszaírása az `ART`-be és a memóriába a `ROB` segítségével)*.
5. **A kivételkezelés soros konzisztenciájának megőrzése** *(pontos megszakítás- és kivételkezelés biztosítása a `ROB` bejegyzéseibe tett hibajelzőkkel)*.

---

### 7.3 Párhuzamos dekódolás

- **Skalár vs. szuperskalár dekódolás:** míg egy skalár processzor ciklusonként egyetlen utasítást vesz ki az utasításpufferből (így a dekódolás és a kibocsátás gyakran egyetlen `D/I` fokozatban egyesül), addig egy szuperskalár processzor **egyszerre több utasítást** olvas ki az utasításpufferből és dekódol párhuzamosan, miközben már az egyazon ciklusban dekódolt utasítások egymás közti függőségeit is vizsgálnia kell (ezért a dekódolás `D` és a kibocsátás `I` külön fokozatra válik szét).
- **A szuperskalár processzor „szélessége”:** a **párhuzamos dekóderek száma** határozza meg a processzor szélességét:
  - kis teljesítményű / alacsony fogyasztású magoknál **2–4 széles**,
  - nagy teljesítményű magoknál **4–12 széles**.
- **Fő nehézség:** különösen változó utasításhosszúságú (CISC, pl. x86: 1–15 bájtos) utasításkészleteknél a második, harmadik, negyedik utasítás kezdőbájtja nem ismert addig, amíg az előző utasítások hosszát meg nem határozták – ez tiszta dekódolással súlyos soros szűk keresztmetszetet okozna.

<p align="center"><img src="figs/parhuzamos_dekodolas.png" width="580" alt="Skalár és négyszeresen szuperskalár processzor dekódolási és kibocsátási fokozatának összehasonlítása"><br><em>Skalár és négyszeresen szuperskalár dekódolás: szuperskalár esetben az utasításpufferből egyszerre több utasítás jut a párhuzamos dekódoló/kibocsátó egységbe, és különválik a D és az I fokozat</em></p>

---

### 7.4 Az elődekódolás (*predecoding*) működése és jelentősége

A párhuzamos dekódolás gyorsítására vezették be az **elődekódoló egységet (*Predecode unit*)**:

<p align="center"><img src="figs/elodekodolas.png" width="700" alt="Az elődekódoló egység elhelyezkedése és szerepe egy modern szuperskalár Front-end / Back-end mikroarchitektúrában"><br><em>Elődekódolás: az L2 gyorsítótár/memória és az L1 utasítás-gyorsítótár (illetve az utasítássor és a párhuzamos dekóderek) közé iktatott elődekódoló egység, kiegészítve a dekódolt mikroműveleteket tároló micro-op cache-sel</em></p>

#### Az elődekódolás működése
- Az elődekódoló egység az **L2 gyorsítótár (vagy operatív memória) és az L1 utasítás-gyorsítótár** között (illetve közvetlenül az L1 I-cache kiolvasása után, a `Predecode` fokozatban a párhuzamos dekóderek előtt) helyezkedik el.
- Az utasítások betöltésekor **minden egyes utasításhoz 4–7 kiegészítő (elődekódoló) bitet fűz hozzá**, illetve előkészíti az összetett **CISC utasítások egységes, fix formátumú, RISC-szerű elemi mikroműveletekre (*micro-op / $\mu\text{op}$*) történő átalakítását**.

#### Az elődekódolás jelentősége
1. **Utasításhatárok és utasításhossz előzetes kijelölése:** változó hosszúságú (CISC) utasításoknál az elődekódoló bitek megjelölik az utasítások kezdő- és végpontját, így a párhuzamos dekóderek várakozás nélkül, egyetlen ciklusban szétoszthatják egymás között a bájtsorozatot.
2. **Az utasítástípus és az elágazások korai felismerése:** a hozzáfűzött bitek jelzik az utasítás osztályát (pl. elágazás-e, egyszerű 1 $\mu\text{op}$-os vagy összetett több $\mu\text{op}$-os utasítás-e), így az elágazásbecslő egység (`Branch Prediction Unit`) már a teljes dekódolás előtt megkezdheti a célcímképzést és az elágazásbecslést.
3. **A párhuzamos dekódolási fokozat egyszerűsítése és az órajel növelése:** a számításigényes előfeldolgozás kikerül a kritikus dekódolási útvonalból, és ha egy utasításblokk (pl. ciklusban) többször lefut az L1 utasítás-gyorsítótárból, az elődekódoló információ már készen áll.
4. **Kiegészítés modern magokban – `micro-op cache` és `Loop Cache`:** a legújabb szuperskalár processzorok a már teljesen RISC-szerű mikroműveletekre dekódolt utasításokat egy külön **`micro-op cache`-ben** (illetve rövid ciklusoknál `Loop Cache`-ben) is eltárolják, így ismételt végrehajtáskor mind az elődekódoló, mind a párhuzamos dekódoló fokozat megkerülhető, ami egyszerre növeli a Front-end sávszélességét és csökkenti az energiafogyasztást.
