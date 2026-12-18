# BadBrain

Učení a denní zkoušení k autorizační zkoušce ČKAIT – **Mosty a inženýrské konstrukce**.
Statická webová aplikace (PWA) ve stylu BadCars: běží v mobilu, offline, pokrok zůstává v zařízení.

## Funkce
- **Dnes** – denní dávka: opakování podle toho, co ti nejde (zjednodušené SM-2) + nové otázky z přečtených témat.
- **Okruhy** – 6 oblastí / 138 témat podle oficiálních okruhů, teorie, otázky, vlastní poznámky, vyhledávání.
- **Zkouška** – ústní část nanečisto (los 3 témat, čas na přípravu, sebehodnocení) a písemný test 30 otázek.
- **Přehled** – úspěšnost, série dní, stav oblastí, výhled opakování.
- **Nastavení** – počet nových otázek denně, výběr a pořadí oblastí, vlastní podklady, záloha do souboru.

## Hosting na GitHub Pages
Settings → Pages → Source: *Deploy from a branch*, větev `main`, složka `/ (root)` → Save.
Aplikace pak běží na `https://franczwolf-er.github.io/BadBrain/`. V telefonu: Sdílet → Přidat na plochu.

## Obsah (teorie a otázky)
Soubory `content/*.md`, jeden na oblast. Opravit je jde přímo na GitHubu, aplikace si je při dalším spuštění načte.

```
## MO-7 | Název tématu
Teorie v markdownu: ### nadpis, - odrážky, **tučně**, tabulky |…|, > poznámka.
### Klíčové body        ← zvýrazněný souhrn
@otazky
Q: Otevřená otázka?
A: Vzorová odpověď (může mít více řádků).

MC: Výběrová otázka?
+ správná odpověď
- špatná
- špatná
E: Vysvětlení.
```
Pokrok otázky je vázaný na její text – oprava překlepu v otázce ji začne počítat jako novou.

> Obsah je studijní pomůcka. Rozhodující je vždy aktuální znění norem a předpisů.
