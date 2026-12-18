# Betonové mosty

## BM-1 | Navrhování betonových mostů PK

### Podklady a normy
- **ČSN EN 1990** (+ příloha A2 pro mosty), **ČSN EN 1991-2** (doprava), **ČSN EN 1992-1-1 a 1992-2** (betonové mosty), ČSN EN 1997 (geotechnika), ČSN 73 6201 (prostorové uspořádání), TKP 17 a 18, ČSN EN 206 + Z (beton), ČSN EN 13670 (provádění).
- Návrhová životnost **100 let**.

### Zásady návrhu
- **Mezní stavy únosnosti:** ohyb s normálovou silou, smyk, kroucení, protlačení, únava, stabilita (štíhlé pilíře), stavy při výstavbě.
- **Mezní stavy použitelnosti:** omezení napětí, šířka trhlin, dekomprese (předpjaté), průhyby, kmitání.
  - Napětí v betonu σc ≤ **0,6 fck** v charakteristické kombinaci (prostředí XD, XF, XS – brání podélným trhlinám); ≤ **0,45 fck** v kvazistálé (jinak nelineární dotvarování).
  - Výztuž σs ≤ 0,8 fyk, předpínací výztuž σp ≤ 0,75 fpk (charakteristická kombinace).
  - Trhliny (ČSN EN 1992-2, tab. 7.101N): ŽB **wmax = 0,3 mm** (kvazistálá kombinace), předpjatý se soudržností **0,2 mm** (častá kombinace) a v agresivním prostředí (XD, XS) **dekomprese**.
- **Trvanlivost:** stupně vlivu prostředí – mostovka pod izolací XC4/XF2, římsy a části v dosahu postřiku XD3 + XF4, základy XC2 (+XA). Beton NK obvykle **C30/37 až C45/55**, římsy C30/37 XF4 s provzdušněním. Krytí cnom = cmin,dur + Δcdev (Δcdev obvykle 10 mm).
- **Robustnost:** předpjaté konstrukce zajistit proti náhlému křehkému porušení (min. betonářská výztuž, ověření při ztrátě části předpětí).
- **Detaily:** odvodnění, přístup pro prohlídky, výměna ložisek, napojení izolace, zjednodušení bednění.

### Volba konstrukce
- Rozpětí, výška nad terénem, překážka, geologie, půdorys (oblouk, šikmost), technologie výstavby, údržba, estetika a cena.
- Typicky: desky do ~20 m (předpjaté do ~35 m), trámy 20–50 m, komory 40–250 m, oblouky, zavěšené.

### Klíčové body
- σc ≤ 0,6 fck (char.) a 0,45 fck (kvazistálá); wmax 0,3 / 0,2 mm; dekomprese u předpjatých v XD.
- Trvanlivost (XD3, XF4, krytí) je u mostů stejně důležitá jako únosnost.

@otazky
Q: Jaké mezní stavy posuzuješ u betonového mostu PK?
A: MSÚ – ohyb a normálová síla, smyk, kroucení, protlačení, únava (výztuž, předpínací výztuž, beton), stabilita a účinky 2. řádu, stavy při výstavbě, mimořádné situace. MSP – omezení napětí (beton 0,6 fck char., 0,45 fck kvazistálá; výztuž 0,8 fyk; předpětí 0,75 fpk), šířka trhlin (0,3 mm ŽB, 0,2 mm předpjaté), dekomprese, průhyby a nadvýšení, kmitání.

Q: Proč se omezuje tlakové napětí v betonu na 0,6 fck a 0,45 fck?
A: 0,6 fck v charakteristické kombinaci – v prostředí XD, XF a XS brání vzniku podélných trhlin od vysokého tlaku, které urychlují degradaci. 0,45 fck v kvazistálé kombinaci – nad touto hranicí je dotvarování nelineární a přetvoření rostou neúměrně, lineární teorie dotvarování přestává platit.

Q: Jaké stupně vlivu prostředí přiřadíš částem betonového mostu?
A: Nosná konstrukce pod izolací XC4 (+XF2, příp. XD1); římsy, obrubníky a svislé plochy v dosahu postřiku solí XD3 + XF4 (provzdušněný beton); pilíře u komunikací XD3/XF4 do výšky postřiku, jinak XC4/XF1–XF3; základy XC2, případně XA podle agresivity vody a zeminy.

MC: Jakou maximální šířku trhlin doporučuje ČSN EN 1992-2 pro železobetonové mosty v kvazistálé kombinaci?
+ 0,3 mm
- 0,1 mm
- 0,4 mm
- 0,5 mm
E: ŽB 0,3 mm; předpjaté se soudržnou výztuží 0,2 mm v časté kombinaci, v XD/XS dekomprese.

MC: Mez tlakového napětí betonu v kvazistálé kombinaci, nad kterou je nutné uvažovat nelineární dotvarování, je:
+ 0,45 fck
- 0,6 fck
- 0,8 fck
- 1,0 fcd
E: 0,45 fck kvazistálá, 0,6 fck charakteristická (podélné trhliny).

## BM-2 | Navrhování betonových mostů železničních

### Specifika
- Vysoké **nahodilé zatížení** (LM71 × α, SW/0, SW/2) a **dynamické účinky** (Φ2, Φ3, případně dynamická analýza).
- Přísné **limity deformací** (ČSN EN 1990 A2): zborcení koleje, průhyb, natočení konců, svislé zrychlení mostovky (3,5 m/s² se štěrkovým ložem), komfort cestujících.
- **Únava** – velký podíl proměnného zatížení; posouzení výztuže a předpětí metodou **λ** (ČSN EN 1992-2, příl. NN) nebo spektrem.
- **Interakce kolej–most**, brzdné a rozjezdové síly do pevných ložisek.
- **Malá stavební výška** – deskové a korýtkové průřezy, zapuštěné nosníky, dolní mostovka.
- **Trvanlivost a údržba** – výměna kolejového lože, izolace pod štěrkem s ochranou, odvodnění žlabu, bludné proudy (ochrana výztuže u elektrizovaných tratí).
- Předpisy **Správy železnic** (S5, vzorové listy), TKP staveb státních drah.

### Typická řešení
- **Rámy a propustky** (malá rozpětí), **plné desky** ŽB/předpjaté, **korýtkové (vanové) průřezy** s kolejí uvnitř, **předpjaté prefabrikované nosníky** (osazení ve výluce), **trámové a komorové spojité mosty** pro estakády a VRT, **oblouky** u velkých přemostění.
- Snaha o spojité konstrukce a co nejméně ložisek; u VRT tuhé komorové průřezy.

### Klíčové body
- Železniční most = tuhost, únava, dynamika, interakce kolej–most.
- Rozhoduje často MSP (deformace, trhliny) a únava, ne MSÚ.

@otazky
Q: Čím se liší návrh železničního betonového mostu od mostu PK?
A: Vyšší nahodilé a dynamické zatížení (LM71, SW, Φ, příp. dynamická analýza), přísné limity deformací a zrychlení (EN 1990 A2), větší význam únavy (metoda λ), interakce kolej–most a velké podélné síly, malá stavební výška, kolejové lože a jeho izolace/odvodnění, bludné proudy, předpisy Správy železnic.

Q: Jak se posuzuje únava výztuže u železničních betonových mostů?
A: Zjednodušeně metodou poškození ekvivalentního rozkmitu napětí – součinitele λ (ČSN EN 1992-2, příloha NN): Δσs,equ = λs · Φ · Δσs,71 se porovná s ΔσRsk/γs,fat. Alternativně spektrem napětí a Palmgren–Minerovým pravidlem. Pro beton se ověřuje tlakové napětí při cyklickém zatížení.

MC: Jaké maximální svislé zrychlení mostovky je přípustné u železničních mostů se štěrkovým ložem?
+ 3,5 m/s²
- 0,7 m/s²
- 5,0 m/s²
- 9,81 m/s²
E: 3,5 m/s² se štěrkovým ložem (destabilizace štěrku), 5 m/s² pro pevnou jízdní dráhu.

MC: Korýtkový (vanový) průřez železničního mostu se volí hlavně kvůli:
+ malé stavební výšce
- snadnému vysouvání
- velkému rozpětí
- nízké hmotnosti
E: Kolej leží uvnitř koryta mezi hlavními nosníky, stavební výška je minimální.

## BM-3 | Lávky pro chodce a cyklisty

### Požadavky
- **Šířka** podle intenzity a druhu provozu (chodci, cyklisté, společný nebo oddělený provoz) – obvykle min. ~3,0 m pro společný provoz; u menších lávek pro pěší méně.
- **Bezbariérové užívání** (vyhl. 398/2009 Sb.) – podélný sklon max. 1:12 (8,33 %), u delších ramp odpočívadla, výhodně do 6 %.
- **Zábradlí** 1,1 m, s cyklisty 1,3 m; výplň do 120 mm.
- **Zatížení** – 5 kN/m², osamělé 10 kN, servisní vozidlo (MO-9); vítr (lehké konstrukce), náraz vozidla na lávku nad komunikací (lehké lávky jsou citlivé).
- **Dynamika** – frekvence a zrychlení (EN 1990 A2), u štíhlých lávek tlumiče (TMD).
- **Estetika** – lávka je často dominantou; architektonická soutěž.

### Konstrukční typy
- Deskové a trámové (ŽB, předpjaté, prefabrikované), **komorové**, **obloukové**, **zavěšené**, **visuté**, **předpjatý pás** (stress ribbon), kombinace pás + oblouk.
- Materiály: předpjatý beton, **UHPC** (velmi štíhlé a trvanlivé prvky), ocel, dřevo (lepené lamelové), kompozity.
- **Prefabrikace** – rychlá montáž přes provoz (jeřáb, vysunutí, otočení).

### Specifika návrhu
- Nízká hmotnost → velký význam dynamiky, větru, montážních stavů.
- Odvodnění a protiskluzný povrch (epoxid s posypem).
- Osvětlení, přístup pro údržbu, ochrana proti vandalismu.
- Lávky z předpjatého pásu a zavěšené: ochrana nosných kabelů proti korozi a jejich kontrolovatelnost (poučení z Troji).

### Klíčové body
- Šířka ≥ 3 m pro společný provoz, sklon ≤ 8,33 %, zábradlí 1,3 m s cyklisty.
- U lávek rozhoduje dynamika a estetika.

@otazky
Q: Jaké požadavky platí pro návrh lávky pro chodce a cyklisty?
A: Šířka podle provozu (společný provoz obvykle min. ~3 m), bezbariérovost (sklon max. 8,33 %, lépe do 6 %), zábradlí 1,1 m, s cyklisty 1,3 m, výplň max. 120 mm, zatížení chodci 5 kN/m² + 10 kN + servisní vozidlo, posouzení kmitání (frekvence, zrychlení), protiskluzný povrch, odvodnění, osvětlení, přístup pro údržbu, estetika.

Q: Jaké konstrukční typy lávek znáš?
A: Deskové, trámové, komorové (beton, ocel, dřevo), obloukové (horní i dolní mostovka), zavěšené, visuté, předpjatý pás, kombinace předpjatého pásu s obloukem, prefabrikované z UHPC.

MC: Maximální podélný sklon bezbariérové lávky je:
+ 8,33 % (1:12)
- 4 %
- 12 %
- 15 %
E: Vyhláška 398/2009 Sb. – rampy max. 1:12; doporučeno méně.

MC: Výška zábradlí lávky s provozem cyklistů je obvykle:
+ 1,30 m
- 1,00 m
- 1,10 m
- 1,80 m
E: S cyklisty 1,3 m, pouze chodci 1,1 m.

## BM-4 | Konstrukční zásady pro vyztužování železobet. mostů

### Výztuž a krytí
- Betonářská ocel **B500B** (případně B500C), průměry obvykle 10–32 mm.
- **Krytí** cnom = cmin + Δcdev; cmin = max(cmin,b; cmin,dur; 10 mm). Pro mosty (100 let) se konstrukční třída zvyšuje – např. XD3 vychází cmin,dur kolem **50–55 mm**, XC4 ~40 mm. Δcdev obvykle 10 mm (5 mm při kontrole kvality).
- Distanční podložky, dodržení krytí = hlavní předpoklad trvanlivosti.

