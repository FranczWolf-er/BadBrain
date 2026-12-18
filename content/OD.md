# Ocelové, ocelobetonové a dřevěné konstrukce

## OD-1 | Ocelové konstrukce, zásady návrhu, technologie provádění

### Zásady návrhu (ČSN EN 1993-1-1)
- **Materiál:** konstrukční oceli S235, S275, S355, S460 (EN 10025), duté profily (EN 10210, 10219), modul pružnosti **E = 210 GPa**, G = 81 GPa, ν = 0,3, ρ = 7850 kg/m³.
- **Dílčí součinitele:** **γM0 = 1,0** (průřezy), **γM1 = 1,0** (stabilita prvků; mosty 1,1), **γM2 = 1,25** (oslabené průřezy, spoje).
- **Třídy průřezů 1–4** – podle štíhlosti tlačených částí (c/t vs. ε = √(235/fy)): 1 a 2 plastická únosnost (1 s rotační kapacitou), 3 pružná, 4 účinný průřez (boulení – EN 1993-1-5).
- **Globální analýza** pružná nebo plastická, 1. nebo 2. řád (αcr ≥ 10 pro pružnou), imperfekce (globální φ0 = 1/200, lokální).
- **Posouzení:** únosnost průřezů (tah, tlak, ohyb, smyk, kombinace), **stabilita prvků** – vzpěr (křivky a0–d, χ), **klopení** (χLT, Mcr), interakce (kyy, kyz…), MSP (průhyby, kmitání).
- **Spoje** (ČSN EN 1993-1-8): šrouby 4.6–10.9, kategorie A–E (střih/tah, třecí – předpjaté), **svary** koutové (a ≥ 3 mm), tupé; styčníky – tuhost (kloubové, polotuhé, tuhé), metoda komponent.
- **Trvanlivost** (PKO), **požár**, **únava** (EN 1993-1-9), **houževnatost** (EN 1993-1-10).

### Technologie provádění
- **ČSN EN 1090-2** – třídy provedení **EXC1–EXC4**, výroba (dělení, vrtání, svařování, rovnání), tolerance, šroubové spoje (utahování), PKO, montáž.
- **ČSN EN 1090-1** – CE značení nosných dílců, systém řízení výroby (FPC).
- Výrobní dokumentace (dílenské výkresy, kusovníky), montážní postup (TePř), kontrolní a zkušební plán.
- **Montáž:** jeřáby, dočasná ztužení, rektifikace, podlití patek, utažení spojů, dokončení PKO.

### Klíčové body
- E = 210 GPa; γM0 = 1,0, γM1 = 1,0, γM2 = 1,25.
- Třídy průřezů 1–4; vzpěr, klopení, interakce.
- EN 1090-2 EXC1–4.

@otazky
Q: Jaké jsou zásady návrhu ocelových konstrukcí podle ČSN EN 1993-1-1?
A: Volba materiálu (S235–S460, houževnatost podle EN 1993-1-10), zatřídění průřezů 1–4, globální analýza (pružná/plastická, 1./2. řád podle αcr, imperfekce), posouzení průřezů (tah, tlak, ohyb, smyk, kombinace) s γM0 = 1,0 a stability prvků (vzpěr, klopení, interakce) s γM1 = 1,0, spoje dle EN 1993-1-8 (γM2 = 1,25), MSP (průhyby, kmitání), únava, požár, PKO a výroba dle EN 1090-2.

Q: Co jsou třídy průřezů a jaký mají význam?
A: Zatřídění podle štíhlosti tlačených částí průřezu (c/t ve vztahu k ε). Třída 1 – plastický kloub s rotační kapacitou (plastická analýza), třída 2 – plastická únosnost bez rotační kapacity, třída 3 – jen pružná únosnost (krajní vlákno na mezi kluzu), třída 4 – lokální boulení před dosažením meze kluzu, únosnost z účinného průřezu (EN 1993-1-5).

MC: Jaký je dílčí součinitel γM2 pro spoje podle ČSN EN 1993-1-8?
+ 1,25
- 1,00
- 1,10
- 1,50
E: γM0 = 1,0, γM1 = 1,0 (mosty 1,1), γM2 = 1,25.

MC: Modul pružnosti konstrukční oceli je:
+ 210 GPa
- 70 GPa
- 30 GPa
- 300 GPa
E: G = 81 GPa, ν = 0,3.

MC: Průřez třídy 4 se posuzuje:
+ na účinném průřezu s ohledem na lokální boulení
- plasticky
- bez ohledu na boulení
- jen na smyk
E: Účinné šířky podle EN 1993-1-5.

## OD-2 | Mechanické vlastnosti oceli, únava materiálu

### Pracovní diagram oceli
- **Pružná oblast** (Hookeův zákon, E = 210 GPa) → **mez kluzu fy** (výrazná prodleva na mezi kluzu u měkkých ocelí) → **zpevnění** → **mez pevnosti fu** → krček a lom.
- Konvenční mez kluzu Rp0,2 u ocelí bez výrazné meze.
- **Tažnost** A (%), poměr **fu/fy ≥ 1,10**, εu ≥ 15 εy – požadavky na duktilitu (EN 1993-1-1).

### Další vlastnosti
- **Lomová houževnatost** – Charpyho zkouška vrubové houževnatosti (KV při teplotě: JR +20 °C, J0 0 °C, J2 −20 °C, K2 −20 °C/40 J, NL −50 °C), přechodová teplota křehkosti; volba dle ČSN EN 1993-1-10.
- **Vlastnosti ve směru tloušťky** (Z15–Z35) – lamelární praskání.
- **Svařitelnost** – uhlíkový ekvivalent CEV, obsah legur.
- **Tvrdost** (Brinell, Vickers), **odolnost proti korozi** (patinující, nerezové oceli).
- **Vliv teploty** – pokles fy a E při vysokých teplotách (požár), křehnutí při nízkých.
- **Stárnutí** (historické oceli), vliv tváření za studena.

### Únava
- Porušení opakovaným proměnným zatížením při napětí pod mezí kluzu – **iniciace trhliny** u vrubu (svar, otvor, koroze), **šíření** a **dolom**.
- Rozhoduje **rozkmit napětí Δσ** a **počet cyklů N**; u svařovaných detailů nezávisle na středním napětí (tahová zbytková napětí).
- **Wöhlerova (S–N) křivka**, kategorie detailu Δσc (při 2·10⁶), sklon m = 3 / 5, prahová hodnota (OM-3).
- V pozemních stavbách: **jeřábové dráhy**, konstrukce strojů, stožáry a komíny (vítr), lávky, dopravníky.
- Posouzení: ekvivalentní rozkmit nebo Palmgren–Miner, γMf podle důsledků.
- Zlepšení: konstrukční detaily, kvalita svarů, dodatečné úpravy (broušení, TIG, HFMI).

### Klíčové body
- σ–ε: pružnost, mez kluzu, zpevnění, pevnost; fu/fy ≥ 1,10.
- Houževnatost (Charpy), Z-vlastnosti, svařitelnost.
- Únava: Δσ, N, S–N křivky, vruby.

@otazky
Q: Popiš pracovní diagram konstrukční oceli.
A: Lineárně pružná oblast (E = 210 GPa) do meze úměrnosti, výrazná mez kluzu fy s prodlevou (plastické tečení), oblast zpevnění do meze pevnosti fu, pak vznik krčku a lom. Mez kluzu je základní návrhová hodnota, tažnost a poměr fu/fy vyjadřují duktilitu.

Q: Co je únava oceli a na čem závisí?
A: Postupné porušení při opakovaném proměnném namáhání pod mezí kluzu: iniciace trhliny u vrubu (svar, otvor, korozní důlek), stabilní šíření a nakonec křehký dolom. Závisí na rozkmitu napětí, počtu cyklů, konstrukčním detailu (kategorie detailu – koncentrace napětí), kvalitě výroby, zbytkových napětích a prostředí (koroze).

MC: Zkouškou podle Charpyho se zjišťuje:
+ vrubová houževnatost
- mez kluzu
- tvrdost
- únavová pevnost
E: Nárazová práce na vrubovaném vzorku při dané teplotě.

MC: Jaký minimální poměr fu/fy požaduje ČSN EN 1993-1-1 pro duktilitu oceli?
+ 1,10
- 1,00
- 1,50
- 2,00
E: Dále εu ≥ 15εy a tažnost ≥ 15 %.

## OD-3 | Konstrukce ocelových skeletů

### Prvky skeletu
- **Sloupy** (HEB, HEM, uzavřené profily, spřažené sloupy), **průvlaky** (IPE, HEA, svařované, spřažené), **stropnice**, **stropní konstrukce** (spřažené desky s trapézovým plechem, prefabrikované panely, ŽB desky na ztraceném bednění).
- **Patky sloupů** – kloubové nebo vetknuté (patní plech, kotevní šrouby, podlití), smykové zarážky.

### Ztužení (zajištění prostorové tuhosti)
- **Příhradová ztužidla** (svislá ve stěnách – K, X, V soustavy; vodorovná ve stropech) – kloubové styky, hospodárné.
- **Rámové** (tuhé styky průvlak–sloup) – volná dispozice, větší spotřeba oceli a deformace.
- **ŽB jádra** (schodiště, výtahy) + ocelový skelet s kloubovými styky – nejčastější u vícepodlažních budov.
- Stropní tabule jako vodorovná ztužidla (spřažené desky).

### Styky
- **Kloubové** – přípojné úhelníky, krátké čelní desky, styčníkové plechy (fin plate).
- **Tuhé / polotuhé** – čelní desky s předpjatými šrouby, svařované, výztuhy stojiny sloupu; posouzení metodou komponent (EN 1993-1-8).
- **Montážní styky sloupů** – po 2–3 podlažích.

