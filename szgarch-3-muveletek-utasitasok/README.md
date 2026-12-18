# Számítógép architektúrák alapjai

**3. fejezet: Műveletek, utasítások (7 tétel)**, kidolgozás a 2026–27-es tételsorhoz

Forrás: „CPU, műveletek és utasítások” diasor (Kratochwill Dominik, Dr. Seebauer Márta anyaga alapján).

Az idézetként (> jellel, behúzva) megjelenő blokkok nem szerepelnek a diákban: magyarázatok, példák és kiegészítések általános szakmai ismeretekből, amelyeket érdemes az előadásjegyzettel vagy a tankönyvvel összevetni. Az ábrák az előadásdiákról származnak.


---

## 1. Műveleti kód és címzési mód ortogonalitása. A műveletek végrehajtásának HW/SW aránya

### Az utasítás szerkezete (előzmény)

Az utasítás három fő részből áll: **Opkód** (műveleti kód), **módosító rész** és **címrész** (az operandusok helye).

- **Opkód:** hossza az utasításkészletbe tervezett utasítások számából adódik. N utasításhoz legalább log₂N bit kell. A hosszat célszerű nagyobbra venni, hogy az utasításkészlet később bővíthető legyen (felülről kompatibilitás), ezért CISC processzoroknál az Opkód mező nem csökkenthető.
- **Címrész:** az operandusok elérési módját adja meg. Ez a mező csökkenthető a leginkább: kevesebb címzett operanddal (de akkor ugyanahhoz a művelethez több utasítás kell), vagy különböző címzési módokkal (de akkor a címkiszámítás miatt nő a végrehajtási idő).
- **Módosító rész:** megmondja, hogyan kell a címrészt értelmezni. Mérete az operandustípusok és a címzési módok számától függ: vegyes architektúránál nagyobb, szabályos architektúránál kisebb.

<p align="center"><img src="figs/p9.png" width="420" alt="Az utasítás szerkezete"><br><em>Az utasítás szerkezete</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Példa az opkód hosszára: 100 utasításhoz ⌈log₂100⌉ = 7 bit kell (2⁶ = 64 kevés, 2⁷ = 128 elég). Ha 8 bitet adunk neki, 256 utasításig bővíthető a készlet az utasításformátum megváltoztatása nélkül.

### Az ortogonalitás fogalma

A diák szerint **ortogonális utasításkészlet** a vegyes architektúrákra jellemző: minden utasítástípus esetében megenged mindenféle címzési módot.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Az ortogonalitás azt jelenti, hogy a **műveleti kód** (mit csináljunk) és a **címzési mód** (hol van az operandus) két egymástól független választás. Bármely műveletet bármely címzési móddal kombinálhatjuk, ahogy egy koordinátarendszer két tengelyén szabadon választunk értéket.
>
> **Előnyei:** szabályos, könnyen megtanulható és programozható utasításkészlet; kevés kivétel; egyszerűbb fordító (nem kell azon gondolkodnia, melyik műveletnél melyik mód engedélyezett).
>
> **Hátrányai:** a kombinációk száma nagy, ezért az utasítások hosszúak és változó hosszúságúak lehetnek, a dekódolás és a végrehajtás bonyolult (mikroprogram kell hozzá), a sok kombináció nagy része pedig ritkán fordul elő.
>
> **Nem ortogonális** az a készlet, ahol egyes műveletek csak bizonyos módokkal használhatók. Példa: az x86-on az ADD kezelhet regiszter–regiszter, regiszter–memória és memória–regiszter operandusokat, de két memóriaoperandust egyszerre nem. A VAX gépcsalád ezzel szemben közel teljesen ortogonális volt.
>
> A **RISC** a szabályosságot másként éri el: a műveleti utasítások csak regiszteroperandusokkal dolgoznak (három címes regiszter–regiszter forma), a címzési módok pedig csak a LOAD és STORE utasításokhoz tartoznak. Így a diák szerinti „szabályos regiszter-architektúra” jön létre, kevés módosítórésszel.

| Szempont | Ortogonális (vegyes) architektúra | Szabályos regiszter-architektúra (RISC) |
| --- | --- | --- |
| Címzési módok | minden művelethez szinte mind | csak LOAD/STORE használ memóriát |
| Módosító rész | nagy | kicsi |
| Utasítások | sokféle, változó hosszú | kevés, rövid |
| Dekódolás | bonyolult, mikroprogram | egyszerű, huzalozott |

### A műveletek végrehajtásának HW/SW aránya

- A számítógépes rendszer hardverből és szoftverből áll, a kettő egymás nélkül nem létezik, de **arányuk folyamatosan változik**.
- A szoftvertechnológiák fejlődésével, a hálózati és elosztott rendszerek elterjedésével egyre több szoftverréteg rakódik egymásra. Ez egyre nagyobb memóriakapacitást és hatékonyabb működést követel a hardvertől.
- Az **ISA szint tehát időben változik**, és meghatározása a processzorgyártók kezében van.
- A diákon szereplő diagram 1957-től 1987-en át 2017-ig mutatja az arány alakulását.

<p align="center"><img src="figs/p24.png" width="400" alt="A műveletek végrehajtásának HW/SW aránya"><br><em>A műveletek végrehajtásának HW/SW aránya</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Egy műveletet háromféleképpen lehet megvalósítani: **áramköri (huzalozott) logikával**, **mikroprogrammal** vagy **szoftverrutinnal**. Minél több funkciót valósítunk meg hardverben, annál gyorsabb a végrehajtás, de a hardver merev, drága és nehezen módosítható. A szoftveres megvalósítás lassabb, de rugalmas.
>
> Példa: szorzáshoz régi processzoron a szoftver léptetéssel és összeadással szorzott (ciklus), ma egyetlen MUL utasítás hajtja végre a hardver. Lebegőpontos számításnál koprocesszor nélkül szoftveres emuláció futott.
>
> Az **szemantikus (szoftver) rés** a magas szintű nyelvek műveletei és a gép elemi utasításai közti távolság. CISC-nél a hardver próbálja ezt a rést csökkenteni (komplex utasítások), RISC-nél a fordítóprogram hidalja át.

