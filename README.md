# ročníkový projekt
# Vypínače a jejich zapojení v elektroinstalaci

## 1. Úvod

Domovní elektroinstalace není jen o tom, aby „světlo svítilo“. Správně navržený a zapojený světelný okruh rozhoduje o tom, zda je ovládání pohodlné, zda kabely nejsou zbytečně drahé a hlavně zda je provoz bezpečný pro každého, kdo v domě nebo bytě žije.

V tomto školním projektu se zaměřuji na **domovní vypínače** (přesněji spínače pro světelné okruhy) a jejich zapojení. 

**Co v projektu najdeš:**
* základní pojmy, princip spínání a přehled vodičů a řazení v tabulce,
* zásady bezpečné práce s elektřinou,
* podrobný popis a postup zapojení vypínačů **č. 1, č. 5, č. 6 a č. 7** (včetně návrhů schémat),
* porovnávací tabulku všech čtyř okruhů a nejčastější chyby a mýty z praxe,
* závěr a přehled použitých zdrojů.

---

## 2. Základní informace, vodiče a značení

### Co je vypínač a jak funguje
**Vypínač** (odborně spínač) je elektrický přístroj, který mechanicky spojuje nebo rozpojuje elektrický obvod. U běžného domovního vypínače zůstává kontakt v nastavené poloze (zapnuto / vypnuto), dokud ho znovu nepřepneš.

* **Vypínač vs. tlačítko:** Vypínač drží polohu (aretuje), zatímco **tlačítko** vrací kontakt zpět do výchozí polohy hned po uvolnění (často se používá u zvonků, nebo u modernějších rozvodů s impulsním relé / chytrou jednotkou).
* **Proč spínáme fázi (`L`)?** Když je světlo vypnuté, chceme, aby na samotném svítidle (v objímce, na kontaktech) **nebylo nebezpečné napětí proti zemi**. Pokud by se spínal nulový vodič (`N`), fáze by v objímce zůstala „čekat“ i při zhasnutém světle – to je bezpečnostně špatně.

### Vodiče a značení v praxi (tabulka)

V běžných domovních světelných okruzích se v současnosti používají měděné kabely (např. `CYKY` nebo `CYKY-J` / `CYKY-O`) s průřezem žil typicky **1,5 mm²** (jištěné nejčastěji jističem B10, případně B16 podle konkrétního návrhu a normových podmínek).

| Označení / pojem | Význam a funkce | Běžná barva izolace (současné značení) | Poznámka k praxi a staršímu značení |
| :--- | :--- | :--- | :--- |
| **L** (fáze) | Živý vodič se střídavým napětím (v ČR typicky 230 V proti N/PE). Spíná se přes vypínač. | **Hnědá**, **černá** nebo **šedá** | U spínaných vodičů mezi vypínačem a světlem se často používá hnědá, černá nebo šedá (hlavně ne modrá nebo zelenožlutá). |
| **N** (neutrální vodič) | Pracovní vodič vracející proud zpět ke zdroji; vede se přímo ke svítidlu, **nespíná se** vypínačem. | **Světle modrá** | Nesmí se používat jako ochranný vodič `PE` ani jako spínaná fáze. |
| **PE** (ochranný vodič) | Ochrana před úrazem elektrickým proudem při poruše izolace (připojuje se na kovové části svítidla). | **Zelenožlutá** | **Nikdy** se nesmí spínat ani používat jako fázový nebo nulový vodič! |
| **Průřez 1,5 mm²** | Standardní průřez měděných vodičů pro světelné okruhy v domovních instalacích. | — | Volí se podle proudového zatížení, způsobu uložení a jištění. |
| **Řazení č. 1, 5, 6, 7** | Tradiční označení typů spínačů/přepínačů podle funkce kontaktů v obvodu. | — | Pomáhá rychle určit, jaký přístroj koupit a jak ho zapojit. |

---

## 3. Bezpečnost

> **Upozornění:** Práce na skutečné elektrické instalaci pod napětím nebo bez odpovídající odborné způsobilosti je nebezpečná a může způsobit těžký úraz elektrickým proudem, popáleniny nebo požár. Tento projekt slouží ke studijním účelům – na reálné rozvody smí zasahovat pouze osoba s příslušnou kvalifikací.