### Konstrukční pravidla (ČSN EN 1992-1-1, kap. 8 a 9)
- **Minimální podélná výztuž:** As,min = 0,26 · fctm/fyk · bt · d ≥ 0,0013 · bt · d; **max.** 4 % Ac (mimo přesahy).
- **Minimální smyková výztuž:** ρw,min = 0,08 √fck / fyk.
- **Kotevní délky a přesahy** podle podmínek soudržnosti; přesahy stykovat vystřídaně, ne v místech max. namáhání.
- **Vzdálenosti prutů** – min. pro betonáž a zhutnění (≥ max(k1·∅; dg + 5 mm; 20 mm)), max. pro omezení trhlin (obvykle ≤ 150–200 mm u mostovek).
- **Výztuž proti trhlinám** od hydratace a omezeného přetvoření (smršťování, teplota) – povrchová výztuž, zejména u masivních prvků a dlouhých stěn (opěry, římsy).
- **Ohyby** – min. průměr trnu, aby nedošlo k rozdrcení betonu v ohybu.

### Detaily mostů
- **Mostovková deska** – hlavní výztuž příčně (u trámových) a rozdělovací podélně, výztuž nad trámy, u konzol horní výztuž kotvená.
- **Rámové rohy** – smyčky, vnitřní náběh, kotvení výztuže v rohu.
- **Ozuby a podporové oblasti** – model náhradní příhradoviny (oblasti D), závěsná výztuž.
- **Pod ložisky** – výztuž proti štěpení (příčný tah), síťky.
- **Římsy** – kotvení do NK, výztuž proti trhlinám, dilatační spáry ve vzdálenosti ~ 6–10 m (nebo s výztuží proti trhlinám).
- **Pracovní spáry** – výztuž prochází, úprava povrchu.

### Klíčové body
- Krytí (XD3 ~ 50–55 mm + Δcdev), min. a max. výztuž, rozteče.
- Oblasti D řešit náhradní příhradovinou.

@otazky
Q: Jak stanovíš krytí výztuže u mostu?
A: cnom = cmin + Δcdev, kde cmin = max(cmin,b (soudržnost, ≥ ∅); cmin,dur (podle stupně prostředí a konstrukční třídy – pro 100 let se třída zvyšuje); 10 mm) a Δcdev obvykle 10 mm. Pro XD3 tak vychází cmin,dur cca 50–55 mm. U kanálků předpětí min. průměr kanálku.

Q: Jaká jsou pravidla pro minimální a maximální výztuž ohýbaných prvků?
A: As,min = 0,26 fctm/fyk · bt · d, nejméně 0,0013 bt · d (zabránění křehkému porušení po vzniku trhliny); As,max = 4 % Ac mimo přesahy (betonáž, zhutnění). Smyková výztuž ρw,min = 0,08 √fck / fyk.

Q: Co jsou oblasti D a jak se vyztužují?
A: Oblasti diskontinuity (u podpor, ozubů, otvorů, kotev, náhlých změn průřezu, osamělých sil), kde neplatí Bernoulliho hypotéza. Navrhují se modelem náhradní příhradoviny (strut-and-tie) – tlačené betonové diagonály, tažená výztuž (táhla) řádně zakotvená, posouzení uzlů.

MC: Minimální podélná tahová výztuž podle ČSN EN 1992-1-1 je:
+ 0,26 fctm/fyk · bt · d, ale min. 0,0013 bt · d
- 0,5 % Ac
- 0,08 √fck / fyk · bw · s
- 4 % Ac
E: 0,08√fck/fyk je minimum smykové výztuže, 4 % je maximum.

MC: Proč se v římsách navrhují dilatační spáry nebo výztuž proti trhlinám?
+ Kvůli smršťování a teplotě, kterým brání spojení s nosnou konstrukcí
- Kvůli zatížení od svodidel
- Kvůli dotvarování nosné konstrukce
- Kvůli výměně ložisek
E: Římsa betonovaná později na NK má omezené smršťování → trhliny.

## BM-5 | Konstrukční zásady pro vyztužování předpjatých mostů

### Předpínací výztuž a kanálky
- Lana Y1860S7 (∅ 15,7 mm, Ap = 150 mm²), dráty, tyče.
- **Kanálky** – plastové (PE, PP, vyšší ochrana a izolace kabelu – elektricky izolovaný systém) nebo ocelové; průměr ≈ 2–2,5× plochy kabelu; **krytí kanálku** ≥ průměr kanálku (max. 80 mm) a podle prostředí; světlé vzdálenosti kanálků ≥ ∅ kanálku (vodorovně i svisle min. 40/50 mm).
- **Minimální poloměry zakřivení** podle ETA systému (řádově 3–6 m).
- **Injektáž** cementovou maltou – ochrana proti korozi a soudržnost; **odvzdušnění** ve vrcholech, kontrola zaplnění.

### Vyztužení
- **Kotevní oblasti** – štěpné (příčné tahové) síly za kotvou: spirála (součást kotvy) + třmínková mřížová výztuž, rozptylové pole (model příhradoviny), povrchové odštěpování.
- **Zakřivené kabely** – radiální síly P/R; výztuž proti **vytržení kabelu** ze stěny nebo desky (třmínky přes kanálek), pozor u kabelů ve stěnách komory a u deviátorů.
- **Deviátory a kotevní bloky** u vnějšího předpětí – silně vyztužené, přenos soustředěných sil.
- **Minimální betonářská výztuž** – omezení trhlin v tažených oblastech (při ztrátách, teplotě, v montážních stavech), **zajištění proti křehkému porušení** při ztrátě předpětí (ČSN EN 1992-1-1, 5.10.1, 6.1(109) ČSN EN 1992-2).
- **Spojkování kabelů** – spojky v pracovních spárách (max. podíl spojkovaných kabelů v jednom řezu), přídavná výztuž, ztráta u spojek.
- **Smyková výztuž** – zmenšení šířky stěny o kanálky (bw,nom), vliv předpětí na smyk (svislá složka síly).

### Trvanlivost
- Vícestupňová ochrana: beton + krytí + kanálek + injektáž, případně elektricky izolovaný systém (PL2/PL3 podle fib).
- Kotvy chránit zabetonováním a izolací, zabránit zatékání.

### Klíčové body
- Kotevní oblast = štěpné síly → spirála + mřížová výztuž.
- Zakřivení → radiální síly → výztuž proti vytržení.
- Min. výztuž proti křehkému porušení, kvalitní injektáž.

@otazky
Q: Jaké zásady platí pro vyztužení kotevních oblastí předpjatých konstrukcí?
A: Za kotvou vznikají příčné tahové (štěpné) síly a povrchové tahy. Navrhuje se spirála (podle ETA) a doplňková mřížová třmínková výztuž, rozptylová oblast se řeší modelem náhradní příhradoviny, posoudí se tlak pod kotevní deskou, dodrží se min. vzdálenosti kotev a od okraje.

Q: Proč je nutná výztuž proti vytržení kabelu?
A: Zakřivený kabel působí na beton radiálními silami P/R směrem do středu zakřivení. Pokud je kabel blízko povrchu nebo v tenké stěně/desce (zejména na vnitřní straně oblouku), může beton vytrhnout. Navrhují se třmínky/spony kotvené za kabel.

Q: Jak se zajišťuje předpjatá konstrukce proti křehkému porušení?
A: Minimální betonářskou výztuží v tažených oblastech, dimenzovanou tak, aby konstrukce při ztrátě části předpětí (porušení kabelů korozí) vykazovala trhliny a deformace (varování) dříve, než dojde ke kolapsu – ověření podle ČSN EN 1992-1-1 a 1992-2 (metoda redukovaného předpětí nebo minimální výztuže).

MC: Jaká je plocha jednoho lana Y1860S7 průměru 15,7 mm?
+ 150 mm²
- 100 mm²
- 140 mm²
- 200 mm²
E: Lano 0,62″ (15,7 mm) má Ap = 150 mm²; lano 15,2 mm má 140 mm².

MC: Co je hlavním účelem injektáže kabelových kanálků?
+ Ochrana předpínací výztuže proti korozi a zajištění soudržnosti
- Zvýšení předpínací síly
- Snížení ztrát třením
- Zvětšení tuhosti kanálku
E: Cementová malta vytváří zásadité prostředí a soudržnost.

## BM-6 | Vliv geologických podmínek na návrh

### Vliv na volbu konstrukce
- **Únosné podloží (skála, ulehlé štěrky):** možné staticky neurčité a citlivé systémy – rámy, spojité nosníky, **oblouky** (velký vodorovný tah do podloží), integrované mosty.
- **Stlačitelné podloží:** preferovat staticky určité nebo málo citlivé systémy (prosté nosníky, spojité s možností **rektifikace ložisek**), hlubinné založení, předpokládat **rozdíly sedání** v návrhu (zatěžovací stav sedání podpěr).
- **Poddolovaná území:** prosté nosníky, kyvné stojky, rektifikovatelná ložiska, lisovací místa, velké posuny; zvláštní posouzení deformací terénu.
- **Svahové deformace a sesuvy:** vyhnout se, sanace (kotvení, odvodnění), umístění podpěr mimo sesuv, hlubinné založení pod smykovou plochu.
- **Hladina podzemní vody:** vztlak, jímky, agresivita vody (XA), čerpání.
- **Krasové oblasti:** dutiny, průzkum, injektáže.

### Vliv na založení a provádění
- Plošné vs. hlubinné (piloty, podzemní stěny, studny); délka pilot do únosné vrstvy.
- Hloubka zámrzné hloubky, výmol u toků, sklon podloží.
- Zemní tlaky a stabilita svahů u opěr; násypy za opěrami – **konsolidace** (předtížení, vertikální drény, odlehčené násypy).
- Postup výstavby (dočasné podpory skruží, sedání skruže).

### Průzkum
- Rozsah dle geotechnické kategorie (ČSN EN 1997), vrty u každé podpěry, laboratorní a polní zkoušky (SPT, CPT, presiometr), hydrogeologie.

### Klíčové body
- Špatné podloží → staticky určité systémy, hlubinné založení, rektifikace.
- Oblouky a rámy jen na únosném podloží.

@otazky
Q: Jak ovlivní geologické poměry volbu nosné konstrukce mostu?
A: Na únosném a málo stlačitelném podloží lze navrhnout citlivé staticky neurčité systémy (rámy, spojité nosníky, oblouky s velkým vodorovným tahem, integrované mosty). Na stlačitelném podloží nebo poddolovaném území se volí staticky určité systémy nebo spojité s rektifikovatelnými ložisky, hlubinné založení a uvažují se rozdíly sedání. Sesuvná území se obcházejí nebo sanují.

Q: Jaká opatření navrhneš pro most na poddolovaném území?
A: Staticky určitý systém (prosté nosníky), kloubové nebo kyvné podpěry, ložiska s velkými posuny a možností rektifikace (lisovací místa, podložky), dostatečné uložení proti sesunutí, tuhé základy (rošty), sledování deformací (nivelace), spolupráce s báňským úřadem.

MC: Který statický systém je nejméně vhodný na silně stlačitelné podloží s nerovnoměrným sedáním?
+ vetknutý oblouk
- prostý nosník
- spojitý nosník s rektifikovatelnými ložisky
- řada prostých polí s kyvnými stojkami
E: Oblouk je citlivý na posuny a vyžaduje přenos velkého vodorovného tahu do podloží.

## BM-7 | Vliv stavebních stádií na návrh

### Proč stádia rozhodují
- Během výstavby se mění **statický systém** (prosté pole → spojitý nosník, vahadlo → spojitý nosník, skruž → samonosná konstrukce), **průřez** (prefabrikát → spřažený průřez), **předpětí** (postupné vnášení) a **stáří betonu**.
- Některé prvky jsou nejvíce namáhány právě **při výstavbě** (vahadlo při letmé betonáži, střídavé momenty při vysouvání, prefabrikát při betonáži desky).

