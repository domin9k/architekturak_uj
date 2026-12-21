# A processzor teljesítménye és teljesítménynövelés

Ez a jegyzet az **Óbudai Egyetem Alba Regia Kar (Mérnöki Intézet)** *A processzor teljesítménye* című előadásanyaga alapján készült[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span). Összefoglalja a legfontosabb fogalmakat, képleteket, architektúrákat és párhuzamosítási elveket[span_2](start_span)[span_2](end_span).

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

* **Átlapolás (pipelining):** A meglévő hardveres erőforrások jobb kihasználása[span_3](start_span)[span_3](end_span), amelynek megvalósítási eszköze a futószalag technika[span_4](start_span)[span_4](end_span).
* **Párhuzamosítás:** A hardveres erőforrások többszörözése[span_5](start_span)[span_5](end_span), amely lehetővé teszi több feladat vagy adatelem egyidejű feldolgozását.

### Amdahl törvénye
Azt írja le, hogy egy program soros (nem párhuzamosítható) része milyen elméleti határt szab a párhuzamosításból nyerhető sebességnövekedésnek[span_6](start_span)[span_6](end_span):

$$S(N, a) = \frac{t_s}{t_p} = \frac{1}{a + \frac{1-a}{N}} = \frac{N}{a(N-1)+1}$$

ahol[span_7](start_span)[span_7](end_span):
* $S$ – a sebességnövekedés mértéke (*speed-up*)[span_8](start_span)[span_8](end_span)
* $a$ – a program soros részének aránya[span_9](start_span)[span_9](end_span)
* $N$ – a párhuzamosan működő processzorok száma[span_10](start_span)[span_10](end_span)

![Amdahl törvénye](images/amdahl_torveny.png)

### Szemcsézettség (Granularity)
A párhuzamosság mértékét jellemzi[span_11](start_span)[span_11](end_span):
* **Durva szemcsézettség:** A program túlnyomó részének végrehajtása a programrészek közötti kevés kommunikációval vagy teljesen kommunikáció nélkül (pl. banki tranzakciós feldolgozó rendszerek)[span_12](start_span)[span_12](end_span).
* **Közepes szemcsézettség:** Egy program egyes részeinek párhuzamos végrehajtása ciklus- vagy eljárásszinten (funkcionálisan párhuzamos programok)[span_13](start_span)[span_13](end_span).
* **Finom szemcsézettség:** A program egészének utasításszinten párhuzamos végrehajtása (futószalag és adatpárhuzamos programok)[span_14](start_span)[span_14](end_span).

---

## 2. A Neumann-típusú számítógépek teljesítménykorlátai és növelési módszerei

![Neumann-architektúra és korlátai](images/neumann_architektura.png)

### Korlátok
* Egy időben egy program soros végrehajtása[span_15](start_span)[span_15](end_span).
* Erőforrások rossz kihasználtsága[span_16](start_span)[span_16](end_span).
* **Szűk keresztmetszet:** A CPU és a tárak közötti adatcsere[span_17](start_span)[span_17](end_span).

### Teljesítménynövelési módszerek
1. **Extenzív módszer** *(paraméterek változtatása)*[span_18](start_span)[span_18](end_span):
   * Órajel frekvencia növelése[span_19](start_span)[span_19](end_span)
   * Processzor szószélességének növelése[span_20](start_span)[span_20](end_span)
   * Processzor címtartományának növelése[span_21](start_span)[span_21](end_span)
   * Regisztertér növelése[span_22](start_span)[span_22](end_span)
2. **Intenzív módszer** *(architekturális változtatás)*[span_23](start_span)[span_23](end_span):
   * Átlapolás – meglévő erőforrások jobb kihasználása[span_24](start_span)[span_24](end_span)
   * Párhuzamosítás – erőforrások többszörözése (funkcionális és adatpárhuzamosság)[span_25](start_span)[span_25](end_span)

