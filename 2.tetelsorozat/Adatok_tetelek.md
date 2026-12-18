# Számítógép architektúrák alapjai – Adatok (5 tétel)

> Forrás: a tételsor és az Archi_merged.pdf előadásanyag (Dr. Seebauer Márta anyagából), az ábrák a Fontos_abrak.pdf-ből.

---

## 1. Architektúrák osztályozása operandus típusok szerint

**Operandus típusok: akkumulátor, operatív tár, regiszter, verem-tároló, immediate operandus.**

Az operandusokat akkor tartjuk ugyanazon típusúnak, ha ugyanabból az adattérből vettük őket, vagy ugyanabba az adattérbe tesszük. A felhasználó szempontjából ideális lenne, ha operandusként tetszőleges adatteret megadhatna.

### Az operandus típusok jellemzői

| Operandus típus | Jele | Jellemzők |
|---|---|---|
| **Akkumulátor** | a | A processzorban az ALU mellett van, gyors elérésű, de csak egy van belőle, ezért nem kell címezni. Szűk keresztmetszetet okoz. |
| **Memória (operatív tár)** | m | Tág lehetőségek, nagy kapacitás, de nagyon lassú elérés. A nagy kapacitás miatt hosszú címe van. |
| **Általános célú regiszter** | r | A processzor lapkáján van, gyors elérésű, rövid címmel. A regiszterek száma korlátozott, ezért drága. |
| **Verem-tároló (stack)** | s | Lehet a processzor lapkáján, ekkor gyors elérésű. Csak a tetejét látjuk, ez szűk keresztmetszet. |
| **Literál (immediate)** | i | Gyors elérésű, mert az utasításban helyezkedik el. Konstans érték, csak programmódosítással változtatható. |

![Szekvenciális utasításvégrehajtás](figs/szekvencialis_vegrehajtas.png)

*Az operandusok helye a gépben: az akkumulátor (AC) közvetlenül az ALU mellett, az általános célú regiszterek a CPU-n belül, az operatív tár (RAM) külön lapkán (a MAR és MDR regisztereken keresztül érhető el), az immediate operandus pedig az utasítással együtt az IR-be kerül.*

### Utasítástípusok a tervezési térben

A 3-címes diadikus műveletek lehetséges kombinációi:

```
{ a, m, r, s, i }  ×  { m, r, s, i }  ×  { a, m, r, s }
  1. operandus         2. operandus        cél operandus
```

Az absztrakt architektúrának minden művelethez meg kell adnia, hogy mely utasítástípusok lehetségesek, és minden operandushoz, hogy mely operandus típusok lehetségesek. Az összes változat biztosítása nem előnyös: túl nagy kódteret igényelne, és hatékonyság szempontjából sem jó.

![Adatmanipulációs fa](figs/adatmanipulacios_fa.png)

*Adatmanipulációs fa (DMT): az ISA szintű tervezés módszertana (Adattípusok → Műveletek → Operandus típusok [pl. rrr, rmr, mmm] → Címzési módok → Kódok).*

### Az architektúrák osztályozása

```
Architektúra
├── Szabályos
│   ├── Akkumulátor
│   │   ├── akku-regiszter:  ara, raa
│   │   └── akku-memória:    ama, maa
│   ├── Memória
│   │   ├── 2 címes:  m1m2m2, m2m1m2
│   │   └── 3 címes:  m3m1m2
│   ├── Regiszter
│   │   ├── 2 címes:  r1r1r2, r2r1r2
│   │   └── 3 címes:  r3r1r2
│   └── Stack
└── Vegyes (pl. IBM 360/370, Intel)
```

**Akkumulátor alapú architektúrák** (aam, ama, aar, ara formátumok)
- Nagyon gyorsak, de az akkumulátor szűk keresztmetszetet alkot.
- Ma már nem aktuálisak, mert a szükséges adatáramlás nem hatékony.

**Regiszter (LOAD/STORE) architektúrák** (rrr formátum)
- Minden adatmanipuláció a regisztertérben történik, ez gyors műveletvégzést tesz lehetővé, ennek következménye a nagy teljesítmény.
- A műveletek előkészítéséhez külön LOAD és STORE műveletek kellenek (rm típusúak).
- A RISC architektúrák, amelyeket a legmodernebb osztálynak tartanak, főleg ezen az elven működnek.