### Gyors összefoglaló

- Ortogonalitás: a műveleti kód és a címzési mód egymástól független, szabadon kombinálható.
- Vegyes architektúra: ortogonális, nagy módosítórész. Szabályos regiszter-architektúra (RISC): kis módosítórész.
- HW/SW arány: egyre több szoftverréteg; az ISA szint időben változik, a gyártók határozzák meg.


---

## 2. Címzési módok

### Alapfogalmak

Az **operandus** az utasítás tárgya (forrásoperandus) vagy eredménye (céloperandus). Meghatározza az adott művelet bemenő és kimenő adatának helyét, vagy magát az értékét. A **diadikus** művelet két forrásoperandust és egy céloperandust feltételez. A **címzési mód** azt adja meg, hogyan kapjuk meg az operandust az utasítás címrészéből.

Az adatmanipulációs fa szerint minden műveletnél az operandustípus (pl. rrr, rmr, mmm, azaz regiszter és memória kombinációi) után következik a címzési módok szintje.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Effektív cím (EA):** az a memóriacím, ahonnan az operandust ténylegesen olvassuk. A címzési módok lényegében azt írják le, hogyan számítjuk ki az effektív címet.

### A címzési módok

- **Közvetlen (immediate):** az operandust közvetlenül az utasításban adjuk meg, csak konstans lehet. Pl. „MOV R1, 4”.
- **Direkt:** a memóriabeli operandust a teljes címével adjuk meg. A változó helye fix, értéke nem feltétlenül.
- **Regiszter:** a direkthez hasonló, de a memóriacím helyett a regiszter címét (sorszámát) adjuk meg.
- **Regiszter-indirekt:** a regiszter tartalmazza az operandus címét (pointer).
- **Index:** a hivatkozott memóriacímet egy regiszter tartalmának és egy konstansnak (offset, eltolás) az összege adja. Az eltolás az utasításban memóriacím hosszúságú mezőt foglal.
- **Bázisindex:** a hivatkozott memóriacím két regiszter tartalmának és egy esetleges eltolásnak az összege. Az egyik regiszter a bázis, a másik az index.
- **Veremcímzés:** a diákon külön nem szerepel, ld. alább.

| Mód | Az operandus helye | Effektív cím | Memóriahivatkozás az operandushoz |
| --- | --- | --- | --- |
| Közvetlen | az utasításban | nincs | 0 |
| Direkt | memória | EA = A | 1 |
| Regiszter | regiszter | nincs (Rn) | 0 |
| Regiszter-indirekt | memória | EA = (Rn) | 1 |
| Index | memória | EA = (Rx) + offset | 1 |
| Bázisindex | memória | EA = (Rb) + (Rx) + offset | 1 |
| Verem | a verem tetején | EA = (SP) | 0 vagy 1 (a verem megvalósításától függ) |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Közvetlen:** a leggyorsabb, mert nem kell memóriát olvasni. Hátránya, hogy az érték csak annyi bites lehet, amennyi a mezőbe belefér, és fordításkor rögzített. Tipikus használat: konstansok, számlálók kezdőértéke.
>
> **Direkt:** egyszerű, de a címmező hosszú (a teljes címtér elérésére elég hosszúnak kell lennie), és a program nem áthelyezhető. Tipikus: globális változók.
>
> **Regiszter:** a mező rövid (regiszterszám), nincs memóriahozzáférés, ezért a leggyorsabb. A regiszterek kis száma miatt csak a leggyakoribb adatok fér el bennük.
>
> **Regiszter-indirekt:** a diákon a megfogalmazás pontatlan: nem a regiszter címét tartalmazza egy másik regiszter, hanem a regiszter **tartalma a memóriacím**. Mutatók, dinamikus adatszerkezetek kezelésére szolgál, és a címmező rövid marad. Gyakori változat az automatikus növelés/csökkentés (pl. tömbön lépkedés).
>
> **Index:** tömbelemek elérésére való. Az offset a tömb kezdőcíme (konstans), az indexregiszter pedig az elem sorszámával változik. Példa: a[i] elérése, ha a kezdőcím 1000 és az i regiszter értéke 5, akkor EA = 1000 + 5 = 1005 (1 szavas elemeknél).
>
> **Bázisindex:** a bázisregiszter egy adatterület (pl. rekord vagy mátrix) kezdőcímét, az indexregiszter az elemen belüli pozíciót tartalmazza, az offset pedig finomhangol. Így kétdimenziós tömbök, tömbökben lévő rekordok mezői és áthelyezhető programok kezelhetők. A „bázis” és „index” elnevezés gyártónként eltérően használt, érdemes a használt jegyzet szerint mondani.
>
> **Veremcímzés:** a műveletek operandusait implicit a verem tetején keresi (SP, veremmutató). Az operandus elhelyezése PUSH-sal, kivétele POP-pal történik. Ez a nullacímes gépek alapja (ld. 3. tétel, X=A\*B+C\*C példa), valamint az eljáráshívások paraméterátadásának és a visszatérési címnek a kezelése is így működik.

