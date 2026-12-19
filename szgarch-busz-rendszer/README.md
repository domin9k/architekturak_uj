# Számítógép architektúrák alapjai: Buszrendszer (3 tétel)

Kidolgozás a 2026–27-es tételsor „Buszok” fejezetéhez, a „Busz rendszer” előadásdiák alapján (Kratochwill Dominik, Dr. Seebauer Márta anyaga alapján). Az ábrák többsége az előadásdiákról származik, a Tanenbaum-féle ábrák a diákon is forrásmegjelöléssel szerepelnek.

Az idézetblokkok (`>`) a diákban nem szereplő magyarázatokat, példákat és kiegészítéseket tartalmaznak általános szakmai ismeretekből. A normál szöveg a diasor tartalmát követi. Az „Ellenőrizendő” blokkok olyan helyeket jelölnek, ahol a diák adatai pontatlannak vagy egymással ellentmondónak tűnnek.

**Tartalom**

1. [A szabványos buszok típusai és jellemzői. Szabványos külső illesztő felületek](#1-tétel-a-szabványos-buszok-típusai-és-jellemzői-számítógépek-szabványos-külső-illesztő-felületei)
2. [A rendszersín és a bővítősín. Sínek csoportosítása, működése. Egy- és többszintű sínrendszerek](#2-tétel-a-rendszersín-és-a-bővítősín-sínek-csoportosítása-működése-egy--és-többszintű-sínrendszerek)
3. [Soros és párhuzamos sínfoglalás, szinkron és aszinkron átvitel, az átvitel gyorsítása](#3-tétel-soros-és-párhuzamos-sínfoglalás-az-átvitel-szinkron-és-aszinkron-szervezése-az-átvitel-gyorsítása)

---

## 1. tétel: A szabványos buszok típusai és jellemzői. Számítógépek szabványos külső illesztő felületei

### A busz fogalma, célja és szabványosítása

A **sín (busz)** műszaki értelemben rendezett vezetékköteg, amelynek az egyes vezetékeihez dedikált funkciók tartoznak. A **sínrendszer** a számítógép részegységeit köti össze szabványos módon: továbbítja az adatot, a címet és a vezérlőjeleket, meghatározza az átvitel irányát és a szinkronizálást. Ezt a jellemzőt szabványos illesztő (interface) valósítja meg.

<p align="center"><img src="figs/p03.png" width="520" alt="A mikroszámítógépek szokásos felépítése: CPU, memória és I/O egységek a közös sínrendszeren (adat-, cím- és vezérlősín)"><br><em>A mikroszámítógépek szokásos felépítése: CPU, memória és I/O egységek a közös sínrendszeren (adat-, cím- és vezérlősín)</em></p>

**Előnye:** modulrendszerű felépítés lehetősége és könnyű karbantarthatóság.

**Célja:** nyitott architektúra, a lehető legnagyobb átviteli sebesség elérése, adatbiztonság.

**A szabvány** két szinten írja le a buszt:

- **logikai architektúra:** a jelek szerepe;
- **fizikai architektúra:** a jelek villamos paraméterei (jelszintek, órajel-frekvencia), a slot (csatlakozó) és a **protokoll**, azaz a jelváltások időbeli lefolyása.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A busz a számítógépben három szinten fordul elő: **számítógépek között** (lokális és távoli hálózat), **a részegységek között** (CPU–memória, CPU–periféria, memória–periféria DMA-val) és **a processzoron belül** (ALU, regiszterek, akkumulátor, verem között). A diák megkülönböztetik a **busz** adatkapcsolt kommunikációját (cím + adat) a **csatorna** csomagkapcsolt kommunikációjától (adatcsomag). Ez a különbség az 1. tétel végén, a PCI Express tárgyalásánál lesz fontos.

### Egy busz jellemzői

- A sín **méretét** a vezetékeinek (vonalainak) **száma** határozza meg.
- A vezetékköteg mindkét irányban rendelkezik kimenettel; egy vezetéken egy adott időpillanatban **egy bitnyi** információ továbbítható.
- A sín **megosztható eszköz**: egyszerre csak egy adó és egy vevő van, de a vételi oldalon elvileg többen is fogadhatnak (**üzenetterítés, broadcasting**).
- **Master:** a busz felé cím kimenettel rendelkező aktív eszköz. **Slave:** cím bemenettel rendelkező passzív eszköz.
- A sín a regiszterhez hasonlóan ideiglenesen képes az adatot tárolni, nevet rendelhetünk hozzá, és az utasításokban hasonlóan címezhetjük, mint a regisztert vagy a memóriahelyet.
- **Sávszélesség:** az egységnyi idő alatt átvitt adatmennyiség. Párhuzamos átvitelnél byte/s, soros átvitelnél bit/s (bps) a mértékegysége.

<p align="center"><img src="figs/p04.png" width="260" alt="A busz mint megosztott összeköttetés két eszköz (A és B) között"><br><em>A busz mint megosztott összeköttetés két eszköz (A és B) között</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Sávszélesség számítása párhuzamos buszon:** sávszélesség = szószélesség (byte) × órajel-frekvencia × az egy órajelre jutó átvitelek száma. Példa: PCI, 32 bit = 4 byte, 33 MHz, ciklusonként egy szó: 4 × 33 = 132 MB/s. Ez egyezik a diákon szereplő értékkel. Ha az átvitel ciklusonként két órajelet igényel, a hatásos sávszélesség a felére esik, ezért van jelentősége a blokkos átvitelnek (3. tétel).
>
> **Címsín szélessége és címtér:** n címvezeték 2ⁿ címet jelent. 20 bit = 1 MB (8086), 24 bit = 16 MB (286), 32 bit = 4 GB (386).

### A szabványos belső (bővítő) buszok

Az alábbiakban a PC-világ szabványos buszait a diák sorrendjében tárgyaljuk. Mindegyik a korábbiak hiányosságaira ad választ, ezért a sor egyben a fejlődés története is.

#### ISA (Industry Standard Architecture), AT-bus

- Az eredeti IBM PC, a PC XT és az első PC AT még csupán **egyetlen sínnel** rendelkezett. A XT gépeknél 2×31 pólusú csatlakozó, **8 bites adat- és 20 bites címvezeték** (1 MB-os címtér).
- Az AT-gépeknél a kivezetések száma kevés lett: **16 bites adatsín, 24 bites címsín** (16 MB-os címtér) és új vezérlőjelek kellettek. A kompatibilitás miatt a 2×31 pólusú csatlakozó megmaradt (az XT-kártyák nagy része használható), és mellé egy **2×18 pólusú** csatlakozót illesztettek. Ezt a csatlakozóformát később szabványosították ISA néven.
- Az I/O sín meghajtása változatlanul **6–8,33 MHz**, szószélessége 16 bit. Szinkron meghajtású, ami lehetővé teszi a régebbi, olcsó I/O kártyák használatát.
- **Minden Intel alapú PC-ben megtalálható.**
- A CPU–memória sín sokkal gyorsabban, a CPU órajelével működhet, 32 bites szószélességgel. Az egyszerű **ISA-sínvezérlő** az I/O műveleteknél **WAIT ciklusokat** iktat be, így a CPU–memória sín sebességét az ISA sín sebességére csökkenti, és mindkét oldal időzítési előírásait teljesíti.

<p align="center"><img src="figs/p39.png" width="440" alt="Az ISA (AT) csatlakozó: a PC/XT csatlakozó és a hozzá csatlakoztatott új AT-csatlakozó (Tanenbaum)"><br><em>Az ISA (AT) csatlakozó: a PC/XT csatlakozó és a hozzá csatlakoztatott új AT-csatlakozó (Tanenbaum)</em></p>

<p align="center"><img src="figs/p40.png" width="480" alt="A 32 bites CPU–memória sín (33 MHz) és a 16 bites ISA bővítősín (8 MHz) kapcsolata az ISA-vezérlővel"><br><em>A 32 bites CPU–memória sín (33 MHz) és a 16 bites ISA bővítősín (8 MHz) kapcsolata az ISA-vezérlővel</em></p>

> **Ellenőrizendő a diákban**
>
> A diákon az ISA maximális sávszélessége 33,3 MB/s. A 16 bit × 8,33 MHz szorzat ennek csak a fele (≈ 16,7 MB/s), a 33,3 MB/s 32 bit × 8,33 MHz-ből adódik, ami az **EISA** értéke (a diák az EISA-nál is 33,3 MB/s-ot írnak). Érdemes az előadásjegyzettel egyeztetni, melyik számot várják el.

#### MCA (MicroChannel Architecture)

Az IBM PS/2-es számítógépében vezették be **1987-ben**. Nagy megbízhatóságú volt, de **nem volt kompatibilis** az előző sínekkel, ezért az akkoriban igen drága bővítőkártyák tulajdonosai körében nem lett népszerű. Az IBM szabadalmaztatta, és a stratégiája szerint a tudományos munkaállomásoktól a nagy teljesítményű mainframe-ekig széles skálán akarta bevezetni.

#### EISA (Extended Industry Standard Architecture)

- 1988-ban a **Compaq** dolgozta ki, mert időszerűvé vált az adatbusz **32 bitesre** bővítése és a cím- és adatvezetékek további növekedése.
- A csatlakozó további hosszabbítása nem volt jó megoldás (az alaplap alapterületének felét így is a kártya- és memória-csatlakozók foglalták el), ezért a meglévő érintkezők **fölé másodikat** tettek: **(31+18)×4 csatlakozási pont**, a **maximális sávszélesség 33,3 MB/s**.
- Előnye, hogy az összes régi PC/XT/AT kártya **átdughatható** az új gépbe (az MCA gépekkel ez nem volt lehetséges). Legnagyobb érdeme, hogy késleltette az MCA elfogadását.
- A fejlesztést a diák szerint a marketingre és nem a mérnöki szükségletekre alapozták; az első adapterek 2,5 évvel a bejelentés után jelentek meg.

#### VESA Local Bus (VLB), három szintű sínrendszer

Az ISA, EISA és MCA buszok egyre inkább hátráltatták a CPU és a gyorsabb merevlemezek, videokártyák kommunikációját. **1991-ben** a VESA bizottság javaslata: a gyors perifériákat **közvetlenül a CPU–memória sínre** kell kapcsolni egy **lokális sínvezérlőn** keresztül.

<p align="center"><img src="figs/p43.png" width="440" alt="Háromszintű sínrendszer: CPU–memória sín, 32/64 bites helyi sín (VLB) és a 16 bites ISA/EISA bővítősín"><br><em>Háromszintű sínrendszer: CPU–memória sín, 32/64 bites helyi sín (VLB) és a 16 bites ISA/EISA bővítősín</em></p>

- A 64 bites helyi sín átviteli sebessége a diák szerint 260 Mbit/s. Egy 64 bites egység 32 bites aljzatban 32 bitesként működhet, a 32 bites egység pedig 64 bites aljzatban is.
- Két típus: **Local Bus Master** (adatátvitelt kezdeményezhet, saját processzora lehet) és **Local Bus Target** (csak válaszol az átviteli igényekre).
- A VLB-nél problémák jelentkeztek a **meghajtóképességgel**, és a sebessége sem volt elegendő.

> **Ellenőrizendő a diákban**
>
> A VLB sebességét a diák „260 Mbit/s”-nak adják meg, ami valószínűleg 260 **MB/s** (a 64 bites VLB elméleti csúcsa ~266 MB/s körüli). A diákon szereplő mértékegységet az előadáson egyeztesd.

#### PCI (Peripheral Component Interconnect)

- Az Intel kezdeményezésére a PCI Special Interest Group tervezte. **32 és 64 bites** nagysebességű adatátvitel, **szinkron** meghajtású sín **33 vagy 66 MHz** órajellel.
- Az átviteli sebesség: **32 bites PCI 132 MB/s, 64 bites 528 MB/s** (a diák szerint). Összehasonlításul a SCSI 5 MB/s, a SCSI-2 40 MB/s.
- A régebbi gépek 5 V-os, az újabbak egyre inkább csak **3,3 V**-os tápfeszültséget használnak. 64 bites címet és 64 bites adatot tud kezelni.
- A kivezetések számának csökkentése érdekében a **cím- és adatvezetékek multiplexeltek**.
- **Két egységtípus:** a **master (sín master)** intelligensebb egység, amely a síntől vagy más egységtől független feldolgozást végez, megosztja a sínt a főprocesszor és a target között, és szolgálhat más master targetjeként. A **target** passzív egység.
- **Három fizikai címteret** definiál: memória, I/O és konfigurációs.
- A specifikáció lehetővé teszi a PCI kártya **automatikus hardver-konfigurálását**: üzembe helyezéskor az illesztőkártya együttműködik a rendszerrel, meghatározza a megszakítás-beállításokat és a szoftveres alapértelmezéseket. Minden egység önmagát konfigurálja, vagy a rendszer konfigurálja a bővítőkártyán tárolt információ alapján.
- **Blokkos (burst) átvitelt** is támogat, és a PCI **centralizált arbitrálást** használ (a részleteket a 3. tétel tárgyalja).

<p align="center"><img src="figs/p44.png" width="440" alt="A PCI-alapú rendszer felépítése: a bridge chip köti össze a CPU/cache-t, a memóriát, a PCI sínt, az AGP-t és az ISA sínt (Tanenbaum)"><br><em>A PCI-alapú rendszer felépítése: a bridge chip köti össze a CPU/cache-t, a memóriát, a PCI sínt, az AGP-t és az ISA sínt (Tanenbaum)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A 32 és a 64 bites érték eltérését a diák két helyen különbözően adják meg (264 MB/s és 528 MB/s a 64 bites PCI-ra). Mindkettő jó: 64 bit × 33 MHz = 264 MB/s, 64 bit × 66 MHz = 528 MB/s. A különbség az órajelből adódik.
>
> **A PCI jelentősége:** processzorfüggetlen (platformfüggetlen) szabvány, a bridge chip választja le a processzor oldali sínt a PCI-ról, így a processzor generációváltása nem teszi szükségessé a bővítőkártyák cseréjét.

#### AGP (Advanced Graphic Port), négy szintű sínrendszer

- **1996-ban az Intel** tervezte, a PC szabványos sínjeihez adták hozzá. **66 MHz-es** szinkron meghajtású bővítősín.
- AGP átvitelnél a **master** a grafikai processzor (graphic board or chip), a **target** a memória-vezérlő (memory controller). PCI átvitelnél a memória-vezérlő (PCI sequencer) master és target is lehet, a grafikai processzor alapvetően target, de rendelkezhet master-funkciókkal.
- **Execute modell:** az AGP a grafikus gyorsítót az operatív tárhoz csatlakoztatja. A videokártyán lévő gyorsító processzor az operatív tárat magas szintű funkciók végrehajtására (pl. 3D gyorsítás) használhatja: kiemeli a forrásadatokat, tárolja a köztes eredményeket, majd a kép végső adatait áttölti a helyi videomemóriába (frame buffer).
- **DMA modell:** közvetlen, gyors csatorna az operatív memória és a frame buffer között. Az AGP-sínen keresztül bittérképes ábrázolás megy az operatív tárból a videokártya frame memóriájába; a grafikai processzor hagyományosan a kártyán lévő memóriában dolgozik.

<p align="center"><img src="figs/p47.png" width="400" alt="Négy szintű sínrendszer: a memóriasín, az AGP sín (500 Mbit/s a diák szerint), a PCI sín és az ISA sín a PCI bridge-en keresztül"><br><em>Négy szintű sínrendszer: a memóriasín, az AGP sín (500 Mbit/s a diák szerint), a PCI sín és az ISA sín a PCI bridge-en keresztül</em></p>

### Számítógépek szabványos külső illesztő felületei

#### SCSI (Small Computer System Interface)

- A **párhuzamos, multipont** átvitel népszerű példája. Minden SCSI-eszköznek **két csatlakozási pontja** van: az egyikbe a bemenő kábel, a másikba a következő eszközhöz menő kimenő kábel kerül. Az így **láncba fűzött** egységek végül a számítógéphez csatlakoznak; a láncot a **SCSI sín lezáró** zárja le.
- Minden SCSI-eszköz **önállóan működik**, és mind a számítógépes rendszerrel, mind egymás között képes adatátvitelre. Példa: egy merevlemez a központi processzor részvétele nélkül készíthet biztonsági másolatot egy mágnesszalagos egységre.
- **Hátránya:** a magasabb intelligenciának ára van: az SCSI-kártya és az SCSI perifériák is drágábbak a hasonló teljesítményű, más illesztővel rendelkező perifériáknál.

<p align="center"><img src="figs/p48.png" width="620" alt="SCSI: a rendszersínre csatlakozó SCSI sínvezérlő, a láncba fűzött I/O egységek és a SCSI sín lezáró"><br><em>SCSI: a rendszersínre csatlakozó SCSI sínvezérlő, a láncba fűzött I/O egységek és a SCSI sín lezáró</em></p>

#### PCI Express (PCIe)

- A párhuzamos buszvezetékek számának további növelése lehetetlenné vált. **2003-ban** a PCIe felváltja a PCI és AGP buszokat.
- Már nem buszról, hanem **soros linkekről (csatornákról)** beszélünk: az **adatkapcsolt** kommunikációt a **csomagkapcsolt** kommunikáció váltja fel. Az alaplapon visszatérünk az eszközök közötti **duplex point-to-point** kommunikációhoz (kapcsoló, „switch” köti össze az eszközöket).
- A processzorok egyre inkább támogatják a PCIe-t; az AMD és az Intel már a processzor és a chipset közötti kommunikációt is egyszerű PCIe sávokra bízza (UMI, DMI).

<p align="center"><img src="figs/p49a.png" width="420" alt="PCI Express: a kapcsoló (switch) párosított soros linkekkel köti össze a perifériákat (Tanenbaum)"><br><em>PCI Express: a kapcsoló (switch) párosított soros linkekkel köti össze a perifériákat (Tanenbaum)</em></p>

<p align="center"><img src="figs/p49b.png" width="520" alt="A PCIe rétegei (szoftver-, tranzakciós-, adatkapcsolati és fizikai réteg) és a csomag felépítése (Tanenbaum)"><br><em>A PCIe rétegei (szoftver-, tranzakciós-, adatkapcsolati és fizikai réteg) és a csomag felépítése (Tanenbaum)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Miért soros?** Nagy sebességnél a párhuzamos busz vezetékei között **órajel-ferdülés (skew)** és **áthallás (interferencia)** lép fel, ezért a vezetékek száma és az órajel nem növelhető tovább (erről a diák a címsínnél is szólnak: azonos vezetékhossz, interferencia). A soros pont-pont kapcsolat kevés vezetékkel, nagyon magas órajellel működik, és **több sáv (lane)** párhuzamos használatával skálázható (x1, x4, x16).
>
> **A PCIe rétegei** a diák ábráján: szoftverréteg, tranzakciós réteg (fejléc + adat), adatkapcsolati réteg (+ sorszám + CRC) és fizikai réteg (+ keretezés). A csomagkapcsolt működés lényege, hogy az adat csomagokban halad, mindegyik hibaellenőrzést kap (CRC).

#### Soros külső/lokális buszok: SPI és I²C

A diák a sínek csoportosításánál (adatátvitel iránya szerint) két egyszerű soros buszt is bemutatnak: egy **I²C-jellegű** (SDA, SCL vezeték, felhúzó ellenállás, egy μC master és több slave) és egy **SPI** buszt (SCLK, MOSI, MISO, SS jelekkel, egy master és több slave).

<p align="center"><img src="figs/p05a.png" width="380" alt="Egy master és több slave eszköz egy kétvezetékes soros buszon (SDA, SCL)"><br><em>Egy master és több slave eszköz egy kétvezetékes soros buszon (SDA, SCL)</em></p>

<p align="center"><img src="figs/p05c.png" width="300" alt="Az SPI busz: egy master és három slave, közös SCLK, MOSI, MISO és külön SS (slave select) vezetékekkel"><br><em>Az SPI busz: egy master és három slave, közös SCLK, MOSI, MISO és külön SS (slave select) vezetékekkel</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Az SPI** teljes duplex, 4 vezetékes (SCLK: órajel, MOSI: master → slave adat, MISO: slave → master adat, SS: slave-kiválasztás), minden slave-hez külön SS vonal tartozik. **Az I²C** két vezetékes (SDA: adat, SCL: órajel), az eszközöket **cím** azonosítja, és félduplex.
>
> **Egyéb szabványos külső felületek** (a diák csak megemlítik őket, a tételsor „külső illesztő felületek” pontjához érdemes ismerni): az **USB** (soros, hot-plug, sokféle eszköz egy porton, a diák a PCI mellett platformfüggetlen szabványként említik), a **soros és párhuzamos port**, valamint a **billentyűzet- és monitorcsatlakozó**, amelyeket a diák az eredeti PC „egyedi, speciális csatolóin” keresztül csatlakoztatott perifériaként sorolnak fel. A mai gépekben az USB, a PCIe-alapú külső (pl. Thunderbolt) és a SATA tipikus külső/belső soros illesztők.

### Összehasonlító táblázat

| Busz | Év | Adatsín | Órajel | Jellemző | Megjegyzés |
| --- | --- | --- | --- | --- | --- |
| ISA (AT-bus) | AT-gépek | 16 bit (cím: 24 bit) | 6–8,33 MHz | szinkron | kompatibilis az XT kártyákkal |
| MCA | 1987 | – | – | nagy megbízhatóság | nem kompatibilis, IBM szabadalom |
| EISA | 1988 | 32 bit | – | 33,3 MB/s | ISA-kompatibilis, Compaq |
| VESA Local Bus | 1991 | 32/64 bit | – | helyi sín, master/target | meghajtó- és sebességprobléma |
| PCI | Intel kezdeményezés | 32/64 bit | 33/66 MHz | 132 / 264 / 528 MB/s | szinkron, multiplexelt cím/adat, auto-konfiguráció |
| AGP | 1996 | – | 66 MHz | grafikához | master: grafikai processzor, target: memória-vezérlő |
| SCSI | – | párhuzamos | – | 5 MB/s (SCSI-2: 40 MB/s) | multipont, láncba fűzött eszközök |
| PCI Express | 2003 | soros link | – | duplex pont-pont, csomagkapcsolt | felváltja a PCI-t és az AGP-t |

### Gyors összefoglaló

- A busz szabványos, vezetékköteg-alapú összeköttetés az adat-, cím- és vezérlőjelek számára; a szabvány a logikai és fizikai architektúrát, a protokollt írja elő.
- Belső (bővítő) buszok fejlődése: ISA → MCA/EISA → VLB → PCI → AGP → PCI Express (párhuzamos buszról soros pont-pont linkekre).
- Külső illesztők: SCSI (láncba fűzött, multipont), PCIe (soros link), SPI/I²C (egyszerű soros buszok), USB.

---

## 2. tétel: A rendszersín és a bővítősín. Sínek csoportosítása, működése. Egy- és többszintű sínrendszerek

### A rendszersín és a bővítősín fogalma

- A **rendszersín (system bus)** a processzort köti össze a gép egyéb részeivel, elsősorban a memóriával, és egy sínmeghajtó közbeiktatásával az I/O eszközökkel.
- A **bővítősín (expansion bus)**, más néven **I/O sín** vagy **helyi sín** általános kapcsolatteremtő funkciója miatt meg kell felelnie valamilyen elfogadott előírásrendszernek, amely megszabja a **fizikai, mechanikai és elektromos jellemzőit**, valamint a rákapcsolódó eszközökre előírt követelményeket.

<p align="center"><img src="figs/p09.png" width="560" alt="A rendszersín (CPU–memória) és a bővítősín (I/O egységek) kapcsolata"><br><em>A rendszersín (CPU–memória) és a bővítősín (I/O egységek) kapcsolata</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A rendszersín **gyors, zárt és gyártóspecifikus**, a processzor gyakran a saját órajelével használja. A bővítősín **szabványos és nyitott**: bármely gyártó kártyája használható, ezért lassabb és kompatibilitásra optimalizált. A két sín közötti sebességkülönbséget az **illesztő/sínvezérlő (bridge)** oldja fel (pl. WAIT ciklusok beiktatásával, ld. ISA).

### Sínek csoportosítása

#### Az adatátvitel iránya szerint

- **Szimplex** (egyirányú): csak egyetlen irányban képes adatátvitelre.
- **Fél-duplex:** mindkét irányban lehetővé teszi az adatátvitelt, de egyidejűleg csupán egyetlen irányban.
- **Duplex** (kétirányú): egyszerre mindkét irányban.

<p align="center"><img src="figs/p05b.png" width="440" alt="Az irány szerinti csoportosítás szemléltetése: szimplex, fél-duplex, duplex (közlekedési táblák analógiája)"><br><em>Az irány szerinti csoportosítás szemléltetése: szimplex, fél-duplex, duplex (közlekedési táblák analógiája)</em></p>

#### A kapcsolat jellege szerint

- **Dedikált kapcsolat:** a sín kizárólag két egység összekapcsolására szolgál. Gyors, de drága.
- **Megosztott (shared) kapcsolat:** egyetlen adatutat használ n egység közötti valamennyi kommunikáció. Egy vezérlő mechanizmus szükséges, amely felügyeli az n egység közötti vonalmegosztást. A vezérlés lehet **központosított** (egyetlen speciális vezérlőegységben) vagy **megosztott** (több egység lehet képes a kapcsolat vezérlésére). Előnye: olcsó és rugalmas. Hátránya: lassú, a sínhasználat biztosítása elég bonyolult folyamat, és az egész rendszer érzékeny a megosztott vonal hibájára, emiatt az egész rendszer kommunikációja megbénulhat.
- **Többszörös (crossbar):** az adatvonal megosztását és **egyidejűleg több adatátvitelt** tesz lehetővé. Multiprocesszoros rendszerekben alkalmazzák.

<p align="center"><img src="figs/p06.png" width="200" alt="Dedikált (U1–U4 között), megosztott (U1…Un egy síren) és crossbar kapcsolat (P1…Pm processzorok és M1…Mn memóriák)"><br><em>Dedikált (U1–U4 között), megosztott (U1…Un egy síren) és crossbar kapcsolat (P1…Pm processzorok és M1…Mn memóriák)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> Dedikált kapcsolatnál n egység között **n(n−1)/2** vonal kell (duplexnél n(n−1)), tehát a költség négyzetesen nő, ezért drága. A crossbar kapcsolópontjai mátrixot alkotnak: egy-egy processzor–memória pár kapcsolható össze, miközben a többiek másik párokkal kommunikálnak.

#### A vezetékköteg egyes vonalainak funkciója szerint

- **Adatsín:** n bites szó valamennyi bitjének **párhuzamos** átvitelére szolgál. Két készlet, egyenként n egyirányú vonalból, vagy egyetlen készlet n kétirányú vonalból áll.
- **Címsín:** az adatátvitelben használt egység vagy egységrész azonosítására, az eszközök címzésére szolgál. Szélessége 32 (esetleg 16–24) bit. Az Intel 8086 címsíne 20 bit, a 286-nál 24, a 386-nál 32 bit volt. A további növelés problémát okoz: biztosítani kell a jelvezetékek azonos hosszát és a jelek közötti interferenciát. Lehetőség van az adatvonalak **időbeli multiplexelésére** is: először a címet küldjük át (az **Address Valid** vezérlővonal beállításával), utána ugyanazokon a vonalakon az adatokat.
- **Vezérlősín:** az időzítő jelek és az egység állapotáról szóló információ átvitelére szolgál, jelezheti az adatvonalakon küldött információ típusát is. A vezérlőjelek száma változó, általában minimálisan 10–15 körül van.

**Az adatátvitelt vezérlő jelek:**

| Jel | Jelentése |
| --- | --- |
| M/IO | az adatátvitel helyét jelöli ki: memória vagy periféria |
| R/W | az átvitel iránya a processzor oldaláról nézve |
| WD/B | az átvitt adat mérete (szó vagy bájt) |
| AS (address strobe) | a cím sínre helyezését jelzi az eszköz (memória) számára |
| DS (data strobe) | az adat sínre helyezését jelzi |
| RDY (ready) | az átvitel befejezését vagy az eszköz rendelkezésre állását jelzi |

**A megszakítást vezérlő jelek:** INTR (Interrupt Request, megszakításkérés), INTACK (Interrupt Acknowledge, megszakítás visszaigazolása).

**A sínvezérlő jelek:** BUSREQ (Bus Request, kérés), BG (Bus Grant, foglalás), BUSACK (Bus Acknowledge, foglalás visszaigazolása).

**Egyéb jelek:** CLK (órajel), tápfeszültség és föld.

#### Az összekapcsolt területek alapján: külső és belső sínrendszer

A sínrendszer nemcsak a processzort és a processzoron kívüli eszközöket köti össze, hanem **magán a processzoron belül** is létezik **belső sínrendszer**. A **külső sínrendszer** a CPU és a környezete (memória, I/O) között létesít kapcsolatot. A belső sínrendszerben a vezérlésre szolgáló vezetékek nem szerepelnek a sínrendszer részeként, mivel a vezérlés módjából adódóan az nem különül el önálló rendszerként.

### A sín működése

#### A sín használói: master és slave

A sínt egy időben **csak egy eszközpár** használhatja (broadcast esetén a vevők száma több is lehet). A **master** a sín használatát kezdeményező aktív eszköz, a **slave** a kapcsolatban részt vevő másik, passzív eszköz, amely csak fogadja és végrehajtja az aktív eszköztől származó vezérléseket.

A mikroszámítógépeknél a sín irányítását megszerző eszköz lehet a **processzor**, a **DMA** vagy az **I/O processzor**. A sín használatát eredményező folyamatot a passzív eszköz is indíthatja azzal, hogy **megszakítási kérelmet** ad a processzornak valamilyen feladat elvégzésére.

| Aktív szereplő (master) | Passzív szereplő (slave) | Művelet |
| --- | --- | --- |
| Processzor | Memória | Utasításlehívás, adat írás/olvasás |
| Processzor | I/O eszköz | Adat be/kivitel |
| Processzor | Co-processzor | Lebegőpontos utasítás végrehajtása |
| I/O eszköz | Memória | Közvetlen memória-hozzáférés (DMA) |
| Co-processzor | Memória | Adat írás/olvasás |

#### Kapcsolópontok: háromállapotú kapuk

A sín **nem megosztható eszköz** abban az értelemben, hogy egy sínen egy időben csak egy adó lehet; ha két adó működik, a bitek ütköznek. Egy sínre több egység kapcsolódik, a rávezető és elvezető vonalban egy-egy **kapcsoló** van, amelynek feladata, hogy egy időben az adatúton csak egyetlen eszköz lehessen nyitva. A kapcsoló nem passzív, hanem **aktív eszköz (tranzisztor)**, és **három állapotú**: 0, 1 és **Z (nagyimpedanciás)**, amikor adat nem folyhat át rajta. A regiszter kimeneti kapuja képes arra, hogy a regisztert elektronikusan lekapcsolja az adatútról, vagy 0-t, illetve 1-et helyezzen rá; az ilyen kaput **háromállapotú (tri-state) kapunak** nevezzük. Önálló bemeneti vezérlés is van. A kapcsolópontok általában a regiszter részét képezik.

<p align="center"><img src="figs/p33a.png" width="360" alt="Egy sínre kapcsolódó egységek: a rávezető és elvezető vonalakban kapcsolók"><br><em>Egy sínre kapcsolódó egységek: a rávezető és elvezető vonalakban kapcsolók</em></p>

<p align="center"><img src="figs/p33b.png" width="140" alt="A kapcsoló: aktív eszköz (tranzisztor), amely a regisztert az adatúthoz köti"><br><em>A kapcsoló: aktív eszköz (tranzisztor), amely a regisztert az adatúthoz köti</em></p>

#### A sínfoglalás kezdeményezése: nem vektoros és vektoros megoldás

- **Nem vektoros sínfoglalás:** minden passzív eszköz **önálló megszakítási lehetőséggel** rendelkezik, így a processzor azonnal el tudja dönteni, melyik eszköz küldte a jelzést, és el tudja indítani a sín lefoglalása iránti kérelmét. Ha egy eszköznek több megszakítási lehetősége is van, a processzornak előbb **szoftveresen** ellenőriznie kell a lehetséges okokat, és csak utána kezdeményezheti a sín foglalását.
- **Vektoros sínfoglalás:** a passzív eszköz **saját, megszakítást értékelő logikával** rendelkezik. Jelzésére a processzor egy **elfogadási jelzést** küld ki, valamint a slave azonosítóját. A processzor második elfogadási jelének megjelenése után a passzív eszköz a megszakítás okának megfelelő **vektort (címet)** helyezi az adatvonalra, amelyet felhasználva a processzor elindítja az átviteli kapcsolat kialakítását, a sín foglalását.

### Egy- és többszintű sínrendszerek

#### Egyszintű sínrendszer

Valamennyi egység ugyanahhoz a sínhez csatlakozik. Mivel egyetlen sín egy időben csak egyetlen átvitelhez használható, **csupán két egység tudja aktívan használni** egy adott időben. Az eredeti IBM PC, a PC XT és az első PC AT még csak egyetlen sínnel rendelkezett, amelyet 6–8,33 MHz-cel hajtottak meg. Funkcionálisan két részre bontható:

- **Rendszersín:** ehhez csatlakozik a CPU, a matematikai társprocesszor, a memória (RAM és ROM), a DMA vezérlő, a megszakítás-vezérlő és az időzítő.
- **Bővítősín:** ehhez csatlakoznak a perifériák. A gép házán kívülről egyedi, speciális csatolókon át a billentyűzet, a monitor, a soros és a párhuzamos port; a gép házát felnyitva az alaplapon lévő **slotokba** (aljzatokba) dughatók az I/O egységek vezérlőkártyái (merevlemez-vezérlő, hajlékonylemez-vezérlő, kiegészítő soros és párhuzamos port, játékport, hangkártya).

Kezdetben csupán egyetlen szabvány létezett, az IBM-é. Később más gyártók és az IBM különféle sínkonfigurációjú szabványokat vezettek be.

#### Kétszintű sínrendszer

A kétsínes architektúra legegyszerűbb formája: a processzor a memóriával a **memóriasínen**, az input és output műveleteket pedig az **I/O sínen** keresztül kezeli. Az adatok a processzoron keresztül mennek a memóriához vezető úton. Ilyen konfigurációban az I/O átvitel általában a **processzor közvetlen felügyelete** alá tartozik: a processzor kezdeményezi az átvitelt és felügyeli a végrehajtását egészen a teljesülésig.

<p align="center"><img src="figs/p31.png" width="480" alt="Kétszintű sínrendszer: processzor–memória (memóriasín) és processzor–I/O (I/O sín)"><br><em>Kétszintű sínrendszer: processzor–memória (memóriasín) és processzor–I/O (I/O sín)</em></p>

A PC-kben az ISA-sínnél a két szint a **32 bites CPU–memória sín** (33 MHz) és a **16 bites ISA bővítősín** (8 MHz), amelyek között az ISA-vezérlő közvetít; a CPU–memória sín az I/O műveletek idejére WAIT ciklusokkal lassul az ISA sebességére (ld. 1. tétel, ISA ábra).

#### Háromszintű sínrendszer

A VESA Local Bus bevezetésével a gyors perifériák (lemezvezérlő, grafikus kártya, hálózati kártya) a **32/64 bites helyi sínre** kerülnek, amelyet a **lokális sínvezérlő** köt a CPU–memória sínhez; a lassú eszközök (szkenner, faxmodem, nyomtató) a **16 bites ISA/EISA bővítősínen** maradnak, amelyet az ISA/EISA vezérlő csatlakoztat a helyi sínhez. Az ábra az 1. tételben, a VESA Local Bus pontnál látható.

#### Négy szintű sínrendszer

Az **AGP** bevezetésével a PC szabványos sínjeihez egy további szint járul: a processzor a **memóriasínen** a memória-managerhez (memóriavezérlőhöz) kapcsolódik, amelyhez csatlakozik az **AGP sín** (grafikai processzor, frame buffer) és a **PCI bridge**; a PCI bridge-en át érhető el a **PCI sín** (hálózati kártya, lemezvezérlő) és az **ISA sín** (szkenner, faxmodem) a megfelelő aljzatokkal. A sebességek az ábra szerint: PCI sín 132/264 MB/s, ISA sín 5 MB/s, AGP sín 500 Mbit/s.

<p align="center"><img src="figs/p47.png" width="400" alt="Négy szintű sínrendszer (ugyanaz az ábra, mint az 1. tételben)"><br><em>Négy szintű sínrendszer (ugyanaz az ábra, mint az 1. tételben)</em></p>

#### A busz hierarchia és működése

Kialakul a **busz hierarchia**, amely biztosítja:

- a különböző teljesítményű eszközök **hatékony kommunikációját**,
- a buszok **felülről kompatibilitását**,
- a buszokon **párhuzamos kommunikációt**,
- a különböző buszokra kapcsolódó eszközök közötti kommunikációt az **átjárók (bridge-ek)** segítségével.

**Platformfüggő megoldások** csak meghatározott processzortípus számára biztosítanak kapcsolatot a külvilággal, például az IBM PC-kompatibilis gépeknél az **ISA-sín** és az **EISA sín**. A **platformfüggetlen megoldások** processzortól független szabványos illesztést biztosítanak a külvilág számára: **PCI, USB, SCSI**.

<p align="center"><img src="figs/p10.png" width="480" alt="Busz hierarchia egy PC-ben: cache sín, helyi sín, memória sín, PCI bridge, PCI sín, ISA bridge, ISA sín és az ezekre csatlakozó eszközök (Tanenbaum)"><br><em>Busz hierarchia egy PC-ben: cache sín, helyi sín, memória sín, PCI bridge, PCI sín, ISA bridge, ISA sín és az ezekre csatlakozó eszközök (Tanenbaum)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **A hierarchia működése:** a processzorhoz legközelebbi szint a leggyorsabb (cache-sín, helyi sín, memóriasín), a távolabbi szintek egyre lassabbak és szabványosabbak. A szintek között **bridge** (átjáró) áll, amely egy-egy sín protokollját és sebességét a másikéhoz illeszti, így a gyors eszközök nem lassulnak le a lassúak miatt, és az ISA-kártyák az új gépben is használhatók (felülről kompatibilitás). Egy időben több sínen folyhat átvitel, ez a hierarchia fő teljesítmény-előnye.

### A processzoron belüli (belső) sínrendszerek

A számítógépekben a megfelelő sebességhez **párhuzamos adatáramlást** kell biztosítani. A mikroarchitektúra kapcsolati rendszere négyféle lehet: **dedikált**, **egysínes**, **kétsínes** és **háromsínes**.

<p align="center"><img src="figs/p34.png" width="560" alt="A mikroarchitektúra kapcsolati rendszere (belső sínrendszer): dedikált, egysínes, kétsínes és háromsínes"><br><em>A mikroarchitektúra kapcsolati rendszere (belső sínrendszer): dedikált, egysínes, kétsínes és háromsínes</em></p>

#### Point-to-point (dedikált) sínrendszer

Minden szükséges információátvitelhez **dedikált sín** áll rendelkezésre. Előnye, hogy sok adatátvitel történhet **párhuzamosan**, ami gyors CPU-t eredményez. Hátránya, hogy nagyon drága lenne az összes sín biztosítása: a duplex kapcsolatok száma **n(n−1) ~ O(n²)**, az eszközök számával négyzetesen nő. Egy egyszerű CPU-nál, amely csak egyetlen felhasználói regisztert (az akkumulátort) ismeri, összesen **tíz sín** kell: négy címsín és hat, utasítást és operandust továbbító adatsín. A gépi utasítás műveleteihez szükséges átvitelek többsége logikailag **nem történhet párhuzamosan** még akkor sem, ha fizikailag lehetséges, ezért a **teljesen dedikált szervezés a gyakorlatban sohasem használatos**.

<p align="center"><img src="figs/p35.png" width="300" alt="Dedikált sínrendszer: a regiszterek (akkumulátor, IR, MDR, MAR, PC) és az ALU közötti külön adatutak"><br><em>Dedikált sínrendszer: a regiszterek (akkumulátor, IR, MDR, MAR, PC) és az ALU közötti külön adatutak</em></p>

#### Közös sín vagy egysínes rendszer

Az ellenkező extrém: **valamennyi adatátvitel a közös sínen** történik. Az adatok regiszterek közötti áramlásához néhány logikai kapura (ki/be kapcsolóra) van szükség, amely lehetővé teszi, hogy egy időben csak a szükséges regiszterek egyike kapcsolódjon a sínre. Előnye: **igen olcsó**. Hátránya: egy időben **kizárólag egyetlen átvitel** lehetséges, nincs párhuzamos művelet, ezért az ilyen processzor **lassú**. Csak nagyon egyszerű, célfeladatokra használt processzoroknál alkalmazták, gyakorlati jelentősége nincs.

<p align="center"><img src="figs/p36.png" width="180" alt="Egysínes rendszer: az akkumulátor, ALU, PC, IR, MDR és MAR egyetlen közös sínre kapcsolódik"><br><em>Egysínes rendszer: az akkumulátor, ALU, PC, IR, MDR és MAR egyetlen közös sínre kapcsolódik</em></p>

#### Kétsínes rendszer

Egyszerű megoldás: **különválasztja az adat- és a címsínt**. Ez általánosan elterjedt megoldás a processzorok körében. Kétsínes rendszert alkalmaz: **LSI-11, MC68020, i386/486/Pentium**.

<p align="center"><img src="figs/p37.png" width="200" alt="Kétsínes rendszer: külön címsín és adatsín"><br><em>Kétsínes rendszer: külön címsín és adatsín</em></p>

#### Háromsínes rendszer

Nagyobb teljesítményű processzoroknál az átvitelek gyorsítására: a címsín mellett **külön adatsín az írásra és az olvasásra** (a diák szerint), így a **közel egyidejű írás és olvasás** megoldható. Háromsínes rendszert alkalmaz: **AM 2900, RISC-processzorok**.

<p align="center"><img src="figs/p38.png" width="300" alt="Háromsínes belső sínrendszer (a Tanenbaum-féle Mic-1 adatút): B sín, C sín, ALU és léptető (Tanenbaum)"><br><em>Háromsínes belső sínrendszer (a Tanenbaum-féle Mic-1 adatút): B sín, C sín, ALU és léptető (Tanenbaum)</em></p>

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A diákon szereplő Mic-1 ábrán a regiszterek tartalma a **B sínre** kerül, az ALU az eredményt a **C sínre** írja vissza, a **H** regiszter a másik operandust adja. Ez a tipikus háromsínes forma: két forrás- és egy célsín, így egy ALU-művelet egyetlen ciklus alatt lefut, ami a RISC-processzorok háromcímes regiszter–regiszter utasításainak (ld. 3. fejezet) természetes hardveres háttere.

### Gyors összefoglaló

- **Rendszersín:** a CPU–memória–(I/O) kapcsolat; **bővítősín:** szabványos, nyitott I/O sín a kártyáknak.
- Csoportosítás: irány (szimplex, fél-duplex, duplex), kapcsolat jellege (dedikált, megosztott, crossbar), funkció (adat, cím, vezérlés), terület (külső, belső).
- Működés: master–slave, háromállapotú kapcsolók, vektoros és nem vektoros sínfoglalás kezdeményezés.
- Többszintű sínrendszer: egy → két → három → négy szint; a szinteket bridge-ek kötik össze, a hierarchia teszi lehetővé a párhuzamos átvitelt és a felülről kompatibilitást.
- Belső sínek: dedikált (drága), egysínes (olcsó, lassú), kétsínes (adat/cím), háromsínes (gyors, RISC).

---

## 3. tétel: Soros és párhuzamos sínfoglalás, az átvitel szinkron és aszinkron szervezése, az átvitel gyorsítása

### Adatátvitel közös sínen

A kommunikáció két fázisra bontható:

1. **sín lefoglalása (bus arbitration):** soros vagy párhuzamos módszerrel;
2. **adatátvitel lebonyolítása (bus timing):** szinkron vagy aszinkron módon.

### A sínfoglalás (arbitráció) általános elve

Egy egységet a fő sínhez való csatlakozásra két módon választhatunk ki:

- a **sínvezérlő egység** kezdeményezheti egy Uᵢ egység kiválasztását egy programutasításra adott válaszképpen, vagy egy feltétel jelenik meg a rendszerben, amely igényli az Uᵢ egység kiszolgálását;
- alternatívan az **Uᵢ egység maga** is igényelheti a megosztott sín elérését úgy, hogy a sínvezérlő számára meghatározott jelet küld.

Mindkét esetben specifikus tevékenységeket kell végrehajtania a sínvezérlő egységnek a logikai kapcsolat stabilizálására az Uᵢ egység és a sín között. Ha **több egység** szimultán generálhat sín-elérési igényt, a sínvezérlőnek rendelkeznie kell egy eljárással, amely kiválasztja a **legmagasabb prioritású** egységet. A sínvezérlést végezheti a **CPU** vagy egy külön **sínvezérlő áramkör (Bus Control Unit)**.

### Soros sínfoglalás

#### Soros kiszolgálás hardveres lekérdezéssel (daisy chaining)

Ha a **BUS BUSY** vonalon senki sem jelzi a foglaltságot, a Bus Control Unit kiadja a szabad jelet. A daisy-chaining technika legfőbb megkülönböztető jellemzője az, ahogyan a **BUS GRANT** jel terjed: a vonal nincs közvetlenül rákapcsolva minden egységre, hanem **sorosan, egységről egységre halad**.

<p align="center"><img src="figs/p15.png" width="560" alt="Soros kiszolgálás hardveres lekérdezéssel: a BUS GRANT jel egységről egységre továbbítódik (daisy chain)"><br><em>Soros kiszolgálás hardveres lekérdezéssel: a BUS GRANT jel egységről egységre továbbítódik (daisy chain)</em></p>

Amikor az **első egység, amely a sínhez való hozzáférést igényelte**, megkapja a BUS GRANT jelet:

- **blokkolja a továbbhaladását**,
- **aktiválja a BUS BUSY jelet**, és
- **megkezdi a sín használatát**.

Ha nem igénylő egység kapja meg a BUS GRANT jelet, **továbbítja a következő egységhez**. A választási prioritást így **teljes mértékben az határozza meg, hogy az egységek milyen sorrendben vannak felfűzve** a BUS GRANT vonalra. A sínkérelmek kezelésének gyorsítására bevezethető egy harmadik jel, a **BUS ACKNOWLEDGE**, amellyel a vezérlő a sínfoglalás megtörténtét jelzi, és lehetővé teszi az újabb sínkérelmek fogadását. A soros rendszerben a processzor szokásosan a **legalacsonyabb prioritású**, hogy minden eszköz megkapja a vezérlést, ha kéri.

**A daisy chain három változata:**

- **Soros sínhasználat-engedélyezés (daisy chained bus grant):** a sínkérelem beérkezése után az engedélyező jel halad végig a láncon, és a sorrendben legelöl álló kérelmező **letiltja a jel továbbhaladását** és igénybe veszi a sínt. Ez a **legáltalánosabban használt** módszer.
- **Soros sínkérelem-engedélyezés (daisy chained bus request):** a BUS REQUEST vonal halad végig az eszközökön; a sínt kérő eszközök kiadják a sínkérelmező jelet az alacsonyabb prioritás irányába, amelyek elérik a jelenlegi sínhasználó eszközt, ha az alacsonyabb prioritású. Ez az eszköz ekkor kiadja a BUS GRANT jelet, amelyet minden eszköz érzékel, de csak az veszi igénybe a sínt, amelynél magasabb prioritású egység nem kérte a sínt.
- **Soros engedélyezés (daisy chained enable):** közös BUS REQUEST és BUS GRANT vezeték van, és egy **engedélyező vonal** halad végig az eszközökön; az eszköz, amelyik igénybe akarja venni a sínt, letiltja a kimenetén a további, alacsonyabb prioritású eszközök számára a sín kérésének lehetőségét.

**Előnyei:** igen kevés vezérlővonalat igényel (összesen kettőt, a diák szerint), és igen egyszerű a kiválasztási algoritmusa; lényegében végtelen számú egység mellett használható.

**Hátrányai:**

- a prioritási sorrend **be van huzalozva**, ezért az egységek prioritását szoftveresen nem lehet megváltoztatni;
- ha egy magas prioritású egység (pl. U1) elég gyakran generál sín-hozzáférési igényt, **zárolhatja az alacsony prioritású egységet** (pl. Un-t, kiéheztetés);
- a BUS GRANT vonal és a hozzá tartozó áramkörök **hibaérzékenyek**: ha például a középső egység nem tudja továbbadni a BUS GRANT jelet, az összes utána következő egység „meghal”, mert nem fér hozzá a sínhez.

#### Soros kiszolgálás szoftveres lekérdezéssel (polling)

A daisy chain BUS GRANT vonalát egy **számláló vonalköteggel** helyettesítjük, amelyet valamennyi sínen lévő egységhez csatlakoztatunk. Az egységek a sínhozzáférési igényüket a közös **BUS REQUEST** vonalon jelzik. A BUS REQUEST jelre válaszul a sínvezérlő a számlálóvonalon egy **számsorozatot** generál. Ezek a számok (egységcímeknek is tekinthetők) összehasonlításra kerülnek minden egység által az adott egységhez tartósan hozzárendelt egyedi címmel. Ha az igénylő egység az U1 volt, megállapítja, hogy a címe megegyezik a számláló vonalon lévő számmal, és aktiválja a **BUS BUSY** jelet. A sínvezérlő erre a **polling folyamat leállításával** válaszol, és az U1 megkapja a sínvezérlést.

<p align="center"><img src="figs/p17.png" width="520" alt="Soros kiszolgálás szoftveres lekérdezéssel (polling): számláló a sínvezérlőben, közös BUS REQUEST és BUS BUSY vonal"><br><em>Soros kiszolgálás szoftveres lekérdezéssel (polling): számláló a sínvezérlőben, közös BUS REQUEST és BUS BUSY vonal</em></p>

**Előnyei:**

- az egység prioritását a **polling sorozatbeli címe** határozza meg; a polling sorozat általában **programmal megváltoztatható** (a számlálót programozható regiszterhez csatlakoztatják), így a kiválasztási prioritás **szoftveresen módosítható**;
- a daisy-chaininggel szemben egy egység meghibásodása **nem hat más egységre**.

**Hátrányai:** a rugalmasságáért **több vezérlővonallal** kell fizetni (k = log₂n vezérlővonal az egyetlen BUS GRANT vonal helyett), és a sínt megosztó egységek számát a számlálóvonalak címképzési kapacitása behatárolja.

**Alkalmazási példa:** az **ISA sín** (azonos elvű az EISA és az MCA is): 65 536-féle egység címezhető, tehát az I/O-címzésre használt címvezetékek száma 16.

### Párhuzamos sínfoglalás (Independent Requesting)

Minden, a megosztott sínt használó egységhez **különálló BUS REQUEST és BUS GRANT vonal** tartozik. A sínvezérlő egység így **azonnal azonosítja az összes igénylő egységet**, és igen gyors választ biztosít a sín-elérési igényre. A prioritást a sínvezérlő egység határozza meg, és az **szoftveresen változtatható**.

<p align="center"><img src="figs/p19.png" width="480" alt="Párhuzamos kiszolgálás (independent requesting): minden egységhez külön BUSREQUEST (BRi) és BUSGRANT (BGi) vonal"><br><em>Párhuzamos kiszolgálás (independent requesting): minden egységhez külön BUSREQUEST (BRi) és BUSGRANT (BGi) vonal</em></p>

**Előnyei:** igen gyors (a bus controller mindig tudja, ki kérte a sínhasználatot, és azonnal neki címezve engedélyezheti); a prioritás szabályozására sokféle módszer áll rendelkezésre; szinte processzorszintű intelligenciára ad lehetőséget.

**Hátrányai:** minden egységhez **külön vonalat** kell húzni; ez bonyolítja a hardvert és növeli a költséget. A sínvezérlő egységhez **2n** db BUS REQUEST és BUS GRANT vonalat kell csatlakoztatni n egység vezérléséhez; a daisy chainnél mindössze kettő, a pollingnál pedig log₂n vonal kell.

**Alkalmazási példa: PCI.** A PCI arbitrálása **központosított**. Minden kártyahely (slot), azaz minden PCI egység saját bus masterrel, valamint saját, külön BUS REQUEST és BUS GRANT vezérlővonallal rendelkezik. Amikor egy PCI egységnek a sínre van szüksége, az adott kártyahely bus mastere BUS REQUEST jelzést küld a sín **központi arbitrálójának**, amely, ha a sín szabad, a kártyahely BUS GRANT jelének beállításával engedélyezi a sínhasználatot. Az arbitrálási folyamat infrastruktúrája **független az adatátviteli folyamat infrastruktúrájától**, ezért egy PCI egység adatátvitele alatt megtörténhet egy másik egység bejelentkezése. Mivel így az arbitrálás nem igényel külön ciklusidőt, **rejtett arbitrálásnak** nevezzük. Több egység sorban állása esetén a PCI szabvány széles szabadságot ad a gyártóknak: **FIFO**, egyszerű körbejáró vagy bármely prioritásos módszer megvalósítható.

<p align="center"><img src="figs/p46a.png" width="400" alt="PCI arbitráció: a központi PCI arbiter és az egyes eszközök REQ# és GNT# vonalai (Tanenbaum)"><br><em>PCI arbitráció: a központi PCI arbiter és az egyes eszközök REQ# és GNT# vonalai (Tanenbaum)</em></p>

### Összehasonlítás

| Szempont | Daisy chain (soros, HW) | Polling (soros, SW) | Független kérés (párhuzamos) |
| --- | --- | --- | --- |
| Vezérlővonalak száma | 2 (3 ACK-val) | log₂n | 2n |
| Prioritás | huzalozott, sorrend határozza meg | programozható (a polling sorozat) | a sínvezérlő határozza meg, szoftveresen változtatható |
| Sebesség | lassabb (a jel végighalad a láncon) | lassabb (számlálás) | igen gyors |
| Hibatűrés | a lánc megszakadása után a többiek elérhetetlenek | egy egység hibája nem hat a többire | – |
| Skálázhatóság | gyakorlatilag végtelen egységszám | számlálóvonalak címkapacitása korlátozza | a vonalak száma n-nel nő, drága |
| Példa | – | ISA sín | PCI |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A táblázatban a vonalszámok, az előnyök és a hibatűrés a diák szerint szerepelnek; a „Sebesség” sor saját összegzés (a diák csak a független kérésről mondják, hogy igen gyors).

### A prioritás szabályozására használt módszerek

| Módszer | Működése |
| --- | --- |
| **Egyszerű körbejáró (simple rotating)** | Minden sínengedélyezés után a prioritás sorrendje változik: minden eszköz eggyel alacsonyabb prioritást kap, és az eddig legalacsonyabb prioritású eszköz a legmagasabb szintre kerül. |
| **Elfogadástól függő körbejáró (acceptance dependent rotating)** | A sínkérelem kiszolgálása után minden eszköz eggyel magasabb prioritást kap, és az eddigi legmagasabb prioritású eszköz a legalacsonyabb szintre kerül. Ezt a módszert használják a legáltalánosabban. |
| **Véletlenszerű (random)** | A prioritási sorrend minden kiszolgálás után véletlenszerűen kerül újra kiosztásra. |
| **Egyenlő (equal)** | Több igény esetén a vezérlő egyenlő valószínűséggel szolgálja ki bármelyik igényt. |
| **A legkevésbé használt eszköz (LFU)** | A sínt legkevésbé használó eszköz kapja meg először. |
| **A legrégebben használt eszköz (LRU)** | A sínt legrégebben használó eszköz kapja meg először. |

> **Magyarázat, kiegészítés (nem a diákból)**
>
> A fenti módszerek célja a **méltányosság (fairness)**: ne fordulhasson elő, hogy egy magas prioritású eszköz tartósan kiéheztet egy alacsonyabbat, amit a fix prioritású daisy chain nem tud megakadályozni. A körbejáró módszerek ezt a prioritások forgatásával érik el, az LFU/LRU a használati előzmények alapján.

### Az átvitel szinkron és aszinkron szervezése

#### Szinkron időzítés

A szinkron kommunikáció feltételezi, hogy minden, a sínen továbbított adategység egy olyan **időperiódus alatt** kerül továbbításra, amelyet **előre ismer** mind a forrás, mind a rendeltetési egység. Ez feltételezi, hogy mindkét egység időzítő mechanizmusa **szinkronizált**. A szinkronizálás kétféleképpen érhető el:

- minden egység **közös forrású órajellel** való ellátásával; ez a módszer csak **kis távolság** esetén valósítható meg;
- minden egységet **önálló, lokális óra** hajt meg, körülbelül ugyanazzal a frekvenciával. A két óra előbb-utóbb „elcsúszik”, ezért **periodikusan egy szinkronjelet** kell átküldeni a kommunikáló egységek között az órajelek összehangolására.

<p align="center"><img src="figs/p22.png" width="400" alt="Memória-olvasás egy WAIT ciklussal szinkron sínen: Φ órajel, ADDRESS, DATA, MREQ, RD és WAIT jelek T₁–T₃ ciklusokban, időzítési paraméterekkel (Tanenbaum)"><br><em>Memória-olvasás egy WAIT ciklussal szinkron sínen: Φ órajel, ADDRESS, DATA, MREQ, RD és WAIT jelek T₁–T₃ ciklusokban, időzítési paraméterekkel (Tanenbaum)</em></p>

**Előnye:** a szinkron sínhez az illesztés egyszerűbb, mert például nincs szükség az egység saját működési sebességéhez illeszkedő nyugtázó jelek előállítására.

**Hátránya:** az információ-átvitelre szolgáló időintervallumot alapvetően a **rendszer leglassúbb egysége** határozza meg, így a gyors egységek nem tudnak a maximális sebességükkel kommunikálni.

**Példák:** az **ISA** bővítősín szinkron meghajtású, 6–8,33 MHz órajellel (így a régebbi, olcsó I/O kártyák használhatók); a **PCI** szintén szinkron, 33 vagy 66 MHz-cel; az **AGP** szinkron, 66 MHz-cel.

#### Aszinkron időzítés

A lokális sínrendszeren gyakran használják. Elve: **minden elemi művelet befejeződése egyben jelzés a következő elemi művelet megkezdésére**. Az aszinkron adatátvitel során az adó annyi ideig tartja fenn az adat- és vezérlőjeleket, amíg a vevő nem jelzi vissza az adatátvitel megtörténtét. **Minden továbbított adatelemet egy önálló vezérlőjel kísér**, amely jelzi a vevőnek az érvényességet; a vevő egy másik vezérlőjellel válaszolhat, amellyel **nyugtázza** az adat fogadását. Egy tipikus sín több, különböző adatátviteli sebességű eszköz között van megosztva, ezért általában az aszinkron kommunikációt alkalmazzák. Két típusa van:

- **egyvezetékes vezérlés:** az időzítő jeleket a két kommunikáló egység közül az egyik adja;
- **kétvezetékes (interlock) vezérlés:** mindkét egység generál időzítő jelet.

<p align="center"><img src="figs/p24.png" width="480" alt="Aszinkron időzítés memóriaolvasásnál: ADDRESS, MREQ, RD, MSYN, DATA és SSYN jelek, a MSYN/SSYN egymásra reagáló jelei (Tanenbaum)"><br><em>Aszinkron időzítés memóriaolvasásnál: ADDRESS, MREQ, RD, MSYN, DATA és SSYN jelek, a MSYN/SSYN egymásra reagáló jelei (Tanenbaum)</em></p>

##### Egyvezetékes vezérlés (half handshake)

**Adó oldali vezérlés:** az adó ráhelyezi az adatszót az adatvonalakra. Egy rövid késleltetés után ez aktiválja a **DATA READY** vezérlővonalat. A késleltetés azért szükséges, nehogy a DATA READY jel hamarabb érje el a vevőt, mint maga az adatszó. Az adatvonalakat és a DATA READY vonalat elég hosszú ideig aktív állapotban kell tartani, hogy a vevő le tudja másolni az adatot a sínről.

**Vevő oldali vezérlés:** a vevő kezdeményezi az adatátvitelt a **DATA REQUEST** vezérlővonal aktiválásával. Az adó úgy válaszol, hogy felteszi az igényelt adatszót az adatvonalakra, és elég hosszú ideig tartja azon, hogy a vevő elolvashassa.

<p align="center"><img src="figs/p25.png" width="300" alt="Egyvezetékes vezérlés (half handshake): adó oldali (data ready) és vevő oldali (data request) kezdeményezés időzítése"><br><em>Egyvezetékes vezérlés (half handshake): adó oldali (data ready) és vevő oldali (data request) kezdeményezés időzítése</em></p>

**Hátránya:** nincs visszajelzés arról, hogy az adatátvitel sikeresen befejeződött. Ha a vevő ki van kapcsolva, a procedúra akkor is lezajlik. Ha a vevő rendkívül lassan reagál a DATA READY jelre, az **adat elveszhet**, és a vevő sem tud visszajelezni arról, hogy kész-e fogadni az adatokat.

##### Kétvezetékes vezérlés (handshake)

Egy második vezérlővonal bevezetése lehetővé teszi a vevő számára, hogy **nyugtázó jelet** küldjön az adónak, amikor megkapja a DATA READY jelet; ennek neve **DATA ACKNOWLEDGE**. Két rendszer együttműködésének igen elterjedt módszere.

- **Az adó kezdeményez:** az adó beállítja a DATA READY jelet, és addig tartja az adatot a sínen, amíg meg nem kapja a DATA ACKNOWLEDGE jelet. A DATA ACKNOWLEDGE csak azután kerül aktiválásra a vevő által, miután az lemásolta az adatot az adatsínről. Ez a séma megengedi az adatátvitel során felmerülő késéseket.
- **A vevő kezdeményez:** a vevő a DATA REQUEST jellel adatokat kér az adótól. Az adó aktiválja a DATA ACKNOWLEDGE jelet annak jelzésére, hogy az igényelt adat elérhető a sínen. Ez addig tartja az adatot az adatsínen, amíg a vevő meg nem szünteti a DATA REQUEST jelet, ami a fogadás visszajelzésére szolgál.

<p align="center"><img src="figs/p26.png" width="360" alt="Kétvezetékes vezérlés (handshake): az adó, illetve a vevő kezdeményezésű átvitel jelsorrendje (data ready/request és data acknowledge)"><br><em>Kétvezetékes vezérlés (handshake): az adó, illetve a vevő kezdeményezésű átvitel jelsorrendje (data ready/request és data acknowledge)</em></p>

| Szempont | Szinkron | Aszinkron |
| --- | --- | --- |
| Időzítés | közös vagy szinkronizált órajel, előre ismert időperiódus | minden lépés befejezése indítja a következőt, nyugtázással |
| Illesztés | egyszerű | bonyolultabb (vezérlőjelek, nyugtázás) |
| Sebesség | a leglassabb eszközhöz kötött | minden eszköz a saját sebességén kommunikál |
| Megbízhatóság | nincs visszajelzés a vevőről | handshake esetén van nyugtázás |
| Példa | ISA, PCI, AGP | lokális sínek, több sebességű eszközök megosztott sínje |

### Az átvitel gyorsítása

Az adatátvitel történhet **bájtonként vagy szavanként** (a sín egyetlen bájt vagy szó átvitelére áll az egység rendelkezésére), illetve **blokkonként** (fix és változó hosszúságú blokkok átvitelére van lehetőség). Utasítás szinten már megkülönböztethető a periféria és a memória (**MR** memória read, **MW** memória write).

#### Blokk-sínciklus (burst cycle)

A blokk-sínciklus arra ad lehetőséget, hogy **több adat blokkos átvitelénél** (pl. gyorsítótárak feltöltésénél, visszaírásánál), ha azok a tároló egymást követő helyein találhatók, az egyszerű tárhoz fordulás helyett egy **gyorsabb megoldást** használjunk. Blokk-sínciklusnál **nem egyenként történik az adatok címzése**, hanem a vezérlő **automatikusan a tároló következő helyét** veszi. Így a megoldás lerövidíti a teljes átviteli időt.

A **PCI** bővítősín az adatátvitel gyorsítására blokkos átvitelre is képes, amellyel **minden sín-órajelnél egy adatszó** átvitele valósul meg. A 33 MHz meghajtású szinkron átvitelt biztosító sín **32 bit szószélességnél 132 MB/s**, **64 bit szószélességnél 264 MB/s** sávszélességet biztosít. A blokkos üzemmódot architekturálisan a CPU–memória–PCI bridge azzal támogatja, hogy lehetővé teszi, hogy:

- miközben a CPU a gyorsító memóriából dolgozik,
- a perifériák és az operatív tár között **DMA vezérlésű** adattranszfer történjen a PCI sínen és a bridge-en keresztül.

Az átvitel megbízhatóságát **paritásjel** és minden adatátviteli ciklushoz tartozó **ACKNOWLEDGE** jelek fokozzák. Az ilyen típusú átvitel jelzésére a **BI (Burst Inhibit)** jelet lehet használni.

<p align="center"><img src="figs/p28.png" width="460" alt="Blokk-sínciklus (burst): Φ, ADDRESS, DATA, MREQ, RD, WAIT és BLOCK jelek, az 1. szó (Count) után a következő szavak egy-egy ütemben (Tanenbaum)"><br><em>Blokk-sínciklus (burst): Φ, ADDRESS, DATA, MREQ, RD, WAIT és BLOCK jelek, az 1. szó (Count) után a következő szavak egy-egy ütemben (Tanenbaum)</em></p>

**Egy 4 szavas blokk átvitele**, ha a blokkos üzemmód engedélyezett:

| Lépés | Ütemszám |
| --- | --- |
| az 1. szó normál üzemmódú átvitele | minimum 2 ütem |
| a 2–4. szó rövidített elérési idővel | 1–1 ütem |
| **teljes blokk-sínciklus** | **5 ütem** |
| ha a blokk üzemmód nincs engedélyezve (1–4. szó normál módban) | 4 × 2 = **8 ütem** |

A blokkos üzemmódot a **processzornak támogatnia kell**, mivel ő a master, és ő adja ki a megfelelő vezérlőjeleket.

#### Átlapolódó sínciklus

A sínciklusok átlapolásának lehetőségét az adja, hogy a **tároló ciklus időtartama nagyobb**, mint a sínciklusé. A sínciklus hossza legalább 2 órajel ütem, a memóriaciklusé ennél hosszabb. Ha a memória elérési ideje nagyobb, mint a buszciklus időtartama, az **átlapolással** gyorsítható az átvitel. Feltétele, hogy a memória a címzés szempontjából **bank-okra** bontható legyen: míg az egyik bank a következő adatot készíti elő, a sín már a másik bankkal dolgozik. Ha a tárolóciklus és a sínciklus aránya más, akkor az átlapolódás mértéke, a sín kihasználtsága és a szükséges tároló bankok száma változik.

<p align="center"><img src="figs/p29.png" width="520" alt="Átlapolt sínciklus két memóriabankkal: a páros és páratlan adatok váltakozva érkeznek a 0. és az 1. memóriabankból"><br><em>Átlapolt sínciklus két memóriabankkal: a páros és páratlan adatok váltakozva érkeznek a 0. és az 1. memóriabankból</em></p>

Átlapolt sínciklust alkalmaznak az **Intel processzorok**: a 286, 386/486 processzoroknál **2 sínciklust**, az i860-as processzornál **3 sínciklust** lapolnak át.

> **Magyarázat, kiegészítés (nem a diákból)**
>
> **Miért gyorsít a bankokra bontás?** Ha egy memóriabank hozzáférési ideje például 2 sínciklus, akkor két bank felváltva használva ciklusonként egy adatszót tud szolgáltatni, mert az egyik bank „pihen” (újratölt), míg a másik válaszol. Az ábra kék és piros nyilai ugyanezt mutatják: a páratlan adatok a 0., a páros adatok az 1. bankból érkeznek, egymást átfedve.
>
> **További gyorsítási lehetőségek** (a diákon nem szerepelnek): szélesebb adatsín, magasabb órajel, a cím és az adat multiplexelés elhagyása, valamint a soros pont-pont átvitelre (PCI Express) való áttérés.

### A PCI sín tranzakciója (példa az összes fázisra)

A PCI sín **centralizált buszvezérlőt** használ, amelyet legtöbbször beépítenek a csatoló áramkörök valamelyikébe. Az ütemező által használt kiszolgáló algoritmus nincs definiálva a PCI specifikációjában.

- **Olvasási művelet:** az első ciklusban a master kiteszi a **címet** a buszra. A második ciklusban visszaveszi, a sín **iránya megfordul**, és a slave küldheti rajta az adatot a harmadik ciklusban.
- **Írási művelet:** a sín irányának nem kell megfordulnia, mert mind a címet, mind az adatot a master teszi a buszra.
- Ha a slave nem tud **három cikluson belül** válaszolni, **WAIT ciklust** tud beiktatni. **Tetszőleges méretű blokk-műveletek** is megengedettek.

<p align="center"><img src="figs/p46b.png" width="420" alt="PCI sín tranzakció: olvasás és írás időzítése (FRAME#, IRDY#, DEVSEL#, TRDY# jelekkel), a cím/adat multiplexelt AD vonalakon (Tanenbaum)"><br><em>PCI sín tranzakció: olvasás és írás időzítése (FRAME#, IRDY#, DEVSEL#, TRDY# jelekkel), a cím/adat multiplexelt AD vonalakon (Tanenbaum)</em></p>

### Gyors összefoglaló

- A kommunikáció két fázisa: **sín lefoglalása (arbitráció)** és **adatátvitel (időzítés)**.
- **Soros sínfoglalás:** daisy chain (hardveres, a BUS GRANT végighalad a láncon, huzalozott prioritás) és polling (szoftveres, számláló, programozható prioritás, log₂n vonal).
- **Párhuzamos sínfoglalás:** minden egységhez külön REQUEST/GRANT vonal (2n), gyors, szoftveresen állítható prioritás (példa: PCI).
- Prioritási módszerek: körbejáró (egyszerű, elfogadástól függő), véletlenszerű, egyenlő, LFU, LRU.
- **Szinkron átvitel:** órajelhez kötött, egyszerű, de a leglassabb egység szabja meg a sebességet. **Aszinkron átvitel:** vezérlőjelekkel nyugtázott (egyvezetékes half handshake, kétvezetékes handshake).
- **Gyorsítás:** blokk-sínciklus (burst: 4 szó 5 ütem 8 helyett), átlapolt sínciklus memóriabankokkal.
