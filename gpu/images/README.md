# GPU, GPGPU és CUDA architektúra

Ez a jegyzet az **Óbudai Egyetem Alba Regia Kar (Mérnöki Intézet)** *GPU* című előadásanyaga alapján készült.

---

## 1. A GPU-k főbb alkalmazási területei és a heterogén rendszerek fejlődése

Az egyre több **adatpárhuzamos feladat** miatt a GPU-kat ma már nemcsak képi megjelenítésre, hanem általános célú számításokra is használják (**GPGPU**).

### Főbb alkalmazási területek
* **Játékipar fejlődése** és 3D alkalmazások
* **Orvosdiagnosztikai alkalmazások**
* **Szimulációs szoftverek** és tudományos kutatás
* **Nagyfelbontású videojelek** feldolgozása
* **Érintőképernyős alkalmazások**
* **Képfelismerés** és **gépi tanulás / mesterséges intelligencia (AI)**

### A heterogén többprocesszoros rendszerek fejlődése
A rendszerek úgy fejlődtek, hogy a soros vezérlésben erős **CPU** mellé masszívan párhuzamos **GPU**-t kapcsoltak (pl. *4 CPU mag + több száz/ezer GPU mag*). A GPU-k **SIMT** (*Single Instruction Multiple Thread*) architektúrájuk révén ugyanazt az utasítást akár több tízezer szálon képesek párhuzamosan végrehajtani.

---

## 2. CPU-k és GPU-k fejlődési trendjének összehasonlítása

![CPU vs GPU összehasonlítás és fejlődési trend](gpu_cpu_osszehasonlitas.png)

| Jellemző | CPU | GPU |
| :--- | :--- | :--- |
| **Felépítés** | Kevés, nagy teljesítményű mag, nagy vezérlőegység és nagy cache | Nagyon sok egyszerű számítóegység (ALU), kicsi vezérlés |
| **Memóriaelérés** | A memóriaelérés lassú, a gyors cache csak néhány MB és nagyon drága | A nagy sávszélességű memóriaelérés olcsóbb és gazdaságosabb |
| **Párhuzamosság** | Kevés szál, alacsony késleltetés | SIMT – több 10 000 szál párhuzamos futtatása |
| **Fejlődési trend (2003–2010)** | Mérsékelt GFLOP/s és GB/s növekedés | Meredek, exponenciális növekedés (pl. GTX 480 > 1300 GFLOP/s, ~180 GB/s) |

---

## 3. Mi jellemzi a GPGPU-t?

A **GPGPU** (*General-Purpose Computing on Graphics Processing Units*) a grafikus processzorok **általános célú számításokra** való használatát jelenti, amelyek nem kapcsolódnak a grafikus megjelenítéshez.
* 2007-ben jelentek meg az első, felhasználó számára is programozható GPGPU-k.
* Drámaian felgyorsítják a számításigényes feladatokat: **gépi tanulás, tudományos kutatás, adatfeldolgozás, szimulációk**.

---

## 4. A klasszikus és a programozható grafikus futószalag

![Grafikus futószalag](grafikus_futoszalag.png)

### Klasszikus grafikus futószalag működése
1. **Host interface** (CPU kapcsolat) és **Vertex control** (csomópontok beolvasása)
2. **VS / T&L (Transform & Lighting):** geometriai csomópontok (*vertexek*) térbeli transzformációja és megvilágítása (DirectX 7-től a GPU végzi)
3. **Triangle Setup:** a csomópontok háromszögekbe rendezése
4. **Raster (Raszterezés):** háromszögek képpontokká (fragmentekké) bontása
5. **Shader (Pixelszintű számolás):** az egyes képpontok színének meghatározása árnyalási egyenletekkel és textúrázással
6. **ROP (Raster Operations / Input Merger):** eredmények összegzése, Z-buffer technikák, **élsimítás (anti-aliasing)**
7. **FBI és Frame Buffer Memory:** a végleges kép összeállítása és tárolása

### Programozható grafikus futószalag
A különböző adatfajták miatt a **vertexek** és a **pixelek (fragmentek)** előállítása programozhatóvá vált (**Vertex Shader**, **Fragment/Pixel Shader**), míg a futószalag többi része (pl. *primitívek gyűjtése, raszterezés, raszterműveletek*) továbbra is fix hardveres funkció marad.

---

## 5. Hogyan működik együtt a CPU és a GPU?

![CPU és GPU együttműködés](cpu_gpu_kapcsolat.png)

A GPU a **PCI-Express 16x** nagy sávszélességű buszon keresztül kapcsolódik a hosthoz (CPU). **Egyik egység sem képes közvetlenül megcímezni a másik memóriáját** – az adatátvitelt a **DMA** végzi.

### A végrehajtás lépései
1. **Adatok átmásolása** a host (CPU) memóriából a GPU memóriájába.
2. **Kernel indítása:** a CPU kiadja a végrehajtási parancsot.
3. **Párhuzamos végrehajtás** a GPU magjain.
4. **Eredmények visszamásolása** a GPU memóriából a host memóriába.

*(Memóriaelérési módok: Paged memory, Page-locked memory, Mapped memory, Write combining.)*

---

## 6. A CUDA architektúra és sikerének okai

A **CUDA** (*Compute Unified Device Architecture*) az **NVIDIA** által kifejlesztett párhuzamos számítástechnikai platform és programozási modell, amely lehetővé teszi a GPU-k erejének általános célú feldolgozásra történő használatát.

### Miért sikeres a CUDA?
* Szabványos, könnyen hozzáférhető nyelvekkel programozható: **C/C++, Python, Fortran** és egyéb kiegészítők.
* Szoros hardver–szoftver integráció az NVIDIA GPU-kkal.
* Egyszerűen skálázható szálkezelési és memóriahierarchia.

### CUDA szoftveres és memóriahierarchia

![CUDA hierarchia](cuda_hierarchia.png)

* **Thread (Szál):** saját privát *Local Memory*-val.
* **Warp:** 32 szálból álló végrehajtási köteg.
* **Block (Blokk):** szálakat tartalmaz (CC1.x: 512, CC2.x: 1024, CC3.x: 2048); közös **Shared Memory**-val.
* **Grid (Rács):** blokkokat tartalmaz; közös **Global Memory**-val.

### Mely processzorcsaládok / architektúrák alkalmazzák?
* **Tesla (2006):** az első igazi CUDA-kompatibilis GPGPU architektúra (*Thread Processing Clusters – TPC*).
* **Fermi (2010):** kifejezetten szuperszámításokra tervezve; koherens L2 cache, ECC támogatás, TLP + ILP.
* **További generációk:** **Kepler** (2012), **Maxwell** (2014), **Pascal** (2016), **Volta** (2017), **Turing** (2018), **Ampere** (2020), **Ada Lovelace** (2022), **Hopper** (2022 – *Transformer Engine*), **Blackwell** (2025 – *5. gen. Tensor magok, FP4/FP6*).

---
*Készült az Óbudai Egyetem Alba Regia Kar előadásanyaga (Kratochwill Dominik; Dr. Seebauer Márta anyaga) alapján.*