### Další aspekty
- Koordinace s **TZB** (prostupy stojinami – otvory, nosníky s otvory, celulární nosníky), **požární ochrana**, akustika a kmitání stropů, **přesnost a tolerance**, rychlá montáž.

### Klíčové body
- Sloupy, průvlaky, stropnice, spřažené stropy.
- Ztužení: příhradová ztužidla, rámy, ŽB jádra.
- Styky kloubové / tuhé; požár a TZB.

@otazky
Q: Jak se zajišťuje prostorová tuhost ocelového skeletu?
A: Svislými ztužidly (příhradová ve stěnách – X, K, V), rámovým působením s tuhými styky, ŽB jádry (schodiště, výtahové šachty) nebo stěnami, ve vodorovné rovině tuhými stropními tabulemi (spřažené desky) nebo vodorovnými ztužidly. Často kombinace – kloubový skelet + ŽB jádro.

Q: Jaké druhy styků se používají v ocelových skeletech?
A: Kloubové (přípojné úhelníky, krátké čelní desky, styčníkové plechy), polotuhé a tuhé (čelní desky s předpjatými šrouby, svařované styky s výztuhami stojiny sloupu), montážní styky sloupů (příložky, čelní desky), patky (kloubové s kotevními šrouby, vetknuté s výztuhami). Posuzují se metodou komponent podle ČSN EN 1993-1-8.

MC: Nejčastější způsob ztužení vícepodlažního ocelového skeletu kancelářské budovy je:
+ kloubový skelet ztužený ŽB jádrem a tuhými stropy
- tuhé rámy ve všech polích
- lanové kotvení
- bez ztužení
E: Hospodárné a jednoduché styky.

## OD-4 | Haly velkých rozpětí

### Příčné vazby
- **Plnostěnné rámy** (dvoukloubové, vetknuté, s náběhy v rozích) – rozpětí obvykle do ~30–40 m.
- **Příhradové vazníky** (s rovnoběžnými pásy, sedlové, pultové) na sloupech – 20–60 m i více.
- **Oblouky** (plnostěnné, příhradové) – velká rozpětí (100 m+), vodorovné síly → táhla nebo masivní patky.
- **Prostorové příhradové konstrukce** (střešní rošty, prutové systémy s uzly – Mero), **lanové a membránové** střechy, **visuté** střechy.
- Výška vazníku L/10–L/15 (příhrada), rámová příčel L/30–L/40.

### Střešní plášť a vaznice
- **Vaznice** – válcované (IPE), tenkostěnné za studena tvarované (Z, C, Σ – spojité přesahy), příhradové; trapézové plechy, sendvičové panely.
- Sání větru – stabilita tenkostěnných vaznic (opačný pás tlačený).

### Ztužení
- **Příčná střešní ztužidla** (v krajních polích) – přenos větru na štít do svislých ztužidel, zajištění tlačených pásů vazníků proti vybočení.
- **Podélná střešní ztužidla** (u jeřábových drah, vysokých hal).
- **Svislá ztužidla** ve stěnách (portálová, X), štítové sloupky.
- Ztužení tlačených dolních pásů vazníků při sání (vzpěrky).

### Zatížení a zásady
- **Sníh** (návěje u atik a výškových rozdílů – časté příčiny havárií), vítr (sání, vnitřní tlak), teplota (**dilatační celky** cca 60–100 m podle konstrukce), **jeřáby**, technologie, požár (často bez požadavku odolnosti nebo nízké R).
- Pružná/plastická analýza, stabilita rámu (2. řád u štíhlých rámů), průhyby a posuny hlavy sloupu (jeřáby).

### Klíčové body
- Rámy do ~40 m, příhrady 20–60 m+, oblouky a prostorové konstrukce pro velká rozpětí.
- Ztužení příčná střešní + svislá; sníh – návěje.

@otazky
Q: Jaké konstrukční systémy hal velkých rozpětí znáš?
A: Plnostěnné rámy (do ~40 m, s náběhy), příhradové vazníky na sloupech (20–60 m+), oblouky s táhly nebo opřené do patek (100 m+), prostorové příhradové konstrukce (rošty), lanové, membránové a visuté střechy, skořepiny. Doplněné vaznicemi a ztužidly.

Q: Jak se ztužuje ocelová hala?
A: Příčnými střešními ztužidly v krajních polích (vítr na štít, stabilizace tlačených pásů vazníků), podélnými střešními ztužidly (vodorovné síly od jeřábů, zachycení štítových sloupků), svislými ztužidly ve stěnách (přenos do základů), vzpěrkami dolních pásů při sání, tuhými rámy; vaznice a plášť mohou spolupůsobit (membránové působení).

MC: Typickou příčinou havárií střech hal v zimě je:
+ podcenění návějí sněhu u atik a výškových rozdílů
- únava vaznic
- teplota
- seizmicita
E: Návěje mohou několikanásobně zvýšit zatížení.

MC: Orientační výška příhradového vazníku je:
+ L/10–L/15
- L/40–L/50
- L/3–L/4
- L/100
E: Rámová příčel je výrazně nižší (L/30–L/40).

## OD-5 | Vysoké budovy s ocelovou nosnou kostrou, statika, provádění

### Konstrukční systémy
- **Rámy** (tuhé styky) – do ~20–30 podlaží.
- **Příhradová ztužidla / příhradová jádra**, **ŽB jádra** + ocelový skelet.
- **Outrigger + obvodový pás** – spolupůsobení obvodových sloupů.
- **Tubus** (obvodový rám s hustými sloupy), **příhradový tubus / diagrid**, **svazkový tubus**, **trubka v trubce**.
- **Spřažené sloupy** (obetonované, trubky plněné betonem), **spřažené stropy**.

### Statika
- Rozhoduje **vodorovné zatížení** (vítr, seizmicita) – tuhost, **drift** (orientačně H/500), mezipodlažní posuny, **komfort** (zrychlení), dynamika (vírové buzení napříč větru), **P–Δ účinky**.
- **Zkracování sloupů** – nerovnoměrné (pružné, u spřažených i dotvarování) → kompenzace délek při výrobě/montáži.
- **Robustnost** – odolnost proti progresivnímu kolapsu (poučení WTC 2001: požár + ztráta požární ochrany, kritické přípoje), redundance.
- **Požár** – vysoké požadavky R (90–180), ochrana prvků i styků.
- **Založení** – velká zatížení a momenty, piloto-deskové základy.

### Provádění
- Montáž **po podlažích** (sloupy po 2–3 podlažích), věžové jeřáby (šplhací), postupná betonáž stropů a jader (jádro může předbíhat – šplhací bednění).
- **Geometrická přesnost** – svislost sloupů, kompenzace zkracování, měření.
- Šroubované montážní spoje, svary na stavbě omezit; dočasná stabilita (ztužení před zmonolitněním stropů).
- Logistika, BOZP ve výšce.

### Klíčové body
- Systémy: rám, ztužidla, jádro, outrigger, tubus, diagrid.
- Vítr: drift, komfort, P–Δ; zkracování sloupů; požár a robustnost.

@otazky
Q: Jaké konstrukční systémy se používají u vysokých budov s ocelovou kostrou?
A: Tuhé rámy, příhradová ztužidla a jádra, ŽB jádro s ocelovým skeletem, outriggery s obvodovým pásem, tubusové systémy (obvodový tubus, diagrid, svazkový tubus, trubka v trubce), megakonstrukce; spřažené sloupy a stropy.

Q: Na co je třeba dbát při provádění vysoké ocelové budovy?
A: Na postup montáže po podlažích a dočasnou stabilitu (ztužení před zmonolitněním stropů), geometrickou přesnost a kompenzaci zkracování sloupů, koordinaci s betonáží jádra a stropů, šroubované montážní spoje, požární ochranu včetně styků, logistiku a BOZP ve výšce.

MC: Hlavní funkcí outriggeru je:
+ zapojit obvodové sloupy do přenosu klopného momentu a zvýšit tuhost budovy
- zvýšit požární odolnost
- snížit hmotnost stropů
- vést instalace
E: Ramena z jádra na obvodové sloupy zmenší posuny a moment v jádře.

## OD-6 | Stožáry a věže

### Druhy
- **Samostatně stojící věže** – příhradové (úhelníky, trubky, čtyř- a tříboké), plnostěnné (trubkové, polygonální), rozhledny, telekomunikační věže, stožáry VVN, osvětlovací stožáry, větrné elektrárny.
- **Kotvené stožáry** – štíhlý příhradový nebo trubkový dřík kotvený lany v několika úrovních.

### Návrh (ČSN EN 1993-3-1)
- **Vítr** – rozhodující; součinitele síly pro příhradové konstrukce (součinitel plnosti, stínění), dynamická odezva (konstrukční součinitel), **vírové buzení** trubkových stožárů a prutů.
- **Námraza** – zvětšení plochy a hmotnosti (ISO 12494), kombinace s větrem, nesymetrická námraza na lanech.
- **Kotvené stožáry:** geometricky **nelineární** výpočet (lana s průvěsem, předpětí lan ~10 % pevnosti), stabilita dříku, ztráta lana (mimořádná situace), kotevní bloky.
- **Stabilita** prutů příhrad (vzpěr úhelníků – excentrické připojení), **únava** (vítr – mnoho cyklů, šroubové spoje, svary přírub trubkových stožárů), **spoje** – předpjaté šrouby, příruby, výplňové prutové soustavy.
- **Deformace** – natočení antén (požadavky provozovatele), komfort u rozhleden.
- **PKO** – žárové zinkování, nátěry; přístupnost pro údržbu (žebříky, plošiny, jištění).
- Zatížení technologií (antény, kabely), bleskosvod, osvětlení (letecké překážkové značení).