Základní bezpečnostní zásady, které by měly být v projektu jasně zmíněny:

1. **Práce bez napětí:** Před jakýmkoli zásahem odpoj daný okruh příslušným jističem v rozvaděči.
2. **Ověření beznapěťového stavu:** Nespoléhej jen na polohu páčky jističe – vždy ověř vhodným měřicím přístrojem / zkoušečkou (fázovka není plnohodnotný náhradní měřák pro všechny situace), že na vodičích skutečně není napětí.
3. **Zajištění proti opětovnému zapnutí:** Zajisti, aby nikdo jistič omylem nezapnul zpět (např. upozorněním ostatních, uzamčením / označením).
4. **Správné barvy a žádné improvizace:** Zelenožlutý vodič patří výhradně na `PE`, modrý na `N`. Nikdy neobcházej jištění ani ochranné vodiče.
5. **Kvalitní spoje a krytí:** Vodiče musí být správně odizolované (bez poškození mědi), pevně dotažené ve svorkách nebo řádně spojené ve svorkovnici/propojovacích svorkách a uložené v krabicích.

---

## 4. Jednotlivé vypínače a jejich zapojení


### 4.1 Jednopólový vypínač (řazení č. 1)

**Princip a použití:** Nejjednodušší vypínač s jedním spínacím kontaktem. Slouží k zapínání a vypínání **jednoho světla (nebo jedné skupiny světel) z jednoho místa** – typicky toaleta, spíž, menší místnost.

**Schéma zapojení (popis uzlů pro nákres):**
* Přívodní fáze `L` jde na jednu svorku vypínače č. 1.
* Druhá svorka vypínače č. 1 vede jako spínaná fáze na svorku `L` svítidla.
* Vodič `N` jde přímo na svítidlo, vodič `PE` na kostru/ochrannou svorku svítidla.

* <img width="1344" height="756" alt="54673629-6f4f-4ea0-b041-d5abfdfa6bbb" src="https://github.com/user-attachments/assets/a22015b1-fd19-4159-8ca9-ecf0fe74c211" />

**Postup zapojení (řazení č. 1):**
1. Přiveď napájecí vodiče (`L`, `N`, `PE`) do krabice vypínače nebo přes krabici ke svítidlu podle zvoleného rozvodu.
2. Připoj přívodní fázi `L` na vstupní svorku jednopólového vypínače.
3. Ze spínací svorky vypínače veď vodič spínané fáze ke svítidlu (na svorku určenou pro fázi).
4. Vodič `N` propoj přímo na neutrální svorku svítidla (vypínač ho nepřerušuje).
5. Ochranný vodič `PE` připoj na ochrannou svorku svítidla (a případně propojte v krabici, pokud je to součástí rozvodu).
6. *Ověření:* Při sepnutí vypínače se uzavře obvod a světlo svítí; při rozepnutí se obvod přeruší a na svítidle není fáze z vypínače.

---

### 4.2 Sériový vypínač (řazení č. 5)

**Princip a použití:** V jednom přístroji jsou dva samostatné spínací kontakty se společným přívodem. Umožňuje ovládat **dva nezávislé světelné okruhy (nebo dvě větve jednoho svítidla, např. půlku lustru) z jednoho místa** – typicky obývací pokoj, kuchyň, větší pokoj.

**Schéma zapojení (popis uzlů pro nákres):**
* Přívodní fáze `L` jde na společnou svorku sériového vypínače č. 5.
* První spínaná větev vede z prvního kontaktu ke svítidlu č. 1 (nebo 1. části svítidla).
* Druhá spínaná větev vede z druhého kontaktu ke svítidlu č. 2 (nebo 2. části svítidla).
* Vodiče `N` a `PE` jdou přímo na obě světla / obě větve.

* <img width="1344" height="756" alt="f409d665-dae9-4e9a-850f-2010b0ffb4d4" src="https://github.com/user-attachments/assets/455b3782-a03a-4eec-83da-1956bc1c7557" />