### Címzési módok elágazó utasításokban

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák ezt a pontot külön nem tárgyalják, ezért saját ismeretből írom, az előadásjegyzettel érdemes összevetni.
>
> Elágazó (vezérlésátadó) utasításoknál az „operandus” a **célcím**, amelyet a program a programszámlálóba (PC) tölt. A cím megadási módjai:
>
> **Abszolút (direkt) cím:** PC ← A. A diák szerint a JMP így működik: a dekódolt címrész kerül a PC-be (DEC címrész → PC).
>
> **Relatív (PC-relatív) cím:** PC ← PC + eltolás, ahol az eltolás előjeles. Rövid mezővel is jól használható, mert a legtöbb ugrás közeli célra mutat (ciklusok, if-ágak). Az így írt program áthelyezhető (helyfüggetlen kód). Feltételes ugrásoknál ez a leggyakoribb.
>
> **Regiszter-indirekt cím:** PC ← (Rn). A célcím futás közben számítható, pl. függvénymutatóhoz, switch-ugrótáblához.
>
> **Memória-indirekt:** a cél a memóriában tárolt címről olvasható.
>
> **Verem:** a visszatérési cím a veremből kerül a PC-be (RETURN), a CALL a visszatérési címet a verembe teszi.
>
> **Feltételes ugrás:** az ugrás csak akkor történik meg, ha az állapotjelzők a feltételt teljesítik (pl. Z=1), különben a PC egyszerűen a következő utasításra lép. A feltétel ellenőrzéséhez a megelőző művelet állapotjelzőit használjuk (ld. 7. tétel).

### Gyors összefoglaló

- Címzési mód = az operandus (effektív cím) kiszámításának módja.
- Közvetlen, direkt, regiszter, regiszter-indirekt, index, bázisindex, veremcímzés.
- Elágazásoknál a célcím a PC-be töltődik: abszolút, relatív, regiszter-indirekt vagy verem alapján.


---

## 3. Processzorok utasításkészlete. Utasításszerkezet, felülről kompatibilitás, optimális utasításkészlet

### A processzor utasításkészlete

Egy processzor **utasításkészlete** azoknak az elemi utasításoknak az összessége, amelyek végrehajtására a legalsó, hardverszinten a processzor alkalmas. A legalsó szint azt jelenti, hogy a végrehajtás vagy **huzalozott módon**, áramköri szinten valósul meg, vagy az elemi lépéseket vezérlő **mikroprogram** segítségével.

Az utasításkészletet az ISA szinten értelmezhető elemi utasítások összessége adja.

**Az utasításkészlet jellemzése:**

- a rendelkezésre álló elemi utasítások száma és tartalma,
- az utasításokkal kezelhető feltételek száma,
- az utasítások jellemzőinek következetes használati lehetősége, a kivételek minimális száma,
- az utasításkészlet mennyire nyújt hatékony támogatást a programíráshoz, a programok fordításához és az ellenőrizhetőséghez.

### Az utasításszerkezet

Az utasítás részei (Opkód, módosító rész, címrész) az 1. tételben szerepelnek. A **címrészben megadott operandusok száma** szerint az utasítás lehet négy-, három-, két-, egy- vagy nulla címes.

<p align="center"><img src="figs/p14.png" width="420" alt="Az utasítás szerkezete: a címrész kiemelve"><br><em>Az utasítás szerkezete: a címrész kiemelve</em></p>

- **Négycímes:** Opkód, 1. operandus címe, 2. operandus címe, eredmény címe, következő utasítás címe. Hátrányai: hosszú utasítások (memóriapazarló), adatrögzítési hibák veszélye, a karbantartás (új utasítások beszúrása) nehézkes. A programszámláló (PC) bevezetésével a következő utasítás címe elhagyható, így háromcímes utasítás lesz.
- **Háromcímes:** Opkód, 1. operandus címe, 2. operandus címe, eredmény címe. Az akkumulátor (AC) bevezetésével, vagy ha az eredmény a 2. operandus helyére kerül, kétcímes formára egyszerűsíthető.
- **Kétcímes:** Opkód, 1. operandus címe, 2. operandus és az eredmény címe. A célrekesz előző tartalma elvész (az eredmény helyének implicit deklarálása), ezért szükség esetén gondoskodni kell a kimentéséről. Az AC bevezetése itt szükséges.
- **Egycímes:** Opkód és egyetlen operandus címe. A művelet mindig a megcímzett tárolóhely és az akkumulátor között zajlik. Egy összeadás három utasítást igényel: az egyik operandus betöltése az akkumulátorba, a másik hozzáadása, majd az eredmény eltárolása. Előnye: rövid, egyszerű utasítás, memóriatakarékos. Hátránya: egy kétcímesnél egyetlen utasítással megoldható műveletnek több utasítás kell. A diák szerint itt a veremtároló bevezetése a következő lépés.
- **Nulla címes:** csak Opkód. Az operandus **implicit**, azaz az utasítás maga egyértelműen meghatározza, a programozónak nem kell megadnia semmit. Előnye: rövid utasítások. Hátránya: igen speciálisak, ezért felduzzaszthatják az utasításkészletet. Példák: NOP, CLEARD (D flag törlése), PUSH, POP, CALL, RET (implicit operandus a veremtároló).

<p align="center"><img src="figs/p15b.png" width="580" alt="Négycímes utasítás"><br><em>Négycímes utasítás</em></p>

<p align="center"><img src="figs/p15a.png" width="200" alt="A következő utasítás címe: PC bevezetése"><br><em>A következő utasítás címe: PC bevezetése</em></p>

<p align="center"><img src="figs/p16.png" width="580" alt="Háromcímes utasítás"><br><em>Háromcímes utasítás</em></p>

<p align="center"><img src="figs/p17.png" width="520" alt="Kétcímes utasítás"><br><em>Kétcímes utasítás</em></p>

<p align="center"><img src="figs/p18.png" width="520" alt="Egycímes utasítás"><br><em>Egycímes utasítás</em></p>

<p align="center"><img src="figs/p19.png" width="200" alt="Nulla címes utasítás"><br><em>Nulla címes utasítás</em></p>

### Példa: X = A\*B + C\*C kiszámítása

