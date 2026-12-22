# Multiprocesszorok, multiszámítógépek, SIMD, NUMA és MPP

Ez a jegyzet az **Óbudai Egyetem Alba Regia Kar (Mérnöki Intézet)** *Adatpárhuzamos architektúrák / Multiprocesszorok / Multiszámítógépek / GRID és Cloud* című előadásanyaga alapján készült.

---

## 1. A párhuzamos architektúrák Flynn-féle és modern osztályozása

![Párhuzamos számítógép architektúrák osztályozása](parhuzamos_osztalyozas.png)

### Flynn-féle osztályozás (1966)
Az egyidejű utasításfolyam (**I**) és adatfolyam (**D**) száma alapján különböztet meg négy osztályt:
* **SISD** (*Single Instruction, Single Data*): klasszikus, szekvenciális Neumann-számítógép.
* **MISD** (*Multiple Instruction, Single Data*): vitatott kategória (egyesek a futószalagos processzorokat sorolják ide).
* **SIMD** (*Single Instruction, Multiple Data*): egyetlen utasításfolyam hajtódik végre több adatfolyamon egyszerre (adatpárhuzamosság).
* **MIMD** (*Multiple Instruction, Multiple Data*): több autonóm processzor egy időben különböző műveleteket végez különböző adatokon.

*Korlát:* a Flynn-féle osztályozás nem kezeli a párhuzamosság szintjét (alkalmazás / folyamat / szál / utasítás).

### Többprocesszoros rendszerek értékelési szempontjai
* **Processzorelemek:** típusa, teljesítménye és száma (minimális ALU-tól a komplett gépig).
* **Memóriamodulok:** típusa, mérete és száma (2–4 szintű cache).
* **Összekapcsolási mód:** statikus vagy dinamikus.
* **Előnyök vs. korlátok:** nagyobb áteresztőképesség és skálázhatóság, viszont a közös busz sávszélessége és hibája (egyszeres hibaforrás), illetve a cache-koherencia kezelése komoly korlátot jelent.

---

## 2. SIMD architektúrájú számítógépek

A **SIMD** gépeknél a processzorelemek közös vezérlőegységet (**CU**) használnak, így ugyanazt az utasítást hajtják végre egy időben több adaton.

### Jellemző géptípusok
* **Tömbprocesszorok:** pl. **ILLIAC IV** (4 db vezérlőprocesszor, egyenként 64 processzoros / 8×8-as tömbbel).
* **Vektorprocesszorok:** vektorregiszterekkel és vektor ALU-val végrehajtott műveletek (pl. **Cray-1**, **CRAY J90** – címkiszámító, fixpontos skalár/vektor és lebegőpontos skalár/vektor egységekkel).

---

## 3. Többprocesszoros topográfiák és kapcsolati jellemzők

![Többprocesszoros rendszerek jellemző topográfiái](topologiak.png)

### Jellemző topográfiák
* Csillag, Gyűrű, Többszörös gyűrű, Cső, Teljes összeköttetés, Dragonfly
* Rács (Mesh), Tórusz, Kocka, Hiperkocka, Fa, Crossbar

### Kapcsolati jellemzők
* **Egyidejűség (Simultaneity):** $S = m / N$ (egy időben üzenetet küldő processzorok aránya)
* **Üzenetterítés (Broadcast scope):** $B = b / (N - 1)$
* **Összekötöttség (Connectivity):** $C = r / N!$

---

## 4. Multiprocesszorok: SMP, UMA, NUMA és gyorsítótár-koherencia

![Sínrendszerű SMP (UMA/NUMA) és MESI állapotok](uma_numa_mesi.png)

A **multiprocesszoros rendszerek** közös címzésű memóriaterületet (*shared memory*) és egy operációs rendszerpéldányt használnak. Speciális osztályuk az **SMP** (*Symmetric MultiProcessor*).

### UMA és NUMA rendszerek
* **UMA** (*Uniform Memory Access*): minden CPU azonos hozzáférési idővel éri el a közös memóriát (busz vagy crossbar).
* **NUMA** (*Non-Uniform Memory Access*): minden CPU-nak van gyors **helyi memóriája**, a távoli memória elérése lassabb.
  * **NC-NUMA** (*Non-Cache Coherent*): nincs cache, így nincs koherenciaprobléma (pl. CM*).
  * **CC-NUMA** (*Cache Coherent*): katalógus alapú (*directory-based*) koherenciával.

### „Write-Through” írásáteresztő gyorsítótár-koherencia protokoll
| Cselekvés | Helyi kérés | Távoli kérés (szaglászó cache) |
| :--- | :--- | :--- |
| **Olvasási hiba** | Behozza a memóriából az adatot | Nem tesz semmit |
| **Sikeres olvasás** | Helyi cache-ben lévő adatot használ | Nem vesz észre semmit |
| **Írási hiba** | Frissíti a memóriában az adatot | Ha nála is megvan, eltávolítja |
| **Sikeres írás** | Frissíti a cache-t és a memóriát is | Ha nála is megvan, eltávolítja |