**Postup zapojení (řazení č. 5):**
1. Přiveď fázi `L` na společnou svorku sériového vypínače (často označenou jako vstup / společný kontakt).
2. Z prvního výstupního kontaktu vypínače veď vodič k prvnímu světlu (nebo první části svítidla).
3. Z druhého výstupního kontaktu vypínače veď samostatný vodič ke druhému světlu (nebo druhé části svítidla).
4. Přiveď vodič `N` přímo na obě svítidla (společný návrat proudu).
5. Přiveď vodič `PE` přímo na ochranné svorky obou svítidel.
6. *Ověření:* Každá klapka sériového vypínače spíná svůj okruh nezávisle na druhé – mohou svítit obě větve, jen jedna, nebo žádná.

---

### 4.3 Střídavý vypínač – „schodišťový“ (řazení č. 6)

**Princip a použití:** Není to obyčejný vypínač, ale **přepínač** – přepíná společný kontakt vždy mezi dvěma výstupními kontakty. Používá se pro ovládání **jednoho světla ze dvou různých míst** – typicky schodiště, dlouhá chodba, průchozí místnost (u vchodu rozsvítíš, na konci chodby zhasneš).

**Schéma zapojení (popis uzlů pro nákres):**
* Na prvním střídavém vypínači je připojená fáze `L` na společný kontakt.
* Mezi prvním a druhým střídavým vypínačem vedou **dva propojovací vodiče** mezi jejich přepínacími kontakty.
* Na druhém střídavém vypínači vede ze společného kontaktu spínaná fáze ke svítidlu.
* Vodiče `N` a `PE` jdou přímo ke svítidlu.

* <img width="1344" height="756" alt="ebc60ca9-a5d6-4d43-a1ff-585d400f2504" src="https://github.com/user-attachments/assets/0bfccef2-105e-403c-8dab-ad4807a57a92" />

**Postup zapojení (řazení č. 6):**
1. Na prvním střídavém vypínači připoj přívodní fázi `L` na společný kontakt (označený typicky šipkou / `L` / společným kontaktem).
2. Mezi prvním a druhým střídavým vypínačem natáhni dva propojovací vodiče (mezi jejich párovými kontakty).
3. Na druhém střídavém vypínači připoj vodič vedoucí ke svítidlu na jeho společný kontakt.
4. Vodič `N` veď přímo na svítidlo.
5. Vodič `PE` veď přímo na ochrannou svorku svítidla.
6. *Ověření:* Přepnutím **kteréhokoli** ze dvou střídavých vypínačů se změní stav světla (zhasnuté se rozsvítí, rozsvícené zhasne) bez ohledu na polohu druhého vypínače.

---

### 4.4 Křížový vypínač (řazení č. 7)

**Princip a použití:** Křížový vypínač má **čtyři kontakty** (dva páry), které při přepnutí prohodí (zkříží) propojení mezi dvěma páry vodičů. Nikdy nefunguje samostatně pro světlo – řadí se **vždy mezi dva střídavé vypínače**, když chceš ovládat **jedno světlo ze tří a více míst** (např. přízemí, 1. patro, podkroví).

**Schéma zapojení (popis uzlů pro nákres):**
* Krajní prvky obvodu jsou dva **střídavé vypínače (č. 6)** – na jednom je `L` na společném kontaktu, na druhém vede ze společného kontaktu vodič ke světlu.
* Mezi tyto dva střídavé vypínače se vřadí **jeden (nebo více) křížový vypínač (č. 7)** – dva vodiče přicházející z prvního střídavého vypínače jdou na vstupní pár křížového vypínače a dva vodiče odcházející ke druhému střídavému vypínači jdou z výstupního páru.
* `N` a `PE` jdou přímo ke svítidlu.

* <img width="1344" height="756" alt="579da8f6-55e6-427e-916c-464f72c9e742" src="https://github.com/user-attachments/assets/564bb28f-2b12-4d57-bfab-e979c74e9e7e" />