### Overclocking és Undervolting
* **Overclocking:** Az órajel frekvenciát növelve a működési sebesség is megnő, azonban a teljesítmény-felvétel (wattos teljesítmény) is emelkedik, ezáltal a disszipáció és a hőteljesítmény is jelentős lesz; megfelelő hűtés mellett biztonságos[span_26](start_span)[span_26](end_span).
* **Undervolting:** A feszültség csökkentésével a felvett wattos és a leadott hőteljesítmény is csökken; a legtöbb gyártó szándékosan magasabbra választja meg a feszültséget az áramkörök stabil működése érdekében[span_27](start_span)[span_27](end_span).

---

## 3. A teljesítmény értékelési módszerei és benchmarkok

A teljesítményértékelés két fő ágra bontható[span_28](start_span)[span_28](end_span):

| Fő kategória | Módszer | Rövid leírás |
| :--- | :--- | :--- |
| **Számítás**[span_29](start_span)[span_29](end_span) | **Paraméterlista**[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span) | Releváns hardverparaméterek táblázatos összevetése (szóhossz, órajel, RAM, bővíthetőség, ár)[span_32](start_span)[span_32](end_span). |
| **Számítás**[span_33](start_span)[span_33](end_span) | **Utasítás mix**[span_34](start_span)[span_34](end_span)[span_35](start_span)[span_35](end_span) | Jellemző utasítások súlyozott átlagos végrehajtási ideje: $t = \sum_{i=1}^{n} k_i t_i$ (I/O műveletek nélkül; pl. Gibson mix)[span_36](start_span)[span_36](end_span)[span_37](start_span)[span_37](end_span). |
| **Mérés**[span_38](start_span)[span_38](end_span) | **Valós feladat**[span_39](start_span)[span_39](end_span)[span_40](start_span)[span_40](end_span) | Tipikus feladatok (fordítóprogram, szövegszerkesztő, CAD) végrehajtási idejének mérése I/O-val együtt[span_41](start_span)[span_41](end_span). |
| **Mérés**[span_42](start_span)[span_42](end_span) | **Kernel**[span_43](start_span)[span_43](end_span)[span_44](start_span)[span_44](end_span) | Valós programok részleteit tartalmazó tesztek[span_45](start_span)[span_45](end_span). |
| **Mérés**[span_46](start_span)[span_46](end_span) | **Benchmark**[span_47](start_span)[span_47](end_span)[span_48](start_span)[span_48](end_span) | Mesterségesen létrehozott tesztprogramok átlagos végrehajtási profilra[span_49](start_span)[span_49](end_span). |
| **Mérés**[span_50](start_span)[span_50](end_span) | **Index**[span_51](start_span)[span_51](end_span) | Összesített értékelő mutató[span_52](start_span)[span_52](end_span). |

### Benchmarkok típusai
* **Játék benchmark:** Tipikusan 10–100 forráskód-soros programok (pl. *Sieve of Eratosthenes*, *Puzzle*, *Quicksort*), amelyek eredménye a futás előtt ismert[span_53](start_span)[span_53](end_span).
* **Benchmark sorozat:** Általában egy-egy utasításban térnek el egymástól; nem tesztel lebegőpontos műveletet[span_54](start_span)[span_54](end_span).
* **Szintetikus benchmark:** Egyetlen valós programsort sem tartalmaz, de egy széles programkörben közelíti a műveletek és operandusok gyakoriságát[span_55](start_span)[span_55](end_span).

---

## 4. Teljesítményt meghatározó tényezők, disszipáció, mértékegységek és Green Computing

### A CPU számítási teljesítménye
Egy meghatározott feladat végrehajtására fordított idő[span_56](start_span)[span_56](end_span):
$$T_{\text{feladat}} = C_{\text{eff}} \cdot T \cdot I$$