### Klíčové body
- EN 1993-3-1; vítr + námraza rozhodují.
- Kotvené: nelineární lana, předpětí, stabilita dříku.
- Únava šroubových spojů a přírub.

@otazky
Q: Jaká jsou specifika návrhu ocelových stožárů a věží?
A: Rozhoduje zatížení větrem (příhrada – součinitele síly a stínění, dynamická odezva, vírové buzení trubkových prvků) a námrazou (zvětšení plochy a hmotnosti). U kotvených stožárů geometricky nelineární výpočet lan s předpětím a stabilita dříku, ztráta lana. Dále vzpěr prutů (úhelníky s excentrickým připojením), únava spojů, deformační požadavky antén, PKO (zinkování), přístupnost.

MC: Které zatížení se u stožárů kombinuje s větrem a výrazně zvětšuje návětrnou plochu?
+ námraza
- sníh na terénu
- teplota
- užitné zatížení
E: ISO 12494, EN 1993-3-1.

MC: Výpočet kotveného stožáru musí být:
+ geometricky nelineární kvůli chování kotevních lan
- vždy lineární
- pouze ruční
- bez uvážení předpětí lan
E: Tuhost lan závisí na jejich průvěsu a síle.

## OD-7 | Tribuny střechy velkých rozponů

### Konstrukce zastřešení tribun
- **Konzolové střechy** – vykonzolované nosníky nebo příhrady (vyložení 20–50 m) bez sloupů ve výhledu; vyvážení zadní částí, kotvení tahem do základů, táhla/vzpěry.
- **Zavěšené** konzoly (pylony, závěsy), **oblouky** nad tribunou s zavěšenou střechou.
- **Lanové střechy** – principu **„loukoťového kola"** (tlačený vnější prstenec, tažený vnitřní prstenec, radiální lana), lanové sítě, **membrány** (PTFE se sklem, PVC s polyesterem, ETFE fólie), pneumatické konstrukce.
- **Prostorové příhradové konstrukce**, posuvné střechy (zatahovací).

### Zatížení a jevy
- **Vítr** – sání a tlak na konzolové střechy, kmitání, aerodynamické zkoušky v tunelu, **interference** s okolními stavbami; u membrán **předpětí** a tvarování (form-finding) – tah ve všech stavech.
- **Sníh** – nerovnoměrný, návěje, u membrán vaky (ponding).
- **Dynamika diváků** – synchronní poskakování a pohupování (koncerty) → kmitání tribun; vlastní frekvence tribun nad kritickým pásmem (svisle obvykle > ~5–6 Hz, vodorovně > ~2–3 Hz), jinak dynamická analýza a tlumiče.
- **Teplota**, **montážní stavy** (vyložené konzoly, napínání lan), **únava** lanových přípojů.
- Požadavky na výhled, akustiku, odvodnění, údržbu membrán.

### Klíčové body
- Konzolové, zavěšené, lanové (loukoťové kolo), membránové.
- Vítr (sání), sníh, dynamika diváků.

@otazky
Q: Jaké konstrukční systémy se používají pro zastřešení tribun?
A: Konzolové nosníky nebo příhrady s vyvážením a kotvením, zavěšené konzoly na pylonech, oblouky nesoucí střechu, lanové střechy typu loukoťového kola (tlačený vnější a tažený vnitřní prstenec s radiálními lany), lanové sítě a membrány (PTFE, ETFE), prostorové příhradové konstrukce, posuvné střechy.

Q: Proč je u tribun důležitá dynamika?
A: Diváci mohou synchronně skákat a pohupovat se (koncerty, fandění), což budí svislé i vodorovné kmitání. Pokud vlastní frekvence tribuny leží v pásmu buzení, vzniká rezonance, nepohodlí až ohrožení únosnosti. Proto se volí dostatečná tuhost (frekvence nad kritickým pásmem), případně dynamická analýza a tlumiče.

MC: Ve střeše typu „loukoťové kolo" je vnější prstenec namáhán převážně:
+ tlakem
- tahem
- kroucením
- jen ohybem
E: Radiální lana táhnou vnější prstenec dovnitř → tlak; vnitřní prstenec je tažený.

## OD-8 | Nádrže, sila a zásobníky

### Normy
- **ČSN EN 1993-4-1** (sila), **4-2** (nádrže), **4-3** (potrubí); zatížení **ČSN EN 1991-4**; skořepiny **ČSN EN 1993-1-6**.

### Nádrže
- **Válcové svislé nádrže** z plechů (lubů) s **odstupňovanou tloušťkou** (nejtlustší dole) – obručový tah **N = p·r** (p hydrostatický tlak), napětí σ = p·r/t.
- **Dno** (ploché na podkladu, okrajový prstenec), **střecha** – pevná (kuželová, kopulová, samonosná nebo na konstrukci) nebo **plovoucí** (ropné produkty – omezení výparů).
- Posouzení: obručový tah, **ohybová porucha u paty** (vetknutí do dna), **stabilita pláště** prázdné nádrže (vítr, podtlak – ztužující prstence), vztlak a kotvení, seizmicita (hydrodynamické tlaky – sloshing), teplota.
- Zkoušky – tlakové/vodní zkoušky, NDT svarů.

### Sila a zásobníky
- Tenkostěnné válcové skořepiny (svařované, šroubované z vlnitých plechů, s výztuhami), výsypky (kuželové), zásobníky (hranaté s výsypkou).
- Zatížení sypkou hmotou (Janssen, plnění/vyprazdňování, patch tlaky, excentricita – BZ-19).
- **Stabilita (boulení) skořepiny** pod svislým tlakem od tření sypkého materiálu – velmi citlivé na **imperfekce** (třídy kvality výroby A, B, C podle EN 1993-1-6); vnitřní tlak příznivý.
- Přechod válec–výsypka (prstenec – tlak), podpory (sloupy – lokální síly do pláště).
- Opotřebení, koroze, výbuch prachu.

### Klíčové body
- Nádrž: obručový tah σ = p·r/t, odstupňované luby, stabilita prázdné nádrže.
- Silo: boulení skořepiny (imperfekce, třídy kvality A–C), tlaky dle EN 1991-4.

@otazky
Q: Jaká jsou hlavní posouzení ocelové válcové nádrže?
A: Obručový tah v plášti od hydrostatického tlaku (σ = p·r/t, odstupňování tloušťky lubů), ohybová porucha u paty pláště (spojení se dnem), únosnost dna a okrajového prstence, stabilita pláště prázdné nádrže proti větru a podtlaku (ztužující prstence), střecha (pevná/plovoucí), vztlak a kotvení, seizmicita (hydrodynamický tlak, vlnění), teplota; tlaková zkouška a NDT svarů.

Q: Co je rozhodující u ocelových sil?
A: Stabilita tenkostěnné skořepiny při svislém tlaku od tření sypké hmoty (velká citlivost na geometrické imperfekce – třídy kvality výroby A, B, C), nesymetrické a lokální tlaky při vyprazdňování (excentrický tok), přechod válce do výsypky (prstenec), lokální síly u podpor, únava a opotřebení. Zatížení dle EN 1991-4, posouzení dle EN 1993-4-1 a 1-6.

MC: Obručové napětí ve stěně válcové nádrže s vnitřním tlakem p, poloměrem r a tloušťkou t je:
+ p·r/t
- p·t/r
- p·r²/t
- 2p·r/t
E: Kotlový vzorec.

MC: Únosnost tlačené válcové skořepiny sila je velmi citlivá na:
+ geometrické imperfekce
- barvu nátěru
- teplotu sypkého materiálu
- typ střechy
E: Proto EN 1993-1-6 zavádí třídy kvality výroby.

## OD-9 | Jeřábové dráhy

### Normy
- **ČSN EN 1993-6** (jeřábové dráhy), **ČSN EN 1991-3** (zatížení od jeřábů a strojů).

### Zatížení od jeřábů
- **Svislá kolová zatížení** Qr,max, Qr,min (vlastní tíha jeřábu + břemeno v nepříznivé poloze kočky).
- **Dynamické součinitele φ1–φ7** – zvedání (φ2 podle třídy zdvihu HC1–HC4), náhlé uvolnění břemene, pojezd po nerovnostech, zrychlení.
- **Vodorovné síly:** od **zrychlení/brzdění** jeřábu (HL – podélné, HT – příčné), **šikmý chod** (HS – příčení jeřábu), od kočky, náraz na **nárazníky**.
- **Únava** – třídy jeřábů podle intenzity užívání (S0–S9), ekvivalentní zatížení na únavu.

### Konstrukce
- **Nosník jeřábové dráhy** – válcovaný nebo svařovaný I, s **výztuženou horní pásnicí** (přivařený U profil, příložka), pro velká vodorovná zatížení **brzdný nosník nebo brzdná příhrada** (vodorovný nosník na úrovni horní pásnice).
- **Kolejnice** (A, S, ploché čtvercové) – upevnění svěrkami (výměnná) nebo přivaření (spolupůsobí), pryžové podložky.
- Uložení na **konzoly sloupů** nebo stupňovité sloupy, prosté nebo spojité nosníky, dilatace, **nárazníky** a koncové zarážky.

### Posouzení
- Ohyb ve dvou rovinách + **kroucení** (excentricita kola vůči ose – ¼ šířky hlavy kolejnice), **lokální napětí ve stojině pod kolem** (σoz,Ed – roznesení přes kolejnici a pásnici), **boulení stojiny** od lokální síly, klopení, **únava** (svar pásnice–stojina pod kolem, výztuhy, přípoje), deformační limity (svislý průhyb, vodorovný posun, rozdíl úrovně kolejnic, rozchod) – přísné **tolerance** (EN 1993-6, EN 1090-2).

