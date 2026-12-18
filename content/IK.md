# Inženýrské konstrukce – obecná témata

## IK-1 | Soustava EN, národní přílohy, porovnání s ČSN

### Eurokódy
| Norma | Obsah |
|---|---|
| EN 1990 | Zásady navrhování (spolehlivost, kombinace, příl. A2 mosty) |
| EN 1991 | Zatížení (1-1 tíhy a užitná, 1-2 požár, 1-3 sníh, 1-4 vítr, 1-5 teplota, 1-6 provádění, 1-7 mimořádná, 2 mosty, 3 jeřáby, 4 sila a nádrže) |
| EN 1992 | Betonové konstrukce (1-1, 1-2 požár, 2 mosty, 3 nádrže) |
| EN 1993 | Ocelové (1-1 … 1-12, 2 mosty, 3 stožáry a komíny, 4 sila a nádrže, 5 piloty, 6 jeřábové dráhy) |
| EN 1994 | Spřažené ocelobetonové (1-1, 1-2, 2 mosty) |
| EN 1995 | Dřevěné (1-1, 1-2, 2 mosty) |
| EN 1996 | Zděné |
| EN 1997 | Geotechnika (1 obecně, 2 průzkum) |
| EN 1998 | Seizmicita (2 mosty) |
| EN 1999 | Hliníkové |

### Národní příloha (NP)
- Eurokód stanoví postupy; **národně stanovené parametry (NDP)** – hodnoty dílčích součinitelů, ψ, mapy (sníh, vítr, teplota, seizmicita), volba postupů – určuje **národní příloha** každého státu.
- NP může dále odkazovat na **doplňující informace (NCCI)**; nesmí měnit principy.
- V ČR vydává ÚNMZ/ČAS jako ČSN EN; u mostů další národní normy (ČSN 73 6200, 6201, 6221, 6222, 6209…) a resortní předpisy.
- Připravuje se **2. generace Eurokódů** (přepracované a rozšířené normy, např. hodnocení existujících konstrukcí, FRP, sklo), zavádění v následujících letech.

### Porovnání s původními ČSN
- Obě soustavy používají **metodu mezních stavů** s dílčími součiniteli.
- Původní ČSN: zatížení ČSN 73 0035, beton ČSN 73 1201, ocel ČSN 73 1401, mosty ČSN 73 6203 (zatížení), 73 6205 (ocelové), 73 6206 (betonové); součinitele zatížení a materiálů, **součinitele kombinace**.
- Eurokódy: jednotná koncepce spolehlivosti (EN 1990), kombinace 6.10 nebo 6.10a/b, **ψ0, ψ1, ψ2**, jiné modely zatížení (LM1, LM71), důraz na **trvanlivost** (stupně prostředí), únavu, robustnost, harmonizace s výrobkovými normami (CE).
- Přechodné období skončilo, ČSN byly zrušeny; pro hodnocení existujících konstrukcí se uplatní ČSN ISO 13822 a ČSN 73 0038.

### Klíčové body
- EN 1990–1999; NP stanoví NDP a mapy.
- Stejná filozofie mezních stavů, jiné modely a součinitele.

@otazky
Q: Popiš soustavu Eurokódů.
A: EN 1990 – zásady navrhování, EN 1991 – zatížení (včetně mostů 1991-2), EN 1992 – beton, 1993 – ocel, 1994 – spřažené, 1995 – dřevo, 1996 – zdivo, 1997 – geotechnika, 1998 – seizmicita, 1999 – hliník. Každá má obecné části (1-1) a části pro požár (1-2) a mosty (-2) apod. V ČR platí jako ČSN EN s národními přílohami.

Q: Co obsahuje národní příloha Eurokódu?
A: Národně stanovené parametry (hodnoty dílčích součinitelů, kombinačních součinitelů ψ, klimatické mapy sněhu, větru, teploty, seizmicity), volbu z alternativních postupů, rozhodnutí o použití informativních příloh a odkazy na doplňující nerozporné informace (NCCI). Nesmí měnit principy normy.

Q: V čem se liší Eurokódy od původních ČSN?
A: Obě vycházejí z metody mezních stavů, ale Eurokódy mají jednotnou koncepci spolehlivosti (EN 1990), jiné modely zatížení (LM1, LM71), kombinační součinitele ψ0/ψ1/ψ2 a kombinace 6.10 nebo 6.10a/b, systematické požadavky na trvanlivost, únavu a robustnost, vazbu na harmonizované výrobkové normy a evropskou spolupráci; národní specifika jen v NP.

MC: Která část Eurokódu obsahuje zatížení mostů dopravou?
+ ČSN EN 1991-2
- ČSN EN 1990
- ČSN EN 1992-2
- ČSN EN 1991-1-7
E: EN 1991-2 Zatížení mostů dopravou; EN 1992-2 je navrhování betonových mostů.

MC: Kdo stanovuje hodnoty národně stanovených parametrů?
+ národní příloha daného státu
- CEN v hlavním textu normy
- projektant podle uvážení
- výrobce materiálu
E: NDP jsou v národní příloze.

## IK-2 | Zatížení konstrukcí všeobecně

### Klasifikace zatížení (ČSN EN 1990)
- **Podle proměnnosti v čase:** stálá **G** (vlastní tíha, ostatní stálé, předpětí P, zemní tlak, sedání), proměnná **Q** (užitná, doprava, sníh, vítr, teplota), mimořádná **A** (náraz, výbuch, požár), seizmická **AE**.
- **Podle proměnnosti v prostoru:** pevná / volná.
- **Podle odezvy:** statická / dynamická.
- **Podle původu:** přímá (síly) / nepřímá (vynucená přetvoření – teplota, smršťování, sedání).

### Hodnoty zatížení
- **Charakteristická hodnota** – stálá obvykle střední hodnota; proměnná 98% kvantil ročních maxim (doba návratu 50 let) pro klimatická zatížení.
- **Reprezentativní hodnoty proměnných:** kombinační **ψ0·Qk**, častá **ψ1·Qk**, kvazistálá **ψ2·Qk**.
- **Návrhová hodnota** Fd = γF · Frep.

### Objemové tíhy (EN 1991-1-1, orientačně)
| Materiál | γ [kN/m³] |
|---|---|
| Železobeton | 25 |
| Prostý beton | 24 |
| Ocel | 77–78,5 |
| Asfalt (vozovka) | 24–25 |
| Štěrkové lože | 20 |
| Dřevo (C24) | ~4,2 |
| Zdivo cihelné | 15–18 |

### Užitná zatížení pozemních staveb (EN 1991-1-1)
- Kategorie A (obytné, 1,5–2,0 kN/m²), B (kanceláře 2,5–3,0), C (shromažďovací 3,0–5,0), D (obchody 4,0–5,0), E (sklady ≥ 7,5), F/G (garáže), H (střechy nepochůzné 0,75).

### Klíčové body
- G, Q, A, AE; charakteristické a reprezentativní hodnoty (ψ0, ψ1, ψ2).
- ŽB 25 kN/m³, ocel 78,5 kN/m³.

@otazky
Q: Jak se klasifikují zatížení podle ČSN EN 1990?
A: Podle proměnnosti v čase: stálá (G, P), proměnná (Q), mimořádná (A), seizmická (AE). Podle proměnnosti v prostoru: pevná a volná. Podle povahy odezvy: statická a dynamická. Podle původu: přímá (síly) a nepřímá (vynucená přetvoření).

Q: Co jsou reprezentativní hodnoty proměnného zatížení?
A: Charakteristická Qk, kombinační ψ0·Qk (pro současné působení s hlavním proměnným zatížením v MSÚ a v charakteristické kombinaci MSP), častá ψ1·Qk (časté kombinace, mimořádné situace), kvazistálá ψ2·Qk (dlouhodobé účinky, kvazistálá kombinace, seizmická situace).

MC: Jaká je objemová tíha železobetonu podle ČSN EN 1991-1-1?
+ 25 kN/m³
- 22 kN/m³
- 20 kN/m³
- 28 kN/m³
E: Prostý beton 24, ŽB 25 kN/m³ (+1 kN/m³ pro čerstvý beton).

MC: Charakteristická hodnota klimatického zatížení odpovídá době návratu:
+ 50 let
- 10 let
- 100 let
- 1000 let
E: 98% kvantil ročních maxim ≈ doba návratu 50 let.

## IK-3 | Účinky větru

### Postup podle ČSN EN 1991-1-4
1. **Výchozí základní rychlost větru vb,0** – z mapy větrných oblastí ČR (NP): oblasti I–V s hodnotami **22,5 / 25 / 27,5 / 30 / 36 m/s**.
2. **Základní rychlost** vb = cdir · cseason · vb,0 (obvykle 1,0).
3. **Střední rychlost** vm(z) = cr(z) · co(z) · vb – drsnost terénu (**kategorie terénu 0–IV**: 0 moře, I jezera, II venkov, III předměstí, IV města) a orografie.
4. **Turbulence** Iv(z), **maximální dynamický tlak** qp(z) = [1 + 7 Iv(z)] · ½ ρ vm²(z) = ce(z) · qb; ρ = 1,25 kg/m³.
5. **Síla** Fw = **cs·cd · cf · qp(ze) · Aref**, nebo tlaky we = qp · cpe (vnější), wi = qp · cpi (vnitřní).
- **cs·cd** – konstrukční součinitel (nesoučasnost špiček a dynamická odezva), u běžných konstrukcí 1,0.
- **cf, cp** – součinitele síly a tlaku podle tvaru (válce, hranoly, příhrady, střechy).

### Dynamické a aeroelastické jevy
- **Vírové buzení** (Karmánova řada) – kritická rychlost v_crit = b·n / St (Strouhalovo číslo); komíny, závěsy, lávky.
- **Galopování** – nesymetrické průřezy, ledová námraza na lanech.
- **Flutter (třepetání)** – štíhlé mosty s nízkou torzní tuhostí.
- **Interferenční galopování, buffeting**, deštěm a větrem buzené kmitání lan.
- Ochrana: tvar (aerodynamické nosy, spirály na komínech), tlumiče, tuhost.

### Mosty (kap. 8)
- Síla na mostovku ve směru x (příčně), y, z (svisle – zdvih), u nezatíženého mostu a s dopravou (výška vozidel 2 m na PK, 4 m na železnici → zvětšená plocha), kombinace s dopravou omezena (vb ≤ 23 m/s s dopravou PK).