| Gép | Programkód |
| --- | --- |
| Egycímes (AC) | LOAD A; MULTIPLY B; STORE T; LOAD C; MULTIPLY C; ADD T; STORE X  (7 utasítás) |
| Kétcímes | MOVE T,A; MULTIPLY T,B; MOVE X,C; MULTIPLY X,C; ADD X,T  (5 utasítás) |
| Háromcímes | MULTIPLY T,A,B; MULTIPLY X,C,C; ADD X,X,T  (3 utasítás) |
| Nulla címes (verem) | PUSH A; PUSH B; MULTIPLY; PUSH C; PUSH C; MULTIPLY; ADD; POP X  (8 utasítás) |

Minél több operandust címez egy utasítás, annál **kevesebb utasítás** kell, de annál **hosszabb** az utasítás. A jelenlegi CISC processzorok többsége egy-, illetve kétcímes utasítástípust használ. A RISC architektúrák szabályos regiszter-architektúrák, ezért a háromcímes formátumot részesítik előnyben, hogy kiküszöböljék a rendeltetési címre vonatkozó korlátozásokat.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák az egycímes utasítás előnyei közt a „RISC gépeket” említik, miközben a következő dia szerint a RISC a háromcímes formátumot szereti. Ezt úgy érdemes érteni, hogy a rövid, egyszerű utasítás szemlélete rokon a RISC-kel, a gyakorlati RISC azonban háromcímes regiszter–regiszter utasításokat használ. Kérdezz rá az előadáson, ha fontos.

### A felülről kompatibilitás fogalma

**Felülről kompatibilitás:** egy CPU képes értelmezni és végrehajtani egy előző generációs processzor utasításait. Két processzor **csereszabatos (klón)**, ha ISA szinten kompatibilisek. A felülről kompatibilitás megtartása a CISC processzorok legfőbb tervezési szempontja, és ezért kell az Opkód mezőt eleve nagyobbra tervezni, hogy az utasítások száma bővíthető legyen.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A felülről kompatibilitás a régi programok megmaradását szolgálja: a felhasználó a meglévő szoftverét az új gépen is futtathatja, az új processzor viszont további utasításokkal bővülhet. Fordítva (régi gépen az újabb programot) általában nem működik.
>
> Példa: az x86 család az 1970-es évek végi 8086-tól a mai x86-64 processzorokig megőrizte a régi utasítások nagy részét. Ennek az ára, hogy a készlet nagy és bonyolult, a „múlt terhei” pedig ott maradnak a hardverben.

### Optimális utasításkészlet kialakítása

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák csak az utasításkészlet jellemzőit sorolják (ld. fent), az „optimális” készlet tervezési szempontjait saját ismeretből foglalom össze.
>
> Nincs egyetlen optimális készlet, az optimum mindig **kompromisszum** a kívánt cél (sebesség, kódméret, ár, fogyasztás) szerint. A szempontok:
>
> **Teljesség:** minden szükséges számítás kifejezhető legyen az utasításokkal.
>
> **Hatékonyság:** a gyakran használt utasítások (adatmozgatás, egyszerű aritmetika, elágazás) legyenek gyorsak és rövidek. Ezt a programokon végzett statisztikai mérések alapján döntik el.
>
> **Szabályosság (ortogonalitás) és kevés kivétel**, ami megkönnyíti a programozást és a fordítást.
>
> **Fordítóbarát:** a fordító könnyen találjon hatékony utasítássorozatot.
>
> **Megvalósíthatóság:** a hardver bonyolultsága (mikroprogram vagy huzalozás), a dekódolás sebessége, a futószalagos végrehajtás támogatása (azonos hosszú, egyszerű utasítások).
>
> **Bővíthetőség és kompatibilitás:** tartalékolt opkódok, hosszabb opkódmező.
>
> A CISC és a RISC éppen két eltérő válasz erre az optimalizálási feladatra (ld. 5. tétel).

### Gyors összefoglaló

- Utasításkészlet = a processzor hardverszinten végrehajtható elemi utasításai (huzalozott vagy mikroprogramos megvalósítással).
- Címek száma szerint: négy-, három-, két-, egy-, nulla címes; több cím → kevesebb, de hosszabb utasítás.
- Felülről kompatibilitás = az új CPU futtatja a régi programokat; CISC-nél alapvető szempont.


---

## 4. Műveletek és utasítások. Az utasítás részei, jellemzői. Utasítástípusok

### Műveletek és utasítások

- A számítógépet a program működteti. A processzor csak a **gépi kódú** programokat képes értelmezni.
- **Utasítás:** a számítógép által végrehajtható, alapvető feladatok ellátására szolgáló művelet leírása, kódja.
- **Operandus:** az utasítás tárgya (forrásoperandus) vagy eredménye (céloperandus).
- **Diadikus művelet:** két forrásoperandust és egy céloperandust feltételez.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A **művelet** elvont feladat (pl. „két szám összeadása”), az **utasítás** pedig ennek az adott szinten (ISA, assembly, magas szintű nyelv) értelmezett kódolt alakja. A kettő közti különbség a diákon is szereplő „művelet – utasítás – szoftverrés”: az egy műveletre kapható egy utasítás hardveresen, vagy több utasításból álló szoftverrutin.
>
> Az operandusok száma szerint: **monadikus** (egyoperandusú, pl. NOT, NEGATE) és **diadikus** (kétoperandusú, pl. ADD) műveletek vannak.

<p align="center"><img src="figs/p8.png" width="360" alt="Az adatmanipulációs fa"><br><em>Az adatmanipulációs fa</em></p>

Az **adatmanipulációs fa** a diák ábrája szerint a következő szinteket tartalmazza: adattípusok (T) → műveletek (O) → operandustípusok (R: rrr, rmr, mmm) → címzési módok (A) → kódok (C). Az adott adattípusnál megállapítja, mely utasítástípusok megengedettek, és ezen belül mely operandustípus választható.