### Klíčové body
- EN 1991-3 + EN 1993-6; φ součinitele, HL, HT, HS.
- Lokální napětí pod kolem, kroucení, únava.
- Brzdný nosník, kolejnice, nárazníky; tolerance.

@otazky
Q: Jaká zatížení od jeřábu působí na jeřábovou dráhu?
A: Svislá kolová zatížení (vlastní tíha jeřábu a kočky, břemeno) s dynamickými součiniteli φ (zdvih, uvolnění břemene, pojezd), vodorovné síly od zrychlení a brzdění jeřábu (podélné HL, příčné HT), od šikmého chodu (příčení HS), od kočky, náraz na nárazníky; únavové zatížení podle třídy jeřábu (S0–S9). Dále zatížení lávek, teplota.

Q: Co se posuzuje u nosníku jeřábové dráhy?
A: Ohyb ve svislé i vodorovné rovině a kroucení (excentricita kola), klopení, lokální tlakové napětí ve stojině pod kolem a boulení stojiny od soustředěné síly, smyk, únavu detailů (svar horní pásnice se stojinou, výztuhy, přípoje, kolejnice), průhyby a vodorovné posuny, geometrické tolerance, uložení a nárazníky.

MC: Která norma upravuje zatížení od jeřábů?
+ ČSN EN 1991-3
- ČSN EN 1993-6
- ČSN EN 1991-1-6
- ČSN EN 1991-4
E: 1993-6 je navrhování jeřábových drah, 1991-4 sila a nádrže.

MC: K čemu slouží brzdný nosník jeřábové dráhy?
+ k přenosu vodorovných příčných sil od jeřábu
- k brzdění jeřábu
- k přenosu svislých kolových sil
- jako nárazník
E: Vodorovný nosník v úrovni horní pásnice zvyšuje tuhost v příčném směru.

## OD-10 | Konstrukce ocelových technologických zařízení

### Druhy
- Nosné konstrukce **strojů a technologických celků** (turbíny, ventilátory, drtiče, síta), **plošiny a lávky**, **potrubní mosty**, **kotelny a nosné konstrukce kotlů**, **dopravníky** (pásové, mostové), **zásobníky a výsypky**, filtry, reaktory, chladicí zařízení, nosné rámy technologie.

### Specifika návrhu
- **Zatížení od technologie:** provozní (hmotnost zařízení, náplně, materiál), **dynamické** (nevyváženost rotujících strojů, rázy, vibrace), **teplota** (provozní, havarijní), tlak, montážní a údržbová zatížení, havarijní stavy (výbuch, zkrat).
- **Dynamika** – vlastní frekvence nosné konstrukce mimo provozní frekvenci stroje (obvykle **odladění o ±20–30 %**), výpočet amplitud, pružné uložení strojů (izolace vibrací), únava.
- **Teplotní účinky** – volná dilatace (posuvná uložení), vynucená napětí, pokles pevnosti za vysokých teplot.
- **Koroze a agresivní prostředí** (chemie, vlhkost) → PKO, nerez, přídavky na korozi.
- **Únava** – vibrace, cyklické provozní stavy.
- **Koordinace s technology** – zadání zatížení, tolerance, prostupy, přístup pro montáž a údržbu, možnost výměny zařízení.
- **Požár a výbuch** – odlehčovací plochy, požární ochrana.
- Normy: EN 1993 (1-1, 1-9, 1-2), EN 1991-3 (stroje), ISO pro vibrace; předpisy pro tlaková zařízení.

### Klíčové body
- Zatížení technologií: dynamika, teplota, provoz.
- Odladění vlastní frekvence (±20–30 %), únava, koroze.

@otazky
Q: Na co dáváš pozor při návrhu nosné konstrukce pro rotující stroj?
A: Na dynamické zatížení od nevyváženosti a rázů, na vlastní frekvence nosné konstrukce, které musí být dostatečně vzdáleny od provozní frekvence stroje (cca ±20–30 %, rozběh a doběh), na amplitudy kmitání a jejich limity (stroj, obsluha), na izolaci vibrací (pružné uložení), únavu svarů a spojů, tuhost a tolerance uložení stroje, teplotní účinky a přístup pro montáž a výměnu.

MC: Vlastní frekvence nosné konstrukce stroje by měla být od provozní frekvence stroje:
+ dostatečně vzdálená (řádově o 20–30 %)
- shodná
- poloviční vždy
- libovolná
E: Shoda frekvencí vede k rezonanci.

## OD-11 | Spřažené konstrukce

### Prvky (ČSN EN 1994-1-1)
- **Spřažené nosníky** – ocelový nosník + betonová deska (monolitická, na trapézovém plechu, prefabrikovaná), spřahovací trny.
- **Spřažené desky** – trapézový plech (s prolisy/výstupky) jako ztracené bednění a tahová výztuž + beton.
- **Spřažené sloupy** – obetonované (úplně/částečně) profily, **trubky plněné betonem** (ovinutí betonu, vysoká únosnost, požární odolnost).

### Spřažení
- **Spřahovací trny** – únosnost PRd (OM-15); u desky s trapézovým plechem **redukční součinitel kt / kℓ** (geometrie žeber, poloha trnu), trny přivařované skrz plech.
- **Plné a částečné spřažení** – stupeň spřažení η = n/nf, minimální η podle rozpětí (u tažných trnů), plastická únosnost s částečným spřažením.
- **Podélný smyk v desce** – příčná výztuž.