### Klíčové body
- vb,0 z mapy (22,5–36 m/s), kategorie terénu 0–IV, qp(z) = ce(z) qb.
- Fw = cs cd · cf · qp · Aref.
- Dynamika: vírové buzení, galopování, flutter.

@otazky
Q: Popiš postup stanovení zatížení větrem podle ČSN EN 1991-1-4.
A: Z mapy NP určit vb,0 (oblasti I–V), vb = cdir·cseason·vb,0. Pro výšku z a kategorii terénu (0–IV) určit součinitel drsnosti, orografie, intenzitu turbulence a maximální dynamický tlak qp(z) = ce(z)·qb, qb = ½ρvb². Síla Fw = cs·cd·cf·qp(ze)·Aref nebo tlaky we = qp·cpe. U citlivých konstrukcí posoudit dynamickou odezvu a aeroelastické jevy.

Q: Co je vírové buzení a jak se mu brání?
A: Za obtékaným tělesem se střídavě odtrhávají víry (Karmánova řada) s frekvencí úměrnou rychlosti větru; pokud se shoduje s vlastní frekvencí konstrukce (kritická rychlost v = b·n/St), vzniká rezonanční kmitání kolmo ke směru větru. Ochrana: změna tvaru (spirálová žebra na komínech, aerodynamické úpravy), zvýšení tlumení (tlumiče), změna tuhosti/frekvence, propojení závěsů.

MC: Kategorie terénu IV podle ČSN EN 1991-1-4 představuje:
+ oblasti, kde je nejméně 15 % povrchu pokryto budovami s průměrnou výškou nad 15 m
- otevřené moře
- venkov s nízkou vegetací
- jezera bez překážek
E: 0 moře, I jezera, II venkov, III předměstí/lesy, IV města.

MC: Jaká je výchozí základní rychlost větru ve větrné oblasti II v ČR?
+ 25 m/s
- 22,5 m/s
- 27,5 m/s
- 30 m/s
E: I 22,5; II 25; III 27,5; IV 30; V 36 m/s.

MC: Flutter je aeroelastický jev typický pro:
+ štíhlé mosty s nízkou torzní tuhostí
- masivní betonové pilíře
- krátké rámové propustky
- zděné stěny
E: Tacoma Narrows 1940.

## IK-4 | Zatížení sněhem

### ČSN EN 1991-1-3
- **Zatížení sněhem na střeše:** **s = μi · Ce · Ct · sk**.
- **sk** – charakteristická hodnota na zemi z **mapy sněhových oblastí ČR**: I 0,7; II 1,0; III 1,5; IV 2,0; V 2,5; VI 3,0; VII 4,0; VIII > 4,0 kN/m² (horské oblasti individuálně).
- **Ce** – součinitel expozice (0,8 otevřená, 1,0 normální, 1,2 chráněná krajina).
- **Ct** – tepelný součinitel (1,0; snížení u prosklených vytápěných střech).
- **μi** – tvarový součinitel: sedlová/pultová střecha μ1 = **0,8** pro sklon 0–30°, lineárně klesá k 0 při 60°; válcové střechy, **návěje** u výškových rozdílů a atik (μ až ~2–4), přilehlé střechy.
- **Uspořádání:** nenavátý a navátý sníh (nesymetrické rozložení).
- **Mimořádná** zatížení sněhem (výjimečné návěje, výjimečné sk v některých oblastech – NP).
- Další: převis sněhu na okraji střechy, zatížení zachytávačů sněhu.

### Mosty
- Sníh se na mostech PK obvykle **nekombinuje** s dopravou (výjimečně u krytých mostů, lávek a pohyblivých mostů nebo v horských oblastech), uvažuje se u lávek (bez davu) a střech nad mosty.

### Klíčové body
- s = μi·Ce·Ct·sk; μ1 = 0,8 do 30°, 0 nad 60°.
- Návěje a nesymetrie jsou častou příčinou havárií střech.

@otazky
Q: Jak se stanoví zatížení sněhem na střeše?
A: s = μi·Ce·Ct·sk, kde sk je charakteristická hodnota na zemi podle sněhové oblasti (mapa NP), Ce součinitel expozice, Ct tepelný součinitel a μi tvarový součinitel podle sklonu a tvaru střechy (sedlová 0,8 do 30°, klesá k nule při 60°, návěje u výškových rozdílů). Uvažuje se nenavátý i navátý (nesymetrický) případ, případně mimořádné návěje.

MC: Tvarový součinitel μ1 pro sedlovou střechu se sklonem 20° je:
+ 0,8
- 1,0
- 0,4
- 1,6
E: Pro sklon 0°–30° je μ1 = 0,8.

MC: Jaká je charakteristická hodnota zatížení sněhem na zemi ve sněhové oblasti I v ČR?
+ 0,7 kN/m²
- 1,0 kN/m²
- 0,5 kN/m²
- 1,5 kN/m²
E: I 0,7; II 1,0; III 1,5; IV 2,0; V 2,5; VI 3,0; VII 4,0 kN/m².

## IK-5 | Účinky teploty

### ČSN EN 1991-1-5
- Teplotní profil v průřezu se rozkládá na složky:
  - **rovnoměrná složka ΔTu (ΔTN)** – prodloužení/zkrácení,
  - **lineárně proměnná složka ΔTM** (ΔTMy, ΔTMz) – ohyb,
  - **nelineární složka ΔTE** – vlastní napětí v průřezu.
- **Klimatické údaje** – izotermy maximální a minimální teploty vzduchu ve stínu Tmax, Tmin (mapy NP, v ČR přibližně +37 až +40 °C a −24 až −32 °C podle oblasti).

### Mosty
- **Typy mostovek:** 1 – ocelová, 2 – spřažená, 3 – betonová (deska, trám, komora); efektivní teplota mostu Te,max a Te,min z teploty vzduchu.
- **Rovnoměrná složka:** rozsah ΔTN,con (zkrácení) a ΔTN,exp (prodloužení) vůči výchozí teplotě T0 (osazení).
- **Rozdíl teplot** horní/dolní povrch ΔTM,heat a ΔTM,cool (např. betonová komora ~10/5 °C, deska ~15/8 °C, ocel 18/13 °C) – upravuje se podle tloušťky vozovky (ksur).
- **Současné působení:** ΔTM,heat + ωN·ΔTN,exp nebo ωN = 0,35 / ωM = 0,75.
- **Posuny ložisek a závěrů** – s **rezervou** (výchozí teplota osazení neznámá → zvětšení rozsahu).
- Rozdíl teplot mezi částmi (komora – vnější stěna, pylon, závěsy) – u komor a zavěšených mostů.

### Účinky
- Staticky určité: posuny, natočení bez napětí (kromě ΔTE).
- Staticky neurčité a integrované: **vynucené síly** (rámy, oblouky, spojité nosníky – ΔTM), zemní tlaky u integrovaných mostů.
- Součinitel teplotní roztažnosti: **beton 10·10⁻⁶ /K**, **ocel 12·10⁻⁶ /K**.

### Klíčové body
- Složky ΔTN, ΔTM, ΔTE; typy mostovek 1–3.
- αT beton 10·10⁻⁶, ocel 12·10⁻⁶ /K.
- Rezerva pro ložiska a závěry.

@otazky
Q: Jaké složky teplotního zatížení rozlišuje ČSN EN 1991-1-5?
A: Rovnoměrnou složku ΔTu (ΔTN) – způsobuje prodloužení/zkrácení; lineárně proměnné složky ΔTMy a ΔTMz – ohyb (u mostů ΔTM,heat a ΔTM,cool); nelineární složku ΔTE – vlastní napětí v průřezu bez vnějších účinků.

Q: Jak se stanoví posuny ložisek od teploty?
A: Z rozsahu rovnoměrné složky ΔTN,exp a ΔTN,con vůči teplotě osazení T0 (efektivní teplota mostu podle typu mostovky a izoterm NP), dilatační délky (vzdálenost od pevného bodu) a součinitele roztažnosti (beton 10·10⁻⁶, ocel 12·10⁻⁶). Přičte se rezerva pro neznámou teplotu osazení a posuny od smršťování, dotvarování, předpětí, brzdných sil a pootočení.

MC: Jaký je součinitel teplotní roztažnosti oceli?
+ 12·10⁻⁶ /K
- 10·10⁻⁶ /K
- 23·10⁻⁶ /K
- 5·10⁻⁶ /K
E: Beton 10·10⁻⁶, ocel 12·10⁻⁶, hliník 23·10⁻⁶ /K.

MC: Typ mostovky 1 podle ČSN EN 1991-1-5 je:
+ ocelová mostovka
- betonová deska
- spřažená mostovka
- dřevěná mostovka
E: 1 ocel, 2 spřažená, 3 betonová.

## IK-6 | Zatížení mimořádná a při provádění

### Mimořádná zatížení (ČSN EN 1991-1-7)
- **Strategie:** pro **identifikovaná** mimořádná zatížení (náraz, výbuch) – návrh na zatížení, ochrana, omezení rizika; pro **neidentifikovaná** – **robustnost** (omezení rozsahu lokálního porušení, alternativní dráhy přenosu, klíčové prvky, provázání).
- **Třídy následků CC1–CC3** (EN 1990) určují rozsah opatření.
- **Náraz silničních vozidel na podpěry** (statická náhradní síla, orientačně): dálnice a silnice I. třídy **Fdx = 1000 kN** (ve směru jízdy), **Fdy = 500 kN** (kolmo); místní komunikace a dvory menší hodnoty; působí ve výšce 0,5 m (osobní) / 1,25 m (nákladní).
- **Náraz na NK** (podjezdná výška), náraz na svodidlo a římsu (EN 1991-2), **náraz vlaku / vykolejeného vozidla** (např. třída A 4000 kN / 1500 kN), **náraz lodí**, výbuchy (plyn), náraz vrtulníku na střechu.
- **Kombinace:** mimořádná návrhová situace (IK-7).