### Časově závislá analýza
- Napjatost na konci výstavby závisí na postupu; **dotvarování** pak vede k **redistribuci** vnitřních sil směrem ke stavu, který by odpovídal betonáži celého systému najednou.
- Metody: krokový výpočet v čase (time-dependent analysis), přibližně součinitel stárnutí (Trost–Bažant, χ ≈ 0,8), věk betonu při zatížení, ztráty předpětí v jednotlivých fázích.
- Výsledky se kombinují se zatížením po uvedení do provozu (t0 i t∞).

### Další aspekty
- **Nadvýšení** (deformace bednění) – kompenzace průhybů od stálého zatížení, předpětí, dotvarování a deformací skruže.
- **Montážní zatížení** – bednění, vozíky, jeřáby, materiál, vítr na vahadlo, nesymetrie (EN 1991-1-6).
- **Pracovní spáry a spojkování** kabelů v místech malých momentů.
- **Teplota a hydratace** – mladý beton, omezení přetvoření, trhliny.
- Bezpečnost proti **překlopení** a stabilita v montážních stavech.

### Klíčové body
- Postup výstavby určuje rozdělení vnitřních sil; dotvarování je redistribuuje.
- Posuzuje se každý stav výstavby i konečný stav (t0, t∞).

@otazky
Q: Proč musí návrh betonového mostu respektovat stavební stádia?
A: Během výstavby se mění statický systém, průřez, stáří betonu a předpětí. Stálé zatížení působí na systémy platné v době betonáže, dotvarování pak způsobuje redistribuci vnitřních sil. Některé prvky jsou nejvíce namáhány při výstavbě (vahadla, vysouvání, prefabrikáty). Bez časově závislé analýzy by výpočet podcenil nebo chybně určil namáhání a deformace.

Q: Co je redistribuce vnitřních sil vlivem dotvarování?
A: Pokud se během výstavby změní statický systém (např. prostá pole se zespojití), dotvarování pod stálým zatížením postupně mění vnitřní síly od stavu na původním systému směrem ke stavu, který by vznikl na konečném systému. Např. nad podporami vznikají přídavné záporné momenty. Výpočet krokově v čase nebo součinitelem stárnutí.

MC: Který norma se zabývá zatížením během provádění?
+ ČSN EN 1991-1-6
- ČSN EN 1991-1-7
- ČSN EN 1991-2
- ČSN EN 1992-2
E: EN 1991-1-6 – Zatížení během provádění; 1-7 mimořádná zatížení.

MC: Nadvýšení bednění kompenzuje:
+ průhyby od stálého zatížení, předpětí, dotvarování a deformace skruže
- jen průhyb od dopravy
- pouze sedání základů
- teplotní roztažnost
E: Cílem je dosáhnout projektované nivelety po odeznění dlouhodobých deformací.

## BM-8 | Význam dotvarování a smršťování

### Definice
- **Smršťování** – objemová změna betonu bez zatížení: autogenní (hydratace, významné u HPC) a od vysychání. Konečná hodnota εcs obvykle **0,3–0,5 ‰**.
- **Dotvarování** – nárůst přetvoření v čase pod trvalým napětím; ε(t) = σ/Ec · (1 + φ(t,t0)). Součinitel φ∞ obvykle **1,5–3,0**.
- Závisí na: vlhkosti prostředí, náhradní tloušťce h0 = 2Ac/u, třídě betonu a cementu, **stáří při zatížení t0** (čím mladší, tím větší), složení.
- Modely: ČSN EN 1992-1-1 příl. B, fib Model Code, B3/B4 (Bažant).

### Účinky na mosty
- **Ztráty předpětí** (dlouhodobé, spolu s relaxací obvykle 10–20 %).
- **Průhyby v čase** – nárůst průhybu u předpjatých i ŽB; u letmo betonovaných mostů dlouhodobý pokles uprostřed rozpětí (historické problémy s nadměrnými průhyby velkých komorových mostů).
- **Redistribuce vnitřních sil** při změně statického systému.
- **Spřažené konstrukce** (ocel–beton, beton–beton): rozdílné smršťování a dotvarování → vnitřní napětí, přerozdělení mezi části průřezu, primární a sekundární účinky.
- **Posuny ložisek a závěrů** (zkracování NK), přídavné síly do pilířů u rámů a integrovaných mostů.
- **Trhliny** od omezeného smršťování (římsy, stěny betonované na starší základ).
- Kladný vliv: **relaxace napětí** od vynucených deformací (sedání, teplotní gradient).

### Opatření
- Vhodná receptura (méně cementu, vhodné kamenivo), ošetřování, pozdější zatížení, nadvýšení, rezervy v předpětí a v posunech, postup betonáže (betonování po polích, smršťovací pásy).

### Klíčové body
- εcs 0,3–0,5 ‰, φ 1,5–3.
- Důsledky: ztráty předpětí, průhyby, redistribuce, posuny, trhliny, napětí ve spřažených průřezech.

@otazky
Q: Na čem závisí dotvarování betonu?
A: Na relativní vlhkosti prostředí, náhradní tloušťce průřezu h0 = 2Ac/u, třídě (pevnosti) betonu a typu cementu, stáří betonu při zatížení (mladý beton dotvaruje víc), úrovni napětí (nad 0,45 fck nelineární), složení betonu (množství pasty, kamenivo), teplotě.

Q: Jaké důsledky má dotvarování a smršťování u předpjatých mostů?
A: Dlouhodobé ztráty předpětí, nárůst průhybů (nutné nadvýšení), redistribuce momentů při změně statického systému, zkracování konstrukce → posuny ložisek a závěrů, přídavné síly do pilířů a rámů, napětí ve spřažených průřezech, trhliny od omezeného smršťování; naopak relaxace vynucených napětí.

Q: Co je součinitel stárnutí a k čemu se používá?
A: Součinitel χ (Trost–Bažant, obvykle 0,8) zohledňuje, že napětí od dotvarování narůstá postupně, takže dotvaruje méně než napětí vnesené najednou. Používá se v metodě efektivního modulu se stárnutím (AAEM) pro přibližný výpočet redistribuce a ztrát: Ec,adj = Ec / (1 + χφ).

MC: Typická konečná hodnota součinitele dotvarování φ∞ pro mostní beton je:
+ 1,5 až 3,0
- 0,1 až 0,5
- 5 až 8
- 10 až 15
E: Závisí na vlhkosti, h0 a stáří při zatížení.

MC: Dotvarování je větší, pokud je beton zatížen:
+ v mladém věku
- ve starším věku
- při nízkém napětí
- v prostředí s vysokou vlhkostí
E: Mladý beton a suché prostředí zvětšují dotvarování.

## BM-9 | Účinky předpětí

### Druhy předpětí
- **Předem předpjatý** beton – lana napnutá na dráze před betonáží, přenos soudržností (prefabrikáty).
- **Dodatečně předpjatý** – kabely v kanálcích, napínání po zatvrdnutí, kotvení kotvami; se soudržností (injektáž) nebo bez soudržnosti.
- **Vnitřní / vnější** (externí kabely mimo průřez, v komoře přes deviátory – kontrolovatelné, vyměnitelné).
- **Centrické, excentrické, plné / částečné / omezené** předpětí.

### Účinky
- **Ekvivalentní zatížení** – kabel působí na beton kotevními silami a radiálními silami v zakřivení: u parabolického kabelu se vzepětím e rovnoměrné zatížení **q = 8·P·e / L²**, u zalomení osamělá síla.
- **Primární moment** M1 = P · e (staticky určité).
- **Sekundární (parazitní) moment** – ve staticky neurčitých konstrukcích předpětí vyvolá reakce v podporách → sekundární moment (lineární mezi podporami); celkový M = M1 + M2. Kabel **konkordantní** = sekundární moment nulový.
- **Tlaková čára** (čára výslednice) – poloha výslednice tlaku v průřezu.
- Smyk: svislá složka síly v kabelu snižuje posouvající sílu.

### Ztráty předpětí
- **Okamžité:** tření v kanálku (μ, úhlový součinitel k – nezáměrné zakřivení), pokluz v kotvě (vtažení klínků, 4–6 mm), pružné přetvoření betonu (postupné napínání), u předem předpjatých relaxace do přenosu a teplota při ošetřování.
- **Dlouhodobé:** smršťování, dotvarování, relaxace oceli (nízkorelaxační lana třída 2).
- Celkem typicky **20–30 %** počáteční síly; P(x) = P0 · e^(−μ(θ + kx)).

### Klíčové body
- q = 8Pe/L²; M = M1 + M2 (sekundární u staticky neurčitých).
- Ztráty: tření, pokluz, pružné přetvoření; smršťování, dotvarování, relaxace.

@otazky
Q: Co je sekundární (parazitní) moment od předpětí?
A: Ve staticky neurčité konstrukci předpětí (ekvivalentní zatížení) vyvolá reakce v nadbytečných podporách, které způsobí přídavný moment – sekundární. Mezi podporami je lineární. Celkový moment = primární (P·e) + sekundární. Pokud je kabel konkordantní, sekundární moment je nulový. Při posouzení MSÚ se sekundární účinky uvažují jako ostatní zatížení.

Q: Vyjmenuj ztráty předpětí.
A: Okamžité: tření v kanálku (zakřivení a nezáměrné odchylky), pokluz v kotvě, pružné přetvoření betonu při postupném napínání; u předem předpjatých relaxace a teplota do přenosu. Dlouhodobé: smršťování, dotvarování, relaxace předpínací výztuže. Celkově obvykle 20–30 %.

Q: Jaké je ekvivalentní zatížení od parabolického kabelu?
A: Rovnoměrné příčné zatížení q = 8 P e / L² (e = vzepětí paraboly mezi koncovými body) působící proti zakřivení, plus kotevní síly na koncích (normálová síla P, příp. svislá složka a moment, není-li kabel v těžišti).

Q: Jaké jsou výhody vnějšího předpětí?
A: Kabely jsou kontrolovatelné a vyměnitelné, lze je dopnout, menší tření (jen v deviátorech), tenčí stěny bez kanálků, snadnější betonáž; vhodné i pro zesilování. Nevýhody: menší excentricita, nesoudržnost (nižší únosnost v MSÚ), nutnost deviátorů a kotevních bloků, ochrana proti požáru a vandalismu.

MC: Ekvivalentní rovnoměrné zatížení od parabolického kabelu se vzepětím e na rozpětí L je:
+ 8Pe/L²
- 4Pe/L²
- Pe/L
- 8Pe/L
E: Z rovnováhy: M = qL²/8 = Pe → q = 8Pe/L².

MC: Která ztráta předpětí patří mezi dlouhodobé?
+ relaxace předpínací výztuže
- pokluz v kotvě
- tření v kanálku
- pružné přetvoření při napínání
E: Dlouhodobé: smršťování, dotvarování, relaxace.

MC: Kabel, který ve staticky neurčité konstrukci nevyvolá sekundární moment, se nazývá:
+ konkordantní
- excentrický
- vnější
- nesoudržný
E: Konkordantní kabel – jeho tlaková čára splývá s polohou kabelu.

## BM-10 | Deskové mosty, tvar, působení, uložení, vyztužování

### Tvar a použití
- **Plná deska** – ŽB rozpětí do cca **15–20 m**, předpjatá do **25–35 m** (spojitá); tloušťka orientačně **L/15–L/20** (ŽB), **L/22–L/30** (předpjatá).
- **Deska s vylehčením** (dutiny – trouby, polystyren) – pro větší rozpětí a tloušťky, snižuje vlastní tíhu.
- **Trámová deska / žebrová** – přechod k trámovým mostům.
- **Deska z prefabrikovaných nosníků** spřažených monolitickou deskou.
- **Rámové deskové mosty** a integrované.
- Výhody: jednoduché bednění a vyztužení, malá stavební výška, dobrá tuhost v kroucení, příčné roznášení, odolnost; nevýhody: velká vlastní tíha.