### Az utasítás részei és jellemzői

- **Részei:** Opkód (műveleti kód), módosító rész, címrész (az 1. tétel szerint).
- **Jellemzői:** az Opkód hossza (N utasításhoz legalább log₂N bit), az operandusok száma és elérési módja (címzési mód), az utasítás hossza (CISC-nél változó, a gyakoribbak lehetnek rövidek; RISC-nél rövid és átlátható), a végrehajtáshoz szükséges órajelciklusok száma (CISC-nél több, RISC-nél műveleti utasításnál egy gépi ciklus).

> **Magyarázat, kiegészítés (nem a diákból)**
>
> További jellemzők: az utasítás milyen állapotjelzőket módosít, melyek az implicit operandusai (pl. akkumulátor, veremmutató), milyen adattípuson értelmezett (fixpontos, lebegőpontos, BCD), és kernel módú-e (privilegizált).

### Utasítástípusok

Az utasítások négy csoportba sorolhatók: **adatmozgató**, **műveleti**, **vezérlésátadó** és **speciális** utasítások.

<p align="center"><img src="figs/p10.png" width="540" alt="Utasítástípusok"><br><em>Utasítástípusok</em></p>

**Adatmozgató utasítások**

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diák az adatmozgató utasításoknál csak a csoport nevét adják meg. Feladatuk az adat másolása egyik helyről a másikra (regiszter, memória, I/O között) az adat megváltoztatása nélkül. Példák: MOVE, LOAD (memória → regiszter/akkumulátor), STORE (regiszter → memória), PUSH és POP (verem), IN és OUT (I/O).

**Műveleti utasítások** (a diák szerint négy alcsoport)

- **Aritmetikai:** a négy alapművelet (ADD, SUB, MUL, DIV), abszolút érték (ABSOLUTE), előjelváltás (NEGATE), eggyel növelés (INCREMENT), eggyel csökkentés (DECREMENT).
- **Logikai:** AND, OR, NOT, EXCLUSIVE-OR, EQUIVALENCE.
- **Léptető/forgató:** léptetés (SHIFT), forgatás (ROTATE).
- **Bit:** bitműveletek.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **SHIFT:** a bitek eltolása balra vagy jobbra. Balra léptetés egy hellyel 2-vel szoroz, jobbra léptetés 2-vel oszt (előjeles számnál aritmetikai léptetés, az előjelbit megmarad). **ROTATE:** a kilépő bit a másik oldalon visszalép (esetleg a carry bitén át). **EXCLUSIVE-OR:** akkor 1, ha a két bit különböző. **EQUIVALENCE** (XNOR): akkor 1, ha a két bit azonos. **Bitműveletek:** egy adott bit beállítása, törlése, tesztelése (pl. egy állapotjelző vagy kapcsoló kezelése).

<p align="center"><img src="figs/p11.png" width="500" alt="Műveletvégző utasítások"><br><em>Műveletvégző utasítások</em></p>

**Vezérlésátadó utasítások**

- **Szubrutinhívás:** CALL; **visszatérés a szubrutinból:** RETURN.
- **Ciklus.**
- **Ugrások:** feltételes (JUMP CONDITIONAL) és feltétel nélküli (JUMP).

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Ezek az utasítások a PC értékét változtatják meg, így megszakítják a soros végrehajtást. A CALL a visszatérési címet a verembe teszi, majd a szubrutin címére ugrik, a RETURN a veremből tölti vissza a PC-t. A feltételes ugrás az állapotjelzők alapján dönt (pl. JZ: ugrás, ha a Z jelző 1), a feltétel nélküli ugrás (JMP) mindig a megadott címre lép.

<p align="center"><img src="figs/p12.png" width="540" alt="Vezérlésátadó utasítások"><br><em>Vezérlésátadó utasítások</em></p>

**Speciális utasítások**

- **Megszakítást engedélyező/tiltó:** SET CONTROL VARIABLES.
- **A processzor működését leállító:** a program leállítása (HALT), a program végrehajtásának felfüggesztése egy feltétel teljesüléséig (WAIT), üres utasítás (NOP).
- **Flag-manipuláló:** feltétel ellenőrzése és a flagek beállítása (TEST), operandusok összehasonlítása és a flagek beállítása (COMPARE), flagek törlése (CLEAR).
- **Koprocesszor vezérlő.**

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A **COMPARE** lényegében kivonást végez az eredmény eltárolása nélkül, csak az állapotjelzőket állítja, ezért egy utána következő feltételes ugrás tudja felhasználni. A **NOP** nem csinál semmit, de időt tölt (várakoztatás, igazítás).

<p align="center"><img src="figs/p13.png" width="480" alt="Speciális vezérlő utasítások"><br><em>Speciális vezérlő utasítások</em></p>

### Gyors összefoglaló

- Utasítás = a végrehajtható alapművelet kódja; operandus = forrás vagy cél; diadikus = 2 forrás + 1 cél.
- Részei: Opkód, módosító rész, címrész.
- Négy típus: adatmozgató, műveleti (aritmetikai, logikai, léptető/forgató, bit), vezérlésátadó, speciális.


---

## 5. CISC és RISC processzorok jellemzői és tervezési szempontjai

### CISC (Complex Instruction Set Computer)