**Memória alapú architektúrák** (mmm formátum)
- Széles elérési teret biztosítanak, de két kritikus hátrányuk van:
  - alacsony a teljesítményük, mert a memória-hozzáférés lassú,
  - alacsony a hatékonyságuk, mert túl hosszú utasításokat igényelnek, és így nagyon memóriaigényesek.

**Stack architektúrák** (sss formátum)
- Előnyei:
  - a stack operandust használó utasítás rövid, mert nem igényel címzést,
  - a kifejezések értéke könnyen meghatározható stack használatával,
  - eljáráshívásnál paraméterátadásra és eredménytárolásra használható,
  - megszakításkor a program státuszának megőrzésére használható.
- Korlátai:
  - az adatokat csak szekvenciálisan lehet fetch-elni,
  - közvetlen elérésükhöz nincs eszköz, mert a processzor csak a stack tetejét látja.
- Az előnyei ellenére sosem érték el a fő irányvonal szintjét.

---

## 2. Az adattér fogalma. Memóriatér, regisztertér, regiszterkészletek bővítése

### Az adattér fogalma

Az adattér olyan tér, amely az adattárolást úgy biztosítja, hogy az a processzor számára látható legyen, vagyis az adattérben tárolt adatokat a processzor közvetlenül manipulálhatja.

Az adattér elvben két különböző típusú térből áll:
- **memóriatér**: külön lapkán található,
- **regisztertér**: a processzor lapkáján helyezkedik el.

A regisztertér kisebb és gyorsabb, de drágább erőforrás, mint a memória.

![Adattér piramis](figs/adatter_piramis.png)

*Az adattér piramis: felül a regiszter (leggyorsabb, legkisebb, legdrágább), alatta cache, operatív tár, háttértároló, legalul az archiváló eszköz.*

### Memóriatér

- Alapjellemzője a **kapacitás**: 2ⁿ × m bájt, ahol n a címbitek száma (2ⁿ rekesz), m a rekesz bitjeinek száma (szószélesség).
- A méret a memória fizikai tulajdonsága (pl. DIMM, SO-DIMM).
- Címdekóder választja ki a rekeszt.
- **Valós memóriatér:** a ténylegesen beépített operatív tár (fizikai címtér).
- **Virtuális memóriatér:** a programok által látott logikai címtér. Akkor van rá szükség, ha az operatív tár véges kapacitása kevés, és a virtuális címeket az MMU képezi le fizikai címekre (lapozás, szegmentálás).

### Regisztertér

- Az adattér nagyteljesítményű, de általában csak kis részét alkotó része.
- Célja a fontos lokális változók és az ideiglenes eredmények tárolása, ezért általános célú regisztereknek nevezik őket.
- Nagy teljesítmény alatt a gyors elérést értjük (az igény és a művelet befejeződése között eltelt idő).
- A regisztertér általában nem része a címtérnek, a címzése külön történik.

![CPU logikai felépítése](figs/cpu_logikai_felepitese.png)

*A memóriatér és a regisztertér kapcsolata a CPU-val: az operatív tár (RAM) külön lapkán, cím-, adat- és vezérlőbuszon keresztül érhető el, míg a regiszterek a CPU-n belül közvetlenül kapcsolódnak az ALU-hoz.*

**A regisztertér fajtái:**
1. egyszerű regiszterkészlet,
2. különféle adattípusokhoz különálló regiszterek,
3. többszörös regiszterkészlet.

### Egyszerű regiszterkészlet

![Regiszterek típusai](figs/regiszterek_tipusai.png)

**a) Egyetlen akkumulátorral rendelkező architektúrák**
- A korai gépekben, így az eredeti Neumann-féle tervben is csak egy akkumulátor volt.
- Halmozott összeg eredményének helye, vagy az egyik operandus forrása.