### Působení
- Deska působí **ve dvou směrech** – podélně jako nosník, příčně roznáší soustředěná zatížení (kola). Analýza MKP deskou (ortotropní/izotropní), u šikmých desek nerovnoměrné rozdělení.
- **Šikmé desky:** hlavní momenty se stáčejí kolmo k podporám, v tupém rohu velké reakce a záporné momenty, v ostrém rohu zvedání; zvýšené kroucení.
- **Uložení na ložiska** – bodové podepření vyvolává lokální špičky momentů a smyku (protlačení) nad ložisky, nutné **nad ložisky** výztuž a posouzení protlačení. Liniové uložení (na úložný práh) jen u malých mostů.

### Vyztužení
- **Hlavní podélná výztuž** dole v poli a nahoře nad podporami (spojité), **příčná** výztuž (roznášení, kroucení, příčný ohyb nad ložisky), **okraje** desky (třmínky – volný okraj, kroucení), výztuž proti protlačení nad ložisky, **v tupých rozích** horní výztuž, u šikmých desek výztuž rovnoběžně s okrajem nebo kolmo na podpory.
- U předpjatých desek kabely ploché (plochá kotva, 4–5 lan), rovnoměrně po šířce, příčné předpětí u širokých desek.

### Klíčové body
- Plná deska: ŽB do ~20 m, předpjatá do ~35 m; h ≈ L/15–L/30.
- Šikmost: tupý roh = velká reakce, ostrý roh = zvedání.
- Nad ložisky protlačení a příčný ohyb.

@otazky
Q: Jaké jsou výhody a nevýhody deskových mostů a pro jaká rozpětí se používají?
A: Výhody: jednoduché bednění a vyztužení, malá stavební výška, příčné roznášení, torzní tuhost, rychlá výstavba, trvanlivost. Nevýhody: velká vlastní tíha, a proto omezené rozpětí – ŽB do ~15–20 m, předpjaté do ~25–35 m; s vylehčením i více.

Q: Jak působí šikmá deska a jak se vyztužuje?
A: Hlavní momenty se stáčejí kolmo k podporám (nejkratší cesta zatížení), reakce v tupém rohu jsou velké, v ostrém rohu může dojít ke zvedání, vznikají kroutící momenty. Vyztužuje se hlavní výztuží ve směru kolmém k podporám nebo rovnoběžně s volnými okraji, příčnou výztuží rovnoběžně s podporami, horní výztuží v tupých rozích, zesílenou okrajovou výztuží a třmínky, posoudí se ložiska na zvedání.

MC: Orientační tloušťka plné ŽB desky prostého pole je:
+ L/15 až L/20
- L/5 až L/8
- L/40 až L/50
- L/60
E: Předpjaté desky lze navrhnout štíhlejší (L/22–L/30).

MC: V šikmé desce vznikají největší reakce v:
+ tupém rohu
- ostrém rohu
- středu podpory
- polovině rozpětí
E: V ostrém rohu naopak hrozí zvedání.

## BM-11 | Trámové mosty, tvar, působení, uložení, vyztužování

### Tvary průřezu
- **T a II průřez** (dvoutrám, vícetrám) – monolitické trámy rozpětí **20–40 m** (předpjaté), prefabrikované nosníky do ~40 m.
- **Komorový průřez** (jedno- i vícekomorový) – vysoká torzní tuhost, velká rozpětí **40–250 m** (letmá betonáž, vysouvání, výsuvná skruž), vhodný do oblouků; prostor pro vnější předpětí a sítě.
- Výška: konstantní trám **L/15–L/20**, konstantní komora **L/17–L/25**; proměnná výška (letmá betonáž) nad podporou **L/16–L/18**, v poli **L/40–L/50**.
- **Konzoly** desky mostovky 2–4 m (i více s příčným předpětím nebo vzpěrami).

### Působení
- Podélně jako nosník (prostý, spojitý, Gerberův – dnes ne), příčně mostovka jako deska mezi trámy/stěnami a konzola.
- **Příčné roznášení** – příčníky nad podporami (u komor diafragmata), mezilehlé příčníky dnes jen výjimečně; příčné roznášení řešit roštem nebo MKP.
- **Smykové ochabnutí** (shear lag) – nerovnoměrné rozdělení normálového napětí v širokých deskách → **spolupůsobící šířka** beff.
- **Kroucení** – u komorových průřezů Bredtův tok, deformace průřezu (distorze) – zajištěno příčníky/diafragmaty.
- Teplota – nerovnoměrné oteplení (lineární + nelineární složka).

### Uložení
- Typicky 2 ložiska na podpoře (u komor pod stěnami), u úzkých komor jedno ložisko + kroucení přes příčník na opěrách; ložiskový plán s pevným bodem.
- **Monolitické spojení** s pilíři (rámy) u vysokých pilířů.

### Vyztužení
- Podélná výztuž (min. a proti trhlinám), **třmínky** (smyk + kroucení), **příčná výztuž desky** (horní a dolní, konzoly), **náběhy** mezi deskou a stěnou, výztuž podporových příčníků (oblast D, ložiska), výztuž kotevních oblastí, výztuž proti vytržení kabelů ve stěnách.

### Klíčové body
- T/II do ~40 m, komory 40–250 m.
- Spolupůsobící šířka, kroucení, příčníky nad podporami.

@otazky
Q: Porovnej trámový (T/II) a komorový průřez mostu.
A: T/II: jednodušší bednění a výroba (i prefabrikace), menší rozpětí (do ~40 m), menší torzní tuhost, vhodné pro přímé mosty. Komorový: vysoká torzní tuhost, vhodný do oblouků a pro velká rozpětí (40–250 m), proměnná výška, prostor pro vnější předpětí a sítě, umožňuje letmou betonáž a vysouvání; složitější bednění.

Q: Co je smykové ochabnutí a jak se zohledňuje?
A: V širokých pásnicích (deskách) se smykovou deformací normálové napětí směrem od stěny zmenšuje. Zohledňuje se zavedením spolupůsobící šířky beff (ČSN EN 1992-1-1, 5.3.2.1), která závisí na vzdálenosti nulových momentů, nebo přímo MKP skořepinovým modelem.

Q: Jaké orientační výšky volíš u trámových a komorových mostů?
A: Konstantní trám L/15–L/20, konstantní komora L/17–L/25; proměnná výška u letmé betonáže: nad podporou L/16–L/18, uprostřed pole L/40–L/50.

MC: Pro velké rozpětí v půdorysném oblouku je nejvhodnější průřez:
+ komorový
- dvoutrám
- plná deska
- prefabrikované nosníky T
E: Komora má vysokou torzní tuhost.

MC: Spolupůsobící šířka desky zohledňuje:
+ smykové ochabnutí v pásnici
- dotvarování
- únavu výztuže
- trhliny ve stěně
E: Shear lag – nerovnoměrné rozdělení napětí v širokých pásnicích.

## BM-12 | Obloukové mosty, tvar, působení, uložení, vyztužování

### Tvar a uspořádání
- **Vzepětí** f/L obvykle **1/2 až 1/10**; čím menší vzepětí, tím větší vodorovný tah H = M0/f.
- **Tvar osy** blízký **tlakové čáře** stálého zatížení: parabola (rovnoměrné zatížení), řetězovka/ zvýšená parabola u kleneb se zásypem.
- **Horní mostovka** – oblouk pod mostovkou, mostovka na stojkách (pro hluboká údolí, skalní podloží).
- **Dolní mostovka** – oblouk nad mostovkou, vodorovný tah zachytí mostovka jako **táhlo** (bowstring, Langerův, **síťový oblouk** se šikmými závěsy) – vhodné při omezené stavební výšce a špatném podloží.
- **Mezilehlá mostovka**.
- **Statický systém:** vetknutý (nejtužší, citlivý na posuny), dvoukloubový, trojkloubový (staticky určitý, necitlivý na sedání); klenba vs. oblouk se stojkami.

### Působení
- Převážně **tlak**; ohyb vzniká od nesymetrického zatížení (doprava na polovině), teploty, smršťování a dotvarování (zkrácení oblouku), posunu podpor.
- **Stabilita** – vzpěr v rovině (nesymetrický tvar) a z roviny (ztužení, spojení oblouků), účinky 2. řádu, imperfekce.
- Vodorovné síly do podloží → vhodné **únosné skalní podloží** (u horní mostovky).
- Spolupůsobení oblouku a mostovky (tuhá mostovka + štíhlý oblouk – Maillart).

### Výstavba
- Pevná skruž (menší rozpětí), **letmá betonáž s dočasným zavěšením** (pylony, kabely), sklápění polovin oblouku, prefabrikace segmentů, ocelová nosná konstrukce zabetonovaná (Melan).

### Vyztužení
- Podélná výztuž u obou povrchů (střídavé momenty), třmínky proti vybočení tlačených prutů, výztuž v patkách a v napojení stojek, u oblouků s táhlem předpětí táhla.

### Klíčové body
- f/L 1/2–1/10, tvar podle tlakové čáry; H = M0/f.
- Horní mostovka = únosné podloží; dolní mostovka (táhlo) = špatné podloží / malá stavební výška.
- Stabilita a účinky 2. řádu.

@otazky
Q: Jak působí obloukový most a čím je ovlivněn tvar oblouku?
A: Zatížení se přenáší převážně tlakem do patek, kde vzniká svislá reakce a vodorovný tah H = M0/f. Tvar se volí podle tlakové čáry stálého zatížení (parabola, řetězovka), aby od stálého zatížení vznikal minimální ohyb. Ohyb vzniká od nesymetrického nahodilého zatížení, teploty, zkrácení oblouku (smršťování, dotvarování) a posunů patek. Rozhoduje stabilita (vzpěr v rovině a z roviny).

Q: Kdy zvolíš oblouk s dolní mostovkou (táhlem)?
A: Při omezené stavební výšce (např. přes řeku s požadovanou plavební výškou) a při nevhodném podloží, které nepřenese vodorovný tah – ten zachytí mostovka jako táhlo (bowstring, síťový oblouk). Do podpor se pak přenášejí převážně svislé reakce.

Q: Jaké jsou technologie výstavby betonových oblouků?
A: Pevná skruž (menší rozpětí, nízko nad terénem), letmá betonáž s dočasným zavěšením na pomocné pylony a kabely, sklápění dvou polovin oblouku betonovaných ve svislé poloze, prefabrikované segmenty, ztracené ocelové jádro (Melanova soustava).

MC: Vodorovný tah oblouku při stejném zatížení a rozpětí roste, když:
+ zmenšíme vzepětí
- zvětšíme vzepětí
- změníme vetknutí na dvoukloubový systém
- zvětšíme průřez oblouku
E: H = M0/f – menší f → větší H.

MC: Který obloukový systém je staticky určitý a necitlivý na sedání podpor?
+ trojkloubový
- vetknutý
- dvoukloubový
- vetknutý s táhlem
E: Trojkloubový oblouk je staticky určitý.

## BM-13 | Přehled technologií výstavby, všeobecný přehled

### Technologie
| Technologie | Typické rozpětí pole | Vhodné pro |
|---|---|---|
| Pevná skruž | do ~40–50 m | nízko nad terénem, nepravidelný tvar |
| Výsuvná skruž (MSS) | 30–60 m | mnoho stejných polí, estakády |
| Vysouvání (ILM) | 30–60 m (s pomocnými podporami víc) | přímá nebo kruhová trasa, konstantní průřez, překážky pod mostem |
| Letmá betonáž | 60–250 m | velká rozpětí, vysoké pilíře, údolí, řeky |
| Podélná prefabrikace (nosníky) | 15–40 m | rychlost, provoz pod mostem |
| Segmenty (příčná prefabrikace) | 30–150 m | dlouhé estakády, rychlost |
| Zavěšené / obloukové s letmou montáží | 100 m a více | velké překážky |
| Otáčení, sklápění, přesuny celku | – | minimalizace výluk, překážky |