### Spřažené desky
- Montážní stav – plech nese čerstvý beton (průhyb, efekt **„louže" (ponding)** – přídavná vrstva betonu), dočasné podpěry.
- Konečný stav – ohyb, **podélný smyk** (metoda m–k nebo částečného spřažení – zkoušky výrobce), svislý smyk, protlačení, průhyb.

### Spřažené nosníky
- **Plastická únosnost** průřezu (třída 1 a 2), poloha plastické neutrálové osy, spolupůsobící šířka beff = Σ Le/8.
- Montáž **bez podepření** (ocel nese čerstvý beton – klopení) nebo **s podepřením**.
- Spojité nosníky – záporný moment (tah v desce, tlak v dolní pásnici – boulení, klopení), redistribuce.
- MSP – průhyby (dotvarování nL, smršťování), kmitání stropů (vlastní frekvence > ~3 Hz pro kanceláře), trhliny nad podporami.
- **Požár** (EN 1994-1-2) – spřažené prvky mají vyšší odolnost (beton jako ochrana a chladič).

### Klíčové body
- Nosníky, desky s trapézovým plechem, sloupy (obetonované, plněné trubky).
- Trny s redukcí kt, částečné spřažení, podélný smyk m–k.
- Montážní stav (ponding, klopení).

@otazky
Q: Jaké druhy spřažených ocelobetonových prvků znáš a jaké mají výhody?
A: Spřažené nosníky (ocel + betonová deska spojená trny), spřažené desky (trapézový plech jako bednění a výztuž), spřažené sloupy (obetonované profily, trubky plněné betonem). Výhody: efektivní využití oceli v tahu a betonu v tlaku, vyšší tuhost a únosnost, menší konstrukční výška, rychlá výstavba bez bednění, lepší požární odolnost.

Q: Jak se posuzuje spřažená deska s trapézovým plechem?
A: V montážním stavu plech jako bednění nese čerstvý beton a montážní zatížení (ohyb, boulení, průhyb – ponding, případně podpěry). Ve stavu spřaženém se posuzuje ohyb, podélný smyk (metoda m–k nebo částečného spřažení podle zkoušek výrobce), svislý smyk, protlačení od soustředěných sil, MSP (průhyb, trhliny nad podporami spojitých desek), požár.

MC: Co je efekt „ponding" u spřažených desek?
+ přídavná vrstva betonu v místě průhybu plechu při betonáži
- koroze plechu
- odtržení trnu
- vznik trhlin od smršťování
E: Průhyb plechu zvětší tloušťku betonu a tím i zatížení.

MC: Trubky plněné betonem mají výhodu především v:
+ ovinutí betonu ocelí (vyšší únosnost) a požární odolnosti
- nižší hmotnosti než prázdné trubky
- snadném svařování na stavbě
- nepotřebují kotvení
E: Beton brání boulení trubky a trubka ovíjí beton.

## OD-12 | Ochrana ocelových konstrukcí proti ohni

### Chování oceli za požáru
- S rostoucí teplotou klesá **mez kluzu a modul pružnosti** (při ~600 °C ~ 47 % fy, E ~ 31 %), roste tepelné protažení.
- **Kritická teplota** θa,cr závisí na **stupni využití μ0** (EN 1993-1-2): obvykle **500–700 °C**; tabulkově např. μ0 = 0,6 → ~ 550 °C.
- Rychlost ohřevu závisí na **součiniteli průřezu Am/V** (resp. Ap/V u chráněných) – štíhlé tenké průřezy se ohřívají rychle.

### Požadavky
- **Požární odolnost** R 15–R 180 podle požárně bezpečnostního řešení (ČSN 73 0802, 73 0804), požární úseky, stupně požární bezpečnosti.
- Normová teplotní křivka ISO 834, případně parametrická/přirozený požár (požární inženýrství), lokální požár.

### Způsoby ochrany
- **Protipožární nástřiky** – vláknité, cementové, vermikulit-sádrové; levné, velké tloušťky, nevzhledné.
- **Deskové obklady** – sádrokartonové (požární), kalciumsilikátové, minerální; suchý proces, estetické.
- **Zpěňující (intumescentní) nátěry** – při zahřátí napění a izolují; vzhledné, typicky do **R 60 (až R 90–120)**.
- **Obetonování**, **spřažené konstrukce**, **trubky plněné betonem**, **vodou chlazené** profily.
- **Zvětšení průřezu** (menší Am/V), umístění prvků mimo požár, sprinklery (aktivní ochrana).
- Ochrana **spojů** (často kritické), certifikované systémy s tloušťkou podle Am/V a kritické teploty.

### Posouzení (ČSN EN 1993-1-2)
- **Tabulkové údaje** výrobců ochran, **zjednodušené metody** (kritická teplota – ověření v teplotní oblasti, únosnost v čase t), **zpřesněné** (MKP – teplotní a mechanická analýza, přirozený požár).
- Mimořádná kombinace, γM,fi = 1,0.

### Klíčové body
- Kritická teplota ~500–700 °C podle využití; Am/V.
- Nástřiky, desky, zpěňující nátěry, obetonování.
- Chránit i spoje.

@otazky
Q: Jakými způsoby se chrání ocelové konstrukce proti požáru?
A: Pasivně – protipožárními nástřiky, deskovými obklady, zpěňujícími nátěry, obetonováním, spřažením, plněním trubek betonem, vodním chlazením, zvětšením průřezu (menší Am/V); aktivně – sprinklery, detekce. Tloušťka ochrany se navrhuje podle požadované odolnosti, součinitele průřezu a kritické teploty, chránit se musí i spoje.

Q: Co je kritická teplota oceli a na čem závisí?
A: Teplota, při které nosný prvek ztratí únosnost při daném zatížení za požáru. Závisí na stupni využití μ0 (poměr účinku zatížení za požáru k únosnosti při 20 °C) – čím nižší využití, tím vyšší kritická teplota; obvykle 500–700 °C. U štíhlých prvků (klopení, vzpěr) se určuje výpočtem únosnosti v čase.

MC: Rychlost ohřevu nechráněného ocelového profilu závisí hlavně na:
+ součiniteli průřezu Am/V
- mezi pevnosti oceli
- délce prvku
- typu šroubů
E: Čím větší Am/V (tenčí profil), tím rychlejší ohřev.

MC: Zpěňující nátěry se obvykle používají pro požární odolnost:
+ do přibližně R 60 (výjimečně více)
- R 240 a více
- jen R 5
- pouze ve venkovním prostředí
E: Pro vyšší odolnosti se používají nástřiky nebo desky.

## OD-13 | Ochrana ocelových konstrukcí proti korozi

### Koroze
- **Elektrochemický proces** za přítomnosti vlhkosti a kyslíku; urychlují ji **chloridy**, SO₂, vlhkost, kondenzace, štěrbiny; **galvanická koroze** při kontaktu různých kovů (ocel–nerez, ocel–hliník), **bodová, štěrbinová**, koroze pod napětím.

### Prostředí (ČSN EN ISO 12944-2)
- **Kategorie korozní agresivity C1–C5, CX** (C1 vytápěné interiéry … C3 městská atmosféra … C5 průmyslová a přímořská, CX extrémní), **Im1–Im4** pro ponoření a zeminu.
- **Trvanlivost systému:** L ≤ 7, M 7–15, H 15–25, VH > 25 let.

### Ochranné systémy
- **Nátěrové systémy** (ISO 12944-5) – příprava povrchu (Sa 2½, ISO 8501-1; drsnost), základní nátěr (zinkový – epoxid-Zn, ethylsilikát-Zn, nebo bez Zn), mezivrstvy, vrchní nátěr (PUR – UV stabilní); tloušťka suché vrstvy dle kategorie a trvanlivosti (např. C4-H ~ 240 µm).
- **Žárové zinkování ponorem** (ISO 1461) – povlak ~ 50–150 µm podle tloušťky oceli, katodická ochrana poškozených míst, omezení velikosti dílců (vana), odvzdušňovací otvory v uzavřených profilech, riziko deformací a LME (praskání za tekutého kovu) u vysokopevnostních a svařovaných dílců.
- **Žárový nástřik (metalizace)** Zn, ZnAl, Al – velké dílce, i na stavbě.
- **Duplexní systém** – zinek + nátěr (dlouhá životnost, synergie).
- **Patinující ocel**, **nerezové oceli** (austenitické – 1.4301, 1.4401 s Mo pro chloridy, duplex), hliník.
- **Katodická ochrana** (ponořené konstrukce, piloty).

### Konstrukční zásady (ISO 12944-3)
- Jednoduché tvary, eliminace kapes a štěrbin, odvodňovací otvory, zaoblené hrany, přístupnost ploch, uzavřené profily vodotěsně zavařené, oddělení rozdílných kovů, okapové hrany, svary souvislé (ne přerušované).

### Kontrola
- Klimatické podmínky (teplota povrchu 3 K nad rosným bodem, vlhkost), tloušťky (DFT), přilnavost (mřížka, odtrh), vizuál, referenční plochy, dokumentace.

### Klíčové body
- ISO 12944: C1–CX, L/M/H/VH; Sa 2½.
- Nátěry, zinkování, metalizace, duplex, patinující, nerez.
- Konstrukční úpravy a galvanická koroze.

@otazky
Q: Jak navrhneš protikorozní ochranu ocelové konstrukce?
A: Určím kategorii korozní agresivity prostředí (C1–CX, Im) a požadovanou trvanlivost (L–VH) podle ČSN EN ISO 12944, navrhnu konstrukční úpravy (bez kapes a štěrbin, odvodnění, přístupnost, oddělení kovů), zvolím systém (nátěrový systém s přípravou Sa 2½, žárové zinkování, metalizace, duplex, patinující nebo nerezová ocel) a tloušťky, stanovím kontrolu (klimatické podmínky, DFT, přilnavost) a údržbu.

Q: Co je galvanická koroze a jak se jí předchází?
A: Koroze méně ušlechtilého kovu při elektricky vodivém kontaktu s ušlechtilejším kovem v přítomnosti elektrolytu (vlhkosti) – např. pozinkovaná nebo uhlíková ocel s nerezí či mědí. Předchází se izolací kovů (podložky, pouzdra, nátěry), volbou kompatibilních materiálů, zamezením přístupu vlhkosti a vhodným poměrem ploch (malá anoda na velké katodě je nejhorší).

MC: Kategorie korozní agresivity C5 podle ISO 12944-2 odpovídá:
+ velmi vysoké agresivitě (průmyslové a přímořské oblasti s vysokou vlhkostí)
- vytápěným interiérům
- venkovské atmosféře
- ponoření ve sladké vodě
E: C1 velmi nízká … C5 velmi vysoká, CX extrémní, Im ponoření.

MC: Proč musí mít uzavřené profily určené k žárovému zinkování odvzdušňovací otvory?
+ aby zinek natekl dovnitř a vzduch/pára unikly – jinak hrozí výbuch a nepozinkovaný vnitřek
- kvůli odvodnění během provozu
- aby se snížila hmotnost
- kvůli montáži šroubů
E: Uzavřený vzduch se v lázni rozpíná.

## OD-14 | Kontrola jakosti

### Systém
- **ČSN EN 1090-1** – posuzování shody nosných ocelových dílců, **řízení výroby (FPC)** certifikované oznámeným subjektem, CE značení, prohlášení o vlastnostech.
- **ČSN EN 1090-2** – technické požadavky na provedení; **třída provedení EXC1–EXC4** volená podle **třídy následků (CC)**, **provozní kategorie** (statické / únavové) a **výrobní kategorie** (svařované / nesvařované, pevnost oceli); EXC určuje rozsah požadavků (svařování, NDT, tolerance, dokumentace).
- **EN ISO 3834** (jakost svařování, část 2 komplexní / 3 standardní / 4 základní), svářečský dozor (EN ISO 14731).

### Kontroly
- **Projekt a dokumentace** – výrobní dokumentace, **specifikace provedení** (EXC, tolerance, PKO, NDT), kontrolní a zkušební plán (KZP), technologický postup.
- **Materiály** – inspekční certifikáty 3.1/3.2 (EN 10204), identifikace a sledovatelnost.
- **Svařování** – WPS/WPQR, kvalifikace svářečů, kontrola před, během a po svařování, **NDT** (VT, MT, PT, UT, RT) v rozsahu podle EXC, kritéria přípustnosti (EN ISO 5817, úroveň B/C).
- **Rozměry a tolerance** – základní (výrobní) a funkční tolerance, kontrola geometrie, předmontáž.
- **Šroubové spoje** – třídy šroubů, příprava třecích ploch, utahování předpjatých šroubů (momentová, kombinovaná, HRC metoda), kalibrace utahovacích nástrojů, kontrola utažení.
- **PKO** – příprava povrchu, klimatické podmínky, tloušťky, přilnavost.
- **Montáž** – postup montáže, geometrie, kotvení, podlití, dokumentace skutečného provedení.

### Přejímky
- Mezioperační, konečná v dílně, na stavbě; TDI/TDS, autorizovaný inspektor u významných staveb; protokoly a dokumentace pro kolaudaci.

### Klíčové body
- EN 1090-1 (FPC, CE), EN 1090-2 (EXC1–4), EN ISO 3834.
- Materiály, svary (NDT), rozměry, šrouby, PKO, montáž.

@otazky
Q: Jak se určí třída provedení EXC ocelové konstrukce?
A: Podle ČSN EN 1090-2 (příloha B) z třídy následků (CC1–CC3), provozní kategorie (SC1 – převážně statické, SC2 – únava, seizmicita) a výrobní kategorie (PC1 – nesvařované nebo s ocelí do S355, PC2 – svařované z vyšších pevností, složité svary). Výsledkem je EXC1–EXC4 (obvykle stanoví projektant ve specifikaci provedení).

Q: Co zahrnuje kontrola jakosti ocelové konstrukce?
A: Kontrolu dokumentace a KZP, materiálů (certifikáty 3.1/3.2, sledovatelnost), svařování (WPS/WPQR, svářeči, VT a NDT podle EXC, kritéria EN ISO 5817), rozměrů a tolerancí (předmontáž), šroubových spojů (třídy, třecí plochy, utahování a jeho kontrola), PKO (příprava, klima, DFT, přilnavost) a montáže (geometrie, kotvení, podlití); mezioperační a konečné přejímky s protokoly.

MC: Která norma stanoví požadavky na systém řízení výroby a CE značení ocelových dílců?
+ ČSN EN 1090-1
- ČSN EN 1090-2
- ČSN EN ISO 5817
- ČSN EN 10204
E: EN 1090-2 obsahuje technické požadavky na provedení.

MC: Typ dokumentu kontroly 3.1 podle EN 10204 vydává:
+ výrobce materiálu prostřednictvím pověřeného zástupce nezávislého na výrobě
- objednatel
- projektant
- autorizovaný inspektor státu
E: 3.2 navíc potvrzuje nezávislý inspektor objednatele.

## OD-15 | Opravy, rekonstrukce, zesilování ocelových konstrukcí

### Důvody
- Změna užívání a zvýšení zatížení, nástavby, koroze a úbytky průřezů, únavové trhliny, mechanická poškození, chyby návrhu/provedení, požadavky nových norem, požár (ověření vlastností po požáru).

### Průzkum a hodnocení
- **Materiál** – historické oceli: **svářková (do ~1890–1900)** – vrstevnatá, nesvařitelná, **plávková** (od konce 19. stol.) – omezeně svařitelná (P, S, N), od 20. let běžné uhlíkové oceli; zkoušky – chemie, tah, Charpy, metalografie.
- Zaměření, úbytky (UT tloušťkoměr), trhliny (MT, PT), stav spojů (nýty – poklep), PKO.
- **Přepočet** – ČSN ISO 13822, ČSN 73 0038 (aktualizované vlastnosti a zatížení, upravené součinitele), únava (zbytková životnost).

### Metody zesílení
- **Zvětšení průřezu** – přivaření nebo přišroubování lamel, úhelníků, plechů (při svařování na zatížené konstrukci omezit napětí, posoudit vliv ohřevu, postup svařování), symetrické přidání.
- **Změna statického systému** – přidání podpor, vzpěr, táhel, zespojitění, vložení ztužidel.
- **Dodatečné předpětí** – táhla, kabely (vzpínadla), snížení namáhání.
- **Spřažení** s betonovou deskou.
- **Výměna prvků** nebo celých částí.
- **CFRP lamely** lepené na ocel (zesílení na ohyb, únava).
- **Oprava spojů** – výměna nýtů za lícované nebo předpjaté šrouby, opravy svarů.
- **Oprava trhlin** – stop hole, převaření, příložky, úprava detailu.
- **Obnova PKO**.

### Zásady
- Zesílení přenáší přírůstky zatížení → **odlehčení** (podepření) před zesílením; pozor na nové vrubové detaily (únava), kompatibilitu materiálů, svařitelnost, požární ochranu, provádění za provozu (BOZP).

### Klíčové body
- Identifikovat ocel (svářková – nesvařovat).
- Zvětšení průřezu, změna systému, předpětí, spřažení, výměna.
- ČSN ISO 13822 / ČSN 73 0038.

@otazky
Q: Jak postupuješ při rekonstrukci a zesílení stávající ocelové konstrukce?
A: Provedu průzkum (zaměření, úbytky korozí, trhliny, spoje, PKO) a materiálové zkoušky (druh oceli, svařitelnost, houževnatost), statický přepočet podle ČSN ISO 13822 a ČSN 73 0038 s aktualizovanými vlastnostmi, únavové posouzení. Navrhnu zesílení (zvětšení průřezu šroubováním nebo svařováním, změna systému, předpětí, spřažení, výměna prvků, CFRP), postup provádění (odlehčení, svařování na zatížené konstrukci), obnovu PKO a požární ochrany.

Q: Proč je důležité zjistit druh historické oceli?
A: Svářková ocel (do konce 19. stol.) je vrstevnatá se struskovými vměstky, má nízkou pevnost kolmo k vrstvám a není svařitelná; plávková ocel může mít vyšší obsah fosforu, síry a dusíku (křehnutí, omezená svařitelnost). Od druhu oceli se odvíjí návrhové hodnoty pevnosti a způsob zesílení (šroubování místo svařování).

MC: Svářková ocel se při zesilování připojuje přednostně:
+ šrouby nebo nýty
- svary
- lepením bez úpravy
- pájením
E: Je nesvařitelná.

MC: Která norma se používá pro hodnocení existujících konstrukcí v ČR (spolu s ČSN ISO 13822)?
+ ČSN 73 0038
- ČSN 73 6201
- ČSN EN 1090-2
- ČSN 73 0802
E: ČSN 73 0038 Hodnocení a ověřování existujících konstrukcí – doplňující ustanovení.

## OD-16 | Dřevěné konstrukce, požadavky na materiál, pevnosti

### Materiály
- **Rostlé dřevo** – jehličnaté třídy **C14–C50**, listnaté **D18–D80** (ČSN EN 338); třídění vizuální (ČSN 73 2824-1: S8, S10, S13) nebo strojové.
- **Lepené lamelové dřevo (GL)** – GL20h–GL32h (h – homogenní), GL…c (kombinované) (ČSN EN 14080).
- **Vrstvené dřevo LVL**, **křížem lepené dřevo CLT** (masivní desky), **OSB**, překližky, dřevovláknité desky.

### Vlastnosti
- **Anizotropie** – pevnosti a tuhosti rovnoběžně s vlákny mnohem vyšší než kolmo k vláknům (tlak kolmo ~ 2,5 MPa, tah kolmo ~ 0,4 MPa).
- **C24 (orientačně):** fm,k = 24 MPa, ft,0,k = 14,5, fc,0,k = 21, fv,k = 4,0, E0,mean = 11 GPa, ρk = 350 kg/m³.
- **Vlhkost** – **třídy provozu 1, 2, 3** (1 – vnitřní vytápěné, 2 – kryté venkovní, 3 – nekryté venkovní); vliv na pevnost, dotvarování, sesychání a bobtnání.
- **Trvání zatížení** – **třídy trvání** (stálé, dlouhodobé, střednědobé, krátkodobé, okamžité).
- Návrhová pevnost **Xd = kmod · Xk / γM**; **kmod** podle třídy provozu a trvání zatížení (např. 0,6 stálé, 0,8 střednědobé, 0,9 krátkodobé – třída 1/2); **γM** = 1,3 (rostlé), 1,25 (lepené), 1,2 (LVL); dotvarování **kdef** (0,6 / 0,8 / 2,0 pro třídy 1/2/3 u rostlého dřeva).
- **Vady:** suky, trhliny, odklon vláken, reakční dřevo, hniloba – vliv na třídu pevnosti.

### Trvanlivost a ochrana
- **Třídy použití 1–5** (ČSN EN 335) podle ohrožení biotickými škůdci (houby, hmyz).
- **Konstrukční ochrana** (přednostně) – zastřešení, přesahy, odvětrání, odstup od terénu, odvodnění, krytí čel.
- **Chemická ochrana** – impregnace (tlaková), nátěry.
- **Požár** – dřevo hoří, ale předvídatelně **odhořívá** (rychlost βn ~ **0,65–0,8 mm/min**), zbytkový průřez má plnou pevnost → návrh metodou účinného (redukovaného) průřezu (EN 1995-1-2); kritické jsou ocelové spojovací prostředky.

### Klíčové body
- C14–C50, D18–D80, GL; C24: fm,k = 24 MPa.
- Xd = kmod·Xk/γM; třídy provozu 1–3 a trvání zatížení; kdef.
- Konstrukční ochrana; odhořívání ~0,7 mm/min.

@otazky
Q: Jak se stanoví návrhová pevnost dřeva podle ČSN EN 1995-1-1?
A: Xd = kmod·Xk/γM, kde Xk je charakteristická pevnost podle třídy (např. C24, GL24h), kmod je modifikační součinitel podle třídy provozu (vlhkost, 1–3) a třídy trvání zatížení (nejkratší trvání v kombinaci), γM dílčí součinitel materiálu (1,3 rostlé dřevo, 1,25 lepené lamelové, 1,2 LVL). Pro MSP se dotvarování zohlední součinitelem kdef.

Q: Jaké jsou zásady ochrany dřevěných konstrukcí?
A: Přednostně konstrukční ochrana – zabránit dlouhodobému zvlhčení (zastřešení, přesahy, odvětrání, odstup od terénu a zdiva, krytí čel, odvodnění, okapnice), volba trvanlivé dřeviny a třídy použití podle EN 335; chemická ochrana (impregnace, nátěry) tam, kde nestačí; požární ochrana (dimenzování na odhořívání, ochrana ocelových spojovacích prostředků, obklady).

MC: Charakteristická pevnost v ohybu dřeva třídy C24 je:
+ 24 MPa
- 14 MPa
- 30 MPa
- 2,4 MPa
E: Číslo ve třídě udává fm,k v MPa.

MC: Dřevo v nekrytém venkovním prostředí patří do třídy provozu:
+ 3
- 1
- 2
- 5
E: 1 vnitřní vytápěné, 2 kryté venkovní, 3 nekryté venkovní.

MC: Jaký je dílčí součinitel γM pro lepené lamelové dřevo?
+ 1,25
- 1,30
- 1,00
- 1,50
E: Rostlé 1,3, lepené lamelové 1,25, LVL 1,2.

## OD-17 | Střešní konstrukce, krovy, soustavy, styky

### Tradiční krovy
- **Krokevní soustava** – dvojice krokví opřené o sebe a o **pozednici** (vazný trám); **hambalková** soustava – krokve spojené **hambalkem** (zmenšení rozpětí krokví, tah/tlak podle zatížení).
- **Vaznicová soustava** – krokve uložené na **vaznicích** (pozednice, středové, vrcholová), vaznice nesené **plnými vazbami** (stolice): **stojatá stolice** (sloupky), **ležatá stolice** (šikmé sloupky – volný podkroví), s pásky a vzpěrami.
- **Věšadlová a vzpěradlová** soustava – pro větší rozpětí bez vnitřních podpor (věšák zavěšuje vazný trám).
- **Kombinované a historické** soustavy.

### Moderní střešní konstrukce
- **Příhradové vazníky** se **styčníkovými deskami** s prolisovanými trny (vazníky z hranolů, rozpětí do ~25–30 m), lepené vazníky (GL), rámy, oblouky, deskové CLT střechy.

### Tesařské spoje
- **Čep a dlab**, **plátování** (přeplátování), **osedlání**, **přeložení**, zapuštění, **rybinové** spoje, **zubové** spoje (vzpěry), kampování; přenos sil hlavně tlakem a kontaktem.

### Mechanické spoje (ČSN EN 1995-1-1, kap. 8)
- Kolíkové spojovací prostředky – **hřebíky, vruty, svorníky, kolíky** (návrh podle Johansenovy teorie), **hmoždíky** (kroužkové, desky s trny – Bulldog, Geka), **styčníkové desky s prolisovanými trny**, ocelové plechy a úhelníky, **vruty se závitem po celé délce**.

### Ztužení a kotvení
- **Zavětrování** – podélné ztužení (pásky, větrová ztužidla, diagonální prkna, OSB desky), stabilizace tlačených prvků (vazníků – montážní a trvalé ztužení), **kotvení krovu** proti sání větru (pozednice kotevní šrouby, ocelové pásky do věnce).

### Klíčové body
- Krokevní, hambalková, vaznicová (stojatá/ležatá stolice), věšadlová, vzpěradlová soustava.
- Tesařské spoje vs. mechanické (Johansen).
- Zavětrování a kotvení proti sání.

@otazky
Q: Jaké krovové soustavy znáš?
A: Krokevní (krokve opřené o sebe a o pozednici/vazný trám), hambalková (krokve spojené hambalkem), vaznicová (krokve na vaznicích nesených plnými vazbami se stojatou nebo ležatou stolicí), věšadlová a vzpěradlová (větší rozpětí bez vnitřních podpor), kombinované; moderní příhradové vazníky se styčníkovými deskami, lepené vazníky a rámy.

Q: Jaké druhy spojů se používají v dřevěných konstrukcích?
A: Tesařské spoje (čep a dlab, plátování, osedlání, přeložení, zapuštění, rybina, zubové spoje) přenášející síly kontaktem; mechanické spoje s kolíkovými prostředky (hřebíky, vruty, svorníky, kolíky – návrh podle Johansenovy teorie), hmoždíky (kroužkové, Bulldog, Geka), styčníkové desky s prolisovanými trny, ocelové plechy a úhelníky, lepené spoje.

MC: Ve vaznicové soustavě nesou krokve:
+ vaznice podporované plnými vazbami (stolicemi)
- hambalky
- věšáky
- jen pozednice
E: Plné vazby se stojatou nebo ležatou stolicí nesou vaznice.

MC: Ležatá stolice se volí, když:
+ je požadován volný prostor podkroví bez svislých sloupků uprostřed
- má krov velmi malé rozpětí
- střecha je plochá
- krov nemá vaznice
E: Šikmé sloupky jsou u obvodu.

## OD-18 | Dřevěné plnostěnné a příhradové nosníky, styky

### Plnostěnné nosníky
- **Rostlé hranoly** (do ~6–8 m), **lepené lamelové** – přímé, **sedlové** (dvojitě sklonité), **zakřivené**, s proměnnou výškou, rozpětí 10–40 m (i více).
- **I nosníky** s pásnicemi z dřeva/LVL a stojinou z OSB nebo překližky (lehké stropy, střechy), **skříňové** nosníky.
- **Posouzení:** ohyb (u nosníků s proměnnou výškou a sklonem – napětí na skloněném okraji, interakce s tlakem/tahem kolmo k vláknům), smyk (kcr – vliv trhlin), **klopení** (kcrit), **tlak kolmo k vláknům** u podpor, **tah kolmo k vláknům ve vrcholové oblasti** sedlových a zakřivených nosníků (objemový efekt – kvol, kdis; zesílení vlepovanými tyčemi nebo vruty), průhyby (dotvarování kdef), kmitání stropů.

### Příhradové nosníky
- Pásy a výplňové pruty z hranolů nebo lepeného dřeva; rozpětí 10–30+ m.
- **Styčníky:** styčníkové desky s prolisovanými trny (průmyslová výroba), vložené ocelové plechy s kolíky / svorníky (velké síly), hmoždíky, tesařské spoje (zubové).
- Posouzení: pruty na tah/tlak (vzpěr kc), ohyb od mimostyčníkového zatížení, **excentricity a poddajnost** styčníků (vliv na deformace), ztužení tlačených pásů.

### Návrh spojů (ČSN EN 1995-1-1, kap. 8)
- **Johansenova teorie (European Yield Model)** – únosnost kolíkových spojů z otlačení dřeva (fh,k) a plastických momentů spojovacího prostředku (My,Rk) pro různé způsoby porušení + lanový efekt.
- **Účinný počet** prostředků v řadě **nef < n**, minimální **roztečné a okrajové vzdálenosti** (a1–a4), riziko **rozštěpení** a **blokového vytržení**, **tah kolmo k vláknům** u přípojů (odtržení – rozštěpení nosníku).
- Poddajnost spojů (Kser, Ku) – deformace a rozdělení sil.

### Klíčové body
- Sedlové a zakřivené nosníky: tah kolmo k vláknům ve vrcholu.
- Příhrady: styčníkové desky, ocelové plechy s kolíky; poddajnost styčníků.
- Johansen, nef, vzdálenosti, štěpení.

@otazky
Q: Na co dáváš pozor při návrhu sedlového nebo zakřiveného lepeného nosníku?
A: Na ohybová napětí na skloněném okraji (interakce s tlakem/tahem kolmo k vláknům a smykem), na tah kolmo k vláknům ve vrcholové oblasti (objemový efekt, zesílení vlepovanými tyčemi nebo celozávitovými vruty), na redukci pevnosti v zakřivené části (poloměr vs. tloušťka lamel), klopení, smyk, tlak kolmo k vláknům v uložení a průhyb s dotvarováním.

Q: Jak se navrhují kolíkové spoje dřevěných konstrukcí?
A: Podle Johansenovy teorie (European Yield Model) – únosnost na jeden střih se určí jako minimum z možných způsobů porušení (otlačení dřeva v jednom nebo obou prvcích, vznik jednoho nebo dvou plastických kloubů ve spojovacím prostředku), plus příspěvek lanového efektu. Dále účinný počet prostředků v řadě nef, minimální roztečné a okrajové vzdálenosti, posouzení blokového vytržení, rozštěpení a tahu kolmo k vláknům, poddajnost spoje.

MC: Ve vrcholové oblasti sedlového lepeného nosníku je kritické namáhání:
+ tahem kolmo k vláknům
- tlakem rovnoběžně s vlákny
- kroucením
- únava
E: Pevnost v tahu kolmo k vláknům je velmi nízká.

MC: Účinný počet spojovacích prostředků v řadě nef je:
+ menší než skutečný počet
- vždy roven skutečnému počtu
- větší než skutečný počet
- roven polovině vždy
E: Nerovnoměrné rozdělení sil a riziko štěpení.

## OD-19 | Lepené konstrukce

### Lepené lamelové dřevo (glulam, GL)
- Slepené **lamely** (tloušťky obvykle **33–45 mm**) s vlákny rovnoběžně; lamely nadstavovány **zubovitými (prstovými) spoji**.
- **Lepidla** – melamin-močovinoformaldehydová (MUF), fenol-resorcinová (PRF), polyuretanová (PUR); typ podle třídy provozu (venkovní – typ I).
- Třídy **GL20h–GL32h** (homogenní), **GL…c** (kombinované – kvalitnější lamely na okrajích).
- Výroba v řízených podmínkách – vlhkost lamel **8–15 %**, kontroly kvality lepení (**delaminační zkoušky**, **zkoušky smyku** lepených spár, zkoušky zubovitých spojů), ČSN EN 14080.

### Výhody
- Velké průřezy a délky (až desítky metrů), **libovolné tvary** (zakřivení, proměnná výška), homogenita a vyšší pevnost (rozptýlení vad), rozměrová stálost, vzhled, nízká hmotnost, příznivá požární odolnost (odhořívání).

### Další lepené materiály
- **CLT** (křížem lepené dřevo) – masivní desky a stěny, vícepodlažní dřevostavby.
- **LVL** – vrstvené dýhy, vysoká pevnost, nosníky a desky.
- **Duo/trio hranoly** (KVH), lepené I nosníky.

### Použití a zásady
- Haly velkých rozpětí (rámy, oblouky, vazníky – 30–100 m), mosty a lávky, střechy sportovních hal, vícepodlažní budovy.
- **Zakřivení** – poloměr ohybu omezen podle tloušťky lamel (redukce pevnosti při malém r/t), tah kolmo k vláknům.
- **Ochrana** – vlhkost (trhliny od sesychání, změny vlhkosti), konstrukční ochrana zejména u mostů (zastřešení, krytí horních ploch), UV.
- **Spoje** – vložené ocelové plechy s kolíky, vlepované tyče, celozávitové vruty.

### Klíčové body
- Lamely 33–45 mm, zubovité spoje, lepidla MUF/PRF/PUR.
- GL24h–GL32h; kontrola lepení (delaminace, smyk).
- Velká rozpětí a tvary; ochrana proti vlhkosti.

@otazky
Q: Co je lepené lamelové dřevo a jaké má výhody?
A: Nosné prvky ze slepených lamel (33–45 mm) s rovnoběžnými vlákny, lamely nadstavované zubovitými spoji, lepené konstrukčními lepidly (MUF, PRF, PUR), třídy GL20–GL32 h/c dle EN 14080. Výhody: velké průřezy a délky, zakřivené a proměnné tvary, homogenita a vyšší pevnost (rozptýlení vad), rozměrová stálost, nízká hmotnost, vzhled, dobrá požární odolnost.

Q: Jak se kontroluje kvalita lepených konstrukcí?
A: Kontrolou vstupních lamel (třídění, vlhkost 8–15 %), řízením lepení (lepidlo, nános, lisovací tlak, teplota, doba), zkouškami zubovitých spojů v ohybu, delaminačními zkouškami a zkouškami smyku lepených spár na vzorcích, rozměrovou kontrolou; výroba v certifikovaném závodě podle ČSN EN 14080.

MC: Typická tloušťka lamel lepeného lamelového dřeva je:
+ 33–45 mm
- 5–10 mm
- 80–100 mm
- 150 mm
E: Tenčí lamely se používají u silně zakřivených prvků.

MC: Písmeno „c" v označení GL28c znamená:
+ kombinovaný průřez (lamely různých tříd)
- certifikovaný výrobek
- zakřivený nosník
- pro venkovní použití
E: h = homogenní, c = kombinovaný.

## OD-20 | Zesilování dřevěných konstrukcí

### Příčiny poruch
- **Biotické napadení** – dřevokazné houby (dřevomorka domácí, koniofora, trámovka – vyžadují vlhkost > ~20 %), dřevokazný hmyz (tesařík krovový, červotoč).
- **Vlhkost** (zatékání, kondenzace, kontakt se zdivem), **přetížení**, **dotvarování** (průhyby), **uvolnění a degradace spojů**, sesychání a trhliny, chybějící ztužení, nevhodné zásahy (odstranění prvků), požár.

### Průzkum
- Vizuální a poklepový, **vlhkoměr**, **odporové vrtání** (resistograf), ultrazvuk, sondy, identifikace škůdců, mykologický posudek, zaměření deformací, přepočet únosnosti.

### Metody zesílení a opravy
- **Odstranění příčiny** (zatékání, vlhkost), **sanace** – odstranění napadených částí, fungicidní a insekticidní ošetření, **horký vzduch** (likvidace hmyzu), u dřevomorky radikální zásah včetně zdiva.
- **Protézování** – nahrazení poškozených částí novým dřevem (plátování, šikmý spoj se svorníky), **epoxidové protézy** s vlepenými tyčemi (zhlaví trámů ve zdivu).
- **Příložky** – dřevěné (svorníky, hmoždíky), ocelové (pásnice, U profily), sevření.
- **Vlepované tyče** (ocel, FRP) – zesílení na ohyb, tah kolmo k vláknům, spoje.
- **Celozávitové vruty** – zesílení tahu kolmo k vláknům, smyku, uložení (tlak kolmo k vláknům), spojení prvků.
- **Spřažení s betonovou deskou** (dřevobetonové stropy) – zvýšení únosnosti a tuhosti stropů (spřahovací vruty, hmoždíky, zářezy).
- **Přidání podpor**, vzpěr, táhel, **doplnění ztužení**, výměna prvků, zesílení FRP lamelami.
- **Památky** – zachování autenticity, tradiční tesařské postupy, vratnost.

### Klíčové body
- Nejprve odstranit příčinu (vlhkost) a sanovat škůdce.
- Protézy, příložky, vlepované tyče, celozávitové vruty, dřevobetonové spřažení.

@otazky
Q: Jaké metody zesilování dřevěných konstrukcí znáš?
A: Protézování (výměna poškozených částí dřevem nebo epoxidovými protézami s vlepenými tyčemi), příložky dřevěné a ocelové, vlepované ocelové nebo FRP tyče, celozávitové vruty (tah kolmo k vláknům, smyk, uložení), spřažení s betonovou deskou (dřevobetonové stropy), FRP lamely, přidání podpor, vzpěr, táhel a ztužení, výměna prvků; vždy spolu s odstraněním příčiny a sanací škůdců.

Q: Jak postupuješ při zjištění napadení krovu dřevokaznou houbou?
A: Zjistím a odstraním zdroj vlhkosti (zatékání, kondenzace), určím druh houby a rozsah napadení (mykologický průzkum, odporové vrtání). Napadené dřevo odstraním s přesahem do zdravého, u dřevomorky sanuji i zdivo, ošetřím fungicidy, nahradím prvky nebo protézuji, staticky přepočítám a zajistím konstrukční ochranu a větrání.

MC: Dřevokazné houby se rozvíjejí zejména při vlhkosti dřeva:
+ nad přibližně 20 %
- pod 10 %
- přesně 12 %
- vlhkost na ně nemá vliv
E: Proto je hlavní ochranou udržení dřeva suchého.

MC: Spřažení dřevěného stropu s betonovou deskou:
+ zvyšuje únosnost a tuhost stropu
- snižuje hmotnost stropu
- odstraňuje potřebu ochrany dřeva
- zvyšuje riziko biotického napadení vždy
E: Beton v tlaku, dřevo v tahu, spřahovací prostředky přenášejí smyk.

## OD-21 | Zatížení a tuhost konstrukcí při montáži

### Proč jsou montážní stavy kritické
- Konstrukce je **neúplná** – chybí ztužení, spřažení, stropní tabule, plášť; prvky mají jiné okrajové podmínky (volné konce, nezajištěné tlačené pásy) → **nižší tuhost a stabilita** než v konečném stavu.
- Velká část havárií vzniká **během montáže**.

### Zatížení při montáži (ČSN EN 1991-1-6)
- Vlastní tíha, montážní zařízení a materiál, pracovníci, **vítr** (s dobou návratu podle délky montáže), sníh (zimní montáž), betonáž (čerstvý beton u spřažených), **imperfekce**, **dynamické účinky** zdvihu (uvolnění, rázy), zatížení od napínání (lana, předpětí), nesymetrie.

### Stabilita a tuhost
- **Klopení** nosníků a vazníků bez zavětrování (zejména štíhlé lepené nosníky a příhradové vazníky – při zdvihu a po osazení), **vzpěr** volně stojících sloupů, **překlopení** rámů, ztráta stability ve zdvihu (rozepření, vahadla, více závěsných bodů).
- **Dočasná ztužení** – montážní ztužidla, kotevní lana, vzpěry, dočasné podpěry; montáž začíná **ztuženým polem**, k němuž se připojují další.
- Poddajnost spojů v montáži (neutažené šrouby), tuhost dočasných podpor a jejich základů.

### Organizace
- **Technologický postup montáže / montážní projekt** (EN 1090-2 – „metoda montáže" a výpočet montážních stavů), posloupnost montáže, polohy jeřábů, zdvihací prostředky a vázací schémata, kontrola geometrie, podmínky (vítr – limitní rychlost pro zdvih), BOZP, odpovědnosti.
- Dřevo: vlhkost a sesychání, ochrana prvků před deštěm během montáže.

### Klíčové body
- Montážní stav = neúplné ztužení → klopení, vzpěr, překlopení.
- Začít ztuženým polem, dočasná ztužidla, montážní projekt.
- EN 1991-1-6 (zatížení), EN 1090-2 (metoda montáže).

@otazky
Q: Proč jsou montážní stavy často rozhodující a jak se zajišťuje stabilita během montáže?
A: Konstrukce je neúplná – chybí ztužidla, stropní tabule, spřažení a plášť, prvky mají nezajištěné tlačené části, proto mají nižší tuhost a hrozí klopení, vzpěr a překlopení, navíc působí montážní zatížení, vítr a dynamika zdvihu. Stabilita se zajišťuje montážním projektem (posloupnost, výpočet montážních stavů), začátkem montáže ve ztuženém poli, dočasnými ztužidly, kotevními lany a podpěrami, vhodnými vázacími prostředky (vahadla) a omezením montáže při větru.

Q: Co obsahuje technologický postup (projekt) montáže?
A: Popis metody a posloupnosti montáže, výpočet montážních stavů (stabilita, dočasná ztužení a podpory, zdvihy), volbu a umístění jeřábů a zdvihacích prostředků, vázací schémata a hmotnosti dílců, požadavky na geometrii a tolerance, utahování spojů, dočasná a trvalá kotvení, meteorologické limity, kontrolní body a BOZP.

MC: Kterým polem se obvykle začíná montáž ocelové haly?
+ polem se ztužidly (ztuženým polem)
- libovolným krajním polem bez ztužení
- středním polem bez ztužení
- štítem bez sloupů
E: Ztužené pole poskytne stabilní základ pro připojení dalších vazeb.

MC: Typickým rizikem při zdvihu štíhlého lepeného nosníku je:
+ klopení
- únava
- koroze
- smršťování
E: Proto se používají vahadla a více závěsných bodů.
