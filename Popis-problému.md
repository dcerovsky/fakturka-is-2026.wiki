# 1. Popis problému

## Komu program slouží

Malý e-shop nebo živnostník vystaví pár faktur měsíčně. Fakturační služba stojí peníze, ruční psaní faktury ve Wordu je pomalé a snadno se v něm udělá chyba: překlep v IČO odběratele, špatně spočítané DPH, nebo překlep v čísle účtu, kvůli kterému zákazník zaplatí jinam a faktura zůstane neuhrazená.

Fakturka tyhle chyby hlídá. Údaje, které mají kontrolní číslici (IČO, kód zboží EAN, číslo bankovního účtu), ověří stejným výpočtem, jaký používá úřad nebo banka, a překlep odhalí hned při zadání. DPH spočítá po sazbách a zaokrouhlí podle obchodních pravidel. Hotovou fakturu uloží jako HTML dokument, který vypadá jako běžná faktura a jde vytisknout nebo uložit jako PDF.

## Co program umí

Program běží v konzoli a ovládá se volbami z menu. Po každé akci se vrátí do hlavního menu, dokud uživatel nezvolí konec.

| Volba | Co dělá |
|---|---|
| 1 Vystavit fakturu | odběratel, položky z katalogu, splatnost, náhled, uložení faktury a HTML dokumentu |
| 2 Přehled faktur | tabulka vystavených faktur, řazení podle data nebo částky, hledání podle čísla faktury, IČO nebo názvu odběratele, souhrn, zobrazení jedné faktury |
| 3 Měsíční přehled tržeb a DPH | tabulka 12 měsíců se základem a DPH po sazbách a barevný sloupcový graf tržeb |
| 4 Katalog zboží | výpis, přidání produktu, změna ceny |
| 5 Údaje dodavatele | název, adresa, IČO, DIČ, plátce DPH, bankovní účet; z účtu se vypočítá IBAN |
| 6 Ukázkový režim | vygeneruje ukázkový e-shop a až 500 faktur generátorem náhodných čísel se seedem, nic neukládá |

## Výstupy programu

| Výstup | Kde | K čemu |
|---|---|---|
| **Faktura** | soubor `faktury/2026001.html` ve složce s daty | poslat zákazníkovi nebo vytisknout; v prohlížeči přes Tisk a Uložit jako PDF |
| Náhled faktury | konzole, barevně | kontrola před vystavením |
| Evidence faktur | `faktury.csv` a `polozky.csv` | všechny vystavené faktury i s položkami; otevře se i v Excelu |
| Přehled faktur | konzole | hledání, řazení, součet, největší a nejmenší faktura |
| Měsíční přehled | konzole, tabulka a graf | podklad pro přiznání k DPH, které plátci podávají měsíčně nebo čtvrtletně |

Data se ukládají do složky `Fakturka` v Dokumentech uživatele, na Macu tedy `~/Documents/Fakturka`. Ne do repozitáře, protože veřejný GitHub nesmí obsahovat údaje zákazníků, a ne vedle programu, protože nový build složku `bin` přepisuje.

**Proč HTML a ne textový soubor nebo PDF:** textovou fakturu by nikdo zákazníkovi neposlal. HTML vypadá jako opravdová faktura a PDF z něj vznikne v prohlížeči. Pořád jde jen o zápis textu do souboru, bez cizí knihovny.

## Jak projekt splňuje zadání

| Požadavek zadání | Kde je v programu |
|---|---|
| program nespadne při chybném vstupu | každé číslo se čte přes `TryParse` a kontrolu rozsahu v opakovaném dotazu (`ConsoleUi.ReadInt`, `ReadDecimal`, ...); přehled všech kontrol je v [uživatelské příručce](Uživatelská-příručka#chybné-vstupy) |
| opakované spuštění bez ukončení | hlavní menu v cyklu `do ... while` v `Program.cs`, stejně tak podmenu katalogu, přehledu a položek faktury |
| větvení | `switch` v menu, `if` u kontrol vstupů, výběr tvaru „koruna / koruny / korun“ u částky slovy |
| cykly | `while` při opakovaném dotazu, `for` v kontrolních součtech a výpočtech, `foreach` při výpočtu IBAN, vnořené `for` v bublinkovém řazení a v grafu |
| 1D pole | `Product[]` v katalogu, `Invoice[]` v evidenci, `InvoiceLine[]` ve faktuře, váhy pro IČO a účet, sazby DPH, slova pro částku slovy, názvy měsíců |
| 2D pole | rekapitulace DPH `[sazba, základ / DPH / celkem]`, měsíční přehled `[měsíc, sazba]` |
| barvy v konzoli | hlavička, nadpisy a popisky tyrkysově, chyby červeně s pípnutím, potvrzení zeleně, graf s nejsilnějším měsícem zeleně a nejslabším červeně |
| vlastní metody | celý program je rozdělený do metod, např. `ErrorBeep()`, `IsValidIco()`, `VatSummary()`, `Sort()` |
| netriviální řešení | kontrolní číslice IČO, EAN a účtu, výpočet IBAN přes dělení 97 po cifrách, rekapitulace DPH, částka slovy, bublinkové řazení, lineární vyhledávání, ukládání do CSV |

Navíc oproti probrané látce program používá třídy, `decimal` pro peníze (u `double` vznikají chyby v haléřích), `DateTime` pro data na faktuře, `switch` a práci se soubory. Proč je to potřeba, vysvětluje [rozbor řešení](Rozbor-řešení).

## Omezení

- Jen tuzemské faktury v korunách, bez přenesené daňové povinnosti.
- Sazby DPH 21 % a 12 % jsou v poli ve třídě `VatRates`. Platí od 1. 1. 2024 a podle novely zákona o DPH schválené v létě 2026 zůstávají i od 1. 1. 2027 ([Daňový a účetní bulletin](https://www.dauc.cz/clanky/17467/dph-u-stravovacich-a-ubytovacich-sluzeb-a-zmeny-pro-rok-2027)). Změna sazby by byla změna jednoho řádku.
- Nejvýš 20 položek na faktuře, 100 produktů v katalogu, 1 000 faktur v evidenci a 999 faktur za rok (číslo faktury je rok a tři číslice pořadí).
- Vystavenou fakturu nejde upravit ani stornovat. V praxi by opravu řešil dobropis, ten program nedělá.
- Evidence neukládá dodavatele ke každé faktuře. Náhled starší faktury v konzoli proto ukazuje aktuální údaje dodavatele; uložený HTML soubor zůstává tak, jak byl vystavený.
- Měsíční přehled počítá s tím, že dodavatel je celý rok plátce, nebo celý rok neplátce DPH.
- Částka slovy do 999 999 999 Kč.
- Jeden uživatel, data v CSV bez zálohování.
- HTML faktura není strojově čitelná e-faktura (formát ISDOC) a program nenahrazuje účetní software.