### Kritéria volby
- Rozpětí a počet polí (opakovatelnost → mechanizované technologie), výška nad terénem, překážka (provoz, voda), půdorysný a výškový průběh, geologie (pro podpory skruže), čas a dostupnost technologie, cena, vliv na provoz, životní prostředí.

### Klíčové body
- Technologie určuje statický systém, předpětí i průřez – volí se už v koncepci.
- Pevná skruž < výsuvná skruž ≈ vysouvání < letmá betonáž (rozpětí).

@otazky
Q: Jaké technologie výstavby betonových mostů znáš a pro jaká rozpětí?
A: Pevná skruž (do ~40–50 m, nízko nad terénem), výsuvná skruž (30–60 m, opakující se pole), vysouvání (30–60 m, konstantní průřez, přímka nebo kružnice), letmá betonáž (60–250 m), podélná prefabrikace nosníků (15–40 m), segmentová výstavba (30–150 m), zavěšené a obloukové konstrukce, speciální technologie (otáčení, sklápění, přesun celku).

Q: Podle čeho volíš technologii výstavby?
A: Rozpětí a počet polí, výška nad terénem, druh překážky (provoz, tok), geometrie trasy (oblouk, sklon), geologie, termíny a omezení provozu, opakovatelnost, dostupnost zařízení, ekonomika, životní prostředí. Technologie ovlivňuje statický systém, průřez a předpětí, proto se volí v koncepci.

MC: Která technologie je nejvhodnější pro rozpětí 150 m přes hluboké údolí?
+ letmá betonáž
- pevná skruž
- výsuvná skruž
- podélná prefabrikace
E: Letmá betonáž je hospodárná pro rozpětí 60–250 m a nevyžaduje podpěry v údolí.

MC: Vysouvání mostu vyžaduje:
+ konstantní průřez a trasu v přímce nebo kružnici
- proměnnou výšku průřezu
- trasu s proměnnou křivostí (klotoida)
- rozpětí nad 150 m
E: NK se posouvá po stálých kluzných ložiskách, geometrie musí být neměnná.

## BM-14 | Pevné skruže

### Druhy
- **Celoplošné podpěrné lešení** (stojkové, věžové, trubkové) – nízké mosty, rovný terén.
- **Skruž s nosníky** (ocelové plnostěnné nebo příhradové nosníky na věžích/podpěrách) – přemostění komunikací, toků, výška nad terénem.
- **Kombinované**, s provizorními podporami a mostními provizorii.
- Konstrukce: základy (patky, panely), stojky/věže, spouštěcí zařízení (šroubové hlavice, klíny, písková spouštědla), podélné a příčné nosníky, bednění.

### Návrh a posouzení
- **ČSN EN 12812** Podpěrné konstrukce (třídy návrhu A, B1, B2), ČSN EN 1991-1-6 (zatížení při provádění).
- Zatížení: **čerstvý beton** (vč. přetížení při betonáži – hromadění), bednění, výztuž, pracovníci a zařízení, **vítr**, **vodorovné síly** (imperfekce – min. vodorovná síla), **teplota**, voda a led u toků, náraz vozidel u provozu pod skruží.
- **Stabilita** stojek a věží, ztužení, únosnost podloží a **sedání** základů skruže.
- **Deformace skruže** – pružné přetvoření, stlačení spojů, sedání → **nadvýšení** bednění.

### Provádění
- **Postup betonáže** – aby deformace skruže nevyvolaly trhliny v již betonovaném betonu (betonovat od místa max. průhybu, nebo celé pole najednou, pracovní spáry).
- **Odbedňování / spouštění** skruže postupně a symetricky, až po dosažení pevnosti a vnesení předpětí (u předpjatých se konstrukce při předepnutí sama nadzdvihne).
- Ochrana provozu pod skruží (ochranné sítě, svodidla, průjezdní profil).

### Klíčové body
- ČSN EN 12812; posouzení stability, sedání základů, nadvýšení.
- Spouštění až po předepnutí a dosažení pevnosti.

@otazky
Q: Jaká zatížení a posouzení se uvažují u pevné skruže?
A: Zatížení: vlastní tíha skruže a bednění, čerstvý beton (vč. hromadění a dynamiky betonáže), výztuž, pracovníci a zařízení, vítr, vodorovná náhradní síla od imperfekcí, teplota, voda/led, náraz vozidel. Posouzení: únosnost a stabilita prvků (vzpěr stojek, klopení nosníků), ztužení, únosnost a sedání podloží, deformace a nadvýšení – podle ČSN EN 12812 a ČSN EN 1991-1-6.

Q: Proč a jak se volí postup betonáže na pevné skruži?
A: Skruž se při betonáži deformuje; pokud by již ztuhlý beton byl namáhán dalšími deformacemi, vznikly by trhliny. Betonuje se proto plynule celé pole, nebo postupně od míst největšího průhybu k podporám, s pracovními spárami v místech malého namáhání, případně se skruž předtíží.

MC: Která norma platí pro podpěrné konstrukce (skruže)?
+ ČSN EN 12812
- ČSN EN 1337
- ČSN EN 13670
- ČSN EN 1090-2
E: ČSN EN 12812 Podpěrné konstrukce – Požadavky na provedení a obecný návrh.

MC: Kdy se u předpjatého mostu spouští skruž?
+ po dosažení požadované pevnosti betonu a vnesení předpětí
- ihned po betonáži
- před napínáním kabelů
- až po pokládce vozovky
E: Předpětím se NK nadzdvihne a převezme vlastní tíhu.

## BM-15 | Výsuvné skruže

### Princip
- **Výsuvná skruž (MSS – movable scaffolding system)** – samonosná ocelová konstrukce, která nese bednění jednoho pole a po betonáži a předepnutí se **přesune do dalšího pole**.
- **Dolní skruž** – pod NK, opírá se o konzoly na pilířích nebo o zárodek; **horní skruž** – nad NK, bednění zavěšeno na táhlech (výhodná při nízké výšce nad terénem nebo překážce dole).
- Rozpětí typicky **30–60 m**, takt **1 pole za 1–2 týdny**.

### Statické a konstrukční zásady
- **Pracovní spára** ve vzdálenosti cca **0,2 L za podporou** (blízko nulového momentu od stálého zatížení), převislý konec (konzola) z předchozího pole.
- **Spojkování kabelů** v pracovní spáře (spojky), část kabelů průběžná – omezení podílu spojkovaných kabelů v jednom průřezu.
- Systém se během výstavby mění z konzoly na spojitý nosník → **časově závislá analýza**, redistribuce.
- **Deformace skruže** (velké průhyby ocelové konstrukce) – nadvýšení, regulace, posouzení napětí v mladém betonu na konzole předchozího pole.
- Průřez obvykle **T, dvoutrám nebo komora** s konstantní výškou; směrové oblouky možné (skruž se natáčí).

### Výhody a nevýhody
- + nezávislost na terénu pod mostem, vysoká produktivita, opakování, kvalita.
- − vysoké pořizovací náklady (vyplatí se pro dlouhé estakády, cca od 300–500 m), omezení geometrie, velká hmotnost skruže.

### Klíčové body
- Pole po poli, spára 0,2 L, spojkování kabelů.
- Dolní vs. horní skruž.

@otazky
Q: Popiš technologii výstavby na výsuvné skruži.
A: Samonosná ocelová skruž (dolní nebo horní) nese bednění jednoho pole. Betonuje se pole po poli s pracovní spárou cca 0,2 L za podporou, kde je moment od stálého zatížení malý. Po dosažení pevnosti se předepne (spojkování kabelů), skruž se spustí a přesune do dalšího pole. Takt 1–2 týdny, rozpětí 30–60 m.

Q: Proč je pracovní spára u výsuvné skruže umístěna asi 0,2 L za podporou?
A: V tomto místě je ohybový moment od stálého zatížení spojitého nosníku přibližně nulový, spára je méně namáhaná a přesah (konzola) nad podporou zároveň umožňuje zakotvit/spojkovat kabely a navázat další pole.

MC: Výsuvná skruž se ekonomicky vyplatí zejména pro:
+ dlouhé estakády s mnoha stejnými poli
- jednopolové mosty
- mosty s rozpětím nad 150 m
- obloukové mosty
E: Vysoké pořizovací náklady se rozpočítají na mnoho polí.

MC: Horní výsuvná skruž se volí, když:
+ pod mostem je nízká výška nebo překážka, která brání umístění skruže
- most má velké rozpětí nad 100 m
- je nutná proměnná výška průřezu
- pilíře jsou velmi vysoké a štíhlé
E: Bednění je zavěšeno na nosníky nad mostovkou.

## BM-16 | Vysouvání

### Princip (ILM – incremental launching method)
- Za opěrou je **výrobna (takt)**, kde se betonují úseky (segmenty) délky **15–30 m** v taktu cca **1 týden**; každý nový úsek se spojí s předchozími a celá konstrukce se **vysune** dopředu lisy (tlačné nebo tažné zařízení) po **kluzných ložiskách** (PTFE desky vkládané pod NK).
- Na čele **vysouvací nos** – lehká ocelová konstrukce délky cca **0,6–0,7 L**, snižuje konzolový moment čela.
- Vhodné rozpětí **30–60 m**, s pomocnými podporami i více.

### Podmínky
- **Konstantní průřez** (výška, tvar) a **geometrie** – přímka, kružnice (konstantní poloměr), konstantní sklon nebo svislý oblouk s konstantním poloměrem.
- Rovné spodní plochy pro kluzná ložiska, přesnost bednění.

### Statika
- Každý průřez prochází během vysouvání **polem i podporou** → střídavé momenty **±M**; proto **centrické (vysouvací) předpětí** (přímé kabely nahoře i dole) a po dokončení **doplňkové (spojitostní) předpětí** podle konečného systému.
- Posouzení stavů vysouvání: konzola s nosem, sedání pomocných podpor (rozdíl výšky kluzných ložisek – citlivost na vynucené deformace), lokální namáhání stěn nad kluznými ložisky, **vodorovné síly** (tření, sklon → brzdění/zachycení u klesajícího vysouvání), boční vedení.
- Pilíře musí přenést vodorovné síly od tření při vysouvání.

### Výhody / nevýhody
- + nezávislé na terénu, výroba na jednom místě (kvalita, počasí), malé investice do zařízení, vhodné nad provozem a vodou.
- − omezení geometrie a průřezu, vyšší spotřeba předpětí, omezené rozpětí.

### Klíčové body
- Výrobna + lisy + kluzná ložiska + nos (0,6 L).
- Centrické předpětí kvůli střídavým momentům, pak doplňkové.
- Geometrie: přímka nebo kružnice, konstantní průřez.

@otazky
Q: Popiš technologii vysouvání a její podmínky.
A: Za opěrou ve výrobně se betonují úseky 15–30 m, spojují se s předchozími a celá konstrukce se po týdnech vysouvá lisy po kluzných ložiskách (PTFE) přes pilíře, na čele s ocelovým vysouvacím nosem (~0,6 L). Podmínky: konstantní průřez, trasa v přímce nebo kružnici (konstantní křivost), konstantní sklon nebo svislý oblouk s konstantním poloměrem, rozpětí cca 30–60 m.

Q: Proč se při vysouvání používá centrické předpětí?
A: Každý průřez během vysouvání prochází postupně polem i podporou, takže namáhání mění znaménko (kladné i záporné momenty). Centrické předpětí (přímé kabely u horního i dolního povrchu) vytvoří rovnoměrný tlak schopný přenést oba typy momentů. Po vysunutí se doplní spojitostní předpětí pro konečný stav.

Q: K čemu slouží vysouvací nos?
A: Lehký ocelový nos na čele konstrukce zkracuje délku těžké betonové konzoly před dosažením další podpory, a tím snižuje záporný moment nad poslední podporou během vysouvání.

