# 3. Uživatelská příručka

Ukázky běhu na této stránce jsou zachycené ze skutečného běhu programu v terminálu o šířce 80 znaků. Vstupy uživatele jsou vidět za dotazy, tak jak je terminál vypsal.

## Spuštění

Program potřebuje [.NET 10 SDK](https://dotnet.microsoft.com/download) a běží na macOS, Windows i Linuxu.

```bash
git clone https://github.com/dcerovsky/fakturka-is-2026.git
cd fakturka-is-2026
dotnet run --project Fakturka
```

V JetBrains Rider nebo Visual Studiu stačí otevřít `fakturka-is-2026.sln` a spustit projekt `Fakturka`.

Při prvním spuštění program nic nenačte a začne s prázdnými daty. Pod menu ukazuje, co chybí, a kde budou data uložená.

![Hlavní menu při prvním spuštění](images/01-prvni-spusteni.png)

**Ovládání je pořád stejné:** napíšete číslo volby nebo požadovaný údaj a potvrdíte klávesou Enter. Na otázky typu „Uložit tyto údaje? (a/n)“ odpovíte `a` (ano) nebo `n` (ne). Volba `0` vás vrátí o úroveň výš a v hlavním menu program ukončí. Po každé akci se program vrátí do menu, takže jde používat opakovaně bez restartu.

Než půjde vystavit první fakturu, je potřeba vyplnit údaje dodavatele (volba 5) a přidat zboží do katalogu (volba 4). Kdo chce program jen vyzkoušet, může rovnou zapnout [ukázkový režim](#ukázkový-režim) (volba 6).

## Krok 1: údaje dodavatele

Volba **5 Údaje dodavatele** a pak **1 Vyplnit údaje**. Program se postupně zeptá na:

1. název firmy nebo jméno (nejvýš 60 znaků),
2. adresu,
3. IČO, kontroluje se kontrolní číslice,
4. zda jste plátce DPH (`a` / `n`),
5. DIČ, jen u plátce, ve tvaru CZ a 8 až 10 číslic,
6. bankovní účet ve tvaru `předčíslí-číslo/kód banky`, například `19-2000145399/0800`, nebo bez předčíslí `2000145399/0800`. Kontroluje se kontrolní součet.

Z čísla účtu program sám vypočítá IBAN a před uložením ukáže rekapitulaci. Údaje se uloží do souboru a při dalším spuštění se načtou. Změnit je jde stejnou volbou, údaje se pak zadávají znovu celé.

Neplátce DPH DIČ nezadává. Jeho faktury pak nemají DPH a nesou text „Nejsem plátce DPH.“

![Uložené údaje dodavatele s vypočítaným IBAN](images/02-udaje-dodavatele.png)

## Krok 2: katalog zboží

Volba **4 Katalog zboží** ukáže tabulku produktů. **1 Přidat produkt** se zeptá na název (nejvýš 40 znaků), kód EAN-13 (nepovinný, `0` = bez kódu, jinak se kontroluje kontrolní číslice a duplicita), cenu za kus bez DPH a sazbu DPH z nabídky. **2 Změnit cenu produktu** změní cenu vybraného produktu, už vystavené faktury zůstanou beze změny.

Cenu jde zadat s desetinnou čárkou i tečkou a s mezerami mezi tisíci: `1290`, `1 290,50` i `89.90` jsou v pořádku. Katalog pojme 100 produktů.

![Katalog zboží](images/03-katalog.png)

## Krok 3: vystavení faktury

Volba **1 Vystavit fakturu**. Program nejdřív oznámí číslo, které faktura dostane (rok a pořadí v roce, například 2026001). Číslo zároveň slouží jako variabilní symbol.

1. **Odběratel:** název, adresa, IČO (`0` = soukromá osoba bez IČO) a u firmy DIČ (Enter = bez DIČ).
2. **Položky:** `1 Přidat položku` se zeptá na produkt, buď jeho číslo z tabulky katalogu, nebo celý EAN, a na počet kusů (1 až 9 999). Když stejný produkt přidáte znovu, program jen sečte kusy. `2 Odebrat položku` odebere položku podle čísla. Pod tabulkou je pořád vidět mezisoučet. Faktura pojme 20 položek.
3. `3 Dokončit a zobrazit náhled` se zeptá na splatnost ve dnech (0 až 90, samotný Enter = 14 dnů).
4. **Náhled:** celá faktura v konzoli včetně rekapitulace DPH po sazbách, zaokrouhlení na celé koruny a částky slovy. Teprve po odpovědi `a` se faktura vystaví.

`0 Zrušit fakturu` rozepsanou fakturu po potvrzení zahodí a nic se neuloží.

![Sestavování položek faktury s mezisoučtem](images/04-polozky-faktury.png)

![Náhled faktury před vystavením](images/05-nahled-faktury.png)

Po vystavení program fakturu zapíše do evidence, uloží ji jako HTML soubor, vypíše cestu k němu a nabídne otevření v prohlížeči.

![Faktura je vystavená](images/06-faktura-vystavena.png)

V prohlížeči jde faktura vytisknout, nebo uložit jako PDF (na Macu Cmd+P a Uložit jako PDF, ve Windows Ctrl+P a Microsoft Print to PDF). Tisk je nastavený na formát A4.

![HTML faktura v prohlížeči](images/06b-faktura-html.png)

Hlavní menu pak pod volbami ukazuje dodavatele, počet produktů a vystavených faktur:

![Hlavní menu s vyplněnými daty](images/07-hlavni-menu.png)

## Přehled faktur

Volba **2 Přehled faktur** ukáže tabulku vystavených faktur, nejnovější nahoře, a pod ní souhrn: počet faktur, součet k úhradě, z toho DPH, největší a nejmenší fakturu. Tabulka ukáže nejvýš 15 řádků, souhrn se ale počítá ze všech faktur ve výběru.

| Volba | Co dělá |
|---|---|
| 1 Seřadit podle data | zeptá se „Nejnovější nahoře?“ |
| 2 Seřadit podle částky | zeptá se „Nejvyšší částka nahoře?“ |
| 3 Hledat | číslo faktury, IČO odběratele, nebo část názvu odběratele; na velikosti písmen a diakritice nezáleží |
| 4 Zobrazit všechny faktury | zruší hledání |
| 5 Zobrazit fakturu | vybere fakturu číslem řádku v tabulce nebo číslem faktury |

![Přehled faktur](images/08-prehled-faktur.png)

Hledání „cerny“ najde i odběratele „Petr Černý“:

![Hledání bez diakritiky](images/09-hledani.png)

**Zobrazit fakturu** ukáže fakturu v konzoli, cestu k jejímu HTML souboru (hodí se, když ji chcete poslat e-mailem) a nabídne otevření v prohlížeči. Kdyby HTML soubor mezitím někdo smazal, program ho vytvoří znovu a upozorní, že použil aktuální údaje dodavatele.

![Zobrazení vystavené faktury](images/10-detail-faktury.png)

Na větším množství faktur (v ukázkovém režimu) je vidět řazení podle částky a hledání firmy:

![Přehled 200 ukázkových faktur](images/13-prehled-ukazka.png)

![Řazení podle částky, nejvyšší nahoře](images/14-razeni-podle-castky.png)

![Hledání firmy podle části názvu](images/15-hledani-firmy.png)

## Měsíční přehled tržeb a DPH

Volba **3 Měsíční přehled tržeb a DPH** se zeptá na rok (samotný Enter = rok nejnovější faktury) a ukáže:

- **tabulku 12 měsíců:** počet faktur, základ a DPH za každou sazbu a tržby bez DPH, dole řádek celkem. Měsíce bez faktur jsou šedě. Měsíc určuje datum zdanitelného plnění, stejně jako v přiznání k DPH. Neplátce DPH vidí jen počet faktur a tržby.
- **sloupcový graf tržeb:** nejsilnější měsíc má sloupec přes celou šířku (40 znaků), ostatní poměrně k němu. Nejsilnější měsíc je zeleně, nejslabší červeně.

![Měsíční přehled tržeb a DPH s grafem](images/17-mesicni-prehled.png)

## Ukázkový režim

Volba **6 Ukázkový režim** vygeneruje ukázkový čajový e-shop: dodavatele, katalog 12 produktů a zvolený počet faktur (1 až 500) za rok 2025. Faktury mají náhodné odběratele, položky a data, s více nákupy před Vánoci.

Program se zeptá na **seed**, výchozí číslo generátoru náhodných čísel (0 až 99 999, samotný Enter = náhodný). Se stejným seedem vyjdou vždy stejná data, takže ukázky jdou zopakovat. Ukázky na této stránce jsou se seedem 42 a 200 fakturami.

![Zapnutí ukázkového režimu](images/11-ukazkovy-rezim.png)

Ukázková data jsou **jen v paměti** a nic se z nich neukládá. V hlavičce svítí DEMO i se seedem a volby, které by ukládaly (vystavení faktury, katalog, údaje dodavatele), jsou šedé a nejdou použít. Ukázkové HTML faktury jdou do dočasné složky systému. Volba **6 Vypnout ukázkový režim** vrátí vaše skutečná data, beze změny.

![Hlavní menu v ukázkovém režimu](images/12-menu-ukazkovy-rezim.png)

## Chybné vstupy

Program na chybný vstup nespadne. Vypíše červenou hlášku, pípne a zeptá se znovu. Hláška vždy říká, co je špatně a jaký tvar program čeká. Všechny kontroly v tabulce jsou vyzkoušené na hotovém programu.

| Kde | Chybný vstup | Odpověď programu |
|---|---|---|
| kterékoli menu | `abc`, `9` | Zadejte celé číslo od 0 do 6. |
| kdekoli | konec vstupu (Ctrl+D na Macu, Ctrl+Z ve Windows) | Vstup byl ukončen, program končí. |
| vystavení faktury | chybí údaje dodavatele | Nejdřív vyplňte údaje dodavatele (volba 5 v hlavním menu). |
| vystavení faktury | prázdný katalog | Katalog je prázdný. Nejdřív přidejte zboží (volba 4 v hlavním menu). |
| název, adresa | prázdný text | Text nesmí být prázdný. |
| název, adresa | text se středníkem | Text nesmí obsahovat středník. |
| název | 75 znaků místo nejvýš 60 | Text může mít nejvýš 60 znaků, zadali jste 75. |
| IČO | `abc` | Zadejte IČO (nejvýš 8 číslic). |
| IČO | `12345678` (překlep) | IČO 12345678 nesedí na kontrolní číslici, nejspíš je v něm překlep. |
| otázka a/n | `x` | Odpovězte a (ano), nebo n (ne). |
| DIČ | `CZ123` | Zadejte DIČ ve tvaru CZ a 8 až 10 číslic, např. CZ12345679. |
| bankovní účet | `2000145399` (chybí kód banky) | Zadejte účet ve tvaru předčíslí-číslo/kód banky, např. 19-2000145399/0800 nebo 2000145399/0800. |
| bankovní účet | `19-2000145398/0800` (překlep) | Číslo účtu nesedí na kontrolní součet, nejspíš je v něm překlep. |
| EAN | `abc` | Zadejte kód EAN (13 číslic), nebo 0, když ho produkt nemá. |
| EAN | `8594007650014` (překlep) | EAN 8594007650014 nesedí na kontrolní číslici, nejspíš je v něm překlep. |
| EAN | kód, který už v katalogu je | Tento EAN už má produkt „Sencha Kagoshima 100 g“. |
| cena | `abc`, `0`, `-5`, `10,555` | Zadejte částku od 0,01 do 1 000 000,00 Kč, nejvýš na 2 desetinná místa. |
| sazba DPH | `3` | Zadejte celé číslo od 1 do 2. |
| přidání produktu | katalog má 100 produktů | Katalog je plný (100 produktů), další produkt nejde přidat. |
| dokončení faktury | faktura bez položek | Faktura musí mít aspoň jednu položku. |
| produkt na fakturu | `99` (není v katalogu) | Produkt s tímto číslem ani EAN v katalogu není. |
| počet kusů | `0`, `10000` | Zadejte celé číslo od 1 do 9 999. |
| přidání položky | faktura má 20 položek | Faktura už má 20 položek, další se na ni nevejde. |
| odebrání položky | `5`, když má faktura 1 položku | Zadejte celé číslo od 1 do 1. |
| splatnost | `100` | Zadejte celé číslo od 0 do 90, nebo jen Enter pro 14. |
| výběr faktury | `abc` | Zadejte číslo řádku z tabulky, číslo faktury, nebo 0 pro návrat. |
| výběr faktury | `2026099` (neexistuje) | Faktura číslo 2026099 v evidenci není. |
| hledání | nic se nenašlo | Hledanému textu neodpovídá žádná faktura. |
| rok přehledu | `abc`, `1999` | Zadejte rok od 2000 do 2099, nebo jen Enter pro 2026. |
| rok přehledu | rok bez faktur | V roce 2025 není žádná faktura. |
| ukázkový režim | počet `abc`, `501` | Zadejte celé číslo od 0 do 500. |
| ukázkový režim | seed `abc` | Zadejte celé číslo od 0 do 99 999, nebo jen Enter pro náhodný seed. |
| ukázkový režim | volba 1, 4 nebo 5 | V ukázkovém režimu se nic nevystavuje ani neukládá. |
| ukládání | soubor nejde zapsat (složka jen pro čtení, soubor zamčený jiným programem) | Soubor katalog.csv nejde uložit: ... a doplnění, že změna platí jen do ukončení programu. Původní soubor zůstane celý. |
| načtení dat | ručně poškozený řádek v CSV | Při startu: V souboru faktury.csv jsou chybné řádky (3, 4, 5). Ostatní data se načtou. |

### Ukázky zachycení chybného vstupu

Písmena a číslo mimo rozsah v hlavním menu:

![Chybná volba v hlavním menu](images/e02-chyba-v-menu.png)

Údaje dodavatele: prázdný název, překlep v IČO, písmena místo IČO, špatná odpověď a/n, neplatné DIČ, překlep v čísle účtu a účet bez kódu banky. Program se po každé chybě zeptá znovu a pokračuje, až když je údaj v pořádku:

![Chyby při vyplňování údajů dodavatele](images/e03-dodavatel-chyby.png)

Nový produkt: prázdný název, středník v názvu, písmena a překlep v EAN, chybná cena a neplatná volba sazby:

![Chyby při přidávání produktu](images/e05-produkt-chyby.png)

Kód EAN, který už má jiný produkt:

![Duplicitní EAN](images/e06-duplicitni-ean.png)

Změna ceny: číslo produktu mimo rozsah a záporná cena. Stejná cena jako dosud se nezmění:

![Chyby při změně ceny](images/e07-zmena-ceny.png)

Vystavení faktury bez údajů dodavatele a s prázdným katalogem:

![Faktura bez údajů dodavatele](images/e01-faktura-bez-dodavatele.png)

![Faktura s prázdným katalogem](images/e04-faktura-bez-katalogu.png)

Překlep v IČO odběratele:

![Chybné IČO odběratele](images/e08-odberatel-ico.png)

Dokončení faktury bez položek:

![Faktura bez položek](images/e09-faktura-bez-polozek.png)

Produkt, který v katalogu není, a počet kusů mimo rozsah:

![Chyby při přidávání položky](images/e10-polozka-chyby.png)

Splatnost mimo rozsah:

![Chybná splatnost](images/e11-splatnost.png)

Výběr faktury v přehledu: písmena, číslo, které není řádkem ani fakturou, a neexistující číslo faktury:

![Chybný výběr faktury](images/e12-vyber-faktury.png)

Rok měsíčního přehledu:

![Chybný rok](images/e13-rok.png)

Volba, která v ukázkovém režimu není dostupná:

![Volba zablokovaná v ukázkovém režimu](images/e14-blokace-v-ukazce.png)

## Soubory s daty

Data jsou ve složce `Fakturka` v Dokumentech (na Macu `~/Documents/Fakturka`, ve Windows `Dokumenty\Fakturka`). Cesta je vidět pod hlavním menu.

| Soubor | Obsah |
|---|---|
| `dodavatel.csv` | údaje dodavatele |
| `katalog.csv` | katalog zboží |
| `faktury.csv` | hlavičky faktur: číslo, data, odběratel |
| `polozky.csv` | položky všech faktur |
| `faktury/2026001.html` | vystavené faktury k tisku nebo odeslání |

Soubory CSV jsou v kódování UTF-8 se středníkem jako oddělovačem, takže je otevře i český Excel. Když je někdo upraví ručně a udělá v nich chybu, program chybný řádek při načtení přeskočí a ohlásí. Před ruční úpravou je dobré soubor zazálohovat.

Pro testy jde složku s daty přesměrovat proměnnou prostředí `FAKTURKA_DATA`, například `FAKTURKA_DATA=/tmp/fakturka-test dotnet run --project Fakturka`. Skutečná data pak zůstanou nedotčená.

## Řešení problémů

| Problém | Řešení |
|---|---|
| Faktura se nevystavila, hláška o ukládání souboru | soubor `faktury.csv` je nejspíš otevřený v jiném programu; zavřete ho a vystavte fakturu znovu |
| Prohlížeč se neotevřel | fakturu najdete v souboru, jehož cestu program vypsal |
| Program nepípá | pípnutí závisí na terminálu; v Terminálu na Macu musí mít profil v nastavení zapnutý zvukový signál |
| Rámečky a čáry se zobrazují špatně | terminál nezobrazuje znaky UTF-8; ve Windows pomůže Windows Terminal místo staré konzole |