### Zatížení během provádění (ČSN EN 1991-1-6)
- **Návrhové situace provádění** jsou **dočasné** → klimatická zatížení s kratší dobou návratu (podle délky výstavby; např. do 3 dnů / 3 měsíců / 1 roku).
- **Zatížení při provádění Qc:** Qca pracovníci a ruční nářadí (≈ 1 kN/m²), Qcb skladovaný materiál, Qcc dočasná zařízení (bednění, lešení), Qcd pohyblivé stroje, Qce hromadění odpadu, Qcf části konstrukce v dočasném stavu; čerstvý beton (s přetížením při betonáži).
- Imperfekce, nesymetrie, vítr na nezajištěnou konstrukci, sedání dočasných podpor, teplota a smršťování mladého betonu.

### Klíčové body
- EN 1991-1-7: náraz (1000/500 kN dálnice), robustnost, CC1–CC3.
- EN 1991-1-6: kratší doby návratu, zatížení pracovníky, materiálem, betonáží.

@otazky
Q: Jaké strategie pro mimořádné návrhové situace uvádí ČSN EN 1991-1-7?
A: Pro identifikovaná mimořádná zatížení (náraz, výbuch): návrh konstrukce na tato zatížení, ochranná opatření (svodidla, odrazné stěny), snížení pravděpodobnosti. Pro neidentifikovaná: zajištění robustnosti – omezení rozsahu lokálního porušení, alternativní dráhy přenosu zatížení, návrh klíčových prvků, provázání konstrukce (táhla). Rozsah podle třídy následků CC1–CC3.

Q: Čím se liší zatížení během provádění od trvalé situace?
A: Jsou to dočasné návrhové situace s kratší dobou trvání, proto se klimatická zatížení uvažují s kratší dobou návratu. Přistupují zatížení od provádění (pracovníci, materiál, bednění, stroje, čerstvý beton), konstrukce je v neúplném stavu (stabilita, chybějící ztužení), uvažují se imperfekce a deformace dočasných podpor (ČSN EN 1991-1-6).

MC: Jaká je náhradní statická síla od nárazu vozidla na podpěru u dálnice ve směru jízdy podle ČSN EN 1991-1-7?
+ 1000 kN
- 150 kN
- 500 kN
- 4000 kN
E: Dálnice 1000 kN ve směru jízdy, 500 kN kolmo.

MC: Zatížení pracovníky a ručním nářadím při provádění je orientačně:
+ 1 kN/m²
- 0,1 kN/m²
- 5 kN/m²
- 10 kN/m²
E: Qca ≈ 1 kN/m² podle EN 1991-1-6 (doporučená hodnota).

## IK-7 | Kombinace zatížení

### Mezní stavy únosnosti (ČSN EN 1990, 6.4)
- **EQU** (statická rovnováha), **STR** (porušení konstrukce), **GEO** (porušení základové půdy), **FAT** (únava), **UPL** (vztlak), **HYD** (hydraulické prolomení).
- **Trvalé a dočasné situace – rovnice 6.10:**
  **Σ γG,j · Gk,j + γP · P + γQ,1 · Qk,1 + Σ γQ,i · ψ0,i · Qk,i**
- **Alternativně 6.10a a 6.10b** (méně nepříznivá z obou): 6.10a – všechny proměnné s ψ0; 6.10b – stálá ×ξ (ξ = 0,85) + hlavní proměnné plně. Volbu upravuje NP.
- **Dílčí součinitele (STR):** γG = **1,35** (nepříznivé) / **1,0** (příznivé), γQ = **1,5** (u dopravy na mostech **1,35**), γP = 1,0.
- **Mimořádná situace:** Σ Gk + P + **Ad** + (ψ1,1 nebo ψ2,1)·Qk,1 + Σ ψ2,i·Qk,i.
- **Seizmická situace:** Σ Gk + P + **AEd** + Σ ψ2,i·Qk,i.

### Mezní stavy použitelnosti
- **Charakteristická** (nevratné účinky): Σ Gk + P + Qk,1 + Σ ψ0,i Qk,i.
- **Častá** (vratné účinky): Σ Gk + P + ψ1,1·Qk,1 + Σ ψ2,i Qk,i.
- **Kvazistálá** (dlouhodobé účinky, vzhled): Σ Gk + P + Σ ψ2,i·Qk,i.

### Geotechnika (ČSN EN 1997-1)
- **Návrhové přístupy 1, 2, 3** (sady součinitelů A, M, R); volba podle NP.

### Spolehlivost
- Třídy spolehlivosti RC1–RC3 (součinitel **KFI** 0,9 / 1,0 / 1,1 pro nepříznivá zatížení).

### Klíčové body
- 6.10 (nebo 6.10a/b), γG 1,35/1,0, γQ 1,5 (doprava 1,35).
- MSP: charakteristická, častá, kvazistálá.
- Mimořádná: Ad + ψ1 / ψ2.

@otazky
Q: Napiš základní kombinaci pro MSÚ (STR) podle ČSN EN 1990.
A: Rovnice 6.10: Σγ_G,j·G_k,j + γ_P·P + γ_Q,1·Q_k,1 + Σγ_Q,i·ψ_0,i·Q_k,i (i > 1), s γ_G = 1,35 (příznivé 1,0), γ_Q = 1,5 (doprava na mostech 1,35). Alternativně méně příznivá z rovnic 6.10a (proměnná všechna s ψ0) a 6.10b (stálá ×ξ = 0,85, hlavní proměnné plně).

Q: Jaké kombinace se používají pro MSP a kdy?
A: Charakteristická (G + P + Qk,1 + Σψ0 Qk,i) pro nevratné účinky (např. omezení napětí, trvalé deformace); častá (G + P + ψ1 Qk,1 + Σψ2 Qk,i) pro vratné účinky (trhliny u předpjatých, kmitání); kvazistálá (G + P + Σψ2 Qk,i) pro dlouhodobé účinky a vzhled (průhyby, trhliny ŽB, dotvarování).

Q: Jak vypadá kombinace pro mimořádnou návrhovou situaci?
A: Σ G_k,j + P + A_d + (ψ_1,1 nebo ψ_2,1)·Q_k,1 + Σ ψ_2,i·Q_k,i – stálá zatížení bez součinitelů, mimořádné zatížení návrhovou hodnotou a proměnná zatížení častými nebo kvazistálými hodnotami (volba podle NP a situace).

MC: Jaký dílčí součinitel se používá pro nepříznivé stálé zatížení v rovnici 6.10?
+ 1,35
- 1,50
- 1,15
- 1,00
E: γG = 1,35 (příznivé 1,0), γQ = 1,5.

MC: Které mezní stavy označuje zkratka GEO?
+ porušení nebo nadměrné přetvoření základové půdy
- ztráta statické rovnováhy
- únavové porušení
- hydraulické prolomení dna
E: EQU rovnováha, STR konstrukce, GEO základová půda, FAT únava, HYD hydraulické prolomení.

MC: Která kombinace MSP se používá pro posouzení průhybu ovlivňujícího vzhled konstrukce?
+ kvazistálá
- charakteristická
- častá
- mimořádná
E: Vzhled a dlouhodobé účinky – kvazistálá kombinace.

## IK-8 | Pracovní a dilatační spáry, požadavky, úpravy

### Pracovní (technologické) spáry
- Vznikají přerušením betonáže (kapacita, postup, bednění).
- **Umístění:** v místech **malého namáhání** (zejména smykem), kolmo ke směru hlavních tlakových napětí, mimo kotevní oblasti; u nosníků cca v 1/5 rozpětí od podpory nebo ve středu (podle systému); u stěn vodorovně nad základem.
- **Úprava:** odstranění cementového mléka a nesoudržných částic (vodní paprsek, otryskání), **zdrsnění** (ozubení), navlhčení před betonáží (bez louží), případně spojovací můstek.
- **Výztuž** prochází spárou (min. smyková výztuž – posouzení spáry podle ČSN EN 1992-1-1, 6.2.5).
- **Vodotěsnost** (bílé vany, nádrže): **těsnicí pásy** (PVC, pryžové, plechové), **bobtnavé pásky**, **injektážní hadice**, krystalizační systémy.

### Dilatační spáry
- Rozdělují konstrukci na **dilatační celky**, aby se omezily účinky **teploty, smršťování, dotvarování, nerovnoměrného sedání** (sedací spáry), případně seizmicity.
- Vzdálenost: orientačně **20–30 m** u masivních a exponovaných konstrukcí (opěrné zdi 8–12 m, nádrže podle návrhu), **30–50 m** u skeletů pozemních staveb (podle tuhosti a vyztužení). U mostů nahrazena ložisky a závěry.
- **Šířka** podle předpokládaných posunů (obvykle 20–30 mm), výplň (stlačitelná deska), **těsnění** (vnější/vnitřní spárové pásy, tmely, profily), krytí spár (plechy, profily).
- **Smršťovací (kontrakční) spáry** – oslabení průřezu, kde se iniciuje trhlina (podlahy, stěny); **smršťovací pásy** – dočasně nevybetonované pásy dobetonované později.

### Klíčové body
- Pracovní spára: malé namáhání, zdrsnění, výztuž přes spáru, těsnění.
- Dilatační spára: teplota, smršťování, sedání; těsnění a výplň.

@otazky
Q: Jaké jsou požadavky na pracovní spáry v betonu?
A: Umístit je do míst s malým namáháním (zejména smykem), kolmo ke směru tlakových napětí; povrch zbavit cementového mléka, zdrsnit, očistit a navlhčit; spárou musí procházet výztuž (posouzení smykové spáry dle EN 1992-1-1, 6.2.5); u vodotěsných konstrukcí těsnicí pásy, bobtnavé pásky nebo injektážní hadice; spáry plánovat v projektu (postup betonáže).

Q: K čemu slouží dilatační spáry a jak se navrhují?
A: Rozdělují konstrukci na dilatační celky a umožňují volné objemové změny (teplota, smršťování, dotvarování) a nerovnoměrné sedání bez vzniku trhlin. Navrhuje se jejich vzdálenost (podle typu konstrukce, cca 20–50 m), šířka podle posunů, výplň, těsnění (spárové pásy, tmely) a krytí; u sedacích spár i oddělení základů.

MC: Jaká je hlavní úprava povrchu pracovní spáry před betonáží?
+ odstranění cementového mléka, zdrsnění a navlhčení
- nátěr odbedňovacím olejem
- vyhlazení ocelovým hladítkem
- posyp suchým cementem
E: Cílem je dobrá soudržnost a přenos smyku.