MC: Délka vysouvacího nosu je obvykle přibližně:
+ 0,6–0,7 rozpětí pole
- 0,1 rozpětí
- 1,5 rozpětí
- 2 rozpětí
E: Optimum je kolem 0,6–0,7 L.

MC: Která trasa je pro vysouvání nevhodná?
+ přechodnice (klotoida) s proměnnou křivostí
- přímka
- kružnice s konstantním poloměrem
- přímka s konstantním podélným sklonem
E: Vysouvaná konstrukce musí mít konstantní křivost.

## BM-17 | Letmé betonování

### Princip
- Z pilíře (zárodku) se symetricky na obě strany betonují **lamely délky 3–5 m** v **betonážních vozících**; vzniká **vahadlo**. Takt cca 1 lamela (pár) za **týden**.
- Po dosažení pevnosti se lamela předepne **horními (konzolovými) kabely**, vozík se posune.
- Vahadla se spojí **uzavírací (spojovací) lamelou** uprostřed pole; poté se vnesou **spojitostní kabely** (dolní, případně vnější).
- Krajní pole se dobetonují na skruži nebo jako nesymetrická vahadla.
- Rozpětí **60–250 m**, obvykle **proměnná výška** komorového průřezu.

### Statické zásady
- **Stabilita vahadla** – nesymetrie (o jednu lamelu napřed, pád vozíku, vítr, rozdíl hmotnosti) → **dočasné vetknutí** zárodku do pilíře (předpjaté tyče, dočasné podpory) nebo monolitické spojení (rám).
- **Změna systému** z vahadel na spojitý nosník → redistribuce dotvarováním (nárůst kladných momentů v poli, nutné dostatečné spojitostní předpětí).
- **Nadvýšení** – geometrická kontrola každé lamely (průhyby od vlastní tíhy, předpětí, dotvarování, deformace vozíku) – **geodetické sledování**, korekce nivelety.
- Uzavírací lamela betonovat za **stálé teploty** (ráno), vahadla spojit ocelovým zámkem.
- Historicky problém **nadměrných dlouhodobých průhybů** – podcenění dotvarování a ztrát; dnes rezervní kabelové kanálky (možnost doplnit vnější předpětí).

### Klíčové body
- Lamely 3–5 m, vozíky, horní kabely, spojení, dolní kabely.
- Stabilita vahadla, nadvýšení a geodetická kontrola, redistribuce dotvarováním.

@otazky
Q: Popiš postup letmé betonáže.
A: Na pilíři se vybetonuje zárodek (dočasně vetknutý do pilíře), na něm se osadí betonážní vozíky. Symetricky se betonují lamely 3–5 m, po dosažení pevnosti se předepnou horními kabely a vozíky se posunou. Vznikají vahadla, která se uprostřed pole spojí uzavírací lamelou (za stálé teploty, zámek), poté se vnese spojitostní předpětí. Krajní úseky na skruži. Průběžně se geodeticky sleduje a koriguje niveleta (nadvýšení).

Q: Jaké jsou kritické stavy při letmé betonáži?
A: Stabilita a překlopení vahadla při nesymetrickém zatížení (lamela napřed, pád vozíku, vítr) – nutné dočasné vetknutí; namáhání průřezu u pilíře (maximální záporný moment), mladý beton při napínání, změna systému po spojení a redistribuce dotvarováním, správné nadvýšení a dlouhodobé průhyby.

MC: Typická délka lamely při letmé betonáži je:
+ 3–5 m
- 0,5–1 m
- 10–15 m
- 25–30 m
E: Omezeno únosností vozíku a hmotností lamely.

MC: Které kabely se vnášejí postupně při betonáži lamel?
+ horní (konzolové) kabely
- dolní spojitostní kabely
- vnější kabely po dokončení
- příčné kabely desky na závěr
E: Vahadlo je namáháno záporným momentem → kabely nahoře.

## BM-18 | Podélná prefabrikace pro PK

### Princip
- Prefabrikované **předem předpjaté nosníky** (průřez T, I, obrácené T, U, deskové nosníky) délky obvykle do **~40 m** (hmotnost až desítky tun, omezení dopravou a jeřáby) se osadí na podpěry a **spřáhnou monolitickou deskou**.
- **Zespojitění** – nad podporami monolitický příčník + výztuž v desce → spojitost pro zatížení působící po zespojitění (ostatní stálé, doprava).
- Alternativně dodatečně předpjaté prefabrikáty (segmenty nosníku) nebo celé prefabrikované desky.

### Návrh
- **Stádia:** prefabrikát nese vlastní tíhu a čerstvou desku (prostý nosník), spřažený průřez nese ostatní stálé a dopravu; spojitost jen pro zatížení po zespojitění.
- **Rozdílné smršťování a dotvarování** prefabrikátu a desky (rozdílné stáří) → vnitřní napětí, kladné momenty nad podporami od dotvarování předpětí (možné trhliny na dolním líci nad podporou – výztuž v příčníku).
- Smyková spára mezi nosníkem a deskou (ČSN EN 1992-1-1, 6.2.5).
- Příčné roznášení – rošt nebo MKP.
- Převýšení (vzepětí) prefabrikátů od předpětí se liší → vyrovnání tloušťkou desky.
- Uložení: elastomerová ložiska pod každým nosníkem nebo integrované řešení.

### Výhody / nevýhody
- + rychlost, minimum skruží, nezávislost na provozu pod mostem, kvalita výroby v prefě, malá stavební výška.
- − doprava a montáž (těžké jeřáby), mnoho ložisek, spáry, menší flexibilita tvaru, trvanlivost styků, omezená rozpětí.

### Klíčové body
- Předem předpjaté nosníky + spřažená deska + zespojitění nad podporami.
- Rozdílné smršťování/dotvarování; smyková spára.

@otazky
Q: Popiš most z prefabrikovaných předpjatých nosníků a jeho působení.
A: Předem předpjaté prefabrikované nosníky (T, I, U) se osadí na podpory jako prosté nosníky, nesou vlastní tíhu a čerstvý beton desky. Po zatvrdnutí desky a vybetonování příčníků nad podporami vznikne spřažená spojitá konstrukce, která nese ostatní stálé zatížení a dopravu. Řeší se smyková spára, rozdílné smršťování a dotvarování, spojitostní výztuž nad podporami a příčné roznášení.

Q: Jaké jsou výhody a nevýhody podélné prefabrikace?
A: Výhody: rychlá výstavba, bez skruží, minimální omezení provozu pod mostem, kvalitní výroba, malá stavební výška. Nevýhody: omezená délka a hmotnost prvků (doprava, jeřáby), mnoho ložisek a spár, menší architektonická volnost, nutnost řešit spojitost a trvanlivost styků, omezení rozpětí cca do 40 m.

MC: Spojitost prefabrikovaných nosníků se obvykle zajišťuje:
+ monolitickým příčníkem a výztuží v desce nad podporami
- dodatečným předpětím celé délky mostu
- ocelovými spojkami na dolních pásech
- lepenou spárou
E: Spojitost platí jen pro zatížení po zespojitění.

## BM-19 | Podélná prefabrikace pro železniční mosty

### Specifika
- Výstavba **ve výlukách** (omezený čas) → rychlá montáž celých prvků (jeřáb, odsun/zasun, výměna NK).
- **Malá stavební výška** – nosníky s kolejí uvnitř, **korýtkové (vanové) průřezy**, obrácené T s deskou mezi nosníky.
- **Velké zatížení a tuhost** – omezení průhybu, zrychlení, únava, dekomprese.
- **Kolejové lože** průběžné, izolace a odvodnění vany.

### Typická řešení
- **Prefabrikované předpjaté nosníky** (T, obrácené T, komorové) spřažené monolitickou deskou; spojitost přes podpory (zespojitění) nebo prostá pole.
- **Prefabrikované celé NK** pro jednu kolej (komorový nebo korýtkový nosník) – osazení jeřábem, minimální práce na místě.
- **Monolitická deska se zabetonovanými ocelovými nosníky** (spřažené ocel–beton, rychlá výstavba, malá stavební výška) – historicky časté u SŽ.
- **Prefabrikované rámy a propustky** (krabicové, rámové díly) – malá rozpětí, montáž ve výluce.
- Postup: provizorní mostní konstrukce (provizoria) pro převedení koleje, výstavba pod provozem.

### Zásady
- Hmotnost prvku vs. kapacita jeřábů (železniční jeřáby, autojeřáby), přepravní rozměry.
- Únava předpínací výztuže a betonu.
- Ochrana proti bludným proudům.
- Dilatace a interakce kolej–most; vzorové listy SŽ.

### Klíčové body
- Výluky → rychlá montáž celých prvků.
- Malá stavební výška → korýtkové průřezy.

@otazky
Q: Jaká jsou specifika podélné prefabrikace u železničních mostů?
A: Montáž ve výlukách (rychlost, celé prvky jeřábem), malá stavební výška (korýtkové průřezy, obrácené T), vysoké zatížení, tuhost a únava, kolejové lože s izolací a odvodněním, ochrana proti bludným proudům, hmotnost a přepravitelnost prvků, použití mostních provizorií pro převedení provozu.

MC: Proč se u železničních mostů používají korýtkové prefabrikované průřezy?
+ Kolej je uvnitř koryta, takže stavební výška je malá
- Jsou nejlehčí
- Umožňují rozpětí přes 100 m
- Nepotřebují izolaci
E: Hlavní nosníky tvoří boční stěny koryta, kolejové lože leží na dolní desce.

## BM-20 | Segmentové konstrukce

### Princip
- **Příčná prefabrikace** – NK (obvykle komorová) je rozdělena na **segmenty délky 2,5–4 m** (podle hmotnosti a dopravy), vyrobené ve výrobně a smontované na místě a **předepnuté**.
- **Výroba „na dotyk" (match casting)** – každý segment se betonuje proti předchozímu → přesná shoda spár; metoda **short line** (pevná forma, segmenty se přesouvají) nebo **long line** (celé pole na dlouhém loži).
- **Spáry** – lepené epoxidem nebo suché, vždy s **ozuby (smykové klíny)** pro přenos smyku.

### Montáž
- **Letmá montáž** (balanced cantilever) – vahadla z pilíře, segmenty zvedány jeřábem nebo montážním vozíkem; dočasné předpětí tyčemi.
- **Pole po poli (span-by-span)** – segmenty celého pole zavěšeny na montážní příhradové konstrukci, pak předepnuty (vnější kabely).
- Postupné vysouvání segmentů, kombinace.

### Předpětí
- **Vnitřní** kabely (letmá montáž), **vnější** kabely v komoře přes **deviátory** (span-by-span) – kontrolovatelné, vyměnitelné.
- Spáry bez průběžné výztuže → v MSP požadovat **plný tlak** ve spáře (dekomprese); únosnost spáry ve smyku přes ozuby.

### Výhody / nevýhody
- + rychlost montáže, kvalita prefabrikace, dokončené dotvarování a smršťování segmentů (starší beton), nezávislost na počasí a terénu.
- − investice do výrobny a zařízení (vyplatí se u dlouhých staveb), trvanlivost spár (zatékání, koroze kabelů u suchých spár), přesnost geometrie.

### Klíčové body
- Segmenty 2,5–4 m, match casting, epoxid/suché spáry s ozuby.
- Letmá montáž vs. pole po poli; vnější předpětí.
- Spára bez výztuže → požadavek plného tlaku.

@otazky
Q: Co je segmentová výstavba a jak se vyrábějí segmenty?
A: NK je rozdělena na příčné segmenty 2,5–4 m, které se vyrábějí ve výrobně metodou betonáže na dotyk (match casting) – každý segment proti předchozímu, takže spáry přesně lícují. Systém short line (pevná forma) nebo long line (dlouhé lože). Na stavbě se segmenty montují letmo nebo pole po poli a spojí předpětím; spáry lepené epoxidem nebo suché s ozuby.