A számítási teljesítmény (egységnyi idő alatt végrehajtott utasítások száma)[span_57](start_span)[span_57](end_span):
$$R = \frac{1}{T_{\text{feladat}}} = \frac{f}{C_{\text{eff}}}$$

ahol[span_58](start_span)[span_58](end_span):
* $C_{\text{eff}}$ – gépi utasításonként az órajelciklusok átlagos száma[span_59](start_span)[span_59](end_span)
* $T$ – az órajelciklusok időtartama ($f = 1/T$)[span_60](start_span)[span_60](end_span)
* $I$ – a feladatonként végrehajtott utasítások száma[span_61](start_span)[span_61](end_span)

A CISC processzoroknál az $I$, míg a RISC processzoroknál a $C$ és $T$ csökkentésére, illetve $f$ növelésére törekszenek[span_62](start_span)[span_62](end_span).

### Mértékegységek
* **MIPS** (*Million Instructions Per Second*): Alapvetően fixpontos CPU-k értékelésére használható; függ az utasításkészlettől és a programtól[span_63](start_span)[span_63](end_span).
  * **Csúcs (peak) MIPS:** A leggyorsabb műveletből (pl. `NOP`) másodpercenként végrehajtható milliók száma[span_64](start_span)[span_64](end_span).
* **MFLOPS** (*Million Floating-Point Operations Per Second*): Lebegőpontos műveletek mérésére szolgál (pl. szuperszámítógépeknél)[span_65](start_span)[span_65](end_span)[span_66](start_span)[span_66](end_span).

### Disszipáció és Green Computing
* A számítási terhelés, az órajel és a feszültség befolyásolja a rendszer fogyasztását (W) és a hődisszipációt[span_67](start_span)[span_67](end_span)[span_68](start_span)[span_68](end_span).
* **Green Computing – Performance per Watt:** Az egységnyi fogyasztásra jutó számítási teljesítmény mutatója[span_69](start_span)[span_69](end_span).

---

## 5. Futószalag elve, alapfutószalag és teljesítményértékelése

Az **alapfutószalag** ideális, elvi, szinkron működésű futószalag[span_70](start_span)[span_70](end_span):
* Minden végrehajtandó feladatot részfeladatok sorozatára kell bontani (pl. **F** – Behívás, **D** – Dekódolás, **E** – Végrehajtás, **WB** – Visszaírás)[span_71](start_span)[span_71](end_span).
* Minden részfeladathoz külön futószalag-fokozat tartozik[span_72](start_span)[span_72](end_span).
* Az egyes részfeladatok végrehajtása azonos ideig tart[span_73](start_span)[span_73](end_span).
* Minden fokozat bemenete az előző fokozat kimenete, kimenete a következő fokozat bemenete[span_74](start_span)[span_74](end_span).

![Alapfutószalag vs Skalár feldolgozás](images/futoszalag_alap.png)

### Futószalagelvű processzorok teljesítménye
$$R = \frac{1}{r \cdot t_c}, \qquad t_c = \frac{T}{N}$$

ahol[span_75](start_span)[span_75](end_span):
* $r$ – a futószalag ismétlési késleltetése ciklusokban[span_76](start_span)[span_76](end_span)
* $t_c$ – a futószalag ciklusideje (a leghosszabb feldolgozási idejű fokozathoz igazodik)[span_77](start_span)[span_77](end_span)
* $N$ – a futószalag fokozatok száma[span_78](start_span)[span_78](end_span)

![Futószalag fokozatok száma vs teljesítmény](images/futoszalag_fokozatok.png)

A fokozatok számának növelése kezdetben növeli a párhuzamosságot, de a végrehajtási ablakban gyakoribbá váló **adat- és vezérlőfüggőségek**, valamint a részfeladatok diszkrét jellege miatt egy ponton túl teljesítménycsökkenéshez vezet[span_79](start_span)[span_79](end_span).

---

## 6. Szál szintű párhuzamosítás és a szálak kezelési módjai