- Legfőbb tervezési szempont a **felülről kompatibilitás** megtartása.
- A komplex utasítások **rövidebb programot** eredményeznek, amely kevesebb tárolóhelyet igényel az operatív tárban.
- A fordítóprogramok egyszerűbbek, mert csökken a magas szintű programnyelvek és a gépi nyelv közötti **szemantikus (szoftver) rés**.
- Az utasítások bonyolult műveletsor végrehajtását eredményezik, ami több órajelciklust is igénybe vehet.
- Nagyszámú utasítás és ezen belül különböző címzési módok.
- Az utasítások **változó hosszúságúak**, a gyakrabban használt utasítások lehetnek rövidek.
- Sokféle, a memóriát közvetlenül használó utasítás.
- **Mikroprogramvezérelt** utasítás-végrehajtás, a mikroprogramok igen bonyolultak.
- A mikroprogramtár nagy helyet foglal a processzor lapkáján (akár 50%).
- Rossz ár/teljesítmény viszony.

### RISC (Reduced Instruction Set Computer)

- Legfőbb tervezési szempont egy adott célra a **leghatékonyabb architektúra** létrehozása.
- A lehető legtöbb feladatot a **fordítóprogramra** és nem a hardverre kell bízni; a fordítóprogram bonyolult, optimalizáló funkciókat tartalmaz.
- A lefordított program **több utasításból** áll, mint a CISC esetében.
- Kevéssé bonyolult utasítások: egyszerű LOAD/STORE, műveletvégző és elágazó utasítások.
- **Kevés utasítás és címzési mód.**
- Az adatelérési idők csökkentésére **háromcímes regiszter–regiszter utasítások** és **háromutas regisztertár-elérés**, külön utasítás- és adatelérési utak (Harvard architektúra).
- Az utasítások rövidek, átláthatóak, lehetővé teszik az utasítás-pipeline alkalmazását.
- A memóriát csak a **LOAD/STORE** utasítások használják.
- A műveleti utasítások végrehajtására **egy gépi ciklus** elegendő.
- **Nincs mikroprogram**, a vezérlést áramkörök oldják meg (huzalozott utasításértelmezés), az utasítások dekódolása gyors.
- Az egyszerű és átlátható architektúra miatt a fejlesztési fázis lerövidül.
- A processzor lapkáján több hely marad regisztertárak és gyorsítótárak (cache) elhelyezésére.

### Összehasonlítás

| Szempont | CISC | RISC |
| --- | --- | --- |
| Tervezési cél | felülről kompatibilitás | leghatékonyabb architektúra adott célra |
| Utasításkészlet | sok, komplex utasítás | kevés, egyszerű utasítás |
| Címzési módok | sokféle | kevés |
| Utasításhossz | változó | rövid, szabályos |
| Memóriahasználat | sok utasítás használhatja közvetlenül | csak LOAD/STORE |
| Utasításformátum | jellemzően egy- és kétcímes | háromcímes, regiszter–regiszter |
| Vezérlés | mikroprogram (nagy tár a lapkán) | huzalozott logika |
| Végrehajtási idő | több órajel is lehet | műveleteknél egy gépi ciklus |
| Program mérete | rövidebb | hosszabb (több utasítás) |
| Fordítóprogram | egyszerűbb | bonyolult, optimalizáló |
| Pipeline | nehezebb | könnyen megvalósítható |
| A lapka kihasználása | mikroprogramtár viszi a helyet | több hely regiszterre és cache-re |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Miért alakult ki a RISC?** Az 1970-es évek végén, 1980-as évek elején végzett mérések azt mutatták, hogy a programok az utasításkészlet kis részét használják a legtöbbször (adatmozgatás, egyszerű aritmetika, elágazás), a bonyolult utasítások pedig ritkák, miközben a hardver bonyolultságát és a lassú dekódolást ők okozzák. Ebből jött az ötlet: a gyakori dolgot kell gyorssá tenni.
>
> **Teljesítményegyenlet:** programfutási idő = utasítások száma × utasításonkénti órajelek száma (CPI) × órajelperiódus. A CISC az első tényezőt csökkenti (kevesebb, erősebb utasítás), de a CPI nagy. A RISC a CPI-t viszi 1 közelébe és az órajelet gyorsítja, miközben az utasítások száma nő.
>
> **Háromutas regisztertár:** a regisztertárnak egyszerre két olvasó és egy író portja van, így egy háromcímes utasítás (két forrás, egy cél) egy ciklus alatt kiszolgálható. **Harvard architektúra:** külön utasítás- és adatmemória (vagy -busz), így az utasításlehívás és az adatelérés egyszerre történhet.
>
> **Ma:** a határ elmosódott. A modern x86 processzorok kívülről CISC-ek, de belül az utasításokat RISC-szerű egyszerű mikroműveletekre bontják és futószalagon hajtják végre. Az ARM, a RISC-V és sok mobil processzor RISC-alapú.

### Gyors összefoglaló

- CISC: kompatibilitás, sok és komplex utasítás, változó hossz, mikroprogram, rövidebb program.
- RISC: kevés, egyszerű, rövid utasítás, LOAD/STORE, háromcímes regiszter–regiszter forma, huzalozott vezérlés, pipeline, több hely cache-nek.
- A különbség lényege: a bonyolultságot a hardver (CISC) vagy a fordító (RISC) vállalja.


---

## 6. A soros programvégrehajtás folyamata. A processzor részei és szerepük

### A processzor részei

A processzor mikroarchitektúra szintű fizikai felépítése: műveletvégző egység (ALU), vezérlő egység (CU), belső buszrendszer, általános célú és speciális célú regiszterek.

<p align="center"><img src="figs/p2.png" width="300" alt="A processzor logikai felépítése (CPU, RAM, vezérlő, cím- és adatbusz)"><br><em>A processzor logikai felépítése (CPU, RAM, vezérlő, cím- és adatbusz)</em></p>