Q: Jaký je rozdíl mezi letmou montáží a montáží pole po poli?
A: Letmá montáž – segmenty se symetricky připojují k vahadlu z pilíře, každý se dočasně přitáhne a předepne vnitřními konzolovými kabely; pro větší rozpětí (do ~150 m). Pole po poli – segmenty celého pole se zavěsí na montážní příhradu, srovnají, lepí a pole se předepne najednou (často vnějšími kabely); pro estakády s rozpětími 30–50 m, velmi rychlé.

MC: K čemu slouží ozuby ve spárách segmentů?
+ k přenosu posouvající síly a vzájemnému vedení segmentů
- k odvodnění spáry
- ke kotvení předpínacích kabelů
- k uložení ložisek
E: Smykové klíny přenášejí smyk, protože přes spáru nevede betonářská výztuž.

MC: Proč se ve spárách segmentových konstrukcí požaduje v MSP plný tlak?
+ Přes spáru neprochází betonářská výztuž, otevření spáry by umožnilo zatékání a ztrátu únosnosti
- Kvůli únavě epoxidu
- Kvůli dotvarování segmentů
- Kvůli teplotní roztažnosti
E: Bez výztuže by se spára otevřela a voda by se dostala ke kabelům.

## BM-21 | Zavěšené a visuté mosty

### Zavěšené mosty
- Mostovka podepřena **šikmými závěsy** kotvenými do **pylonů**; mostovka je **tlačená** (vodorovná složka závěsů) a ohýbaná mezi závěsy.
- **Uspořádání závěsů:** vějíř (všechny do vrcholu pylonu), harfa (rovnoběžné), polovějíř (nejčastější); v příčném řezu jedna rovina (osová, vyžaduje torzně tuhou komoru) nebo dvě roviny (okrajové).
- **Pylony:** tvaru A, H, obrácené Y, jeden sloup; jeden pylon (asymetrický most) nebo dva.
- **Rozpětí:** zhruba **150–1100 m**, betonová mostovka do cca 500 m.
- **Extradosed** mosty – nízké pylony (cca L/8–L/12), kombinace s komorovým předpjatým nosníkem, závěsy jako vnější předpětí (menší rozkmit napětí).
- **Závěsy:** paralelní lana (sedmidrátová, pozinkovaná, voskovaná, v HDPE plášti), kotvení na mostovce a v pylonu, **únava**, výměnitelnost jednotlivých lan, napínání a **rektifikace** sil.
- **Kmitání závěsů** (déšť + vítr, vírové buzení, parametrické buzení) → tlumiče u kotev, spirálový povrch HDPE, propojovací lana.
- **Výstavba:** letmá výstavba mostovky z pylonu se současným napínáním závěsů; geometrická kontrola.

### Visuté mosty
- **Nosné kabely** (paralelní dráty) parabolického tvaru přes pylony, **kotvené do kotevních bloků** (gravitačních nebo do skály); mostovka zavěšena na **svislých závěsech**.
- Největší rozpětí (nad 1000 m – přes 2000 m); mostovka slouží jako ztužující nosník (aerodynamická stabilita – Tacoma).
- **Samokotvené** visuté mosty – kabely kotvené do mostovky (tlačená), menší rozpětí, lávky.
- Visuté lávky (pěší).

### Klíčové body
- Zavěšený: šikmé závěsy, mostovka tlačená, vějíř/harfa/polovějíř, extradosed.
- Visutý: parabolický nosný kabel, svislé závěsy, kotevní bloky.
- Únava a kmitání závěsů, aerodynamika.

@otazky
Q: Jaký je rozdíl mezi zavěšeným a visutým mostem?
A: Zavěšený most: mostovka je přímo podepřena šikmými závěsy kotvenými do pylonu, mostovka je tlačená vodorovnými složkami sil v závěsech, systém je samokotvený, tuhý, staví se letmo. Visutý most: hlavní nosné kabely parabolického tvaru vedou přes pylony a jsou kotveny v kotevních blocích, mostovka visí na svislých závěsech, je poddajnější, pro největší rozpětí.

Q: Jaká uspořádání závěsů zavěšených mostů znáš?
A: Vějířové (závěsy se sbíhají do vrcholu pylonu – nejúčinnější, ale složité kotvení), harfové (rovnoběžné – estetické, větší ohyb pylonu), polovějířové (kompromis, nejčastější). Příčně: jedna osová rovina (torzně tuhá komora) nebo dvě okrajové roviny.

Q: Co je extradosed most?
A: Přechod mezi trámovým předpjatým a zavěšeným mostem – nízké pylony (cca L/8–L/12), závěsy s malým sklonem fungují jako vnější předpětí vyvedené nad mostovku, mostovka je relativně tuhá (komora). Výhodou je menší rozkmit napětí v závěsech (únava), proto vyšší dovolené napětí než u klasických závěsů.

MC: Ve kterém prvku zavěšeného mostu vzniká velká tlaková normálová síla?
+ v mostovce
- v závěsech
- v kotevních blocích
- v nosném kabelu
E: Vodorovné složky závěsů tlačí mostovku směrem k pylonu.

MC: Visutý most přenáší tah nosných kabelů do:
+ kotevních bloků (případně do mostovky u samokotvených)
- pylonů jako vodorovnou sílu
- mostovky vždy
- ložisek na opěrách
E: Klasický visutý most má gravitační kotevní bloky.

## BM-22 | Předpjatý pás

### Princip
- **Předpjatý pás (stress ribbon)** – tenký betonový pás (deska tl. cca 0,25–0,4 m), nesený **nosnými kabely** napnutými mezi opěrami s malým **průvěsem** (cca **L/50–L/60**); po zmonolitnění a předepnutí se pás chová jako předpjatá „visutá deska".
- Pás z **prefabrikovaných segmentů** zavěšených na nosných kabelech, spáry zmonolitněny, poté dopnuty předpínací kabely.
- Velmi štíhlé a elegantní lávky (a vzácně silniční mosty); české prvenství – **J. Stráský** (Brno, Praha-Troja 1984, lávky v USA).