**b) Egy akkumulátor és dedikált (kiterjesztés) regiszterek**
- Az egyetlen akkumulátor korlátozást és jelentős teljesítménycsökkenést okoz. Például osztásnál két eredmény keletkezik (hányados és maradék), így egy akkumulátor nem elég. Egy regiszter esetén ráadásul többlet adatátvitel kell az eredmény lementéséhez és az új operandusok behívásához.
- Ezért hamar kibővítették egy vagy több adatregiszterrel (hányados- vagy kiterjesztés-regiszter).
- Tipikus architektúra az 50-es és a korai 60-as években.

**c) Univerzális (általános célú) regiszterkészlet**
- Jelentősen növeli a teljesítményt: a gyakran használt változó állandóan regiszterben tartható, és sok művelet végezhető a gyors regiszterekkel. Új programozási stílust tesz lehetővé.
- A 60-as és 70-es évek fő fejlődési iránya volt.

**d) Stack (LIFO regiszterek)**
- Lásd az 1. tételnél (előnyök, korlátok).

### Különféle adattípusokhoz különálló regiszterek

- A regiszterkészlet két külön készletre bővül:
  - univerzális regiszterkészlet a **fixpontos és logikai** adatokhoz,
  - külön regiszterkészlet a **lebegőpontos** műveletekhez.
- **Előny:** a fixpontos és a lebegőpontos műveletek párhuzamosan végrehajthatók.
- Lebegőpontos SIMD regiszterkészlet multimédia alkalmazásokra.

### Többszörös regiszterkészlet

- A legfejlettebb regiszterkészlet, különösen hatékony kontextuskapcsolásnál.
- **Kontextus:** a program végrehajtása során a regisztertér állapota az állapottérrel (PC, flagek stb.) együtt.
- Eljáráshívásnál a hívó eljárás kontextusát általában el kell menteni, mielőtt az aktivált eljárás elindul, és a hívás általában egymásba ágyazott.
- A kontextuskapcsolás csak akkor gyors, ha nem kell kontextust menteni, vagyis ha minden kontextusnak külön regiszterkészlete van.
- Kell továbbá egy univerzális regiszterkészlet is a kontextusok közötti kommunikációra.

---

## 3. BCD kódok, zónázott és pakolt BCD, előjelkezelés, BCD összeadás

### BCD kódok osztályozása

Bináris kódolt decimális (BCD) számrendszerek: minden decimális számjegyet 4 bit ír le.

| Decimális | BCD | Gray | Aiken | Stibitz | 2 az 5-ből |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 0000 | 0000 | 0000 | 0011 | 11000 |
| 1 | 0001 | 0001 | 0001 | 0100 | 00011 |
| 2 | 0010 | 0011 | 0010 | 0101 | 00101 |
| 3 | 0011 | 0010 | 0011 | 0110 | 00110 |
| 4 | 0100 | 0110 | 0100 | 0111 | 01001 |
| 5 | 0101 | 0111 | 1011 | 1000 | 01010 |
| 6 | 0110 | 0101 | 1100 | 1001 | 01100 |
| 7 | 0111 | 0100 | 1101 | 1010 | 10001 |
| 8 | 1000 | 1100 | 1110 | 1011 | 10010 |
| 9 | 1001 | 1101 | 1111 | 1100 | 10100 |

**A BCD formátumok osztályozása:**

```
BCD
├── Zónázott
│   ├── EBCDIC  (változó / fix hosszúságú)
│   └── ASCII   (változó / fix hosszúságú)
└── Pakolt  (változó / fix hosszúságú)
```

**Alkalmazás:** digitális kijelzős eszközökben és adminisztratív alkalmazásokban, mert megfelel a felhasználó adatábrázolásának. A belső és külső forma közti konverzió könnyű, ami ezeknél az alkalmazásoknál ellensúlyozza a lassabb belső műveleteket (+ − × ÷). Általában csak néhány, egyszerűbb műveletet rendelnek a BCD számokhoz.

### Pakolt BCD

- Minden bájtot két 4 bites mezőre (tetrádra) bontunk, mindegyik egy BCD számjegyet tartalmaz.
- A belső műveletekhez hatékonysága miatt ezt a formátumot használják leginkább.
- Az előjel a legalacsonyabb helyiértékű bájt alacsonyabb tetrádjában van (vagy a legfelső bájt legfelső bitjén).

