# Számítógép architektúrák alapjai – ALU és CU (2 tétel)

> **Források:** a 2026–27-es *Tételek_végleges.pdf* tételsor, az *Archi_merged.pdf* „Vezérlő- és műveletvégző egységek” fejezete (92–136. oldal, Kratochwill Dominik – Dr. Seebauer Márta anyaga alapján), valamint a *Fontos_abrak.pdf* kiemelt ábrái.

**Tartalomjegyzék**

1. [1. tétel – A fixpontos műveletvégző felépítése és alapműveletei; egybites, n-bites párhuzamos és CLA összeadó](#1-tétel--a-fixpontos-műveletvégző-felépítése-az-alapműveletek-megvalósítása-egybites-összeadó-félösszeadó-és-teljes-összeadó-tervezése-n-bites-párhuzamos-összeadó-cla-célja-és-megvalósítása)
2. [2. tétel – Korszerű mikroprogramozott vezérlőegység; horizontális és vertikális mikroprogramozás; típusok, mikroutasítások szerkezete és hossza](#2-tétel--korszerű-mikroprogramozott-vezérlőegység-horizontális-és-vertikális-mikroprogramozás-a-mikroprogramozott-vezérlőegységek-típusai-összehasonlításuk-a-mikroutasítások-szerkezete-a-mikroutasítás-hosszát-meghatározó-tényezők)

---

## 1. tétel – A fixpontos műveletvégző felépítése, az alapműveletek megvalósítása. Egybites összeadó (félösszeadó és teljes összeadó tervezése), n-bites párhuzamos összeadó. CLA célja és megvalósítása.

### 1.1 A műveletvégző egység (ALU) szerepe, műveletei és felépítése

Az **ALU (Arithmetic Logic Unit – aritmetikai és logikai egység)** a processzor komplex műveletvégző egysége, amely aritmetikai és logikai műveletek végrehajtására képes.

- **Hardver és mikroprogram munkamegosztása:** minden olyan, az utasításszintű architektúrában (ISA) definiált műveletet, amelyet az ALU hardveresen nem képes közvetlenül elvégezni, a **mikroprogramnak** (mint beépített interpreternek) kell megvalósítania elemi ALU-műveletek sorozatával. A processzor tervezőjének tehát el kell döntenie, hogy az egyes utasításokat közvetlen áramkörökkel vagy mikroprogrammal valósítja-e meg.
- **Műveletek visszavezetése:** a magasabb szintű műveleteket a négy **aritmetikai alapműveletre** (összeadás, kivonás, szorzás, osztás), az aritmetikai alapműveleteket pedig végső soron **logikai kapuműveletekre** vezetik vissza:
  - a **kivonást** komplemensképzésre és összeadásra vezetjük vissza;
  - a **szorzás és az osztás** megvalósítható dedikált hardveráramkörökkel, vagy összeadások/kivonások és léptetések sorozatával mikroprogram (illetve szoftver) útján.

**Az ALU műveleteinek négy fő csoportja:**
1. **Fixpontos (integer) műveletek**
2. **Lebegőpontos műveletek**
3. **BCD (binárisan kódolt decimális) műveletek**
4. **Az ALU egyéb műveletei / funkciói:**
   - bitenkénti logikai műveletek (`AND`, `OR`, `NOT`, `XOR`),
   - léptetések és forgatások (*shifter*),
   - címgenerálás (pl. bázis- és indexregiszteres címképzés),
   - összehasonlítás (kivonás végrehajtása és az előjel-/nulla-állapotjelző vizsgálata) a feltételes ugró utasításokhoz,
   - állapotjelzők (*flags*: `Z`, `N`/`S`, `C`, `OVF`) beállítása és kezelése.

**A fixpontos műveletvégző jellemzői:**
- Az integer műveleteket a processzor **egyszerűbben és gyorsabban** hajtja végre, mint a lebegőpontosakat.
- Az operandusok **kevesebb memóriát** foglalnak (8, 16, 32 vagy 64 bit, míg az egyszeres lebegőpontos formátum is 32, a dupla 64 bites), így a **sínről való behívásuk is gyorsabb**.
- Az egész számok ábrázolása **egzakt (pontos)** – szemben a lebegőpontos kerekítési hibákkal –, ugyanakkor egész-osztásnál a törtrész elveszik (pl. `7 / 4 = 1`), ezért a várható értéktartománynak megfelelő, lehető legrövidebb integer típust célszerű választani.

---

### 1.2 Regiszterek, adatút és az egybites komplex ALU felépítése

#### Regiszterek és adatút (datapath)

A műveletvégző egységen belül gyors elérésű átmeneti tárolók, **regiszterek** találhatók, amelyek írása vezérlőjellel engedélyezhető vagy tiltható. Két csoportjuk van:
- **programozható regiszterek:** a logikai (ISA) architektúrában is láthatók, a programozó/fordító szabadon használhatja őket;
- **„rejtett” (belső) regiszterek:** a felhasználó számára nem látható belső pufferregiszterek (pl. ALU bemeneti és kimeneti pufferek, `H` segédregiszter).

Az **adatút (datapath)** a CPU azon része, amely az ALU-t, annak bemeneteit, kimeneteit, a regisztereket és az ezeket összekötő belső síneket tartalmazza. Kialakítása szerint lehet **egy-, két- vagy három-adatutas**. A tipikus három-adatutas felépítésben két bemeneti út táplálja az ALU két operandusát (`A` és `B` bemeneti regisztereken keresztül), egy kimeneti út pedig az `A + B` eredményregiszterből ír vissza a regisztertárba.

<p align="center"><img src="figs/alu_adatut.png" width="460" alt="Három-adatutas műveletvégző egység: regisztertár, A és B bemeneti pufferregiszterek, ALU és kimeneti regiszter"><br><em>Három-adatutas műveletvégző egység: regisztertár, rejtett bemeneti (A, B) és kimeneti (A + B) regiszterek, valamint az ALU</em></p>

<p align="center"><img src="figs/haromsines_adatut.png" width="420" alt="Háromsínes belső adatút (Tanenbaum Mic-1): H regiszter, B-sín, ALU, léptető (Shifter) és visszacsatoló C-sín"><br><em>Konkrét adatút-példa (Tanenbaum, Fontos_abrak.pdf): a regiszterek a B-sínre olvashatók ki, az ALU másik bemenetét a H segédregiszter adja, az eredmény pedig a Shifteren és a C-sínen át íródik vissza</em></p>

#### Az egybites komplex ALU felépítése (Tanenbaum)

Egy $n$ bites fixpontos ALU $n$ darab azonos felépítésű **egybites komplex ALU-szeletből** épül fel. Egyetlen bitszelet felépítését az alábbi ábra mutatja:

<p align="center"><img src="figs/egybites_alu.png" width="600" alt="Egybites komplex ALU belső felépítése (Tanenbaum, Fontos_abrak.pdf)"><br><em>Egybites komplex ALU felépítése: bemeneti engedélyező/invertáló fokozat, 2→4 dekóder, logikai egység és a központi teljes összeadó (Fontos_abrak.pdf)</em></p>

**Az egybites ALU fő részegységei és vezérlőpontjai:**

1. **Bemeneti kapuzó és komplemensképző fokozat (bal felső rész):**
   - `ENA` (*Enable A*) és `ENB` (*Enable B*): ÉS-kapukkal engedélyezik vagy `0`-ra kényszerítik az `A`, illetve `B` adatbemenetet.
   - `INVA` (*Invert A*): egy XOR-kapu segítségével szükség esetén negálja (egyes komplemensre alakítja) az engedélyezett `A` jelet (`ENA=0, INVA=1` esetén konstans `1`-et állít elő).
2. **Műveletválasztó dekóder (`Decoder`, bal alsó rész):**
   - Az `F0` és `F1` vezérlőbitekből **4 darab engedélyező vonalat (`Enable lines`)** állít elő, amelyek közül egyszerre pontosan egy aktív (`1`).
3. **Logikai egység (`Logical unit`, középső felső rész):**
   - Párhuzamosan előállítja az `AB` (`AND`), az `A + B` (`OR`) és a `B̄` (`NOT B`) logikai eredményeket, amelyek közül a dekóder engedélyező vonala választja ki a megfelelőt.
4. **Teljes összeadó (`Full adder`, jobb alsó rész) – az ALU központi eleme:**
   - Az előkészített `A`, `B` bitekből és a `Carry in` ($C_{in}$) bemenő átvitelből előállítja az összegbitet (`Sum`) és a kimenő átvitelt (`Carry out`, $C_{out}$). A `Sum` kimenetet a dekóder negyedik (`F0=1, F1=1`) engedélyező vonala kapuzza.
5. **Kimeneti VAGY-kapu (`Output`):**
   - A négy részeredmény közül az éppen engedélyezett ág jelét engedi ki az `Output` kimenetre.

| `F0` | `F1` | Aktív egység | Kimenet (`Output`) |
| :---: | :---: | :--- | :--- |
| `0` | `0` | Logikai ÉS | $A \cdot B$ |
| `0` | `1` | Logikai VAGY | $A + B$ |
| `1` | `0` | Logikai NEM | $\overline{B}$ |
| `1` | `1` | Teljes összeadó (`Full adder`) | $(A' + B' + C_{in})$ összegbitje (`Sum`) |

> **Kiegészítés:** a 6 vezérlőjel (`F0, F1, ENA, ENB, INVA, Carry in`) kombinálásával az összeadáson túl kivonás és inkrementálás is közvetlenül elvégezhető: például `F0=1, F1=1, ENA=1, ENB=1, INVA=1, Carry in=1` hatására az ALU a $\overline{A} + B + 1 = B - A$ kivonást számítja ki kettes komplemensben.

---

### 1.3 A fixpontos alapműveletek megvalósítása

#### Összeadás és kivonás komplemenskódban

A kivonást ($A - B$) a fixpontos ALU-ban **komplemensképzésre és összeadásra** ($A + (-B)$) vezetjük vissza, így nincs szükség külön kivonó áramkörre.

##### 1. A TRANS (komplemensképző) egység

A második operandus ($B$) előjelváltását a **TRANS egység** végzi, amelyet az **opkód műveletbitje** (összeadás vagy kivonás) és a **kivonandó előjelbitje** közösen vezérel (`Vezérlés (+/-)` jel: `0` vagy `1`). Felépítése helyiértékenként egy-egy **XOR ($\oplus$) kapuból** áll:

$$X_i = B_i \oplus \text{Vezérlés}$$

- Ha `Vezérlés = 0` (összeadás): $X_i = B_i \oplus 0 = B_i$ – a bitek változatlanul jutnak az összeadóra.
- Ha `Vezérlés = 1` (kivonás / komplemensképzés): $X_i = B_i \oplus 1 = \overline{B_i}$ – minden bit invertálódik, vagyis előáll $B$ **egyes komplemense**.

<p align="center"><img src="figs/trans_egyseg.png" width="440" alt="A TRANS egység igazságtáblája és XOR-kapus felépítése"><br><em>A TRANS egység igazságtáblája és megvalósítása XOR-kapukkal</em></p>

##### 2. Műveletvégző egyes komplemens kódban

- A negatív szám egyes komplemensét a `Trans` egység állítja elő; az előjelbitet az összeadó a többi bittel azonos módon kezeli, így az eredmény előjelbitje is helyesen adódik. Ha az eredmény negatív (előjelbitje `1`), abszolút értéke ismételt egyes komplemens képzéssel kapható meg.
- **Körbefutó átvitel (*end-around carry*):** ha a legnagyobb helyiértéken átvitel keletkezik ($C_{out} = 1$), a nyers összeg 1-gyel kisebb a helyes értéknél, ezért a **$C_{out}$ átvitelt vissza kell csatolni a legkisebb helyiérték $C_{in}$ bemenetére** (hozzá kell adni az LSB-hez).
- *Példa a diáról ($13 + (-7) = +6$, 5 biten, ahol $+7 = 00111_2 \Rightarrow -7 = 11000_2$):*
  - $01101_2 + 11000_2 = \mathbf{1}\,00101_2$ (a nyers alsó 5 bit `00101` = 5, még nem helyes);
  - a kilépő `1`-es átvitelt az LSB-hez adva: $00101_2 + 1_2 = 00110_2 = +6$ (helyes eredmény).

<p align="center"><img src="figs/egyes_komplemens_alu.png" width="440" alt="Egyes komplemens műveletvégző: Trans egység, körbefutó átvitel (Cout -> Cin) és OVF XOR-kapu"><br><em>Műveletvégző egyes komplemens kódban: a legnagyobb helyiérték átvitele (Cout) visszacsatolódik a Cin bemenetre</em></p>

##### 3. Műveletvégző kettes komplemens kódban

Kettes komplemensben $-B = \overline{B} + 1$. A legkisebb helyiértéken szükséges **`+1` hozzáadását magával az összeadással egy menetben** végezzük el úgy, hogy a `Trans` egységet vezérlő `Vezérlés` (`0`/`1`) jelet egyúttal az összeadó **`Cin` bemenetére** is rákötjük:

- `Vezérlés = 0` esetén: $S = A + B + 0 = A + B$
- `Vezérlés = 1` esetén: $S = A + \overline{B} + 1 = A - B$

<p align="center"><img src="figs/kettes_komplemens_alu.png" width="680" alt="Kettes komplemens műveletvégző: a Vezérlés jel egyszerre invertálja B-t a Trans egységben és ad +1-et a Cin bemeneten"><br><em>Kettes komplemens műveletvégző és számpélda (13 + (−7) = +6): a +1 közvetlenül a Cin bemeneten adódik hozzá</em></p>

**A kettes komplemens műveletvégző két döntő előnye az egyes komplemenssel szemben:**
1. az egyes komplemens helyett mindenütt egyértelmű kettes komplemens ábrázolást használunk (egyetlen nulla létezik);
2. **nem kell visszacsatolni a legnagyobb helyiérték átvitelét** (nincs utólagos korrekció), így **egy teljes összeadási művelet megtakarítható** (a kilépő $C_{out}$ egyszerűen elhagyható).

##### 4. Túlcsordulás (Overflow – `OVF`) érzékelése

**Túlcsordulásról** akkor beszélünk, ha egy aritmetikai művelet eredménye kívül esik az adott szóhosszon ábrázolható értéktartományon (például két pozitív szám összegeként negatív előjelbitet, vagy két negatív szám összegeként pozitív előjelbitet kapunk). Ilyenkor az eredmény hibás, amit az ALU-nak egy **`OVF` állapotjelző (flag)** beállításával jeleznie kell (ez megszakítást/kivételt válthat ki).

- **Érzékelési szabály:** a túlcsordulásjel a **legnagyobb helyiértékből kifolyó átvitel ($C_{out} \equiv C_{n-1}$) és a legnagyobb helyiértékbe befolyó átvitel ($C_{n-2}$) XOR (kizáró VAGY) kapcsolata** (a dián általános indexeléssel $\text{OVF} = C_i \oplus C_{i-1}$):

$$\text{OVF} = C_{out} \oplus C_{n-2}$$

- Pozitív számok túlcsordulásakor az előjelbitbe befolyik egy átvitel ($C_{n-2}=1$), de nem folyik ki ($C_{out}=0$): $0 \oplus 1 = 1 \Rightarrow \text{van túlcsordulás}$.
- Negatív számok túlcsordulásakor az előjelbitből kifolyik átvitel ($C_{out}=1$), de nem folyik be ($C_{n-2}=0$): $1 \oplus 0 = 1 \Rightarrow \text{van túlcsordulás}$.
- Ha a két átvitel megegyezik ($0 \oplus 0 = 0$ vagy $1 \oplus 1 = 0$), az eredmény helyes, nincs túlcsordulás.

#### Fixpontos szorzás és osztás megvalósítása

A szorzás és az osztás lényegesen összetettebb és hosszabb végrehajtási idejű művelet, mint az összeadás vagy a kivonás, mivel alapvetően **összeadások/kivonások és léptetések (`SHIFT`) sorozatára** épül. Ár és teljesítmény alapján három megvalósítási szint különíthető el:

| Géptípus / kategória | Megvalósítás módja | Jellemzők |
| :--- | :--- | :--- |
| **Olcsó gép** | **Gépi kódú szoftveres eljárás** | A meglévő `ADD`, `SUBTRACT` és `SHIFT` gépi utasításokból épített szubrutin végzi; olcsó hardver, de lassú. |
| **Közepes gép** | **Mikroprogram** | Az ALU-ban zajló összeadási/kivonási–léptetési ciklust a vezérlőegység mikroprogramja vezérli. |
| **Gyors, drága gép** | **Dedikált áramköri szorzó és osztó** | Külön hardveres szorzó- és osztóáramkörök biztosítják a nagy aritmetikai sebességet. |

*Példák a diákról:*
- **PowerPC:** 2 db fixpontos műveletvégző az egyszerű (`+`, `-`) és 1 db külön fixpontos műveletvégző az összetett (`*`, `/`) műveletekhez.
- **Pentium:** külön dedikált fixpontos összeadó/kivonó, fixpontos szorzó és fixpontos osztó egység.

---

### 1.4 Egybites összeadó tervezése (félösszeadó és teljes összeadó)

**Kombinációs hálózat tervezésének 4 általános lépése:**
1. **Igazságtábla** felírása a feladat specifikációja alapján.
2. **Logikai függvények** felállítása az igazságtáblából (diszjunktív normálalak).
3. **Azonos átalakítások** elvégzése két célból:
   - a felhasznált logikai elemek (kapuk) számának minimalizálása,
   - a végrehajtási idő (kapumélység) optimalizálása.
4. **Áramköri megvalósítás** logikai kapukkal.

#### A félösszeadó (Half Adder) tervezése

A **félösszeadó** két egybites bináris számot ($A$, $B$) ad össze; előző helyiértékről érkező átvitelt **nem tud fogadni**. Kimenetei az összegbit ($S$ – *Sum*) és a kimenő átvitel ($C$ – *Carry*).

| $A$ | $B$ | $S$ (*Sum*) | $C$ (*Carry*) |
| :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0` |
| `0` | `1` | **`1`** | `0` |
| `1` | `0` | **`1`** | `0` |
| `1` | `1` | `0` | **`1`** |

**Logikai függvények és megvalósítás:**

$$S = \overline{A}B + A\overline{B} = A \oplus B \qquad\qquad C = A \cdot B$$

Megvalósítása mindössze **1 db XOR kapuból** és **1 db ÉS (AND) kapuból** áll:

<p align="center"><img src="figs/felosszeado.png" width="480" alt="Félösszeadó igazságtáblája és kapuáramköri megvalósítása"><br><em>Félösszeadó igazságtáblája és felépítése egy XOR és egy AND kapuval</em></p>

#### A teljes összeadó (Full Adder) tervezése

A **teljes összeadó** három egybites adatot ad össze: az $A$ és $B$ operandusbiteket, valamint az alacsonyabb helyiértékről érkező $C_{in}$ (*Carry in*) átvitelt. Kimenetei az $S$ (*Sum*) összegbit és a $C_{out}$ (*Carry out*) továbbmenő átvitel.

| $A$ | $B$ | $C_{in}$ | $S$ (*Sum*) | $C_{out}$ (*Carry out*) |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `0` | `0` |
| `0` | `0` | `1` | `1` | `0` |
| `0` | `1` | `0` | `1` | `0` |
| `0` | `1` | `1` | `0` | **`1`** |
| `1` | `0` | `0` | `1` | `0` |
| `1` | `0` | `1` | `0` | **`1`** |
| `1` | `1` | `0` | `0` | **`1`** |
| `1` | `1` | `1` | `1` | **`1`** |

**Logikai függvények és azonos átalakítások:**
- Az **összegbit** akkor `1`, ha páratlan számú bemenet értéke `1`:

$$S = A \oplus B \oplus C_{in}$$

- A **kimenő átvitel** akkor `1`, ha a három bemenet közül legalább kettő értéke `1`:
  - **Két félösszeadóval és egy VAGY-kapuval felépítve** (kevesebb kapu, az $A \oplus B$ részeredmény újrahasznosításával):

$$C_{out} = AB + (A \oplus B)\cdot C_{in}$$

  - **Kétszintű ÉS–VAGY alakban, illetve kiemeléssel** (kisebb kapumélység a gyorsabb átvitelképzéshez, és közvetlenül innen származik a CLA $G$ és $P$ fogalma!):

$$C_{out} = AB + AC_{in} + BC_{in} = AB + (A + B)\cdot C_{in}$$

<p align="center"><img src="figs/teljes_osszeado.png" width="520" alt="Teljes összeadó igazságtáblája és felépítése két félösszeadóból és egy OR kapuból"><br><em>Teljes összeadó igazságtáblája és felépítése két félösszeadóval + egy VAGY-kapuval</em></p>

<p align="center"><img src="figs/teljes_osszeado_carry.png" width="340" alt="A Cout = AB + ACin + BCin kétszintű ÉS-VAGY áramköri megvalósítása"><br><em>A Cout = AB + ACin + BCin átvitelképző függvény közvetlen kétszintű (3 ÉS + 1 VAGY) megvalósítása</em></p>

---

### 1.5 Az n-bites párhuzamos összeadó

A valamennyi $n$ bitpárt szimultán fogadó összeadót **párhuzamos összeadónak** (*ripple-carry adder*) nevezzük. Egyszerű változata **$n$ darab teljes összeadó láncba (kaszkádba) kötésével** alakítható ki: minden fokozat jobbról (az alacsonyabb helyiérték felől) kapja a $C_{i-1}$ átvitelt, és balra adja tovább a $C_i$ átvitelt.

<p align="center"><img src="figs/parhuzamos_osszeado.png" width="560" alt="n-bites párhuzamos összeadó felépítése n darab teljes összeadóból"><br><em>n-bites párhuzamos összeadó: az átvitel (piros nyilak) a legkisebb helyiértéktől (A0, B0) végighalad a legnagyobb helyiértékig (An−1, Bn−1)</em></p>

**Működési korlát (átvitelterjedési késleltetés):**
- Az operandusok megváltozása után az $S_i$ kimeneteken **tranziens (átmeneti) változások** zajlanak le mindaddig, amíg az összes megelőző $C_{i-1}$ átvitelbemenet értéke nem állandósul.
- Legkedvezőtlenebb esetben a legkisebb helyiértéken ($0.$ bit) keletkező átvitelnek végig kell haladnia az összes fokozaton egészen a legnagyobb ($n-1.$) helyiértékig.
- Ha egyetlen teljes összeadó fokozat késleltetése $d$, akkor a **maximális összeadási időigény**:

$$T_{\text{párhuzamos}} = n \cdot d$$

- **Következtetés:** jelentős többlet-áramkör beépítése ellenére ugyanaz az időprobléma marad fenn, mint a soros összeadónál – **az összeadási idő a bitek számával ($n$) lineárisan nő**.

---

### 1.6 A CLA (Carry Look-Ahead – átvitelgyorsító) célja és megvalósítása

#### A CLA célja és matematikai alapelve

A **CLA (*Carry Look-Ahead* – szimultán vagy előretekintő átvitelképzés, rekurzív módszer)** célja az egymásra váró átviteli lánc feloldása: az összes helyiérték átvitelét ($C_0, C_1, \dots, C_{n-1}$) **még az összeadás elvégzése előtt, minden helyiértéken egyszerre** állítja elő közvetlenül a kezdettől ismert $A_i, B_i$ operandusbitekből és a külső $C_{in}$ átvitelből.

A teljes összeadó $C_i = A_i B_i + (A_i + B_i)\cdot C_{i-1}$ egyenletéből két, kizárólag az $i$-edik bitpártól függő segédváltozót definiálunk:

- **$G_i = A_i \cdot B_i$ (*Generate* – átvitelt generáló bitcsoport):** ha $A_i = 1$ és $B_i = 1$, az $i$-edik helyiérték a bejövő átviteltől függetlenül biztosan átvitelt termel ($G_i = 1 \Rightarrow C_i = 1$).
- **$P_i = A_i + B_i$ (*Propagate* – átvitelt terjesztő bitcsoport):** ha az egyik bemenet `1`, akkor a fokozat a beérkező $C_{i-1} = 1$ átvitelt továbbterjeszti a következő helyiértékre.

Ezekkel az átvitel rekurzív alakja:

$$C_i = G_i + P_i \cdot C_{i-1}$$

Az egyenleteket egymásba helyettesítve és a zárójeleket felbontva minden $C_i$ átvitel felírható **kizárólag a $G_k, P_k$ értékek és a bemenő $C_{in}$ függvényében**:

$$\begin{aligned}
C_0 &= G_0 + P_0 C_{in} \\
C_1 &= G_1 + P_1 C_0 = G_1 + P_1 G_0 + P_1 P_0 C_{in} \\
C_2 &= G_2 + P_2 C_1 = G_2 + P_2 G_1 + P_2 P_1 G_0 + P_2 P_1 P_0 C_{in} \\
C_3 &= G_3 + P_3 C_2 = G_3 + P_3 G_2 + P_3 P_2 G_1 + P_3 P_2 P_1 G_0 + P_3 P_2 P_1 P_0 C_{in} \\
&\;\;\vdots \\
C_{n-1} &= G_{n-1} + P_{n-1}\bigl(G_{n-2} + P_{n-2}(G_{n-3} + \dots)\bigr)
\end{aligned}$$

#### Kapumélység és sebességnövekedés

Akármeddig fejtjük is ki az egyenleteket, a felbontott alak mindig **kétszintű szorzatösszeg** marad:
1. $P_i$ és $G_i$ párhuzamos előállítása az $A_i, B_i$ bitekből → **1 kapumélység ($1d$)**,
2. az ÉS-szorzatok párhuzamos képzése → **1 kapumélység ($1d$)**,
3. a szorzatok VAGY-kapus összegzése → **1 kapumélység ($1d$)**.

Az összes átvitel előállítása a CLA-ban tehát mindössze **3 kapumélység ($3d$)** időt igényel – vagyis elméletileg **konstans, a szóhossztól ($n$) független idő alatt** előáll!

#### A CLA áramköri megvalósítása és gyakorlati korlátja

<p align="center"><img src="figs/cla_kapuaramkor.png" width="420" alt="4 fokozatú CLA áramkör belső kapuhálózata"><br><em>4 bites CLA egység belső kapuáramköri megvalósítása (bal oldalon P és G képzés, középen ÉS-szorzatok, jobb oldalon VAGY-összegzés)</em></p>

- **Gyakorlati korlát (< 8 fokozat):** az ábrán is látható, hogy a fokozatok számával az egyenletek összetettsége (az ÉS-kapuk száma, valamint az ÉS- és VAGY-kapuk bemenetszáma – *fan-in*) gyorsan nő. Ezért gyakorlati megfontolásokból egyetlen CLA egység fokozatainak száma **8-nál kisebb** (a gyakorlatban tipikusan 4 bites CLA blokkokat kaszkádoznak vagy szerveznek többszintű CLA-hierarchiába).

**Az összeadó és a CLA összekapcsolásának két módja:**

1. **Közvetlen bemenetű CLA + teljes összeadók:** az $A_i, B_i$ operandusbitek és a $C_{in}$ egyszerre mennek a CLA-ba és a teljes összeadókba. A CLA minden helyiértékre egyszerre előállítja a bemenő átvitelt; a teljes összeadók saját, lassú átvitelkimenetei (az ábrán szaggatott nyilakkal jelölt $C_0 \dots C_{n-1}$) továbbra is képződnek, de **nem használjuk őket semmire**.

<p align="center"><img src="figs/cla_blokk.png" width="600" alt="Összeadó és CLA áramkör blokkvázlata (Fontos_abrak.pdf)"><br><em>Összeadó és CLA áramkör: a CLA előre előállítja az átviteleket, az összeadók lassú carry-kimeneteit (szaggatott nyilak) nem használjuk (Fontos_abrak.pdf)</em></p>

2. **$P_i$ és $G_i$ előállítása közvetlenül az összeadófokozatokban (gyakorlati megoldás):** minden teljes összeadónak a feleslegessé vált $C_i$ carry-kimenetét helyettesítik a $P_i$ és $G_i$ jelet előállító áramkörrel (tokonként mindössze két kapu többlet). A teljes összeadás így **három párhuzamos lépésben** zajlik:
   1. az összeadókban helyiértékenként párhuzamos részösszeg-, valamint $P_i$ és $G_i$ képzés;
   2. a CLA egységben egyszerre az összes átvitel ($C_0 \dots C_{n-2}, C_{out}$) előállítása;
   3. az összeadókban helyiértékenként párhuzamosan az átvitelek hozzáadása a kapott részösszegekhez ($S_0 \dots S_{n-1}$).

<p align="center"><img src="figs/cla_pg_osszeado.png" width="560" alt="P és G jelek előállítása az összeadókban és átadásuk a CLA egységnek"><br><em>Gyakorlati CLA-felépítés: az egyes összeadófokozatok adják át a Pi és Gi jeleket a CLA áramkörnek</em></p>

---

## 2. tétel – Korszerű mikroprogramozott vezérlőegység. Horizontális és vertikális mikroprogramozás. A mikroprogramozott vezérlőegységek típusai, összehasonlításuk. A mikroutasítások szerkezete. A mikroutasítás hosszát meghatározó tényezők.

### 2.1 A vezérlés alapfogalmai, huzalozott és mikroprogramozott vezérlés

#### A vezérlőegység (CU) feladata és kapcsolata a műveletvégzővel

A **vezérlés célja** az utasítás-végrehajtás elemi lépései során az **adatutak megnyitása vagy lezárása**, valamint az **állapotjelzők beállítása vagy törlése** a mikroarchitektúra **vezérlőpontjaira** küldött, megfelelő sorrendű jelek segítségével. A **vezérlőegység (CU – Control Unit)** feladata a processzor összes külső (pl. memória-olvasás/írás) és belső (pl. regiszter-engedélyezés, ALU-műveletválasztás) vezérlőjelének előállítása.

<p align="center"><img src="figs/vezerlo_muveleti_kapcsolat.png" width="580" alt="A vezérlőegység és a műveleti egység kapcsolata visszacsatolás nélkül és állapot-visszacsatolással"><br><em>A vezérlőegység és a műveleti egység kapcsolata: balra egyirányú vezérlés, jobbra a műveleti egység állapotjelzőinek visszacsatolásával</em></p>

A műveletvégző ($f_d$) és a vezérlőegység ($f_c$) kapcsolata kétféleképpen írható le (ahol $A_c, B_c$ a vezérlési be- és kimenetek, $A_d, B_d$ az adatbemenetek és -kimenetek):
- **állapot-visszacsatolás nélkül:** $B_c = f_c(A_c)$ és $B_d = f_d(A_d, A_c)$;
- **állapot-visszacsatolással** (feltételes elágazásokhoz a műveleti egység állapotjelzői visszahatnak a vezérlésre): $B_c = f_c(A_c, A_d)$ és $B_d = f_d(A_d, A_c)$.

**Megvalósítási elv szerint két alapvető vezérlési mód létezik:**
- **Huzalozott (*hardwired*) vezérlés:** a vezérlőegység rögzített kombinációs és sorrendi logikai áramkörökből áll, így az $f_c$ vezérlési függvény alapvetően állandó. Nagyon gyors (a RISC processzorokra jellemző), de bonyolult utasításkészletnél nehezen tervezhető és utólag nem módosítható.
- **Mikroprogramozott vezérlés:** az $f_c$ függvényt **memóriában (mikroprogramtárban) tárolt vezérlési információkkal** valósítják meg, így a vezérlési funkciók szoftverszerűen épülnek fel (elsősorban a komplex utasításkészletű CISC processzoroknál elterjedt).

#### A mikroprogramozott vezérlés alapfogalmai és az ütemezés

- **Mikroprogram:** egy-egy gépi kódú (makro-)utasítás végrehajtását vezérlő program.
- **Mikroutasítás:** a mikroprogram egyetlen utasítása, amely egy elemi lépésben (órajelciklusban) vezérlőjeleket ad ki a vezérlési pontokhoz kapcsolódó elemi műveletek (*mikroműveletek*) engedélyezésére.
- **Mikrovezérlő egység:** a CU azon része, amely a mikroprogram végrehajtásával a műveleti vezérlést megvalósítja. Bonyolult gépi utasításokhoz **feltételes vezérlésátadó (ugró)** és **eljáráshívó (mikroszubrutin)** mikroutasításokat is használ, külső feltételek vizsgálatával.
- **Firmware és formulavezérelt vezérlő:**
  - a mikroprogram rendszerint **ROM-ba égetett program (*firmware*)**;
  - ha a mikroprogram **RAM-ban** (írható mikroprogramtárban) helyezkedik el, tartalma cserélhető – ezt nevezzük **formulavezérelt vezérlőnek**. Segítségével ugyanazon a hardveren akár másik utasításkészlet is emulálható, azonban hibás mikroprogram esetén a gép működésképtelenné válhat (veszélyes művelet), ezért a gyakorlatban főként a fejlesztés fázisában alkalmazzák.
- **Szinkron és aszinkron ütemezés:**
  - **Szinkron vezérlés:** órajel-generátor (`CLK`) állítja elő a $T$ ciklusidejű ($f = 1/T$ [Hz] frekvenciájú) impulzusokat; minden műveleti lépés órajelre indul. A $T$ ciklusidőt a leghosszabb adatút összkésleltetéséhez kell méretezni (eltérő sebességű adatutaknál az ütemet több alciklusra osztják, így jön létre a külsőnél nagyobb frekvenciájú belső órajel). Bár a rövidebb műveleteknek várniuk kell a következő órajelig, egyszerűsége miatt **minden mai processzor szinkron ütemezésű**.
  - **Aszinkron vezérlés:** a következő lépés azonnal indul az előző befejeződésekor, egy külön befejezés-érzékelő logikai áramkör jelzésére. Drágább, bonyolultabb, és az érzékelési idő csökkenti az időnyereséget, ezért CPU-kban nem alkalmazzák.

<p align="center"><img src="figs/mic1_blokkvazlat.png" width="520" alt="Tanenbaum Mic-1 mikroprogramozott mikroarchitektúrájának teljes blokkvázlata"><br><em> Teljes mikroprogramozott mikroarchitektúra példa (Tanenbaum Mic-1): bal oldalon az adatút, jobb oldalon az 512 × 36 bites mikroprogramtár, az MPC és a 36 bites MIR mikroutasítás-regiszter</em></p>

---

### 2.2 Korszerű mikroprogramozott vezérlőegység felépítése és működése

#### A mikroutasítás általános formátuma

Egy korszerű mikroprogramozott vezérlőegység mikroutasítása három fő funkcionális mezőből áll:

```
+-----------------------+-------------------+---------------------------------------+
|  Feltétel-kiválasztás |    Ugrási cím     |              Vezérlőrész              |
+-----------------------+-------------------+---------------------------------------+
```

1. **Feltétel-kiválasztó mező:** feltételes ugró mikroutasításoknál kiválasztja, hogy az adatfeldolgozó egység által előállított külső feltételváltozók (pl. ALU nulla-, negatív-, átvitel- vagy túlcsordulás-jelzője) közül melyiket kell tesztelni. *(Tartalmazhat „nincs ugrás” és „feltétel nélküli ugrás” kódot is.)*
2. **Ugrási cím mező:** a következő mikroutasítás CM-beli címét tartalmazza arra az esetre, **ha a kiválasztott ugrási feltétel igaz**. Ha nincs ugrási igény (vagy a feltétel hamis), a következő címet a mikroprogram-számláló (`MPC`) szolgáltatja.
3. **Vezérlési mező (vezérlőrész):** kódolt vagy kódolatlan formában határozza meg az adott mikroművelet(ek) végrehajtásához aktiválandó vezérlőjeleket (vezérlési pontokat). Az alkalmazott vezérlési formától függően további almezőkre bontható.

#### A vezérlőegység blokkvázlata és részegységei

<p align="center"><img src="figs/vezerloegyseg_felepitese.png" width="460" alt="Korszerű mikroprogramozott vezérlőegység felépítése: MUX, MPC, CM, CMDR, DEC"><br><em>Korszerű mikroprogramozott vezérlőegység felépítése</em></p>

| Rövidítés | Megnevezés | Feladata |
| :--- | :--- | :--- |
| **`CM`** | *Control Memory* – mikroprogramtár | A gépi utasításokat megvalósító mikroprogramok (mikroutasítások) tárolása. |
| **`MPC`** | *Microprogram Counter* – mikroprogram-számláló | A `CM` címregisztere: kijelöli a következőként lehívandó mikroutasítást (`inc`: növelés 1-gyel; `load`: új cím betöltése). |
| **`CMDR`** | *Control Memory Data Register* – mikroprogram adatregiszter | A `CM`-ből kiolvasott aktuális mikroutasítást tárolja a végrehajtási ciklus alatt (más néven `MIR`). |
| **`MUX`** | Feltételválasztó multiplexer | A `CMDR` *külső feltétel kiválasztása* mezője alapján kiválasztja a megfelelő `COND` állapot-/feltételjelet, és eldönti, hogy az `MPC` növelődjön (`inc`) vagy ugrási címet töltsön be (`load`). |
| **`DEC`** | Vezérlőjelek dekódere | A `CMDR` vezérlőmezőjének kódolt bitjeiből előállítja a hardver vezérlőpontjait meghajtó vezérlőjeleket. |

**A működés menete:**
1. **Új gépi utasítás indítása:** az utasításregiszterbe (`IR`) került gépi utasítás **műveleti kódja (opkódja)** mint **külső cím** betöltődik az `MPC`-be – ez jelöli ki a megfelelő mikroprogram belépési pontját a mikroprogramtárban (`CM`).
2. **Mikroutasítás lehívása és végrehajtása:** az `MPC` által címzett mikroutasítás bekerül a `CMDR`-be, a vezérlőrész pedig (szükség esetén a `DEC` dekóderen keresztül) kiadja a vezérlőjeleket az adatút felé.
3. **Következő mikroutasítás címének képzése:**
   - **szekvenciális lépésnél** (nincs ugrás vagy a `MUX` által vizsgált feltétel hamis) a `MUX` az **`inc`** bemenetet aktiválja: $\text{MPC} \leftarrow \text{MPC} + 1$;
   - **sikeres ugrásnál** (a vizsgált `COND` feltétel igaz) a `MUX` a **`load`** bemenetet aktiválja, így a `CMDR` *ugrási cím* mezője töltődik az `MPC`-be.
- **Alternatív címképzési megoldás:** megengedhető, hogy a feltételváltozók **közvetlenül módosítsák a `CM` címregiszterének (`MPC`) egyes bitjeit** (például a Mic-1 architektúrában a `JAMN`/`JAMZ` jelek VAGY-kapcsolattal módosítják a cím legfelső bitjét), amivel részben vagy teljesen kiküszöbölhető a külön ugrási cím mező.

---

### 2.3 Horizontális és vertikális mikroprogramozás

A mikroprogramozott processzorokat alapvetően azzal jellemezzük, hogy **egyetlen mikroutasításban hány elemi művelet (mikroművelet) írható elő egyidejűleg** – ez a szám **1-től néhány százig** terjedhet.

#### Horizontális mikroprogramozás
- Az utasításfeldolgozás **lehetséges maximális párhuzamosítását** jelenti: egyetlen mikroutasítás elvben akár száz elemi mikroművelet egyidejű elvégzését is vezérelheti.
- A vezérlési mező **minden egyes bitje közvetlenül egy-egy vezérlési pontot** engedélyez vagy tilt (kódolatlan eset), vagy egymástól független funkcionális mezőkre tagolódik (kódolt horizontális eset).
- Ha egy gépi utasítás csak több lépésben hajtható végre, a mikroutasítás a következő mikroutasítás címét is tartalmazhatja.
- **Fő jellemzői:** **hosszú mikroutasítás-formátum**, minden vezérlőjel közvetlenül azonosítható, **magas fokú párhuzamosság** és **nagy végrehajtási sebesség** (nincs vagy minimális a dekódolási késleltetés).

#### Vertikális mikroprogramozás
- Az utasításfeldolgozás **maximálisan soros elvégzését** jelenti: egy mikroutasítás **csak egyetlen (vagy nagyon kis számú) elemi művelet** végrehajtását engedélyezi.
- A vezérlőinformáció **szélsőségesen kódolt**: minden mikroművelethez egy **műveleti kód (opkód)** tartozik, amelyet dekóder alakít vezérlőjelekké.
- Egy gépi utasítás végrehajtása több egymás utáni mikroutasítást igényel; a mikroprogram tartalmazhat mikroeljárásokat és mikroszubrutin-hívásokat is, így felépítése teljesen hasonlóvá válik a makroszintű gépi kódú programokhoz (az automatikus végrehajtáshoz `MPC` számláló szükséges).
- **Fő jellemzői:** **rövid mikroutasítás-formátum**, kis mikroprogramtár-szélesség, könnyebb programozhatóság, de **több ciklus és dekódolás miatt lassabb végrehajtás**.
- **Konkrét példa (IBM 370 Model 145):** 4 bájtos (32 bites) vertikális mikroutasítás:

```
+-------------------+-------------------+-------------------+-------------------+
|   Műveleti kód    |   1. operandus    |   2. operandus    |     CM címzés     |
|     (1 bájt)      |     (1 bájt)      |     (1 bájt)      |     (1 bájt)      |
+-------------------+-------------------+-------------------+-------------------+
```

  A bal oldali bájt az elvégzendő mikroművelet opkódja, a középső két bájt az operandusokat (leggyakrabban CPU-regisztereket) címzi, a jobb szélső bájt pedig a következő mikroutasítás címképzési információját hordozza.

---

### 2.4 A mikroutasítások szerkezete, a mikroprogramozott vezérlőegységek típusai és összehasonlításuk

A vezérlőinformáció kódolása és a mikroprogramtár szervezése alapján **négy alapvető mikroutasítás-szerkezetet (és vezérlőegység-típust)** különböztetünk meg:

<p align="center"><img src="figs/mikroutasitasok_szerkezete.png" width="720" alt="A négy mikroutasítás-szerkezet: horizontális, kódolt horizontális, kétszintű horizontális (nanotáras) és vertikális"><br><em>A mikroutasítások négy alapvető szerkezete és a hozzájuk tartozó vezérlőegység-típusok</em></p>

1. **Kódolatlan (tiszta) horizontális vezérlőegység:**
   - *Szerkezete:* `[ Vezérlőbitek (1 bit / vezérlési pont) | Következő mikroutasítás címe ]`.
   - *Működése:* dekódoló nélkül, közvetlenül a `CMDR` bitjei hajtják meg a vezérlési pontokat.
   - *Értékelése:* a leggyorsabb és legnagyobb párhuzamosságú megoldás, de a mikroutasítás rendkívül széles, és egy adott lépésben a bitek többsége inaktív (`0`), így rossz a tárkihasználtság.
2. **Kódolt horizontális vezérlőegység (csoportos kódolás):**
   - *Szerkezete:* `[ Kódolt mező 1 | Kódolt mező 2 | … | Kódolt mező k | Következő mikroutasítás címe ]`, mezőnként egy-egy külön **dekódolóval**.
   - *Működése:* az egymást kölcsönösen kizáró vezérlőjeleket (pl. melyik regiszter kerülhet egy közös sínre, vagy melyik műveletet végezze az ALU) külön-külön mezőkbe csoportosítják és binárisan kódolják ($N$ kizáró jelhez $\lceil \log_2(N+1) \rceil$ bit elegendő).
   - *Értékelése:* jó kompromisszum – megőrzi a különböző egységek közötti párhuzamosságot, miközben jelentősen lerövidíti a mikroutasítást; cserébe egy dekóderszintnyi késleltetés jelenik meg. A gyakorlatban ez a legelterjedtebb megoldás (ilyen pl. a Tanenbaum-féle Mic-1 is).
3. **Kétszintű horizontális (nanoprogramozott) vezérlőegység:**
   - *Szerkezete:* a felső szintű mikroprogramtár (`CM`) keskeny szavakat tárol: `[ Következő mikroutasítás címe | Nanoutasítás címe ]`; az alsó szintű **Nanotár** pedig a széles, kódolatlan `[ Vezérlőbitek ]` nanoutasításokat tartalmazza.
   - *Működése:* a `CM`-ből kiolvasott *nanoutasítás címe* megcímzi a nanotárat, amely kiadja a tényleges horizontális vezérlőbiteket.
   - *Értékelése:* akkor gazdaságos, ha egy nagy mikroprogramban ugyanazok a széles vezérlőbit-kombinációk sokszor ismétlődnek – így minden egyedi bitmintát csak egyszer kell eltárolni a nanotárban, jelentős összesített memóriamegtakarítást elérve (klasszikus példa: Motorola MC68000). Hátránya a két egymás utáni tárhozzáférésből (`CM` → `Nanotár`) adódó nagyobb késleltetés.
4. **Vertikális vezérlőegység:**
   - *Szerkezete:* `[ Műveleti kód | Operandus cím(ek) | Kiegészítő rész ]`.
   - *Működése:* egy központi dekóder értelmezi az opkódot, és lépésenként egyetlen (vagy néhány összetartozó) elemi műveletet hajt végre.
   - *Értékelése:* keskeny mikroprogramtár és egyszerű, gépi kódhoz hasonló mikroprogramozás jellemzi, viszont egy makroutasítás sok mikroutasításból áll, így a végrehajtás lassabb.

#### Összehasonlító táblázat

| Szempont | Tiszta horizontális | Kódolt horizontális | Kétszintű (nanotáras) | Vertikális |
| :--- | :--- | :--- | :--- | :--- |
| **Mikroutasítás hossza** | Nagyon hosszú (széles) | Közepes | `CM`: rövid; `Nanotár`: hosszú | Rövid (keskeny, pl. 16–32 bit) |
| **Párhuzamosság foka** | Maximális (akár ~100 jel) | Magas (mezők között párhuzamos) | Magas (a nanoutasítás szintjén) | Minimális (soros, ~1 művelet) |
| **Dekódolási igény** | Nincs | Kisebb csoportdekóderek | Indirekt nanotár-olvasás | Teljes opkód-dekódolás |
| **Egy ciklus sebessége** | Leggyorsabb | Gyors | Lassabb (2 egymás utáni tárolvasás) | Közepes (dekódolási idő) |
| **Mikroprogram hossza (lépésszám)** | Rövid (kevés ciklus / utasítás) | Rövid | Rövid | Hosszú (sok ciklus / utasítás) |
| **Tárhatékonyság** | Rossz (sok `0` bit) | Jó | Nagyon jó (ismétlődő mintáknál) | Jó (tömör kódolás) |
| **Mikroprogramozás nehézsége** | Nehéz, hardverközeli | Közepes | Közepes–bonyolult | Könnyű, assembly-szerű |

---

### 2.5 A mikroutasítás hosszát meghatározó tényezők

A mikroutasítás teljes szóhosszát a három alapmező – a **feltétel-kiválasztó mező**, a **címmező (címrész)** és a **vezérlőmező (vezérlőrész)** – hossza adja össze:

#### 1. A feltétel-kiválasztó mező hossza
- A tesztelhető külső feltételek és állapotjelzők számától függ ($K$ feltételhez $\lceil \log_2 K \rceil$ bit szükséges).
- Ez a mező eleve **rövid** (jellemzően néhány bit), így a mikroutasítás összhosszát **nem tudjuk rajta keresztül jelentősen csökkenteni**.

#### 2. A címmező (címrész) hosszát meghatározó tényezők és csökkentési módszerei

A mikroprogramtár (`CM`) kapacitása (szavainak száma, $2^m$) szabja meg egy teljes cím bitszámát ($m$ bit), a címrész tényleges hossza azonban a választott címképzési technikától függ:

- **Explicit következő cím(ek) tárolása:** ugrási mikroutasításnál elvileg két lehetséges következő cím is megadható (igaz és hamis ág). Előnye, hogy nem kell időt fordítani címgenerálásra, hátránya viszont a nagyon széles mikroutasítás és a pazarlóan kihasználatlan `CM`-tér.
- **`MPC` (mikroprogram-számláló) alkalmazása:** mivel a `CM`-ből kizárólag utasításokat kell lehívni, a szekvenciálisan következő mikroutasítás címmezőjét az ugró utasítások kivételével kiküszöbölhetjük az `MPC` automatikus növelésével (új gépi utasításnál a belépési címet az `IR`-beli opkód adja).
- **A címrész többcélú (megosztott) kihasználása jelzőbittel:** a mikroprogramokban viszonylag kevés az ugró mikroutasítás, így fix ugrásicím-mező esetén a bitek többsége kihasználatlan maradna. Ezért ugyanazt a bitmezőt ugrás hiányában **vezérlési célokra** hasznosítják, egy mellette álló **jelzőbit** pedig megadja, hogy a mező éppen *ugrási címet* vagy *vezérlőjeleket* tartalmaz-e.
- **Részleges címzés (csak az alacsony helyiértékű címbitek tárolása):** `CM`-tér takarítható meg, ha a mikroutasításban nem a teljes címet, hanem csak néhány alsó bitjét rögzítik. Hátránya, hogy az ugró utasítás mozgásterét egy szűk régióra (aktuális lapra) korlátozza, ami megnehezítheti egyes mikroprogramok megírását.
- **Kétféle mikroutasítás-formátum bevezetése:**
  - *általános (műveleti) mikroutasítás:* csak a vezérlőmezőket tartalmazza (hosszabb vezérlőrész, ugrási cím nélkül);
  - *ugrási mikroutasítás:* csak az opkódot/feltételt és az ugrási címet tartalmazza (rövid).
- **Direkt címregiszter-módosítás:** a feltételváltozók közvetlenül módosítják az `MPC` egyes bitjeit, részben vagy teljesen kiváltva az ugrási cím mezőt.

<p align="center"><img src="figs/cimresz_megvalositas.png" width="440" alt="A címrész megvalósítása: külön ugrási cím mező, illetve jelzőbittel vezérlőjellel megosztott mező és MPC"><br><em>A címrész kialakítása: felül külön ugrási cím mezővel, középen jelzőbittel megosztott ugrási cím / vezérlőjel mezővel, alul az MPC-vel címzett mikroprogramtár</em></p>

#### 3. A vezérlőmező (vezérlőrész) hosszát meghatározó tényezők

A mikroutasítás hosszát legnagyobb mértékben a vezérlőrész szabja meg, amelyet három fő tényező határoz meg:
1. **A vezérlési pontok száma** a processzor adatútjában és külső buszillesztőiben (minél komplexebb a hardver, annál több vezérlőjel kell).
2. **Az egy mikroutasításban megengedett párhuzamosság foka** (az egyidejűleg specifikálható elemi műveletek száma: horizontális megközelítésnél nagy → hosszú mező; vertikálisnál kicsi → rövid mező).
3. **A vezérlőinformáció kódolási módja és a tárhierarchia:**
   - *kódolatlan* (1 bit / vezérlőpont – leghosszabb),
   - *csoportosan kódolt* (egymást kizáró vezérlőjelek bináris kódolása külön dekóderekkel – közepes hossz),
   - *teljesen kódolt / opkódos* (vertikális mikroutasítás – legrövidebb),
   - *kétszintű (nanotáras)* szervezés (a `CM`-ben a széles vezérlőszó helyett csak a rövid nanoutasítás-cím szerepel).
