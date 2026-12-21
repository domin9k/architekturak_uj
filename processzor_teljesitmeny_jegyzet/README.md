# A processzor teljesítménye és teljesítménynövelés

Ez a jegyzet az **Óbudai Egyetem Alba Regia Kar (Mérnöki Intézet)** *A processzor teljesítménye* című előadásanyaga alapján készült. Összefoglalja a legfontosabb fogalmakat, képleteket, architektúrákat és párhuzamosítási elveket.

---

## Tartalomjegyzék
1. [Átlapolt feldolgozás, párhuzamosítás, Amdahl törvénye és szemcsézettség](#1-átlapolt-feldolgozás-párhuzamosítás-amdahl-törvénye-és-szemcsézettség)
2. [A Neumann-típusú számítógépek teljesítménykorlátai és növelési módszerei](#2-a-neumann-típusú-számítógépek-teljesítménykorlátai-és-növelési-módszerei)
3. [A teljesítmény értékelési módszerei és benchmarkok](#3-a-teljesítmény-értékelési-módszerei-és-benchmarkok)
4. [Teljesítményt meghatározó tényezők, disszipáció, mértékegységek és Green Computing](#4-teljesítményt-meghatározó-tényezők-disszipáció-mértékegységek-és-green-computing)
5. [Futószalag elve, alapfutószalag és teljesítményértékelése](#5-futószalag-elve-alapfutószalag-és-teljesítményértékelése)
6. [Szál szintű párhuzamosítás és a szálak kezelési módjai](#6-szál-szintű-párhuzamosítás-és-a-szálak-kezelési-módjai)
7. [Utasítás-, szál- és folyamatszint, ütemezési politika, többmagos processzorok](#7-utasítás--szál--és-folyamatszint-ütemezési-politika-többmagos-processzorok)
8. [A párhuzamosság osztályozása, szintjei, hardveres és szoftveres megvalósítása](#8-a-párhuzamosság-osztályozása-szintjei-hardveres-és-szoftveres-megvalósítása)

---

## 1. Átlapolt feldolgozás, párhuzamosítás, Amdahl törvénye és szemcsézettség

* **Átlapolás (pipelining):** A meglévő hardveres erőforrások jobb kihasználása, amelynek megvalósítási eszköze a futószalag technika.
* **Párhuzamosítás:** A hardveres erőforrások többszörözése, amely lehetővé teszi több feladat vagy adatelem egyidejű feldolgozását.

### Amdahl törvénye
Azt írja le, hogy egy program soros (nem párhuzamosítható) része milyen elméleti határt szab a párhuzamosításból nyerhető sebességnövekedésnek:

$$S(N, a) = \frac{t_s}{t_p} = \frac{1}{a + \frac{1-a}{N}} = \frac{N}{a(N-1)+1}$$

ahol:
* $S$ – a sebességnövekedés mértéke (*speed-up*)
* $a$ – a program soros részének aránya
* $N$ – a párhuzamosan működő processzorok száma

![Amdahl törvénye](images/amdahl_torveny.png)

### Szemcsézettség (Granularity)
A párhuzamosság mértékét jellemzi:
* **Durva szemcsézettség:** A program túlnyomó részének végrehajtása a programrészek közötti kevés kommunikációval vagy teljesen kommunikáció nélkül (pl. banki tranzakciós feldolgozó rendszerek).
* **Közepes szemcsézettség:** Egy program egyes részeinek párhuzamos végrehajtása ciklus- vagy eljárásszinten (funkcionálisan párhuzamos programok).
* **Finom szemcsézettség:** A program egészének utasításszinten párhuzamos végrehajtása (futószalag és adatpárhuzamos programok).

---

## 2. A Neumann-típusú számítógépek teljesítménykorlátai és növelési módszerei

![Neumann-architektúra és korlátai](images/neumann_architektura.png)

### Korlátok
* Egy időben egy program soros végrehajtása.
* Erőforrások rossz kihasználtsága.
* **Szűk keresztmetszet:** A CPU és a tárak közötti adatcsere.

### Teljesítménynövelési módszerek
1. **Extenzív módszer** *(paraméterek változtatása)*:
   * Órajel frekvencia növelése
   * Processzor szószélességének növelése
   * Processzor címtartományának növelése
   * Regisztertér növelése
2. **Intenzív módszer** *(architekturális változtatás)*:
   * Átlapolás – meglévő erőforrások jobb kihasználása
   * Párhuzamosítás – erőforrások többszörözése (funkcionális és adatpárhuzamosság)

### Overclocking és Undervolting
* **Overclocking:** Az órajel frekvenciát növelve a működési sebesség is megnő, azonban a teljesítmény-felvétel (wattos teljesítmény) is emelkedik, ezáltal a disszipáció és a hőteljesítmény is jelentős lesz; megfelelő hűtés mellett biztonságos.
* **Undervolting:** A feszültség csökkentésével a felvett wattos és a leadott hőteljesítmény is csökken; a legtöbb gyártó szándékosan magasabbra választja meg a feszültséget az áramkörök stabil működése érdekében.

---

## 3. A teljesítmény értékelési módszerei és benchmarkok

A teljesítményértékelés két fő ágra bontható:

| Fő kategória | Módszer | Rövid leírás |
| :--- | :--- | :--- |
| **Számítás** | **Paraméterlista** | Releváns hardverparaméterek táblázatos összevetése (szóhossz, órajel, RAM, bővíthetőség, ár). |
| **Számítás**| **Utasítás mix**| Jellemző utasítások súlyozott átlagos végrehajtási ideje: $t = \sum_{i=1}^{n} k_i t_i$ (I/O műveletek nélkül; pl. Gibson mix). |
| **Mérés** | **Valós feladat** | Tipikus feladatok (fordítóprogram, szövegszerkesztő, CAD) végrehajtási idejének mérése I/O-val együtt. |
| **Mérés** | **Kernel**| Valós programok részleteit tartalmazó tesztek. |
| **Mérés** | **Benchmark** | Mesterségesen létrehozott tesztprogramok átlagos végrehajtási profilra. |
| **Mérés** | **Index**| Összesített értékelő mutató. |

### Benchmarkok típusai
* **Játék benchmark:** Tipikusan 10–100 forráskód-soros programok (pl. *Sieve of Eratosthenes*, *Puzzle*, *Quicksort*), amelyek eredménye a futás előtt ismert.
* **Benchmark sorozat:** Általában egy-egy utasításban térnek el egymástól; nem tesztel lebegőpontos műveletet.
* **Szintetikus benchmark:** Egyetlen valós programsort sem tartalmaz, de egy széles programkörben közelíti a műveletek és operandusok gyakoriságát.

---

## 4. Teljesítményt meghatározó tényezők, disszipáció, mértékegységek és Green Computing

### A CPU számítási teljesítménye
Egy meghatározott feladat végrehajtására fordított idő:
$$T_{\text{feladat}} = C_{\text{eff}} \cdot T \cdot I$$

A számítási teljesítmény (egységnyi idő alatt végrehajtott utasítások száma):
$$R = \frac{1}{T_{\text{feladat}}} = \frac{f}{C_{\text{eff}}}$$

ahol:
* $C_{\text{eff}}$ – gépi utasításonként az órajelciklusok átlagos száma
* $T$ – az órajelciklusok időtartama ($f = 1/T$)
* $I$ – a feladatonként végrehajtott utasítások száma

A CISC processzoroknál az $I$, míg a RISC processzoroknál a $C$ és $T$ csökkentésére, illetve $f$ növelésére törekszenek.

### Mértékegységek
* **MIPS** (*Million Instructions Per Second*): Alapvetően fixpontos CPU-k értékelésére használható; függ az utasításkészlettől és a programtól.
  * **Csúcs (peak) MIPS:** A leggyorsabb műveletből (pl. `NOP`) másodpercenként végrehajtható milliók száma.
* **MFLOPS** (*Million Floating-Point Operations Per Second*): Lebegőpontos műveletek mérésére szolgál (pl. szuperszámítógépeknél).

### Disszipáció és Green Computing
* A számítási terhelés, az órajel és a feszültség befolyásolja a rendszer fogyasztását (W) és a hődisszipációt.
* **Green Computing – Performance per Watt:** Az egységnyi fogyasztásra jutó számítási teljesítmény mutatója.

---

## 5. Futószalag elve, alapfutószalag és teljesítményértékelése

Az **alapfutószalag** ideális, elvi, szinkron működésű futószalag:
* Minden végrehajtandó feladatot részfeladatok sorozatára kell bontani (pl. **F** – Behívás, **D** – Dekódolás, **E** – Végrehajtás, **WB** – Visszaírás).
* Minden részfeladathoz külön futószalag-fokozat tartozik.
* Az egyes részfeladatok végrehajtása azonos ideig tart.
* Minden fokozat bemenete az előző fokozat kimenete, kimenete a következő fokozat bemenete.

![Alapfutószalag vs Skalár feldolgozás](images/futoszalag_alap.png)

### Futószalagelvű processzorok teljesítménye
$$R = \frac{1}{r \cdot t_c}, \qquad t_c = \frac{T}{N}$$

ahol:
* $r$ – a futószalag ismétlési késleltetése ciklusokban
* $t_c$ – a futószalag ciklusideje (a leghosszabb feldolgozási idejű fokozathoz igazodik)
* $N$ – a futószalag fokozatok száma

![Futószalag fokozatok száma vs teljesítmény](images/futoszalag_fokozatok.png)

A fokozatok számának növelése kezdetben növeli a párhuzamosságot, de a végrehajtási ablakban gyakoribbá váló **adat- és vezérlőfüggőségek**, valamint a részfeladatok diszkrét jellege miatt egy ponton túl teljesítménycsökkenéshez vezet.

---

## 6. Szál szintű párhuzamosítás és a szálak kezelési módjai

A **szál (*thread*)** kisebb, önálló egységként kezelhető utasítássorozat a folyamaton belül, amely egyazon folyamat többi szálával osztozik az erőforrásokon.

### Többszálas végrehajtási modellek
* **Superscalar**
* **Fine-Grained**
* **Coarse-Grained**
* **Simultaneous Multithreading (SMT)**

---

## 7. Utasítás-, szál- és folyamatszint, ütemezési politika, többmagos processzorok

### Hierarchia
**Program** $\rightarrow$ **Folyamat (process / task)** $\rightarrow$ **Szál (thread)** $\rightarrow$ **Utasítás (instruction)**

A folyamatok életciklusát és adatait az operációs rendszer a **PCB (Process Control Block)** folyamatleíró tábla segítségével kezeli.

![Folyamat állapotátmeneti modell](images/folyamat_allapotok.png)

### Ütemezési politikák
* **Preemptív ütemezés:** az ütemező megszakíthatja a futó folyamatot (pl. **SRTF**, **Round Robin**).
* **Nem preemptív ütemezés:** a következő folyamat csak az előző befejezése vagy önkéntes lemondása után fut (pl. **SJF**, **FCFS** – konvoj-effektussal, **Prioritásos ütemezés**).

---

## 8. A párhuzamosság osztályozása, szintjei, hardveres és szoftveres megvalósítása

| Rendelkezésre álló párhuzamosság| Szemcsézettség | Hasznosított párhuzamosság[span_92]( | Hasznosító / megvalósítás |
| :--- | :--- | :--- | :--- |
| Alkalmazás (program) szint | Durva | Alkalmazás szint | Operációs rendszer|
| Eljárás szint | Közepes | Folyamat szint| Többszálas és MIMD|
| Ciklus szint | Közepes | Szál szint| Többszálas és MIMD |
| Utasítás szint | Finom | Utasítás szint | ILP architektúra / hardver |

* **Implementációs szintek:** architektúra, párhuzamosságra optimalizáló fordítóprogramok, többfeladatos vagy többszálas operációs rendszer, speciális programnyelvi szerkezetek.

---
*Készült az Óbudai Egyetem Alba Regia Kar előadásanyaga (Kratochwill Dominik; Dr. Seebauer Márta és prof. Dr. Simon Gyula anyaga) alapján.*