### MESI gyorsítótár-koherencia protokoll
1. **M – Modified (Módosított):** érvényes, nincs másolat, a főmemória **nincs** frissítve.
2. **E – Exclusive (Kizárólagos):** nincs más cache-ben másolat, a memória frissítve van.
3. **S – Shared (Osztott):** több cache-ben is lehet, a memória frissítve van.
4. **I – Invalid (Érvénytelen):** nem tartalmaz érvényes adatot.

---

## 5. Nem blokkoló kapcsolóhálózatok – Sun Enterprise 10000 SMP

A **Crossbar Switch** nem blokkoló kapcsolóhálózatot valósít meg (egyszerre több CPU érhet el különböző memóriamodulokat ütközés nélkül), viszont a kapcsolók nagy száma miatt drága.

### Sun Enterprise 10000 (1998)
* Akár **64 UltraSPARC II** processzorig skálázható SMP rendszer.
* **Gigaplane-XB 16×16 Crossbar** kapcsolóhálózat köti össze a processzorkártyákat.
* **4 körbefutó címbusz** a gyorsítótárak szaglászásához (*snooping*), hogy a koherencia fennmaradjon.

---

## 6. CC-NUMA architektúrák: Stanford DASH és SGI Origin 2000

![CC-NUMA / DASH és MPP felépítés](cc_numa_mpp.png)

### Stanford DASH (Directory Architecture for Shared Memory)
* Klaszterekből áll, amelyeket két hálózat (**Request Mesh** és **Reply Mesh**) köt össze.
* **Katalógus (Directory)** tárolja, melyik klaszterben van másolat, valamint az állapotot:
  * **Uncached:** egyetlen másolat a memóriában.
  * **Shared:** memória friss, több cache-ben is lehet másolat.
  * **Modified:** memória érvénytelen, csak egy cache tartalmazza.
* **Olvasási/írási folyamat:** saját cache → helyi klaszter → tulajdonos (*home*) klaszter katalógusa → szükség esetén távoli klaszter értesítése / érvénytelenítése.

### SGI Origin 2000 (és Origin 3000)
* **R10000** processzorokkal, modulonként **HUB** chippel (ez kezeli a memóriát, a katalógust és az XIO-t).
* **CrayLink** összekötő hálózat (**ccNUMA link / Xpress Links**) és **Router** elemek.
* A 32–64 processzoros kiépítésben a felezési sávszélesség (*bisection bandwidth*) sokkal jobb, mint a hagyományos SMP buszon (pl. 32 CPU esetén 12,5 GB/s vs. 2,5 GB/s SMP buszon).

---

## 7. Hibrid architektúrák (konstelláció) – Earth Simulator

A **konstelláció** olyan hibrid rendszer, amely SMP-csomópontokból (itt vektorprocesszorokból) épül fel nagysebességű hálózattal összekötve.

### Earth Simulator (NEC SX-6, 2002)
* 2002–2004 között a világ 1. szuperszámítógépe (**35,86 TFLOP/s** Linpack).
* **Felépítés:** **640 csomópont**, csomópontonként 8 vektorprocesszor és 16 GB memória (összesen **5120 processzor**, **10 TB RAM**).
* **Kapcsolóhálózat:** teljes **Crossbar** (*full crossbar*, $12{,}3\text{ GB/s} \times 2$), 83 200 összekötő kábellel.
* **Alkalmazás:** globális klíma- és óceánmodellezés (10 km-es felbontás), geofizika, földrengés- és légköri szimulációk.

---

## 8. Multiszámítógépek és MPP rendszerek

A **multiszámítógépek** a MIMD architektúrák **elosztott memóriájú** (*distributed memory*) osztályát alkotják. Minden csomópont saját lokális memóriával rendelkezik; a kommunikáció **üzenetátadással** (*message passing*, `SEND`/`RECEIVE`, pl. **MPI**, **PVM**) történik.

### Típusai
* **MPP (*Massively Parallel Processors*):** szorosan csatolt, gyártóspecifikus nagysebességű hálózattal (pl. **Cray T3E** – 2048 DEC Alpha, Duplex 3D Torus; **Intel Sandia Option Red** – 9072 Pentium Pro).
* **COW (*Cluster of Workstations*):** lazán csatolt PC-k/munkaállomások kereskedelmi hálózaton (Ethernet, Myrinet).
* **Modern folytatások:** **GRID** (desktop, alkalmazói, szolgáltató) és **Cloud Computing** (**IaaS, PaaS, SaaS**).

### Főbb alkalmazási területek
* Tudományos számítások (asztrofizika, meteorológia, géntechnológia)
* Szimulációk (végeselem-számítás, időjárás- és földrengés-előrejelzés)
* Vezérlések (űrhajózás, légiközlekedés)
* Kép- és jelfeldolgozás, adatbázis-szerverek, **mesterséges intelligencia**

---
*Készült az Óbudai Egyetem Alba Regia Kar előadásanyaga (Kratochwill Dominik; Dr. Seebauer Márta anyaga) alapján.*