```
| BCD | BCD | BCD | BCD | BCD | Előjel |
                                  (LSB)
```

### Zónázott BCD

- Minden bájt két 4 bites mezőre oszlik: **zóna (Z)** és **szám (BCD)**. Egy bájt egyetlen számjegyet ad.
- A zónamezőt úgy választják meg, hogy a Z-BCD mező nyomtatható karakterkombináció legyen. Egyébként a zóna ASCII kódban `3₁₆`, EBCDIC kódban `F₁₆` szokott lenni.
- Az előjel a legalacsonyabb helyiértékű bájt zónarészében van.

```
| Z | BCD | Z | BCD | Előjel | BCD |
                      (LSB bájt)
```

### Az előjel kezelése BCD formátumban

- Az előjel állhat a **legmagasabb helyiértéken**, ez az outputot egyszerűsíti (pl. nyomtatóra).
- Az előjel állhat a **legalacsonyabb helyiértéken**, ez az aritmetikai műveleteket egyszerűsíti, mert a művelet mindig itt kezdődik, és már az elején ismerni kell mindkét operandus előjelét.
- **Pakolt** formátumnál a legfelső bájt legfelső bitje, vagy a legalacsonyabb helyiértékű bájt alacsonyabb tetrádja az előjel.
- **Zónázott** formátumnál a legalacsonyabb helyiértékű bájt zónarészében van az előjel.
- A pozitív és negatív előjel kódolása:
  - a számok által nem használt hat érvénytelen tetrád felhasználásával (pl. A, C, E, F = +; B és D = −),
  - a + és − ASCII kódjával,
  - külön előjelbájttal, amelynek legfelső bitje az előjel, a többi bit kihasználatlan.

### A BCD műveletvégzés elve, az összeadás megvalósítása

**Elv:** a BCD kódban megadott számok a bináris számrendszer szabályai szerint összeadhatók, de ha az eredmény 9-nél nagyobb, akkor a tízes számrendszer szabályai szerint kell átvitelt képezni. Ezt **korrekciónak** nevezzük: az összegből 10₁₀ = 1010₂-t kell kivonni, aminek kettes komplemense 0110₂, tehát végső soron **6-ot hozzáadunk**. Az eredmény előjelét külön állapítjuk meg.

**Példa (8 + 7):**

```
    8      1000
 +  7      0111
   15      1111   ← érvénytelen tetrád (> 9)
         + 0110   ← korrekció (+6)
          10101   → átvitel: 1, számjegy: 0101 → 15
```

**Érvényes tetrádok:** 0000–1001 (0–9). **Érvénytelenek:** 1010–1111 (A–F).

**Az összeadó felépítése (ábra):**

- Felül egy 4 bites bináris összeadó adja a nyers összeget (S₃S₂S₁S₀ és az átvitel).
- A korrekciót akkor kell elvégezni, ha az összeg érvénytelen tetrád, vagy van átvitel:
  - C_out = C₃ + S₃·S₂ + S₃·S₁ = C₃ + S₃·(S₂ + S₁)
- Alul két összeadó (Σ/2 blokkok) adja hozzá a 0110 korrekciót, ez adja az X₃X₂X₁X₀ eredményt.
- A megvalósítás lehet dedikált vagy univerzális műveletvégző egység. Az átvitel gyorsabb terjedéséhez itt is használnak CLA-t.

![BCD összeadó](figs/bcd_osszeado.png)

### BCD aritmetika értékelése

- **Előny:** pontosság (pénzügyi programoknál fontos az input adatok pontosságának megőrzése).
- **Hátrányok:**
  - bonyolultabb műveletvégzés, drágább és lassabb műveletvégző (ma már elhanyagolható),
  - rosszabb memória-kihasználtság: a 16 lehetséges kombinációból csak 10-et (kb. 60%-ot) használ (ma már szintén elhanyagolható).