MC: Bobtnavé pásky v pracovních spárách slouží k:
+ utěsnění spáry proti průsaku vody
- přenosu smyku
- zvětšení posunu
- urychlení tvrdnutí
E: Při kontaktu s vodou zvětší objem a spáru utěsní.

## IK-9 | Opěrné a zárubní zdi, zemní tlaky

### Pojmy
- **Opěrná zeď** – podpírá **násyp** (zemní těleso vytvořené uměle).
- **Zárubní zeď** – podpírá **rostlý terén** ve výkopu (zářezu).
- Obkladní zeď – chrání svah před zvětráváním, nenese zemní tlak.

### Druhy
- **Gravitační (tížné)** – beton, kámen, gabiony; stabilitu zajišťuje vlastní tíha.
- **Úhlové (L, T)** – ŽB dřík + základová deska, využívá tíhu zeminy na desce; nejčastější.
- **Žebrové / s opěrnými pilíři** – vysoké zdi.
- **Kotvené** – stěna (pilotová, mikropilotová, záporová, podzemní) kotvená předpjatými zemními kotvami.
- **Vyztužená zemina** (geomříže, pásky – MSE) s lícovými prvky (bloky, panely, gabiony).
- **Hřebíkované svahy** (soil nailing) se stříkaným betonem.
- **Prefabrikované** (L prvky, prefabrikované bloky).

### Zemní tlaky
- **Aktivní** Ka (Rankine: tan²(45° − φ/2)), **klidový** K0 = 1 − sin φ′, **pasivní** Kp (tan²(45° + φ/2)); Coulomb pro tření o zeď δ a sklon terénu.
- Přitížení terénu (doprava, sklady) → přídavný tlak K·q; **hydrostatický tlak** při nefunkční drenáži; hutnicí tlak; seizmicita (Mononobe–Okabe).

### Posouzení (ČSN EN 1997-1)
- **GEO:** únosnost základové půdy (efektivní plocha, excentricita), **posunutí** v základové spáře, **celková stabilita** svahu (smykové plochy), sedání a natočení.
- **EQU:** **překlopení** (pro zdi na skále).
- **STR:** vnitřní únosnost (dřík, deska, kotvy).

### Konstrukční zásady
- **Drenáž** za zdí (filtrační vrstva, drenážní trubka, odvodňovací otvory – barbakány), propustný zásyp hutněný po vrstvách, dilatační celky 8–12 m, izolace rubu, nezámrzná hloubka založení, odvodnění koruny.

### Klíčové body
- Opěrná = násyp, zárubní = rostlý terén.
- Posun, překlopení, únosnost, celková stabilita.
- Drenáž je zásadní.

@otazky
Q: Jaký je rozdíl mezi opěrnou a zárubní zdí?
A: Opěrná zeď podpírá násyp (uměle navezenou zeminu, zeď se staví před nasypáním), zárubní zeď podpírá rostlý terén ve výkopu nebo zářezu. Obkladní zeď jen chrání svah a nenese zemní tlak.

Q: Jaká posouzení se provádějí u opěrné zdi?
A: Podle ČSN EN 1997-1: únosnost základové půdy (s excentricitou – efektivní plocha), posunutí v základové spáře, překlopení (EQU, hlavně na skále), celková stabilita svahu včetně zdi (smykové plochy), sedání a natočení, vnitřní únosnost konstrukce (STR – dřík, základ, kotvy, výztuž zeminy).

Q: Jaké druhy opěrných konstrukcí znáš?
A: Gravitační (betonové, kamenné, gabionové), úhlové ŽB (L, T), žebrové, kotvené stěny (pilotové, mikropilotové, záporové, podzemní stěny s kotvami), vyztužená zemina (geomříže, pásky, s lícovými bloky nebo panely), hřebíkované svahy se stříkaným betonem, prefabrikované systémy.

MC: Zeď podpírající rostlý terén v zářezu se nazývá:
+ zárubní
- opěrná
- obkladní
- návodní
E: Opěrná podpírá násyp.

MC: Proč se za opěrnou zdí navrhuje drenáž?
+ aby na zeď nepůsobil hydrostatický tlak vody
- aby se snížil aktivní tlak zeminy na nulu
- kvůli snadnějšímu hutnění
- aby zeď nemusela mít základ
E: Hydrostatický tlak by výrazně zvýšil zatížení zdi.

## IK-10 | Inženýrsko-geologický průzkum

### Cíl a etapy
- Zjistit **geologickou stavbu, hydrogeologii a geotechnické parametry** zemin a hornin pro návrh založení, zemních konstrukcí a technologie.
- **Etapy:** rešerše (archiv **Geofond / ČGS**, mapy), **předběžný** průzkum (pro koncepci a výběr varianty), **podrobný** (pro DSP/PDPS – pod každou podpěrou), **doplňkový** (během výstavby, ověření předpokladů).
- Rozsah podle **geotechnické kategorie** (ČSN EN 1997-1): 1 – jednoduché, 2 – běžné (většina mostů), 3 – složité (velké, neobvyklé, složité podloží).

### Metody
- **Vrtné práce** – jádrové vrty, odběr vzorků (porušené, neporušené), hloubka pod základovou spáru obvykle min. několik šířek základu nebo do únosné vrstvy + rezerva; **kopané sondy**.
- **Polní zkoušky:** statická penetrace **CPT/CPTu**, dynamická penetrace (DPL, DPH, DPSH), **SPT**, presiometr, dilatometr, **zatěžovací zkouška deskou** (Edef), vrtulková zkouška (neodvodněná pevnost), čerpací a vsakovací zkoušky.
- **Geofyzika:** seizmika (refrakce), odporová tomografie, georadar, karotáž.
- **Laboratoř:** zrnitost, Atterbergovy meze (konzistence), vlhkost, objemová tíha, **smyková pevnost c′, φ′** (triaxiál, krabicová), **stlačitelnost** (oedometr – Eoed), propustnost, agresivita vody a zeminy (síranová – XA), pevnost hornin.
- **Klasifikace** zemin a hornin – ČSN EN ISO 14688, 14689; ČSN 73 6133 (zemní těleso PK).

### Výstupy
- Závěrečná zpráva: geologické řezy, popis vrstev, **geotechnické parametry** (charakteristické hodnoty), HPV a její kolísání, agresivita, doporučení způsobu založení, rizika (sesuvy, poddolování, kras, nestabilní zeminy).
- Pro návrh se zpracovává **geotechnická zpráva / Geotechnical Design Report**.

### Klíčové body
- Etapy: rešerše → předběžný → podrobný → doplňkový.
- Geotechnické kategorie 1–3.
- Vrty, CPT, SPT, laboratorní c′, φ′, Eoed, HPV, agresivita.

@otazky
Q: Popiš etapy a metody inženýrsko-geologického průzkumu.
A: Etapy: archivní rešerše (Geofond ČGS, mapy), předběžný průzkum pro koncepci, podrobný průzkum pro projekt (vrty u každé podpěry), doplňkový při výstavbě. Metody: vrty a kopané sondy, polní zkoušky (CPT, dynamická penetrace, SPT, presiometr, deska), geofyzika, hydrogeologické zkoušky, laboratorní zkoušky (zrnitost, konzistence, smyková pevnost, stlačitelnost, propustnost, agresivita). Výstupem je zpráva s geologickými řezy, parametry a doporučením založení.

Q: Co jsou geotechnické kategorie?
A: Kategorie podle ČSN EN 1997-1 určující náročnost průzkumu, návrhu a kontroly: 1 – malé a jednoduché konstrukce s jednoduchými základovými poměry (zanedbatelné riziko), 2 – běžné konstrukce a základové poměry (většina mostů), 3 – velké, neobvyklé konstrukce nebo složité, rizikové poměry (vyžadují specialistu a podrobný průzkum).

MC: Která polní zkouška měří odpor hrotu a plášťové tření kontinuálním zatlačováním?
+ statická penetrační zkouška (CPT)
- dynamická penetrace
- zatěžovací zkouška deskou
- čerpací zkouška
E: CPTu měří navíc pórový tlak.

MC: Kterým laboratorním přístrojem se zjišťuje oedometrický modul?
+ oedometrem (zkouška stlačitelnosti)
- triaxiálním přístrojem pro smykovou pevnost
- Casagrandeovým přístrojem
- sítovým rozborem
E: Oedometr – stlačitelnost při bráněném bočním přetvoření.

## IK-11 | Stavební jámy

### Nepažené jámy
- **Svahované** – sklon podle druhu zeminy a hloubky (posouzení stability), ochrana svahů (fólie, stříkaný beton), odvodnění; jen tam, kde je místo a nízká HPV.

### Pažené jámy – druhy pažení
- **Záporové pažení** – zápory (I profily) vrtané/beraněné po 1,5–2,5 m + pažiny (dřevo, beton, stříkaný beton); nepropustné není.
- **Štětovnicové stěny** – ocelové štětovnice (Larssen) beraněné/vibrované; **vodotěsné**, opakovaně použitelné.
- **Pilotové stěny** – převrtávané (těsné), tangenciální, s mezerami (se stříkaným betonem).
- **Podzemní (milánské) stěny** – těsné, tuhé, i trvalá konstrukce.
- **Mikropilotové stěny**, **trysková injektáž** (jet grouting – sloupy, clony), **hřebíkování** se stříkaným betonem.
- Pažení **rozepřené** (rozpěry, převázky), **kotvené** (dočasné/trvalé předpjaté zemní kotvy), **vetknuté** (konzolové).

### Posouzení
- Zemní a hydrostatický tlak, **vetknutí** stěny, únosnost a deformace stěny, kotev (vnitřní a vnější únosnost, celková stabilita kotveného bloku), rozpěr.
- **Hydraulické prolomení dna** (kritický hydraulický gradient), **zvednutí dna** (vztlak), stabilita dna v měkkých zeminách.
- **Vliv na okolí** – deformace a sedání sousedních objektů, snížení HPV.

### Odvodnění
- Povrchové čerpání, **snižování HPV** (studny, jehlové filtry), **těsnicí clony** + dno (injektované, trysková injektáž); posouzení vlivu čerpání na okolí.

### Monitoring a provádění
- Geodetické sledování, **inklinometry**, extenzometry, měření sil v kotvách (**zkoušky kotev** – napínací, kontrolní), piezometry.
- Postup výkopu po etapách v souladu s výpočtem (kotvení před dalším výkopem), BOZP.