A **szál (*thread*)** kisebb, önálló egységként kezelhető utasítássorozat a folyamaton belül, amely egyazon folyamat többi szálával osztozik az erőforrásokon[span_80](start_span)[span_80](end_span).

### Többszálas végrehajtási modellek
* **Superscalar**[span_81](start_span)[span_81](end_span)
* **Fine-Grained**[span_82](start_span)[span_82](end_span)
* **Coarse-Grained**[span_83](start_span)[span_83](end_span)
* **Simultaneous Multithreading (SMT)**[span_84](start_span)[span_84](end_span)

---

## 7. Utasítás-, szál- és folyamatszint, ütemezési politika, többmagos processzorok

### Hierarchia
**Program** $\rightarrow$ **Folyamat (process / task)** $\rightarrow$ **Szál (thread)** $\rightarrow$ **Utasítás (instruction)**[span_85](start_span)[span_85](end_span)

A folyamatok életciklusát és adatait az operációs rendszer a **PCB (Process Control Block)** folyamatleíró tábla segítségével kezeli[span_86](start_span)[span_86](end_span)[span_87](start_span)[span_87](end_span).

![Folyamat állapotátmeneti modell](images/folyamat_allapotok.png)

### Ütemezési politikák
* **Preemptív ütemezés:** az ütemező megszakíthatja a futó folyamatot (pl. **SRTF**, **Round Robin**)[span_88](start_span)[span_88](end_span).
* **Nem preemptív ütemezés:** a következő folyamat csak az előző befejezése vagy önkéntes lemondása után fut (pl. **SJF**, **FCFS** – konvoj-effektussal, **Prioritásos ütemezés**)[span_89](start_span)[span_89](end_span).

---

## 8. A párhuzamosság osztályozása, szintjei, hardveres és szoftveres megvalósítása

| Rendelkezésre álló párhuzamosság[span_90](start_span)[span_90](end_span) | Szemcsézettség[span_91](start_span)[span_91](end_span) | Hasznosított párhuzamosság[span_92](start_span)[span_92](end_span) | Hasznosító / megvalósítás[span_93](start_span)[span_93](end_span)[span_94](start_span)[span_94](end_span) |
| :--- | :--- | :--- | :--- |
| Alkalmazás (program) szint[span_95](start_span)[span_95](end_span) | Durva[span_96](start_span)[span_96](end_span) | Alkalmazás szint[span_97](start_span)[span_97](end_span) | Operációs rendszer[span_98](start_span)[span_98](end_span) |
| Eljárás szint[span_99](start_span)[span_99](end_span) | Közepes[span_100](start_span)[span_100](end_span) | Folyamat szint[span_101](start_span)[span_101](end_span) | Többszálas és MIMD[span_102](start_span)[span_102](end_span) |
| Ciklus szint[span_103](start_span)[span_103](end_span) | Közepes[span_104](start_span)[span_104](end_span) | Szál szint[span_105](start_span)[span_105](end_span) | Többszálas és MIMD[span_106](start_span)[span_106](end_span) |
| Utasítás szint[span_107](start_span)[span_107](end_span) | Finom[span_108](start_span)[span_108](end_span) | Utasítás szint[span_109](start_span)[span_109](end_span) | ILP architektúra / hardver[span_110](start_span)[span_110](end_span)[span_111](start_span)[span_111](end_span) |

* **Implementációs szintek:** architektúra, párhuzamosságra optimalizáló fordítóprogramok, többfeladatos vagy többszálas operációs rendszer, speciális programnyelvi szerkezetek[span_112](start_span)[span_112](end_span).

---
*Készült az Óbudai Egyetem Alba Regia Kar előadásanyaga (Kratochwill Dominik; Dr. Seebauer Márta és prof. Dr. Simon Gyula anyaga) alapján[span_113](start_span)[span_113](end_span)[span_114](start_span)[span_114](end_span)[span_115](start_span)[span_115](end_span).*