- Előfordulás: a mikroprocesszorok többsége támogatja, sok Basic fordító minden numerikus műveletet BCD-vel végez, a zsebszámológépek és digitális órák is ezt használják.

---

## 4. Alfanumerikus adatok (ASCII, Unicode), logikai adatok, egyéb adattárolási módok

### Alfanumerikus adatok

- Alfanumerikus ábrázolásról akkor beszélünk, ha számokat, betűket és különféle karaktereket önállóan, karakterenként ábrázolunk.
- Az ábrázolás bájtonként egy karakter, akár EBCDIC, akár ASCII kódot használunk.
- A `char` adattípus egy bájton tárolja a karaktert. A `sztring` karakter típusú elemekből épül fel és szöveges információt tárol (255 karakterig).

### ASCII (American Standard Code for Information Interchange)

- Latin ábécén alapuló karakterkészlet és kódolási szabvány, az angol és sok nyugat-európai nyelv betűit tartalmazza.
- Leggyakoribb felhasználás: szövegek reprezentációja számítógépeken és szövegkezelő eszközökön.
- **128 karakterhelyet** tartalmaz (7 bit). Az első 32 karakter (0–31) és a 127-es kódú karakter vezérlőkód.
- A 7 bites kód a táblázatból az oktális (X₁) és hexadecimális (X₂) értékek kiolvasásával határozható meg. A **8 bites ASCII** a 7 bites kód kiegészített változata.

### Unicode

| Kódolás | Jellemzők |
|---|---|
| **UTF-32** | teljes kódkészlet, karakterenként 4 bájt |
| **UTF-16** | a FFFF-nél nagyobb kódértékeket helyettesítő pár módszerrel kezeli |
| **UTF-8** | változó hosszúságú kódolás (1–6 bájt), az 1 bájtos kódok az ASCII-nak felelnek meg |

**Unicode lapok:**

| Lap | Tartomány | Neve |
|:-:|---|---|
| 0. | 0000–FFFF | Alap többnyelvű lap (BMP) |
| 1. | 10000–1FFFF | Kiegészítő többnyelvű lap (SMP) |
| 2. | 20000–2FFFF | Kiegészítő lap a szóképlapokhoz (SIP) |
| 3.–13. | 30000–DFFFF | nem használt |
| 14. | E0000–EFFFF | Kiegészítő lap speciális felhasználáshoz (SSP) |
| 15. | F0000–FFFFF | saját használatú terület (PUA) |
| 16. | 100000–10FFFF | saját használatú terület (PUA) |

### Logikai adatok

Logikai adat a logikai műveletben szereplő változó. Elvileg egy bitet igényel.

- **Fix (rögzített) hosszúságú ábrázolás:** a gép minimálisan egy bájton tárolja, mert ez a legkisebb megcímezhető egység. A logikai adat a bájt legnagyobb helyiértékű bitjén van, a többi bit 0.
- **Változó hosszúságú ábrázolás:** bármilyen adaton végezhető logikai művelet, így bármely adat (karaktersorozat, bitsorozat, numerikus operandus) tekinthető logikai változónak. A gép az operandus bitjeit egymástól függetlenül kezeli, és mindegyikkel külön elvégzi a műveletet. A hossz a bitsorozattól függ, de mindig egész számú bájt.
- Ha több logikai változót egyetlen gépi szóban tárolunk, egy mező kiemeléséhez **maszkolás** kell.

### Egyéb adattárolási módok

**Öndefiniáló adatforma:** az adatot ábrázoló bitek mellett kiegészítő biteket alkalmaznak az adat típusának jelölésére.

- **Jelölt adattárolás (tagged storage):** a tárolt adat kiegészül a felhasználás módját befolyásoló információval (pl. adattípus, paritásbit). Előny: hardver szintű adatkonverzió és hibaellenőrzés.
- **Deszkriptoros tárolási forma (data descriptor):** egyszerűbb adatstruktúrák kezelését segíti kiegészítő információval (pl. hozzáférési jogok, felhasználási cél, tárolási hely). Előny: hardver szintű írásvédelem és hibaellenőrzés.
- **Összetett strukturális forma (objektumorientált, capability addressing):** hardverszintű megoldásként segíti a szoftver működését. Jellemzői:
  - a kapcsolódó információkat egy egységben kezeli,
  - az objektum létrehozása/törlése nem külön adatműveletekkel történik,
  - az objektumhoz tartozó összes adat egy ütemben elérhető,
  - konverziója speciális utasítással oldható meg.