**Postup zapojení (řazení č. 7):**
1. Zapoj krajní dva střídavé vypínače (č. 6) stejně jako u schodišťového zapojení – na prvním fáze `L` na společný kontakt, z druhého spínaná fáze ke světlu.
2. Přeruš dva propojovací vodiče mezi střídavými vypínači v místě, kde má být další místo ovládání (3. místo).
3. Přiveď oba vodiče z prvního střídavého vypínače na jeden pár svorek křížového vypínače.
4. Přiveď oba vodiče vedoucí ke druhému střídavému vypínači na druhý pár svorek křížového vypínače (dbej na správné spárování kontaktů podle výrobce).
5. Pokud potřebuješ 4. a další místo ovládání, vlož do cesty další křížový vypínač stejným způsobem.
6. *Ověření:* Přepnutím kteréhokoli ze všech vypínačů v řadě (střídavých i křížových) se vždy změní stav světla.

---

## 5. Porovnávací tabulka vypínačů

| Řazení | Název | Počet míst ovládání | Počet ovládaných okruhů / větví | Typické použití | Hlavní zvláštnost zapojení |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **č. 1** | Jednopólový vypínač | 1 místo | 1 okruh | WC, spíž, menší místnost | Jeden spínací kontakt, nejjednodušší zapojení. |
| **č. 5** | Sériový vypínač | 1 místo | 2 okruhy / větve | Obývák, kuchyň, lustr se 2 větvemi | Společný přívod `L` a dva samostatné výstupy. |
| **č. 6** | Střídavý („schodišťový“) | 2 místa | 1 okruh | Chodba, schodiště, průchozí pokoj | Dva přepínače propojené dvěma vodiči; `L` na společném kontaktu jednoho, výstup ke světlu ze společného kontaktu druhého. |
| **č. 7** | Křížový vypínač | 3 a více míst | 1 okruh | Vícepatrové schodiště, dlouhá hala | Vkládá se **mezi** dva střídavé vypínače; kříží dva propojovací vodiče. |

---

## 6. Časté chyby a mýty v praxi

* **Mýtus: „Když vypínač vypne, na světle už nic není.“**
  * *Realita:* Záleží na tom, co je spínáno. Správně se spíná fáze (`L`). Pokud by někdo spínal vodič `N`, fáze zůstává na svítidle i po vypnutí.
* **Chyba: záměna společného kontaktu u střídavého vypínače (č. 6).**
  * *Realita:* Když se na střídavém vypínači prohodí společný kontakt s jedním z přepínacích kontaktů, okruh nebude fungovat správně (světlo třeba zůstane trvale zhasnuté nebo nebude reagovat na oba vypínače).
* **Chyba: snaha udělat schodišťové zapojení (č. 6) s obyčejným vypínačem (č. 1).**
  * *Realita:* Jednopólový vypínač nemá přepínací funkci pro dva propojovací vodiče – pro dvě místa potřebuješ dva střídavé vypínače.
* **Chyba: zapojení samotného křížového vypínače (č. 7) místo střídavých.**
  * *Realita:* Křížový vypínač je mezikus mezi dvěma střídavými vypínači; sám o sobě nenahrazuje krajní střídavé vypínače.
* **Chyba: podcenění počtu žil mezi krabicemi / vypínači.**
  * *Realita:* U složitějších zapojení (např. sériové, schodišťové nebo křížové) je potřeba si předem rozmyslet, kolik vodičů mezi jednotlivými body skutečně vede, aby nechyběla spínaná fáze nebo propojovací vodič.

---

## 7. Závěr

Téma vypínačů a jejich zapojení ukazuje, jak může na pohled jednoduchý prvek v bytě ukrývat promyšlenou logiku. Zatímco řazení č. 1 a č. 5 řeší ovládání z jednoho místa (jednoho nebo dvou okruhů), řazení č. 6 a č. 7 umožňují pohodlné ovládání jednoho světla z více míst.

Zpracování projektu na GitHubu mi pomohlo rozdělit látku do přehledných celků, srovnat jednotlivé typy do tabulek a uvědomit si, že u elektřiny platí na prvním místě **bezpečnost, správné zapojení vodičů a jasná logika obvodu**.

---

## 8. Citace a zdroje

Mým hlavním zdrojem byla AI, konkrétně Google Gemini. Pomohla mi udělat osnovu, vymyslet, co do projektu dát a co ne, připravila ilustrační obrázky schémat a celkově mi pomohla napsat text. Něco jsem samozřejmě musel upravit, protože se tam občas objevily chyby nebo nepřesnosti, ale celkově mi AI hodně pomohla.