### Klíčové body
- Záporové, štětovnicové, pilotové, podzemní stěny, trysková injektáž, hřebíkování.
- Kotvení / rozepření; hydraulické prolomení dna; vliv na okolí; monitoring.

@otazky
Q: Jaké způsoby pažení stavebních jam znáš a kdy je použiješ?
A: Záporové pažení (nad HPV, propustné, levné), štětovnice (vodotěsné, v zeminách bez překážek, vibrace), pilotové stěny (převrtávané – těsné, i trvalé), podzemní stěny (tuhé, těsné, trvalé, hluboké jámy u objektů), mikropilotové stěny (omezený prostor), trysková injektáž (těsnění, podchycení), hřebíkování svahů. Kotvené, rozepřené nebo vetknuté podle hloubky a okolí.

Q: Co je hydraulické prolomení dna stavební jámy a jak se mu brání?
A: Při čerpání vody z jámy proudí voda pod stěnou vzhůru do dna; pokud hydraulický gradient dosáhne kritické hodnoty, efektivní napětí v zemině klesne k nule a dno se prolomí (zemina se „uvaří"). Brání se prodloužením vetknutí stěny (delší dráha proudění), těsněním dna (trysková injektáž, podvodní beton), snížením HPV vně jámy, zatížením dna.

MC: Které pažení je vodotěsné?
+ štětovnicová stěna
- záporové pažení s dřevěnými pažinami
- pilotová stěna s mezerami
- hřebíkovaný svah
E: Štětovnice se zámky; těsné jsou i převrtávané pilotové a podzemní stěny.

MC: K čemu slouží inklinometr při monitoringu jámy?
+ k měření vodorovných deformací pažicí stěny nebo zeminy po hloubce
- k měření HPV
- k měření síly v kotvě
- k měření hluku
E: Inklinometrická pažnice umožní měřit odklon po hloubce.

## IK-12 | Stavební jímky

### Účel
- Dočasná konstrukce, která umožní **práce pod hladinou vody** (založení pilířů a opěr v toku nebo nádrži) v suchu.

### Druhy
- **Zemní (sypané) hrázky** – mělká voda, pomalý proud, s těsnicím jádrem nebo fólií.
- **Štětovnicové jímky** – jednoduchá stěna (rozepřená), **dvojitá stěna** s výplní zeminy, **buňkové** jímky (pro velké hloubky).
- **Jímky z pilot / podzemních stěn**, **kesony** (pneumatické – práce pod přetlakem vzduchu, dnes výjimečně), **spouštěné studny**.
- **Těsnicí dno** – **podvodní beton** (betonáž kontraktorem/tremie, tl. podle vztlaku), trysková injektáž dna.

### Návrh a provádění
- **Výška koruny** nad hladinou návrhového průtoku pro dobu výstavby (obvykle Q5–Q20 podle dohody se správcem toku) + rezerva; **havarijní plán** při povodni (zatopení jímky – zaplavovací otvory).
- **Zatížení:** hydrostatický tlak, proudění, vlny, led a plovoucí předměty, náraz lodí; zemní tlak.
- **Posouzení:** únosnost stěn a rozpěr, **vztlak dna** (podvodní beton – tíha vs. vztlak, případně kotvení dna pilotami), **hydraulické prolomení**, obtékání a průsak, vymílání u paty.
- **Zúžení průtočného profilu** – vzdutí, rychlosti, souhlas správce toku a vodoprávního úřadu, ochrana vod před znečištěním (ropné látky, cementové mléko).
- Postup: beranění štětovnic → výkop pod vodou → podvodní beton → odčerpání → základ → zpětné zasypání a vytažení štětovnic.

### Klíčové body
- Štětovnicové jímky + podvodní beton.
- Vztlak dna, prolomení, výška koruny pro Q dle správce toku.

@otazky
Q: Jaké druhy stavebních jímek znáš?
A: Zemní (sypané) hrázky s těsněním, štětovnicové jímky (jednoduché rozepřené, dvojité s výplní, buňkové), jímky z pilot nebo podzemních stěn, spouštěné studny, kesony. Dno se těsní podvodním betonem nebo tryskovou injektáží.

Q: Na co je třeba dbát při návrhu štětovnicové jímky s podvodním betonem?
A: Na výšku koruny nad návrhovou hladinou pro dobu výstavby (dohoda se správcem toku) a havarijní zatopení, zatížení vodou, proudem, ledem a plovoucími předměty, únosnost štětovnic a rozpěr, tloušťku podvodního betonu na vztlak (případně kotvení), hydraulické prolomení a obtékání, vymílání, vliv na průtočný profil a ochranu vod.

MC: Podvodní beton ve dně jímky se navrhuje především na:
+ vztlak vody po odčerpání jímky
- ohyb od zemního tlaku
- únavu
- teplotní namáhání
E: Tíha betonu (případně s kotvením) musí vyrovnat vztlak.

MC: Pro jaký průtok se obvykle navrhuje výška koruny jímky?
+ pro průtok dohodnutý se správcem toku pro dobu výstavby (např. Q5–Q20)
- vždy pro Q1000
- vždy pro Q100
- pro průměrný roční průtok
E: Jímka je dočasná, riziko se dohodne se správcem toku, při vyšší vodě se řízeně zatopí.

## IK-13 | Plošné základy

### Druhy
- **Patky** (pod sloupy, pilíře), **pasy** (pod stěnami), **základové rošty**, **desky** (celoplošné), **masivní bloky** (opěry, pilíře mostů).
- Materiál: ŽB, prostý beton (masivní), kamenné (historické).

### Hloubka založení
- Pod **nezámrznou hloubkou** (v ČR obvykle min. ~0,8–1,2 m, v horských oblastech více), do únosné vrstvy, pod úrovní **výmolu** u toků, pod vysychající vrstvou u objemově nestálých jílů, s ohledem na sousední základy a HPV.

### Posouzení (ČSN EN 1997-1)
- **Únosnost základové půdy** – obecný vzorec: R/A′ = c′·Nc·bc·sc·ic + q′·Nq·bq·sq·iq + 0,5·γ′·B′·Nγ·bγ·sγ·iγ (odvodněné podmínky); neodvodněné: (π + 2)·cu·… + q. **Efektivní plocha** A′ = B′·L′ při excentricitě (B′ = B − 2e).
- **Posunutí** v základové spáře (tření, případně pasivní odpor).
- **Sedání** – metoda **vrstvového součtu** s oedometrickým modulem (deformační zóna do hloubky, kde přírůstek napětí ≈ 20 % původního geostatického), časový průběh konsolidace; **nerovnoměrné sedání** a natočení – limity podle citlivosti konstrukce.
- Excentricita (výslednice v jádru, omezení e ≤ B/6 pro tlak po celé ploše, u mostů přísněji v kvazistálé kombinaci).
- **STR** – ohyb, smyk, **protlačení** (patky), kotvení výztuže sloupu.

### Provádění
- Převzetí základové spáry geologem (ověření předpokladů), ochrana spáry před rozbředáním a mrazem, **podkladní beton**, odvodnění jámy, betonáž, izolace.

### Klíčové body
- Únosnost (efektivní plocha), posunutí, sedání (vrstvový součet), excentricita.
- Nezámrzná hloubka, výmol, převzetí základové spáry.

@otazky
Q: Jaká posouzení se dělají u plošného základu?
A: Únosnost základové půdy (obecný vzorec s efektivní plochou při excentricitě, odvodněné/neodvodněné podmínky), posunutí v základové spáře, celková stabilita (svah), sedání a jeho rozdíly a natočení (vrstvový součet, konsolidace), omezení excentricity, a vnitřní únosnost základu (ohyb, smyk, protlačení, kotvení výztuže).

Q: Jak se počítá sedání plošného základu?
A: Metodou vrstvového součtu: podloží se rozdělí na vrstvy, v každé se určí přírůstek svislého napětí od základu (Boussinesq, Steinbrenner), přetvoření Δσz/Eoed se sečtou do hloubky deformační zóny (přírůstek ≈ 20 % geostatického napětí, nebo strukturní pevnost). U jílů se posoudí časový průběh konsolidace. Porovnává se s limity celkového a nerovnoměrného sedání.

MC: Efektivní šířka základu při excentricitě e je:
+ B′ = B − 2e
- B′ = B − e
- B′ = B + 2e
- B′ = B/2
E: Zatížení se uvažuje rovnoměrně na zmenšené ploše se středem v působišti výslednice.

MC: Proč musí geolog převzít základovou spáru?
+ aby ověřil, že skutečné základové poměry odpovídají předpokladům návrhu
- aby zkontroloval výztuž
- aby změřil teplotu betonu
- aby schválil bednění
E: Při odchylce se musí návrh upravit.

## IK-14 | Hlubinné zakládání, přehled

### Kdy hlubinně
- Únosné vrstvy jsou **hluboko** pod povrchem, povrchové vrstvy jsou měkké nebo stlačitelné, velká zatížení (zejména vodorovná a momenty), požadavek na malé sedání, **výmol** v toku, vysoká HPV, blízkost jiných základů, svahy.

### Přehled druhů
| Typ | Popis |
|---|---|
| **Vrtané piloty** | ∅ 0,6–2,5 m, pažené výpažnicí, suspenzí nebo CFA; nejčastější u mostů |
| **Ražené / vibrované piloty** | prefabrikované ŽB, ocelové trubky a profily, Franki; vytlačují zeminu |
| **Mikropiloty** | ∅ < 300 mm, ocelová výztužná trubka, injektáž kořene; omezený prostor, podchycení |
| **Podzemní stěny / barety** | lamely v rýze pod bentonitem; velká únosnost, těsnění |
| **Spouštěné studně** | prstenec spouštěný odtěžením zeminy uvnitř |
| **Kesony** | spouštěné komory s přetlakem vzduchu (historicky) |
| **Trysková injektáž** | sloupy zpevněné zeminy, podchycení, těsnění |
| **Zlepšení podloží** | štěrkové pilíře, vibroflotace, dynamická konsolidace (spíše „mezi" plošným a hlubinným) |

### Návrh
- ČSN EN 1997-1 (kap. 7 piloty), prováděcí normy ČSN EN 1536 (vrtané piloty), 12699 (ražené), 14199 (mikropiloty), 1538 (podzemní stěny), 12716 (trysková injektáž).
- Únosnost svislá (plášť + pata), vodorovná, skupinový účinek, sedání, negativní plášťové tření, vnitřní únosnost (ŽB), zkoušky.

### Klíčové body
- Piloty vrtané/ražené/mikropiloty, podzemní stěny, studně, trysková injektáž.
- Volba podle geologie, zatížení, HPV, prostoru a vlivu na okolí (vibrace).

@otazky
Q: Kdy volíš hlubinné založení a jaké druhy znáš?
A: Když jsou únosné vrstvy hluboko, povrchové vrstvy měkké, zatížení velká (vodorovná, momenty), požadavek na malé sedání, hrozí výmol, je vysoká HPV nebo omezený prostor. Druhy: vrtané piloty, ražené a vibrované piloty, mikropiloty, podzemní stěny a barety, spouštěné studně, kesony, trysková injektáž; zlepšení podloží (štěrkové pilíře).

MC: Jaký je mezní průměr, pod kterým se pilota označuje jako mikropilota?
+ 300 mm
- 600 mm
- 100 mm
- 1000 mm
E: Mikropiloty mají průměr do 300 mm (ČSN EN 14199).

MC: Která norma upravuje provádění vrtaných pilot?
+ ČSN EN 1536
- ČSN EN 1538
- ČSN EN 12699
- ČSN EN 14199
E: 1538 podzemní stěny, 12699 ražené piloty, 14199 mikropiloty.

## IK-15 | Piloty

### Druhy
- **Podle způsobu výroby:** **vrtané** (odtěžení zeminy – pažené ocelovou výpažnicí, pod bentonitovou/polymerní suspenzí, **CFA** – průběžným šnekem), **ražené / vibrované / zavrtávané** (vytlačení zeminy – prefabrikované, ocelové, monolitické Franki), **mikropiloty**.
- **Podle přenosu zatížení:** **opřené** (převážně patou do únosné vrstvy), **plovoucí** (převážně pláštěm), kombinované.
- **Materiál:** ŽB (monolit, prefabrikát), ocel, dřevo (historicky).

### Únosnost a návrh (ČSN EN 1997-1, kap. 7)
- **Rc = Rb + Rs** (pata + plášť).
- Stanovení: **statické zatěžovací zkoušky** (nejspolehlivější – EN ISO 22477-1), **dynamické zkoušky**, výpočet z **polních zkoušek** (CPT, SPT) nebo z parametrů zemin; **korelační součinitele ξ** podle počtu zkoušek/profilů; dílčí součinitele odporu γb, γs.
- **Sedání** piloty a skupiny (mobilizace pláště při malém posunu, paty při velkém).
- **Skupinový účinek** – osová vzdálenost obvykle **≥ 3 d**, roznášení přes pilotovou desku (převázku), interakce.
- **Negativní plášťové tření** – sedání okolní zeminy (násyp na měkkých vrstvách) táhne pilotu dolů.
- **Vodorovné zatížení** – piloty jako nosník na pružném podkladu (Winkler, p–y křivky), vetknutí do desky, šikmé piloty.
- **Vnitřní únosnost** – ŽB průřez, vzpěr (jen v měkkých zeminách), krytí ≥ 50–75 mm.

### Provádění a kontrola
- Vrtání (hloubka, průměr, svislost), čištění paty, osazení armokoše s distančníky, **betonáž kontraktorem** pod suspenzí (beton S4–S5 konzistence), odsekání hlav.
- **Kontrola integrity:** ultrazvuková **prozvučování (CHA)** přes chráničky, **PIT** (nízkodeformační – kladívko), vrty jádrové; protokoly o vrtání.

### Klíčové body
- Rc = Rb + Rs; zkoušky → korelační součinitele ξ.
- Opřené vs. plovoucí; skupina ≥ 3 d; negativní plášťové tření.
- Integrita: CHA, PIT.

@otazky
Q: Jak se stanoví svislá únosnost piloty?
A: Rc = Rb + Rs (únosnost paty + plášťové tření). Charakteristická únosnost se určí ze statických zatěžovacích zkoušek, dynamických zkoušek nebo výpočtem z polních zkoušek (CPT) či parametrů zemin, vydělí se korelačními součiniteli ξ (podle počtu zkoušek) a dílčími součiniteli odporu (γb, γs, γt). Ověří se i sedání a skupinový účinek.

Q: Co je negativní plášťové tření a kdy vzniká?
A: Zemina kolem piloty sedá více než pilota (např. konsolidace měkkých vrstev pod nově vybudovaným násypem nebo při snížení HPV) a třením pilotu strhává dolů – přidává zatížení místo odporu. Uvažuje se jako zatížení piloty; omezí se např. bitumenovým nátěrem dříku, předtížením, včasným násypem.

Q: Jak se kontroluje kvalita vrtaných pilot?
A: Protokoly o vrtání a betonáži (hloubka, geologie, objem betonu), kontrola armokoše a čištění paty, zkoušky integrity – ultrazvukové prozvučování mezi chráničkami (CHA), nízkodeformační metoda (PIT), případně jádrové vývrty; statické nebo dynamické zatěžovací zkoušky únosnosti.

MC: Pilota, která přenáší zatížení převážně patou do únosné vrstvy, je:
+ opřená
- plovoucí
- tažená
- kotevní
E: Plovoucí pilota přenáší zatížení převážně pláštěm.

MC: Minimální obvyklá osová vzdálenost pilot ve skupině je:
+ 3 d
- 1 d
- 1,5 d
- 10 d
E: Při menších vzdálenostech se výrazně uplatní skupinový účinek.

MC: Zkouška integrity piloty metodou CHA spočívá v:
+ ultrazvukovém prozvučování mezi chráničkami zabetonovanými v pilotě
- úderu kladívkem na hlavu piloty
- zatěžování piloty lisem
- jádrovém vývrtu celé délky
E: Crosshole Analysis – měří se rychlost a útlum mezi chráničkami.

## IK-16 | Podzemní stěny

### Princip
- Stěna betonovaná do **rýhy** hloubené pod ochranou **pažicí suspenze** (bentonit nebo polymer), která svým hydrostatickým tlakem stabilizuje stěny rýhy.
- Hloubení **drapákem** (mechanický, hydraulický) nebo **hydrofrézou** (velké hloubky, tvrdé horniny), mezi **vodicími zídkami**.
- **Lamely** délky 2,5–7 m, tloušťka **0,6–1,2 (1,5) m**, hloubky desítky metrů.
- Do rýhy armokoš, betonáž **kontraktorem** (beton vytlačuje suspenzi), spáry mezi lamelami (pažnice, koncové prvky, těsnicí pásky), ČSN EN 1538.

### Použití
- **Pažení** hlubokých jam (v zastavěném území, malé deformace, těsnost),
- **trvalá nosná konstrukce** (obvodové stěny podzemních podlaží, tunely hloubené, podchody),
- **hlubinný základ** – **barety** (krátké lamely jako „piloty"),
- **těsnicí stěny** (jílocementové, podzemní clony u hrází, skládek).
- **Milánská (top-down) metoda** – nejprve stěny, pak stropní desky shora dolů jako rozpěry, výkop pod nimi.

### Návrh
- Zemní a hydrostatický tlak, fáze výkopu (kotvy, rozpěry, stropy), vetknutí, deformace (interakce – pružiny / MKP), vnitřní únosnost ŽB, těsnost spár, hydraulické prolomení, napojení stropů (vyvrtávané trny, ozuby).

### Výhody / nevýhody
- + tuhost, těsnost, malé otřesy a hluk, trvalá funkce, velké hloubky.
- − nákladná technologie, nakládání se suspenzí, kvalita povrchu (nutná úprava), spáry.

### Klíčové body
- Rýha pod bentonitem, lamely, kontraktor, vodicí zídky.
- Pažení, trvalé stěny, barety, těsnicí stěny, top-down.

@otazky
Q: Popiš technologii podzemních stěn a jejich využití.
A: Mezi vodicími zídkami se drapákem nebo frézou hloubí rýha po lamelách, stabilizovaná pažicí suspenzí (bentonit/polymer). Do rýhy se osadí armokoš a lamela se betonuje kontraktorem odspodu, beton vytlačuje suspenzi. Spáry řeší pažnice nebo koncové prvky s těsněním. Využití: pažení hlubokých jam, trvalé obvodové stěny podzemních konstrukcí, barety jako hlubinný základ, těsnicí stěny, top-down metoda.

MC: Čím je stabilizována rýha podzemní stěny při hloubení?
+ pažicí (bentonitovou nebo polymerní) suspenzí
- ocelovými štětovnicemi
- stříkaným betonem
- zmrazováním
E: Hydrostatický tlak suspenze a filtrační koláč udrží stěny rýhy.

MC: Milánská (top-down) metoda znamená:
+ provedení podzemních stěn a postupnou betonáž stropů shora dolů jako rozpěr
- betonáž základové desky před stěnami
- hloubení jámy pod ochranou svahů
- spouštění kesonu
E: Stropy rozpírají stěny a nad nimi může současně pokračovat výstavba.

## IK-17 | Vliv geologických poměrů na způsob založení a volbu nosné konstrukce

### Základové poměry a způsob založení
| Podloží | Vhodné založení |
|---|---|
| Skála, ulehlé štěrky mělko | plošné, kotvení do skály |
| Únosná vrstva hlouběji pod měkkými | piloty opřené, studně |
| Mocné měkké jíly bez únosné vrstvy | plovoucí piloty, desky, zlepšení podloží, předtížení |
| Vysoká HPV, tok | piloty, jímky, podvodní beton, ochrana proti výmolu |
| Sesuvné území | hlubinné pod smykovou plochu, sanace, vyhnutí se |
| Poddolované území | tuhé rošty, staticky určité systémy, rektifikace |
| Kras | průzkum dutin, injektáže, piloty, překlenutí |
| Objemově nestálé jíly | hlubší založení, ochrana před vysycháním |

### Vliv na nosnou konstrukci
- **Citlivost na sedání:** staticky neurčité konstrukce (spojité nosníky, rámy, oblouky, integrované mosty) reagují na nerovnoměrné sedání vnitřními silami → vhodné jen na málo stlačitelném podloží, nebo s rektifikací.
- **Staticky určité systémy** (prosté nosníky, trojkloubové oblouky) jsou necitlivé, ale mají více závěrů a ložisek.
- **Velké vodorovné síly** (oblouky, rámy, opěrné stěny) vyžadují únosné podloží nebo táhla / piloty.
- **Rozpětí** – drahé založení → menší počet podpor, větší rozpětí (a naopak).
- **Hmotnost** konstrukce – lehčí (ocel, spřažené) na špatném podloží.
- **Dlouhodobé sedání** (konsolidace) – časový průběh, sledování, rezervy ložisek a závěrů.

### Klíčové body
- Geologie určuje typ založení a často i statický systém.
- Na špatném podloží: staticky určité, lehké, hlubinně založené, s rektifikací.

@otazky
Q: Jak ovlivní geologické poměry způsob založení a volbu nosné konstrukce?
A: Na skalním a únosném podloží blízko povrchu plošné založení a lze volit staticky neurčité a citlivé systémy (rámy, oblouky, spojité, integrované). Na měkkém podloží hlubinné založení (opřené nebo plovoucí piloty), zlepšení podloží; volí se konstrukce necitlivé na sedání (prosté nosníky, rektifikovatelná ložiska), lehčí konstrukce a větší rozpětí. Sesuvná, poddolovaná a krasová území vyžadují zvláštní opatření.

MC: Na podloží s velkým očekávaným nerovnoměrným sedáním je nejvhodnější:
+ staticky určitá konstrukce nebo spojitá s rektifikovatelnými ložisky
- vetknutý oblouk
- rám bez kloubů
- integrovaný most
E: Staticky neurčité systémy jsou citlivé na vynucené deformace.

## IK-18 | Mezní stavy únosnosti

### Princip (ČSN EN 1990)
- MSÚ se týkají **bezpečnosti osob a konstrukce** – zřícení, nadměrné přetvoření, ztráta stability, únava.
- Ověření: **Ed ≤ Rd** (návrhový účinek ≤ návrhová odolnost), u rovnováhy Ed,dst ≤ Ed,stb.

### Druhy MSÚ
- **EQU** – ztráta statické rovnováhy (překlopení, zvednutí) konstrukce jako tuhého tělesa.
- **STR** – vnitřní porušení nebo nadměrné přetvoření konstrukce (průřezy, prvky, spoje, stabilita).
- **GEO** – porušení nebo nadměrné přetvoření základové půdy.
- **FAT** – únava.
- **UPL** – ztráta rovnováhy vlivem vztlaku.
- **HYD** – hydraulické prolomení, vnitřní eroze.

### Spolehlivost
- **Metoda dílčích součinitelů** – γF (zatížení), γM (materiály: beton γc = 1,5, výztuž γs = 1,15, ocel γM0 = 1,0, γM1 = 1,0 (budovy) / 1,1 (mosty), γM2 = 1,25).
- **Index spolehlivosti β** – cílová hodnota pro třídu RC2: **3,8 pro 50 let**, 4,7 pro 1 rok; pravděpodobnost poruchy ~ 10⁻⁴ / 50 let.
- **Třídy následků CC1–CC3** a spolehlivosti **RC1–RC3** (KFI 0,9 / 1,0 / 1,1), úroveň kontroly návrhu (DSL) a provádění (IL).
- **Pravděpodobnostní metody** (FORM, Monte Carlo) – pro zvláštní případy a hodnocení existujících konstrukcí.

### Návrhové situace
- Trvalé, dočasné, mimořádné, seizmické (+ únava).

### Analýza
- Lineárně pružná (s omezenou redistribucí), nelineární, plastická (mezní rovnováha), teorie 2. řádu.

### Klíčové body
- EQU, STR, GEO, FAT, UPL, HYD; Ed ≤ Rd.
- β = 3,8 / 50 let (RC2); γc 1,5, γs 1,15.

@otazky
Q: Jaké druhy mezních stavů únosnosti rozlišuje ČSN EN 1990?
A: EQU – ztráta statické rovnováhy konstrukce jako tuhého tělesa; STR – vnitřní porušení nebo nadměrné přetvoření konstrukce; GEO – porušení nebo nadměrné přetvoření základové půdy; FAT – únavové porušení; UPL – ztráta rovnováhy vztlakem; HYD – hydraulické prolomení a vnitřní eroze.

Q: Co je index spolehlivosti β a jaké jsou jeho cílové hodnoty?
A: Míra spolehlivosti vztažená k pravděpodobnosti poruchy (Pf = Φ(−β)). Pro třídu spolehlivosti RC2 je cílová hodnota β = 3,8 pro referenční dobu 50 let (Pf ≈ 7·10⁻⁵) a 4,7 pro 1 rok. Pro RC3 vyšší, RC1 nižší. Dílčí součinitele jsou kalibrovány tak, aby bylo β dosaženo.

MC: Jaký je dílčí součinitel spolehlivosti betonu pro trvalé a dočasné návrhové situace?
+ 1,5
- 1,15
- 1,35
- 1,0
E: γc = 1,5; výztuž γs = 1,15.

MC: Cílový index spolehlivosti pro RC2 a referenční dobu 50 let je:
+ 3,8
- 4,7
- 2,5
- 5,2
E: 4,7 platí pro referenční dobu 1 rok.

## IK-19 | Mezní stavy použitelnosti

### Princip
- MSP se týkají **funkce** konstrukce při běžném užívání, **pohodlí uživatelů** a **vzhledu**; dílčí součinitele obvykle **1,0**.
- **Vratné** (po odtížení zmizí) a **nevratné** (trvalé) mezní stavy.
- Ověření: Ed ≤ Cd (mezní hodnota kritéria).

### Kombinace
- **Charakteristická** – nevratné účinky (omezení napětí, trvalé deformace).
- **Častá** – vratné účinky (trhliny předpjatých konstrukcí, kmitání).
- **Kvazistálá** – dlouhodobé účinky a vzhled (průhyby, trhliny ŽB, dotvarování).

### Kritéria
- **Deformace (průhyby):** beton (EN 1992-1-1) celkový průhyb L/250 (kvazistálá), přírůstek po provedení příček L/500; ocel (budovy) podle NP (např. L/250–L/300 pro stropnice od proměnného); mosty – EN 1990 A2 (železnice L/600, zrychlení, zborcení), nadvýšení.
- **Trhliny:** wmax 0,2–0,4 mm podle prostředí a typu (ŽB, předpjatý), dekomprese.
- **Napětí:** beton 0,6 fck / 0,45 fck, výztuž 0,8 fyk, předpínací výztuž 0,75 fpk; u oceli σ ≤ fy/γM,ser, dýchání stěn.
- **Kmitání:** vlastní frekvence, zrychlení (lávky, stropy, železniční mosty), komfort.
- **Trvanlivost** – vazba na trhliny a napětí.
- Funkce zařízení (výtahy, jeřábové dráhy), vodotěsnost (nádrže – EN 1992-3: třídy těsnosti 0–3).

### Klíčové body
- MSP = funkce, pohodlí, vzhled; γ = 1,0.
- Průhyby, trhliny, napětí, kmitání.

@otazky
Q: Co ověřují mezní stavy použitelnosti a jaká jsou typická kritéria?
A: Funkci konstrukce při běžném užívání, pohodlí uživatelů a vzhled. Kritéria: průhyby a posuny (např. L/250 celkový průhyb betonových prvků, L/500 po provedení příček, mosty dle EN 1990 A2), šířka trhlin (0,2–0,4 mm), omezení napětí (beton 0,6/0,45 fck, výztuž 0,8 fyk), kmitání (frekvence, zrychlení), vodotěsnost.

MC: Doporučený limit celkového průhybu betonového prvku v kvazistálé kombinaci podle ČSN EN 1992-1-1 je:
+ L/250
- L/100
- L/600
- L/1000
E: L/500 platí pro přírůstek průhybu po provedení příček a navazujících konstrukcí.

MC: Jaké dílčí součinitele se obvykle používají v MSP?
+ 1,0
- 1,35 a 1,5
- 1,15
- 0,85
E: MSP se ověřují s charakteristickými hodnotami.

## IK-20 | Posouzení konstrukce na mimořádná zatížení (požár, seismicita, havar. stavy)

### Požár
- **Požární odolnost** – doba, po kterou konstrukce plní funkci: **R** (únosnost), **E** (celistvost), **I** (izolace), např. R 60, REI 90; požadavky požárně bezpečnostního řešení (ČSN 73 08xx).
- **Teplotní křivky:** normová (ISO 834), venkovní, uhlovodíková (tunely), parametrické (přirozený požár).
- **Metody posouzení (EN 199x-1-2):** **tabulkové** údaje (min. rozměry a osová vzdálenost výztuže), **zjednodušené** metody (izoterma 500 °C, zónová), **zpřesněné** (teplotní a mechanická analýza).
- **Beton:** ztráta pevnosti nad cca 300–400 °C, **odprýskávání** (HPC – přidání PP vláken), krytí výztuže; výztuž ztrácí pevnost nad ~400 °C.
- **Ocel:** **kritická teplota** cca **500–600 °C** (podle stupně využití), součinitel průřezu Am/V; ochrany – **protipožární nástřiky, obklady (desky), zpěňující nátěry**, obetonování.
- **Mosty:** zpravidla neposuzovány, výjimečně (požár cisterny pod mostem, kabely zavěšených mostů, tunely).
- Mimořádná kombinace s ψ1/ψ2, γM,fi = 1,0.

### Seizmicita (ČSN EN 1998)
- ČR – území s **nízkou seizmicitou**; referenční zrychlení **agR** z mapy NP (řádově setiny až ~0,1 g).
- Při ag·S ≤ 0,05 g (velmi nízká seizmicita) se ustanovení EN 1998 nemusí uplatnit; při nízké seizmicitě zjednodušené postupy.
- Postupy: **spektrum odezvy** (pružné / návrhové s **faktorem duktility q**), modální analýza, kategorie podloží A–E, třída významu (součinitel γI).
- Konstrukční zásady: pravidelnost, duktilní detaily, zabránění křehkému porušení (smyk), dostatečné uložení NK (proti sesunutí z podpor), seizmická ložiska a tlumiče u mostů.
- Technická seizmicita (vibrace od dopravy, trhacích prací) – ČSN 73 0040.

### Havarijní stavy
- Náraz (vozidla, vlaky, lodě), výbuch, ztráta podpory, **robustnost** – alternativní dráhy zatížení, svázání konstrukce, klíčové prvky (EN 1991-1-7, IK-6), progresivní kolaps (Ronan Point).

### Klíčové body
- Požár: R/E/I, metody tabulkové/zjednodušené/zpřesněné, ocel kritická teplota ~550 °C.
- Seizmicita ČR nízká, spektrum odezvy, faktor q.
- Robustnost proti progresivnímu kolapsu.

@otazky
Q: Jak se posuzuje konstrukce na účinky požáru?
A: Podle EN 199x-1-2 pro požadovanou požární odolnost (R, E, I v minutách) a teplotní křivku (normová ISO 834, uhlovodíková…). Metody: tabulkové hodnoty (min. rozměry, osová vzdálenost výztuže), zjednodušené výpočetní metody (izoterma 500 °C u betonu, kritická teplota u oceli), zpřesněné metody (teplotní a mechanická analýza MKP). Uvažuje se mimořádná kombinace a γM,fi = 1,0, u betonu riziko odprýskávání.

Q: Jaké jsou zásady seizmického návrhu podle ČSN EN 1998 v podmínkách ČR?
A: ČR má nízkou seizmicitu – podle mapy NP referenční zrychlení agR řádově setiny g až ~0,1 g. Při velmi nízké seizmicitě (ag·S ≤ 0,05 g) se EN 1998 nemusí použít, při nízké zjednodušené postupy. Výpočet metodou spektra odezvy s faktorem duktility q, kategorie podloží A–E, třída významu. Zásady: pravidelnost, duktilní detaily, dostatečná délka uložení NK, seizmická ložiska u mostů.

Q: Jakými způsoby se chrání ocelové konstrukce proti požáru?
A: Protipožárními nástřiky (cementové, minerální), deskovými obklady (sádrokarton, kalciumsilikát), zpěňujícími (intumescentními) nátěry, obetonováním, plněním trubek betonem, zvětšením průřezu (menší součinitel průřezu Am/V), vodním chlazením, sprinklery.

MC: Kritická teplota ocelových prvků při požáru se obvykle pohybuje okolo:
+ 500–600 °C
- 100–200 °C
- 900–1000 °C
- 300 °C vždy
E: Závisí na stupni využití prvku.

MC: Proč se do vysokopevnostních betonů přidávají polypropylenová vlákna?
+ aby se omezilo explozivní odprýskávání při požáru
- aby se zvýšila pevnost v tlaku
- aby se snížilo dotvarování
- jako náhrada výztuže
E: Vlákna se roztaví a vytvoří kanálky pro únik páry.

## IK-21 | Zkoušení stavebních konstrukcí

### Účel
- Ověření **kvality provedení** (materiály, rozměry), **skutečného chování** (zatěžovací zkoušky), **stavu existujících konstrukcí** (diagnostika), **navrhování na základě zkoušek** (ČSN EN 1990, příloha D), zkoušky prototypů a nových výrobků.

### Zkoušky materiálů v konstrukci
- **Beton:** jádrové **vývrty** (ČSN EN 12504-1), **tvrdoměrné** zkoušky – odrazový tvrdoměr (EN 12504-2), **ultrazvuk** (EN 12504-4), vytrhávací zkoušky; vyhodnocení pevnosti v konstrukci **ČSN EN 13791**; karbonatace, chloridy, nasákavost, mrazuvzdornost.
- **Výztuž:** poloha a krytí (elektromagnetické indikátory, georadar), sondy, odběr vzorků (tahová zkouška), koroze (potenciály).
- **Ocel:** chemický rozbor, tahová zkouška, vrubová houževnatost, tvrdost, tloušťky (UT), svary (NDT – VT, MT, PT, UT, RT).
- **Zdivo:** pevnost cihel a malty (vývrty, tvrdoměry), plochý lis (flat jack) pro napětí a modul.
- **Dřevo:** odporové vrtání (resistograf), vlhkost, biotické napadení.

### Zkoušky konstrukcí
- **Statické zatěžovací zkoušky** (mosty – ČSN 73 6209, stropy, piloty), **dynamické zkoušky** (vlastní frekvence, tlumení), **monitoring** (dlouhodobé měření deformací, trhlin, teplot, sil v kotvách).
- **Zkoušky do porušení** (prototypy, výzkum).

### Vyhodnocení
- Statistické vyhodnocení – **charakteristická hodnota** jako 5% kvantil (s ohledem na počet vzorků – součinitel kn), Bayesovské metody, kalibrace nedestruktivních metod vývrty.
- Hodnocení existujících konstrukcí – ČSN ISO 13822, ČSN 73 0038 (aktualizované vlastnosti materiálů a zatížení).

### Klíčové body
- NDT (tvrdoměr, UZ, georadar) kalibrovat vývrty.
- ČSN EN 12504, 13791; zatěžovací zkoušky; EN 1990 příl. D.

@otazky
Q: Jak zjistíš pevnost betonu v existující konstrukci?
A: Jádrovými vývrty (ČSN EN 12504-1) – nejspolehlivější, doplněnými nedestruktivními metodami (odrazový tvrdoměr EN 12504-2, ultrazvuk EN 12504-4) kalibrovanými na vývrty; vyhodnocení podle ČSN EN 13791 (charakteristická pevnost v konstrukci, zařazení do třídy). Počet a umístění vývrtů podle velikosti a homogenity konstrukce.

Q: Jaké jsou účely zkoušení stavebních konstrukcí?
A: Kontrola kvality materiálů a provedení nových konstrukcí, ověření skutečného chování (zatěžovací zkoušky) a modelu, zjištění stavu a vlastností existujících konstrukcí pro hodnocení a návrh oprav, navrhování na základě zkoušek (prototypy, nové výrobky – EN 1990 příl. D), dlouhodobý monitoring.

MC: Která norma upravuje zkoušku odrazovým tvrdoměrem na betonu v konstrukci?
+ ČSN EN 12504-2
- ČSN EN 12504-1
- ČSN EN 12390-3
- ČSN EN 206
E: 12504-1 vývrty, 12504-2 tvrdoměr, 12504-4 ultrazvuk.

MC: Která norma slouží k vyhodnocení pevnosti betonu v tlaku v konstrukcích?
+ ČSN EN 13791
- ČSN EN 13670
- ČSN EN 1990
- ČSN EN 12350
E: 13791 – posuzování pevnosti betonu v tlaku v konstrukcích a prefabrikátech.

## IK-22 | Zesilování a rekonstrukce zákl. konstrukcí

### Příčiny
- Nadměrné nebo nerovnoměrné **sedání**, **zvýšení zatížení** (nástavba, zvýšená zatížitelnost mostu), **degradace** materiálu základu (vyluhování, mráz, agresivní voda), **výmol** u mostních podpěr, **prohloubení** sousedního výkopu nebo podsklepení, změna HPV, poddolování, sesuvy.

### Metody
- **Podchycení klasické** – podbetonování nebo podezdění po krátkých úsecích (střídavě), prohloubení základu.
- **Mikropiloty** – vrtané skrz stávající základ nebo vedle s **převázkou** (ŽB trámy, objímky), rychlé, malá mechanizace; možnost předpětí (aktivace).
- **Trysková injektáž** – sloupy zpevněné zeminy pod základem (podchycení, zvětšení plochy, těsnění).
- **Rozšíření základu** – přibetonování se spojením (vlepované trny, předpjaté kotvy), zvětšení plochy.
- **Injektáže podloží** – cementové, chemické (zpevnění), **zhutňovací injektáž** (compaction grouting), expanzní pryskyřice (zvedání).
- **Nové piloty / studně** s převázkou (u mostních pilířů kolem stávajícího základu), **štětovnicová obálka** proti výmolu.
- **Rektifikace / zvedání** konstrukce (lisy, injektáže), úprava ložisek u mostů.
- **Odlehčení** konstrukce, **ochrana proti výmolu** (kamenný pohoz, gabiony, betonové matrace).
- **Sanace materiálu** základu (injektáž zdiva, torkret, ŽB obálka).

### Postup
- Diagnostika a **průzkum podloží**, zjištění příčiny, statický návrh fází (dočasné podepření, vliv na nadzemní konstrukci), **monitoring** (nivelace, trhliny) před, během a po zásahu, provádění po etapách.

### Klíčové body
- Podchycení po úsecích, mikropiloty s převázkou, trysková injektáž, rozšíření, injektáže.
- U mostů: ochrana proti výmolu, nové piloty kolem základu.
- Zjistit příčinu a monitorovat.

@otazky
Q: Jaké metody zesílení základů znáš?
A: Klasické podchycení (podbetonování po úsecích), mikropiloty skrz základ nebo s převázkou, trysková injektáž pod základem, rozšíření základu přibetonováním se spojením, injektáže podloží (cementové, chemické, zhutňovací, expanzní pryskyřice), nové piloty nebo studně s převázkou, rektifikace a zvedání, odlehčení konstrukce, ochrana proti výmolu, sanace materiálu základu.

Q: Jak postupuješ při sanaci základu mostního pilíře ohroženého výmolem?
A: Zjistím rozsah výmolu a stav základu (prohlídka po povodni, potápěčský průzkum, sondy), případně omezím provoz. Navrhnu ochranu dna (kamenný pohoz, gabiony, betonové matrace, štětovnicová obálka), případně zesílení založení (mikropiloty nebo piloty kolem základu s převázkou, trysková injektáž pod základ), vyplnění výmolu, a nasadím monitoring (nivelace, posuny).

MC: Proč se klasické podchycení základu provádí po krátkých úsecích?
+ aby základ nikdy neztratil podepření na větší délce a nesedal
- kvůli rychlosti výstavby
- kvůli úspoře betonu
- aby se nemusela odčerpávat voda
E: Střídavé úseky zajišťují, že většina základu zůstává podepřena.

MC: Mikropiloty se při zesilování základů často provádějí:
+ vrtané skrz stávající základ nebo vedle něj s ŽB převázkou
- beraněním velkým beranidlem
- jako podzemní stěna
- pouze jako tahové kotvy bez spojení se základem
E: Malé vrtné soupravy se vejdou i do sklepů a pod mosty.