---

## 5. Adattípusok. Fixpontos számábrázolás. Negatív számok ábrázolása

### Adattípusok

Az adatszerkezetek elemi adatokból épülnek fel. Az elemi adatnak nincs szerkezete, részeit nem lehet külön kezelni. Adatszerkezetekről általában a memóriával kapcsolatban beszélünk:
- azonos típusú elemekből áll (tömb, vektor, szöveg, verem, sor, lista, fa): **reguláris adatszerkezet**,
- különböző típusú részekből áll: **rekord**,
- többféle típusú részekből áll, de a részekre osztás is többféle lehet: **alternatív szerkezet**.

### Elemi adattípusok osztályozása

```
Elemi adattípusok
├── Numerikus
│   ├── Előjeles
│   │   ├── Fixpontos
│   │   ├── Lebegőpontos
│   │   └── Binárisan kódolt decimális (BCD)
│   └── Nem előjeles
│       └── Fixpontos
└── Nem numerikus
    ├── Alfanumerikus
    ├── Logikai
    └── Öndefiniáló
        ├── Jelölt
        ├── Deszkriptoros
        └── Összetett
```

### Fixpontos számábrázolás

**Hosszak:** bájt = 8 bit, félszó = 16 bit, szó = 32 bit, dupla szó = 64 bit, quadszó = 128 bit.

**Előjel nélküli fixpontos tárolási formák:**
- **Fixpontos egész** (a bináris pont az LSB után van): értéktartomány 0 ≤ A ≤ 2ⁿ − 1.
- **Fixpontos tört** (a bináris pont az MSB előtt van): értéktartomány 0 ≤ A ≤ 1 − 2⁻ⁿ.

**Előjeles fixpontos számok** negatív ábrázolása szerint: abszolútértékes, egyes komplemens, kettes komplemens, többletes.

### Negatív számok ábrázolása (8 bites példák)

**1. Abszolútértékes kód**
- Az előjelbit 0 pozitív, 1 negatív szám. A további bitek a szám abszolút értékét adják.
- Tartomány: −127 … +127. Két nulla van (0000 0000 és 1000 0000).

**2. Egyes komplemens (inverz) kód**
- A negatív számot egyszerű inverzképzéssel (minden bit negálása) kapjuk.
- Tartomány: −127 … +127. Két nulla van (0000 0000 és 1111 1111).

**3. Kettes komplemens kód**
- Inverzképzés, majd 1 hozzáadása az LSB-hez. 8 biten 256 érték ábrázolható.
- Tartomány: −128 … +127. Egyetlen nulla van.

**4. 2ᵐ⁻¹-többletes (additív, eltolt nullájú) kód**
- Például a 128-többletes kód: az érték + 128 tárolódik. A nulla kódja 1000 0000.
- Tartomány: −128 … +127.

| Decimális | Abszolútértékes | Egyes komplemens | Kettes komplemens | 128-többletes |
|:-:|:-:|:-:|:-:|:-:|
| +127 | 0111 1111 | 0111 1111 | 0111 1111 | 1111 1111 |
| +1 | 0000 0001 | 0000 0001 | 0000 0001 | 1000 0001 |
| 0 | 0000 0000 | 0000 0000 | 0000 0000 | 1000 0000 |
| −1 | 1000 0001 | 1111 1110 | 1111 1111 | 0111 1111 |
| −127 | 1111 1111 | 1000 0000 | 1000 0001 | 0000 0001 |
| −128 | nem ábrázolható | nem ábrázolható | 1000 0000 | 0000 0000 |

> Megjegyzés: a −127 és −128 sorokat a definíciók alapján számoltam ki. Az előadásdiák egyes helyeken elírt bináris értékeket tartalmaznak (pl. „1000 000" 8 helyett), ezért érdemes ezt a táblázatot használni.