### Působení
- Vodorovná síla **H = q·L² / (8·f)** – při malém průvěsu velmi velká → **masivní opěry kotvené do skály nebo zemními kotvami**.
- Pás přenáší tah (nosné kabely) a ohyb v oblastech u opěr (velké momenty – sedla, „saddle").
- Tuhost dána **předpětím** a geometrií; vícepolové s mezilehlými sedly na pilířích.
- Varianty: **pás podepřený obloukem**, zavěšený pás.
- **Dynamika** – nízké frekvence, citlivost na chodce a vítr, tlumení.
- **Teplota** mění průvěs a sílu H.

### Rizika a údržba
- **Koroze nosných a předpínacích kabelů** v místech nedokonalé ochrany (spáry, sedla, kotvy) → zřícení trojské lávky (2017). Nutná kvalitní injektáž, izolace, odvodnění, kontrolovatelnost a monitoring.

### Klíčové body
- Průvěs ~L/50, H = qL²/(8f) → velké síly do kotev opěr.
- Prefabrikované segmenty na nosných kabelech + předpětí.
- Kritická je ochrana kabelů proti korozi.

@otazky
Q: Popiš konstrukci a působení předpjatého pásu.
A: Tenký betonový pás (často z prefabrikovaných segmentů) zavěšený na nosných kabelech s malým průvěsem (~L/50) mezi opěrami; po zmonolitnění se pás předepne. Působí jako visutá předpjatá deska – zatížení přenáší tahem do opěr, vodorovná síla H = qL²/(8f) je velmi velká a vyžaduje masivní, kotvené opěry. U opěr a sedel vznikají velké ohybové momenty, tuhost zvyšuje předpětí. Citlivý na dynamiku, teplotu a korozi kabelů.

Q: Jaká poučení plynou ze zřícení lávky v Praze-Tróji?
A: Kritická je trvalá ochrana nosných a předpínacích kabelů proti korozi (kvalitní injektáž, utěsnění spár, odvodnění, izolace), kontrolovatelnost kritických míst, podrobné prohlídky a diagnostika, případně monitoring; při podezření na korozi včas omezit provoz.

MC: Vodorovná síla v předpjatém pásu při rovnoměrném zatížení q, rozpětí L a průvěsu f je:
+ qL²/(8f)
- qL/(2f)
- qL²/f
- 8qf/L²
E: Stejně jako u lana – H = M0/f.

MC: Typický průvěs předpjatého pásu lávky je přibližně:
+ L/50–L/60
- L/5–L/10
- L/10–L/20
- L/200
E: Malý průvěs kvůli sklonu chodníku → velká vodorovná síla.

## BM-23 | Spřažené konstrukce beton-beton

### Princip
- Průřez složený z **prefabrikované části** (nosník, filigránová deska, prefa skořepina) a **monolitické části** (deska, nadbetonávka) spojených tak, že po zatvrdnutí působí jako **jeden průřez**.
- Uplatnění: prefabrikované nosníky + deska mostovky, ztracené bednění (filigránové desky), zesilování nadbetonávkou.

### Smyková spára (ČSN EN 1992-1-1, 6.2.5)
- vRdi = **c·fctd + μ·σn + ρ·fyd·(μ·sin α + cos α)** ≤ 0,5·ν·fcd.
- Povrch spáry: **velmi hladký** (c = 0,025–0,10; μ = 0,5), **hladký** (0,20; 0,6), **drsný** (0,40; 0,7 – drsnost min. 3 mm), **ozubený** (0,50; 0,9).
- Spojovací výztuž (třmínky z prefabrikátu), u dynamického a únavového zatížení redukce součinitele c na polovinu.
- Příprava spáry: zdrsnění, očištění, navlhčení.

### Návrh po stádiích
1. Prefabrikát nese vlastní tíhu + čerstvý beton desky (+ montážní zatížení).
2. Spřažený průřez nese ostatní stálé a nahodilé zatížení.
- Napětí se sčítají podle stádií (prefabrikát již napjat).
- **Rozdílné smršťování a dotvarování** (deska mladší, smršťuje víc) → vnitřní napětí, tah v desce, ohyb, přerozdělení předpětí; u spojitých ve staticky neurčité konstrukci i sekundární účinky.
- Rozdílné moduly pružnosti (různé třídy betonu) – ideální průřez.

### Klíčové body
- vRdi = c·fctd + μ·σn + ρ fyd(μ sin α + cos α).
- Stádia: prefabrikát sám → spřažený průřez.
- Rozdílné smršťování/dotvarování → vnitřní napětí.

@otazky
Q: Jak se posuzuje smyková spára mezi betony různého stáří?
A: Podle ČSN EN 1992-1-1, čl. 6.2.5: vEdi ≤ vRdi = c·fctd + μ·σn + ρ·fyd·(μ sin α + cos α) ≤ 0,5νfcd. Součinitele c a μ podle úpravy povrchu (velmi hladký, hladký, drsný, ozubený), σn je normálové napětí kolmo ke spáře (tlak), ρ stupeň vyztužení spáry. Při únavě/dynamice se c redukuje na polovinu.

Q: Jaké problémy přináší rozdílné stáří betonů ve spřaženém průřezu?
A: Mladší monolitická deska se více smršťuje a dotvaruje než starší prefabrikát. Protože jsou spojeny, vznikají vnitřní napětí (tah v desce, tlak v prefabrikátu), ohyb průřezu, ve staticky neurčitých konstrukcích sekundární účinky (např. kladné momenty nad podporami), riziko trhlin v desce.

MC: Jaké součinitele c a μ platí pro drsný povrch spáry podle ČSN EN 1992-1-1?
+ c = 0,40; μ = 0,7
- c = 0,20; μ = 0,6
- c = 0,50; μ = 0,9
- c = 0,025; μ = 0,5
E: Drsný (min. 3 mm drsnost): 0,40 / 0,7; ozubený 0,50 / 0,9; hladký 0,20 / 0,6.

## BM-24 | Přesypané konstrukce, klenby

### Přesypané konstrukce
- NK je pod **zásypem (přesypávkou)**, zatížení od dopravy se roznáší zeminou; NK spolupůsobí se zeminou (interakce konstrukce–zemina).
- Typy: **rámy a propustky** (monolitické, prefabrikované krabicové), **klenby a oblouky** (prefabrikované oblouky), **trouby** (betonové), **ocelové konstrukce z vlnitých plechů** (flexibilní – únosnost vzniká spolupůsobením se zhutněným zásypem), ekodukty.
- Výhody: **bez ložisek a závěrů**, jednoduchá izolace, malá údržba, tlumení dynamiky, trvanlivost.
- Návrh: zemní tlaky (klidový až zvýšený), přitížení zásypem, **roznášení zatížení dopravy** zeminou (ČSN EN 1991-2 – roznášení 2:1 ve zemině / 30°), interakce (u flexibilních konstrukcí zásadní), min. výška přesypávky, vztlak, hydraulika u propustků.
- **Provádění:** **symetrické zasypávání a hutnění po vrstvách** (rozdíl výšky zásypu po stranách omezen), kontrola deformací (zejména ocelové vlnité), propustný a hutnitelný zásyp, izolace rubu a drenáž.
- **Propustky** – minimální světlost kvůli čištění a prohlídkám, šikmost, čela, opevnění vtoku a výtoku, migrační prostupnost.

### Klenby
- Historické kamenné a cihelné klenby – působení tlakem, tlaková čára v jádru průřezu, zásyp a nadezdívka spolupůsobí a stabilizují.
- **Poruchy:** zatékání a vyplavování malty, mráz, podélné trhliny (odtržení čel), posuny opěr, vegetace, vybočení čelních zdí.
- **Rekonstrukce:** výměna zásypu a **nová izolace rubu**, injektáž zdiva, přespárování, **ŽB spřažená skořepina nad klenbou** (roznášecí deska, zesílení), stříkaný beton z podhledu (ztráta vzhledu), kotvení čelních zdí, nové římsy s konzolami pro rozšíření.
- Posouzení: metoda tlakové čáry, mezní analýza (mechanismus kloubů), MKP s nelineárním zdivem.

### Klíčové body
- Přesypané: bez ložisek a závěrů, interakce se zeminou, symetrické hutnění.
- Klenby: tlak, sanace izolací rubu, injektáží a ŽB skořepinou.

@otazky
Q: Jaké výhody mají přesypané konstrukce a na co dbát při jejich návrhu a provádění?
A: Výhody: bez ložisek a mostních závěrů, malá údržba, jednoduchá izolace, tlumení dynamických účinků, trvanlivost, často nižší cena. Návrh: interakce konstrukce se zeminou, zemní tlaky, roznášení dopravy zásypem, minimální výška přesypávky, vztlak a hydraulika. Provádění: symetrické zasypávání a hutnění po vrstvách, kvalitní zásypový materiál, drenáž a izolace, kontrola deformací (zejména ocelových vlnitých konstrukcí).

Q: Jak se rekonstruuje kamenná klenba?
A: Odstraní se zásyp, provede se sanace zdiva (injektáž, přespárování, výměna poškozených kamenů), nad klenbou se může vybetonovat spřažená ŽB skořepina nebo roznášecí deska, nová izolace rubu s drenáží, nový zásyp, kotvení čelních zdí, nové římsy (případně rozšíření konzolami), odvodnění. Posouzení metodou tlakové čáry nebo mezní analýzou.

MC: Únosnost ocelové konstrukce z vlnitého plechu pod zásypem je zásadně závislá na:
+ kvalitě a zhutnění zásypu kolem konstrukce
- tloušťce vozovky
- délce konstrukce
- třídě betonu základu
E: Flexibilní konstrukce spolupůsobí se zeminou.

MC: Při zasypávání rámové přesypané konstrukce je nutné:
+ zasypávat a hutnit symetricky po vrstvách
- nejprve zasypat jednu stranu celou
- hutnit těžkým válcem přímo na stropní desce bez krytí
- zasypat až po pokládce vozovky
E: Nesymetrický zásyp vyvolá nepředpokládaný ohyb a posun.

## BM-25 | Integrované konstrukce

### Definice
- **Integrovaný most** – NK je **monoliticky spojena s opěrami (a pilíři)**, bez ložisek a mostních závěrů.
- **Semi-integrovaný** – ložiska na pilířích nebo opěry s ložisky, ale bez závěrů (NK přechází do přechodové desky); případně závěrná zídka spojená s NK.
- Celková délka obvykle **do cca 60–100 m** (podle podloží, šikmosti a klimatu), u nás podle TP pro integrované mosty.

### Výhody
- Odpadá údržba a výměna **ložisek a závěrů** (nejčastější zdroje poruch), lepší **trvanlivost** (žádné zatékání ze závěrů), robustnost a seizmická odolnost, nižší náklady životního cyklu, rychlejší výstavba, estetika.

### Nevýhody a návrh
- **Teplotní dilatace, smršťování a dotvarování** NK jsou bráněny → vnitřní síly v NK i opěrách, **cyklický zemní tlak** za opěrami (nárůst k pasivnímu – „ratcheting"), sedání a dutiny v zásypu.
- Nutná **interakce konstrukce–zemina** (pružiny, nelineární modely), horní a dolní mez tuhosti zeminy.
- **Poddajné založení** opěr – jedna řada pilot (natáčení), štíhlé opěry, aby dilatace nevyvolaly velké síly.
- **Přechodová deska** – přenáší posuny na vozovku, nutné řešit konec přechodové desky (trhliny ve vozovce).
- Šikmost zvyšuje natáčení v půdorysu.
- Výstavba: postup betonáže a zasypávání, smršťování mladého betonu.

### Klíčové body
- Bez ložisek a závěrů → nízká údržba.
- Dilatace bráněny → interakce se zeminou, cyklický zemní tlak, poddajné založení.
- Délka obvykle do ~60–100 m.

@otazky
Q: Co jsou integrované mosty a jaké mají výhody a nevýhody?
A: Mosty, jejichž NK je monoliticky spojena s opěrami (a pilíři), bez ložisek a mostních závěrů. Výhody: odpadá údržba a výměna ložisek a závěrů, lepší trvanlivost (nezatéká), robustnost, nižší náklady životního cyklu. Nevýhody: omezená délka, složitější analýza (interakce se zeminou, teplota, smršťování, dotvarování), cyklický zemní tlak, nároky na poddajné založení a přechodovou oblast.

Q: Jak se modeluje interakce integrovaného mostu se zeminou?
A: Zemina za opěrami a kolem pilot se nahradí pružinami (lineárními nebo nelineárními, závislými na posunu), s uvážením horní a dolní meze tuhosti, protože nelze přesně určit. Uvažuje se klidový až zvýšený tlak a cyklický nárůst tlaku od opakovaných dilatací. Výpočet pro teplotu (oteplení/ochlazení), smršťování, dotvarování, dopravu a brzdné síly.

MC: Proč se u integrovaných mostů navrhují opěry založené na jedné řadě pilot?
+ Aby opěra byla poddajná a dilatace NK nevyvolávaly velké síly
- Aby se zvýšila únosnost v tlaku
- Kvůli rychlejší výstavbě
- Aby nebylo nutné provádět zásyp
E: Poddajné založení umožní natočení a posun opěry.

MC: Cyklický zemní tlak za opěrami integrovaného mostu vzniká vlivem:
+ opakovaných teplotních dilatací nosné konstrukce
- brzdných sil
- dotvarování základů
- hladiny podzemní vody
E: Opakované tlačení opěry do zásypu vede k postupnému nárůstu tlaku.

## BM-26 | Zesilování betonových mostů, důvody, způsoby

### Důvody
- **Zvýšení zatížitelnosti** (vyšší zatížení dopravou, přechod těžkých vozidel), změna užívání, rozšíření mostu.
- **Degradace** – koroze výztuže a předpětí, ztráty průřezu, poruchy betonu.
- **Chyby návrhu nebo provádění**, nedostatečná výztuž (smyk, kotvení), havárie (náraz, požár, povodeň).
- Změna předpisů (vyšší požadavky na únosnost, seizmicitu).

### Postup
1. Prohlídka a **diagnostika** (materiály, výztuž, předpětí, trhliny),
2. **statický přepočet** stávajícího stavu (ČSN ISO 13822, ČSN 73 6222 – zatížitelnost),
3. návrh zesílení (TP pro sanace a zesilování betonových konstrukcí), 
4. provedení s kontrolou kvality, případně **zatěžovací zkouška**.

### Způsoby
- **Zvětšení průřezu** – nadbetonávka desky (spřažení, smyková spára), přibetonování s doplněnou výztuží, **stříkaný beton**.
- **Dodatečné vnější předpětí** – kabely v komoře nebo vně průřezu přes deviátory a kotevní bloky; aktivně snižuje namáhání a průhyby.
- **Lepená výztuž** – lamely a tkaniny z **CFRP** (uhlík), ocelové lamely; vložená výztuž do drážek (NSM); ovinutí sloupů FRP (zvýšení tlakové únosnosti a duktility).
- **Změna statického systému** – zespojitění prostých polí, přidání podpor, změna uložení.
- **Snížení zatížení** – lehčí vozovka, římsy, odstranění zbytečných vrstev.
- **Doplnění smykové výztuže** – vlepované kotvy, předpjaté třmínky.
- **Sanace** – reprofilace (PCC malty), injektáž trhlin (epoxid – silová, PUR – těsnicí), **katodická ochrana**, realkalizace, extrakce chloridů, hydrofobizace a nátěry.
- **Výměna prvků** (NK, mostovky, říms).

### Zásady
- Zesílení přenáší jen přírůstek zatížení po jeho aplikaci → **odlehčení** (podepření) před zesílením zvyšuje efektivitu.
- Spolupůsobení starého a nového materiálu (soudržnost, smrštění), požární odolnost lepených systémů, ochrana proti UV a vandalismu.

### Klíčové body
- Diagnostika → přepočet → návrh → provedení → kontrola.
- Nadbetonávka, vnější předpětí, CFRP, změna systému, snížení zatížení, sanace.

@otazky
Q: Jaké jsou důvody a způsoby zesilování betonových mostů?
A: Důvody: zvýšení zatížitelnosti, změna užívání nebo rozšíření, degradace (koroze výztuže a předpětí), chyby návrhu a provedení, havárie. Způsoby: zvětšení průřezu (nadbetonávka, přibetonování, stříkaný beton), dodatečné vnější předpětí, lepená výztuž (CFRP lamely a tkaniny, ocelové lamely, NSM), ovinutí FRP, změna statického systému (zespojitění, nové podpory), snížení stálého zatížení, doplnění smykové výztuže, sanace (reprofilace, injektáž, katodická ochrana).

Q: Proč je výhodné konstrukci před zesílením odlehčit?
A: Přidaný prvek (nadbetonávka, lamela) přenáší jen zatížení vnesené po jeho připojení. Pokud se konstrukce před zesílením podepře nebo odlehčí (odstranění vozovky), zesilující prvek pak převezme i část stálého zatížení a zesílení je účinnější.

Q: Jaké jsou výhody dodatečného vnějšího předpětí při zesilování?
A: Aktivně snižuje namáhání i průhyby (uzavírá trhliny), je kontrolovatelné a dopínatelné, lze ho provést bez přerušení provozu (v komoře), relativně malá přidaná hmotnost. Nevýhody: nutnost kotevních bloků a deviátorů (zásah do stávající konstrukce), ochrana kabelů, lokální namáhání.

MC: Čím se nejčastěji lepí lamely CFRP na beton?
+ epoxidovým lepidlem
- cementovou maltou
- polyuretanovou pěnou
- asfaltovým tmelem
E: Epoxidová lepidla; pozor na požár a teplotu (Tg).

MC: Katodická ochrana výztuže se používá k:
+ zastavení koroze výztuže v betonu kontaminovaném chloridy
- zvýšení pevnosti betonu
- urychlení tvrdnutí
- zesílení na smyk
E: Výztuž se stane katodou, koroze se potlačí.