| Elem | Szerepe az utasítás-végrehajtásban |
| --- | --- |
| PC (programszámláló) | a soron következő utasítás címét tartalmazza; lehívás után a következő utasításra lép |
| MAR (címregiszter) | a memória felé küldött cím |
| MDR (adatregiszter) | a memóriából olvasott vagy oda írandó adat átmeneti tárolója |
| IR (utasításregiszter) | a lehívott utasítást tárolja a végrehajtás idejére |
| DEC (dekódoló) | az utasítás műveleti kódjából meghatározza a típusát, és kiadja a címrészt |
| CU (vezérlő egység) | a dekódolt utasításnak megfelelően vezérlőjeleket ad ki az ALU, a regiszterek és a memória felé |
| ALU (számolómű) | elvégzi az aritmetikai és logikai műveletet |
| AC (akkumulátor) | az ALU operandusa és eredménye |
| Általános célú regiszterek | operandusok és részeredmények gyors tárolása |
| SR / PSW (állapotregiszter) | az eredmény alapján beállított állapotjelzők |
| IN / OUT | az I/O eszközök felé |
| Buszok (Control, Address, Data) | a CPU és az operatív tár (RAM) közötti vezérlő-, cím- és adatvonalak |

<p align="center"><img src="figs/p6.png" width="540" alt="A szekvenciális utasításvégrehajtás folyamata"><br><em>A szekvenciális utasításvégrehajtás folyamata</em></p>

### A soros programvégrehajtás lépései

- **1. Lehívás (fetch):** a soron következő utasítás beolvasása a memóriából az utasításregiszterbe; a programszámláló beállítása a következő utasítás címére.
- **2. Dekódolás:** a beolvasott utasítás dekódolása, típusának meghatározása.
- **3. Operandus helyének megállapítása:** ha az utasítás memóriabeli szót használ, a szó helyének (effektív cím) meghatározása.
- **4. Operandus beolvasása:** ha szükséges, a szó beolvasása egy regiszterbe.
- **5. Végrehajtás:** az utasítás végrehajtása, az eredmény visszaírása a kijelölt helyre, szükség esetén az állapotregiszter megfelelő bitjének beállítása.
- **6. Vezérlésátadás:** vezérlésátadó utasítás esetén a következő cím kiszámítása és betöltése a programszámlálóba.

Ezután a ciklus újra kezdődik az új PC-értékkel. **Soros** a végrehajtás, mert a következő utasítás feldolgozása csak az előző befejezése után kezdődik.

### Az elemi lépések (regiszter-átvitelek)

**Utasításlehívás (fetch)** (a PC a következő utasítás címét tartalmazza):

```
PC → MAR
(MAR) → MDR
MDR → IR
PC+1 → PC
```

| Utasítás | Végrehajtás | Jelentés |
| --- | --- | --- |
| LOAD | IR → DEC; DEC.címrész → MAR; (MAR) → MDR; MDR → AC | az adat betöltése az akkumulátorba |
| ADD (műveletvégzés) | IR → DEC; DEC → MAR; (MAR) → MDR; AC + MDR → AC | az AC és a memóriaszó összege az AC-be |
| STORE | IR → DEC; DEC.címrész → MAR; AC → MDR; MDR → (MAR) | az AC tartalmának eltárolása |
| JMP (feltétlen ugrás) | IR → DEC; DEC.címrész → PC | a PC az ugrás célcímét kapja |

A zárójel a regiszter tartalmán lévő memóriacímet jelöli: (MAR) a MAR által megadott memóriahely tartalma.

<p align="center"><img src="figs/p7.png" width="580" alt="Az utasítás-végrehajtás lépései (fetch, LOAD, ADD, STORE, JMP)"><br><em>Az utasítás-végrehajtás lépései (fetch, LOAD, ADD, STORE, JMP)</em></p>

### Példa a végrehajtás követésére

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Tegyük fel, hogy a memóriában a 100-as címen LOAD 200, a 101-esen ADD 201, a 102-esen STORE 202 utasítás áll, a 200-as helyen az érték 5, a 201-esen 7. A PC kezdőértéke 100.

| Utasítás | Lehívás után | Végrehajtás | Eredmény |
| --- | --- | --- | --- |
| LOAD 200 | MAR=100, IR=„LOAD 200”, PC=101 | MAR=200, MDR=5, AC=MDR | AC = 5 |
| ADD 201 | MAR=101, IR=„ADD 201”, PC=102 | MAR=201, MDR=7, AC=5+7 | AC = 12; Z=0, N=0 |
| STORE 202 | MAR=102, IR=„STORE 202”, PC=103 | MAR=202, MDR=AC=12, MDR → (MAR) | a 202. címen 12 |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A lépések közben a **CU** adja ki az időzített vezérlőjeleket (melyik regiszter adata kerül a buszra, melyik tölt be, mit végez az ALU, olvas vagy ír a memória). Az utasítás végén a vezérlésátadó utasítások a PC-t felülírják, a többinél a PC lehíváskor már a következő utasításra mutat. Valós processzoron a megszakításkérések vizsgálata is az utasításciklus végén történik.
>
> A diákon szereplő Mic-1 ábra (Tanenbaum) ugyanezt a működést mutatja részletesebb adatúttal: regiszterek (MAR, MDR, PC, MBR, SP, LV, CPP, TOS, OPC, H), ALU, léptető, mikroprogramtár (512×36 bit) és vezérlőjelek.

<p align="center"><img src="figs/p3.png" width="360" alt="A Mic-1 mikroarchitektúra blokkvázlata (Tanenbaum)"><br><em>A Mic-1 mikroarchitektúra blokkvázlata (Tanenbaum)</em></p>

### Gyors összefoglaló

- Az utasításciklus: lehívás → dekódolás → operandus címe → operandus beolvasása → végrehajtás és eredmény írása (jelzők) → PC frissítése.
- Fő szereplők: PC, MAR, MDR, IR, dekódoló, CU, ALU, AC, állapotregiszter, buszok.
- Lehíváskor a PC inkrementálódik; ugrásnál a PC-be a célcím kerül.


---

## 7. Az állapottér szerepe. Állapotjelzők, állapotműveletek

### Az állapottér szerepe

Az **állapottér** a processzor működését befolyásoló állapotinformációk összessége: a programszámláló (PC) és az állapotjelzők (flagek). Ez határozza meg, hogy a Neumann-modell véges automatája éppen melyik állapotban van. A PC jelöli ki a következő utasítást, az állapotjelzők teszik lehetővé a feltételes elágazásokat.

Az állapotjelzők **dedikált indikátorok**, közös néven flagek. Az **állapotszót (PSW – Processor State Word)** az állapotregiszterben tároljuk. Az eszköz bekapcsolásakor az állapotteret alapállapotba kell hozni, ezt nevezzük **Resetnek**.

<p align="center"><img src="figs/p26.png" width="580" alt="Az állapottér"><br><em>Az állapottér</em></p>

### A felhasználó által kezelhető (látható) állapotjelzők

- **Programszámláló (PC).**
- **Állapotjelzők:** feltételkód (CC); egyetlen állapotindikátor; adattípusonként változó állapotindikátorok.
- **Egyéb**, pl. nyomkövetés.

**Alapvető jelzők (N, Z, V, C):**

| Jelző | Neve | Jelentése |
| --- | --- | --- |
| N | negative | az eredmény negatív (előjelbit 1) |
| Z | zero | az eredmény nulla |
| V | overflow | előjeles túlcsordulás |
| C | carry | átvitel (előjel nélküli túlcsordulás) |

<p align="center"><img src="figs/p25b.png" width="230" alt="Az N, Z, V, C állapotjelzők"><br><em>Az N, Z, V, C állapotjelzők</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Példa 8 biten:** 0111 1111 (127) + 0000 0001 (1) = 1000 0000. Előjeles értelmezésben ez −128, tehát hibás eredmény: **V = 1**, N = 1, Z = 0, C = 0. Előjel nélküli értelmezésben 1111 1111 (255) + 1 = 0000 0000 átvitellel: **C = 1**, Z = 1.
>
> **Egyetlen állapotindikátor (feltételkód):** minden utasítás egyetlen közös jelzőcsoportot módosít, amelyet a következő feltételes ugrás vizsgál. **Adattípusonként változó indikátorok:** külön jelzőkészlet tartozik az egyes adattípusokhoz, pl. fixpontos és lebegőpontos műveletekhez.
>
> A diákon látható összetett állapotszó (busy, TOP, c3–c0 feltételkód, hibaösszegző bit, veremjelző, kivételjelzők: precision, underflow, overflow, zero divide, denormalized operand, invalid operation) egy lebegőpontos egység állapotszavára hasonlít (x87-es FPU), és az adattípusonként eltérő, bővebb jelzőkészletet példázza. A „nyomkövetés” (trace) jelző egylépéses futtatást tesz lehetővé a hibakereséshez.
>
> **Feltételes ugrások jelzőkből:** JZ (ugrás, ha Z=1), JNZ, JC, JN; előjeles „kisebb” feltétel: N ≠ V.

<p align="center"><img src="figs/p25a.png" width="420" alt="Összetett állapotszó adattípusonként eltérő jelzőkkel"><br><em>Összetett állapotszó adattípusonként eltérő jelzőkkel</em></p>

### A felhasználó számára transzparens állapotjelzők

- **Veremkezelés,**
- **megszakításkezelés,**
- **virtuális memóriakezelés.**

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Ezeket a processzor és az operációs rendszer kezeli, a felhasználói program nem látja és közvetlenül nem módosítja őket. Példák: a veremmutató és a veremhatár ellenőrzése; a megszakításmaszk, a függő megszakítások és a megszakítási vektortábla; a lapozás/szegmentálás állapota (lap- és szegmenstáblák címe, MMU-regiszterek). A felhasználó számára a hatásuk látszik (a verem „magától” működik, a megszakítás után a program folytatódik), az információ maga nem.

### Állapotműveletek

Az állapotinformációt gyakran tágabb értelemben használjuk, ezt nevezzük **PSW-nek vagy kontextusnak**. Célja egy hatékony mechanizmus biztosítása az állapotinformáció **mentésére és visszatöltésére** eljáráshíváskor vagy multitaszk üzemmód stb. esetén. A PSW általában tartalmazza a felhasználó által látott státuszinformációt és a rendszer által látott információ egy bizonyos részét. A PSW gyakran korrelál a vezérlőegység státuszával.

A felhasználó által látható állapot legtöbb komponensét speciális utasítással lehet manipulálni:

- **beállítani** (set),
- **tesztelni** (test),
- **kiinduló állapotba hozni** (reset),
- **betölteni** (load),
- **menteni** (store).

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Miért kell menteni?** Ha egy eljárás hívásakor, megszakításkor vagy folyamatváltáskor a futó program helyett más kezd futni, a futó program PC-jét, PSW-jét és regisztereit el kell menteni (pl. a verembe vagy egy folyamatleíró blokkba), hogy később pontosan onnan folytatódhasson. Visszatéréskor ezeket az értékeket vissza kell tölteni (load).
>
> A set/reset jelzőket 1-re/0-ra állítja (pl. carry törlése, megszakítások engedélyezése), a test lekérdezi őket, a store/load pedig az egész állapotszót átviszi a memóriába vagy onnan vissza.

### Gyors összefoglaló

- Állapottér = PC + állapotjelzők (PSW); ez dönti el az elágazásokat és a folytathatóságot.
- Látható: PC, jelzők (N, Z, V, C, feltételkód, adattípusonkénti jelzők), nyomkövetés. Transzparens: veremkezelés, megszakításkezelés, virtuális memóriakezelés.
- Állapotműveletek: set, test, reset, load, store; a PSW/kontextus mentése és visszatöltése.
