# 2. Rozbor řešení

## Hlavní myšlenka

Program pracuje s několika druhy věcí: zboží, obchodní strana (dodavatel nebo odběratel), faktura a její položky. Každá z nich je **třída** s vlastními daty. Kdyby byla data jen v samostatných polích, bylo by jich přes deset a musela by zůstat srovnaná podle indexu (název zboží v jednom poli, cena ve druhém, sazba ve třetím...). Jeden posun by rozbil všechno.

Zadání ale výslovně chce pole, takže všechny seznamy jsou **pole s pevnou kapacitou a počtem obsazených míst**, stejně jako na cvičeních: katalog má `Product[100]`, evidence `Invoice[1000]`, faktura `InvoiceLine[20]`. `List<T>` ani LINQ program nepoužívá. Řazení a vyhledávání jsou napsané ručně, protože jsou to algoritmy, které se hodnotí.

Výpočty, které nepotřebují vlastní data (kontrola IČO, IBAN, částka slovy), jsou ve **statických třídách**. `Program.cs` zůstal jako na cvičeních bez `class Program` a `Main`: obsahuje jen hlavní menu v cyklu.

## Struktura projektu

```text
Fakturka/
├── Program.cs                  hlavní menu v cyklu do-while
├── Models/                     data
│   ├── Product.cs              zboží v katalogu
│   ├── Catalog.cs              katalog: pole Product[100] + počet
│   ├── Party.cs                dodavatel nebo odběratel
│   ├── InvoiceLine.cs          položka faktury
│   ├── Invoice.cs              faktura: pole InvoiceLine[20], rekapitulace DPH
│   └── InvoiceBook.cs          evidence: pole Invoice[1000], řazení, hledání, měsíční součty
├── Logic/                      výpočty
│   ├── VatRates.cs             sazby DPH v poli
│   ├── Validators.cs           kontrolní číslice IČO, EAN-13, čísla účtu, tvar DIČ
│   ├── Iban.cs                 výpočet IBAN
│   ├── AmountInWords.cs        částka slovy
│   └── DemoData.cs             ukázková data přes Random se seedem
├── Ui/                         konzole
│   ├── ConsoleUi.cs            bezpečné čtení vstupů, hlášky, pípnutí
│   ├── ConsoleViews.cs         tabulky, náhled faktury, měsíční tabulka a graf
│   └── *Screen.cs              jedna třída na každou část menu
└── Output/                     soubory
    ├── Storage.cs              načítání a ukládání CSV
    └── InvoiceHtml.cs          HTML faktura
```

Vrstvy programu a kdo koho volá:

```mermaid
flowchart LR
    P["Program.cs<br/>hlavní menu"] --> S
    subgraph UI["Ui: konzole"]
        S["obrazovky *Screen<br/>Invoice, Catalog, Supplier,<br/>InvoiceList, MonthlyReport, Demo"]
        C["ConsoleUi<br/>čtení vstupů, hlášky"]
        V["ConsoleViews<br/>tabulky, náhled, graf"]
        S --> C
        S --> V
    end
    S --> M
    S --> L
    S --> O
    subgraph M["Models: data"]
        M1["Product, Catalog, Party,<br/>Invoice, InvoiceLine, InvoiceBook"]
    end
    subgraph L["Logic: výpočty"]
        L1["Validators, Iban, AmountInWords,<br/>VatRates, DemoData"]
    end
    subgraph O["Output: soubory"]
        O1["Storage (CSV)<br/>InvoiceHtml"]
    end
```

## Diagram tříd

Datové třídy a jejich vztahy. Plný kosočtverec znamená, že položky patří jen jedné faktuře. Prázdný kosočtverec znamená, že katalog a evidence objekty jen drží v poli.

```mermaid
classDiagram
    direction LR
    class Catalog {
        +int Capacity = 100
        -Product[] products
        +int Count
        +Add(Product) bool
        +Get(int index) Product
        +FindByEan(long ean) int
    }
    class Product {
        +long Ean
        +string Name
        +decimal UnitPrice
        +decimal VatRate
        +PriceWithVat() decimal
    }
    class InvoiceBook {
        +int Capacity = 1000
        -Invoice[] invoices
        +int Count
        +Add(Invoice) bool
        +NextNumber(int year) int
        +FindByNumber(int number) int
        +Copy() Invoice[]
        +Search(string query) Invoice[]
        +Sort(Invoice[] array, int key, bool descending)$
        +MonthlySummary(int year, int column) decimal[,]
    }
    class Invoice {
        +int MaxLines = 20
        +int Number
        +DateTime IssueDate
        +DateTime DueDate
        +bool WithVat
        -InvoiceLine[] lines
        +AddLine(InvoiceLine) bool
        +RemoveLine(int index)
        +VatSummary() decimal[,]
        +TotalToPay() decimal
        +Rounding() decimal
    }
    class InvoiceLine {
        +long Ean
        +string Name
        +int Quantity
        +decimal UnitPrice
        +decimal VatRate
        +Base() decimal
    }
    class Party {
        +string Name
        +string Address
        +int Ico
        +string Dic
        +bool IsVatPayer
        +long AccountPrefix
        +long AccountNumber
        +int BankCode
        +IbanText() string
    }
    Catalog o-- "0..100" Product
    InvoiceBook o-- "0..1000" Invoice
    Invoice *-- "1..20" InvoiceLine
    Invoice --> "1" Party : odběratel
```

**Proč položka faktury neodkazuje na produkt, ale kopíruje si jeho název, cenu a sazbu:** cena v katalogu se později může změnit, ale vystavená faktura musí zůstat s cenou, za kterou se prodávalo.

## Datové struktury: co je v polích

| Pole | Kde | Obsah |
|---|---|---|
| `Product[]` | `Catalog` | katalog zboží, nejvýš 100 produktů |
| `Invoice[]` | `InvoiceBook` | evidence faktur, nejvýš 1 000 |
| `InvoiceLine[]` | `Invoice` | položky jedné faktury, nejvýš 20 |
| `Invoice[]` | `InvoiceBook.Copy()`, `Search()` | kopie evidence nebo výsledek hledání; tohle pole se řadí |
| `decimal[]` | `VatRates.All` | sazby DPH v %: `{ 21m, 12m }` |
| `int[]` | `Validators` | váhy pro kontrolu IČO, předčíslí a čísla účtu |
| `string[]` | `AmountInWords` | slova pro jednotky, náctky, desítky a stovky |
| `string[]` | `ConsoleViews` | názvy měsíců |
| `int[]` | `InvoiceBook.MonthlyCounts()` | počet faktur v jednotlivých měsících |
| `decimal[]` | `ConsoleViews.PrintMonthlyChart()` | tržby měsíců pro graf |
| `int[]`, `string[]`, `Party[]` | `DemoData` | váhy měsíců, jména, ulice, obce a firmy pro ukázková data |
| `decimal[,]` | `Invoice.VatSummary()` | rekapitulace DPH: řádek = sazba, sloupec 0 = základ, 1 = DPH, 2 = celkem |
| `decimal[,]` | `InvoiceBook.MonthlySummary()` | měsíční přehled: řádek = měsíc (0 = leden), sloupec = sazba |

Obsazená jsou vždy jen místa `0` až `Count - 1`. Když se pole naplní, metoda `Add` vrátí `false` a program to ohlásí, nespadne.

## Vývojový diagram: vystavení faktury

Celé vystavení faktury. Sestavení položek je samostatná smyčka, ta je rozkreslená v dalším diagramu.

```mermaid
flowchart TD
    A(["Volba 1:<br/>Vystavit fakturu"]) --> B{"Je vyplněný dodavatel,<br/>zboží v katalogu<br/>a volné číslo?"}
    B -- ne --> B1[/"Hláška, co chybí<br/>a kde to doplnit"/] --> Z(["Návrat do<br/>hlavního menu"])
    B -- ano --> E["Číslo faktury =<br/>nejvyšší pořadí v roce + 1"]
    E --> F[/"Odběratel: název, adresa,<br/>IČO s kontrolou, DIČ"/]
    F --> G[["Sestavení položek"]]
    G -- zrušeno --> Z
    G -- dokončeno --> L[/"Splatnost 0-90 dnů,<br/>Enter = 14"/]
    L --> M["Rekapitulace DPH,<br/>zaokrouhlení, částka slovy"]
    M --> N[/"Náhled faktury"/]
    N --> O{"Vystavit?"}
    O -- ne --> Z
    O -- ano --> P["Přidat do evidence<br/>a uložit CSV"]
    P --> Q{"Uložení<br/>se povedlo?"}
    Q -- ne --> Q1["Odebrat z evidence,<br/>chybová hláška"] --> Z
    Q -- ano --> R["Uložit HTML fakturu"]
    R --> S[/"Nabídnout otevření<br/>v prohlížeči"/] --> Z
```

Sestavení položek: podmenu ve smyčce, dokud uživatel fakturu nedokončí nebo nezruší.

```mermaid
flowchart TD
    G{"Volba"} -- "1 přidat" --> H[/"Produkt podle čísla<br/>nebo EAN, počet kusů"/]
    H --> H1{"Je už<br/>na faktuře?"}
    H1 -- ano --> H2["Sečíst kusy"] --> G
    H1 -- ne --> H3{"Má faktura<br/>20 položek?"}
    H3 -- ano --> H4[/"Chyba: plná"/] --> G
    H3 -- ne --> H5["Přidat kopii<br/>produktu"] --> G
    G -- "2 odebrat" --> I["Odebrat, ostatní<br/>posunout v poli"] --> G
    G -- "3 dokončit" --> K{"Aspoň jedna<br/>položka?"}
    K -- ne --> K1[/"Chyba: prázdná<br/>faktura"/] --> G
    K -- ano --> D(["Dokončeno"])
    G -- "0 zrušit" --> J{"Opravdu<br/>zrušit?"}
    J -- ne --> G
    J -- ano --> X(["Zrušeno"])
```

Faktura je vystavená, až když je bezpečně uložená. Když zápis selže (například soubor je otevřený v jiném programu), evidence se vrátí do původního stavu a číslo faktury se neztratí.

## Klíčové algoritmy

### Bezpečné čtení čísla

Základ toho, že program nespadne. `int.TryParse` při nečíselném vstupu nevyhodí výjimku, jen vrátí `false`. Druhá část podmínky hlídá logický rozsah: i platné číslo může být mimo meze. Dotaz se opakuje, dokud vstup není v pořádku.

```csharp
public static int ReadInt(string prompt, int min, int max, string? error = null)
{
    Console.Write(prompt);
    int value;
    while (!int.TryParse(ReadLineOrExit(), out value) || value < min || value > max)
    {
        PrintError(error ?? $"Zadejte celé číslo od {min:#,0} do {max:#,0}.");
        Console.Write(prompt);
    }

    return value;
}
```

`PrintError` vypíše hlášku červeně a zavolá `ErrorBeep()`, tedy `Console.Beep()`. Stejným způsobem jsou napsané `ReadLong`, `ReadDecimal` (částka nejvýš na haléře), `ReadText` (neprázdný, bez středníku, který by rozbil CSV) a `ReadYesNo`. Když vstup úplně skončí (Ctrl+D), `Console.ReadLine` vrátí `null` a program se slušně ukončí, místo aby donekonečna hlásil chybu.

### Kontrola IČO

IČO má 8 číslic, poslední je kontrolní. Prvních 7 se vynásobí vahami 8, 7, 6, 5, 4, 3, 2 a sečte. Kontrolní číslice je `(11 - součet % 11) % 10`.

Číslice se z čísla získají stejně jako u ciferného součtu ze cvičení: `% 10` dá poslední číslici a `/ 10` ji z čísla odřízne.

```csharp
private static readonly int[] IcoWeights = { 8, 7, 6, 5, 4, 3, 2 };

public static bool IsValidIco(int ico)
{
    if (ico < 1 || ico > MaxIco)
    {
        return false;
    }

    int[] digits = ToDigits(ico, 8);
    int remainder = WeightedSum(digits, IcoWeights) % 11;

    // Zbytek 0 dává kontrolní číslici 1, zbytek 1 dává 0, jinak 11 - zbytek.
    int check = (11 - remainder) % 10;
    return digits[7] == check;
}
```

**Ruční výpočet pro IČO 23456787:** 2 x 8 + 3 x 7 + 4 x 6 + 5 x 5 + 6 x 4 + 7 x 3 + 8 x 2 = 147, 147 % 11 = 4, (11 - 4) % 10 = 7. Poslední číslice je 7, IČO je platné.

**A pro překlep 12345678:** 1 x 8 + 2 x 7 + 3 x 6 + 4 x 5 + 5 x 4 + 6 x 3 + 7 x 2 = 112, 112 % 11 = 2, (11 - 2) % 10 = 9. Poslední číslice je 8, ne 9, takže program ohlásí překlep (viz [příručka](Uživatelská-příručka#chybné-vstupy)).

Stejný princip s jinými vahami používá **EAN-13** (váhy střídavě 1 a 3, kontrolní číslice `(10 - součet % 10) % 10`) a **číslo bankovního účtu** podle vyhlášky ČNB 169/2011 Sb. (předčíslí s vahami 10, 5, 8, 4, 2, 1 a číslo s vahami 6, 3, 7, 9, 10, 5, 8, 4, 2, 1; vážený součet každé části musí být dělitelný 11).

### IBAN: zbytek po dělení 97 po cifrách

IBAN = `CZ` + 2 kontrolní číslice + kód banky (4 číslice) + předčíslí (6) + číslo účtu (10). Kontrolní číslice: za 20 číslic se připojí `1235` (písmena C = 12, Z = 35) a `00`, spočítá se zbytek po dělení 97 a kontrolní číslice je `98 - zbytek`.

Takové číslo má 26 číslic a do `long` (nejvýš 19 číslic) se nevejde. Zbytek se proto počítá jako při písemném dělení, číslici po číslici, a pamatuje se jen zbytek, který nikdy nepřesáhne 96:

```csharp
private static int Mod97(string digits)
{
    int remainder = 0;
    foreach (char c in digits)
    {
        int digit = c - '0';   // znak '7' má kód o 7 větší než '0'
        remainder = (remainder * 10 + digit) % 97;
    }

    return remainder;
}
```

**Příklad:** účet 19-2000145399/0800 dá základ `0800 000019 2000145399`, s připojeným `123500` je zbytek 33 a kontrolní číslice 98 - 33 = 65. Výsledek je `CZ65 0800 0000 1920 0014 5399`.

### Rekapitulace DPH ve 2D poli

Základy položek se sčítají do řádku podle sazby, DPH se pak počítá ze součtu za každou sazbu (ne po řádcích), takže součty vždy sedí na haléř. Zaokrouhluje se `MidpointRounding.AwayFromZero`: výchozí `Math.Round` zaokrouhluje „bankéřsky“ (2,5 na 2), což se u peněz nehodí.

```csharp
public decimal[,] VatSummary()
{
    decimal[,] summary = new decimal[VatRates.All.Length, 3];

    // 1. Sečteme základy položek do řádku podle jejich sazby
    for (int i = 0; i < LineCount; i++)
    {
        int rate = VatRates.IndexOf(lines[i].VatRate);
        summary[rate, ColumnBase] += lines[i].Base();
    }

    // 2. Pro každou sazbu spočítáme daň ze součtu základů. Neplátce DPH daň nepočítá.
    for (int rate = 0; rate < VatRates.All.Length; rate++)
    {
        decimal vat = 0;
        if (WithVat)
        {
            vat = Math.Round(summary[rate, ColumnBase] * VatRates.All[rate] / 100, 2, MidpointRounding.AwayFromZero);
        }

        summary[rate, ColumnVat] = vat;
        summary[rate, ColumnTotal] = summary[rate, ColumnBase] + vat;
    }

    return summary;
}
```

**Příklad z faktury 2026001** ([náhled v příručce](Uživatelská-příručka#krok-3-vystavení-faktury)):

| Sazba | Základ | DPH | Celkem |
|---|---:|---:|---:|
| 21 % | 1 290,00 Kč | 270,90 Kč | 1 560,90 Kč |
| 12 % | 1 026,00 Kč | 123,12 Kč | 1 149,12 Kč |
| | | **součet** | **2 710,02 Kč** |

Částka k úhradě se zaokrouhlí na celé koruny: 2 710 Kč, řádek „Zaokrouhlení“ ukáže -0,02 Kč.

### Částka slovy

Částka se rozloží na trojice číslic (miliony, tisíce, jednotky) přes `/ 1000` a `% 1000`, stejně jako rozklad na číslice, jen po tisících. Slova jsou v polích. Čeština přidává dvě komplikace:

- **rod:** „dva tisíce“ a „dva miliony“ (mužský rod), ale „dvě koruny“ (ženský),
- **tvar podle počtu:** 1 koruna česká, 2-4 koruny české, 5 a víc korun českých. Rozhoduje poslední číslice, kromě 12-14, a „dvacet jedna korun“ má 2. pád.

```csharp
private static string PluralForm(long count, string one, string few, string many)
{
    if (count == 1)
    {
        return one;
    }

    long lastDigit = count % 10;
    long lastTwoDigits = count % 100;
    if (lastDigit >= 2 && lastDigit <= 4 && (lastTwoDigits < 12 || lastTwoDigits > 14))
    {
        return few;
    }

    return many;
}
```

Příklad: 2 710 Kč = „dva tisíce sedm set deset korun českých“, 1 002 Kč = „tisíc dvě koruny české“.

### Řazení: bubble sort nad kopií pole

Evidence zůstává v pořadí, v jakém se faktury vystavily. Přehled si vezme kopii pole (nebo výsledek hledání) a tu seřadí. Prohazují se jen odkazy na faktury, ne faktury samotné.

```csharp
public static void Sort(Invoice[] array, int key, bool descending)
{
    for (int pass = 0; pass < array.Length - 1; pass++)
    {
        bool swapped = false;

        for (int i = 0; i < array.Length - 1 - pass; i++)
        {
            int comparison = Compare(array[i], array[i + 1], key);
            bool wrongOrder = descending ? comparison < 0 : comparison > 0;

            if (wrongOrder)
            {
                Invoice temp = array[i];
                array[i] = array[i + 1];
                array[i + 1] = temp;
                swapped = true;
            }
        }

        // Když se za celý průchod nic neprohodilo, pole už je seřazené
        if (!swapped)
        {
            break;
        }
    }
}
```

Po každém průchodu „probublá“ na konec největší prvek, takže další průchod může být o jedno místo kratší. `Compare` porovná datum nebo částku k úhradě a při shodě rozhodne číslo faktury, aby pořadí bylo pokaždé stejné. Stejné řazení používá i ukázkový režim: vygenerované faktury seřadí podle data a teprve potom je očísluje.

Bubble sort má v nejhorším případě n x (n - 1) / 2 porovnání, pro plnou evidenci 1 000 faktur zhruba 500 000. Změřeno na Macu, na kterém program vznikal: seřazení 1 000 faktur podle částky trvá kolem 200 ms, takže rychlejší algoritmus by nic viditelného nepřinesl.

### Vyhledávání: lineární průchod polem

Číslo faktury a IČO musí sedět celé, u názvu odběratele stačí část. Hledá se bez ohledu na velikost písmen a diakritiku, takže „cerny“ najde „Černý“.

```csharp
private static bool Matches(Invoice invoice, string query)
{
    if (int.TryParse(query, out int number))
    {
        // Odběratel bez IČO má Ico = 0, hledání „0“ ho proto najít nesmí
        if (invoice.Number == number || (invoice.Customer.Ico != 0 && invoice.Customer.Ico == number))
        {
            return true;
        }
    }

    CompareInfo compare = CultureInfo.InvariantCulture.CompareInfo;
    return compare.IndexOf(invoice.Customer.Name, query, CompareOptions.IgnoreCase | CompareOptions.IgnoreNonSpace) >= 0;
}
```

`Search` projde evidenci dvakrát: v prvním průchodu spočítá shody, aby věděl, jak velké pole vytvořit, ve druhém ho naplní. Výsledkem je pole přesné délky, se kterým pak pracuje řazení i tabulka.

Proč invariantní kultura a ne česká: v české abecedě jsou č, ř, š, ž a ch samostatná písmena, ne písmena s diakritikou. S českou kulturou by „cerny“ nenašlo „Černý“. Přišlo se na to testem.

### Měsíční přehled a graf

`MonthlySummary(rok, sloupec)` projde faktury daného roku a jejich rekapitulace DPH sečte do 2D pole `[měsíc, sazba]`. Volá se dvakrát, jednou pro základy a jednou pro DPH. Měsíc určuje datum zdanitelného plnění, stejně jako v přiznání k DPH.

Graf: délka sloupce = tržba měsíce / nejvyšší tržba x 40 znaků, zaokrouhleno nahoru, aby i malá tržba měla aspoň jeden dílek. Nejsilnější a nejslabší měsíc se najdou hledáním maxima a minima. Vnější cyklus jde po měsících, vnitřní kreslí sloupec po znacích:

```csharp
for (int month = 0; month < MonthNames.Length; month++)
{
    int length = (int)Math.Ceiling(revenue[month] / revenue[best] * ChartWidth);

    Console.Write($"  {MonthNames[month],-9}");

    if (month == best)
    {
        Console.ForegroundColor = ConsoleColor.DarkGreen;
    }
    else if (month == worst)
    {
        Console.ForegroundColor = ConsoleColor.Red;
    }
    else
    {
        Console.ForegroundColor = ConsoleColor.DarkCyan;
    }

    for (int i = 0; i < length; i++)
    {
        Console.Write('█');
    }

    Console.ForegroundColor = ConsoleColor.DarkGray;
    for (int i = length; i < ChartWidth; i++)
    {
        Console.Write('░');
    }

    Console.ResetColor();
    Console.WriteLine($" {revenue[month],13:#,0.00} Kč");
}
```

Příklad z ukázkových dat (seed 42, 200 faktur): nejsilnější je prosinec s tržbou 53 651,00 Kč (40 dílků), srpen se 7 726,00 Kč má 7 726 / 53 651 x 40 = 5,76, tedy po zaokrouhlení nahoru 6 dílků.

### Ukázková data: seed a vážené losování

`new Random(seed)` dá při stejném seedu vždy stejnou posloupnost čísel, takže stejný seed vygeneruje stejné faktury a screenshoty jdou zopakovat. Ukázkové faktury jsou z pevného roku 2025, aby výsledek nezávisel na dnešním datu.

Aby graf ukazoval sezónu, měsíc se nelosuje rovnoměrně, ale podle vah: e-shop prodává nejvíc před Vánoci.

```csharp
private static readonly int[] MonthWeights = { 6, 5, 6, 6, 7, 5, 4, 4, 6, 8, 12, 16 };

int ticket = random.Next(totalWeight);   // 0 až 84
int chosenMonth = 0;
while (ticket >= MonthWeights[chosenMonth])
{
    ticket -= MonthWeights[chosenMonth];
    chosenMonth++;
}
```

Čísla 0 až 84 jsou rozdělená na úseky dlouhé jako váhy měsíců. Prosinec s vahou 16 tak vyjde čtyřikrát častěji než červenec s vahou 4.

### Ukládání do CSV

Data jsou v textových souborech s hodnotami oddělenými středníkem, které otevře i český Excel. Program nejdřív zapíše dočasný soubor a teprve hotový ho přejmenuje na ostrý, takže chyba uprostřed zápisu nepoškodí původní data. Při načítání prochází každá hodnota stejnými kontrolami jako vstup z klávesnice, protože soubor mohl někdo upravit ručně. Poškozený řádek se přeskočí a program ho ohlásí číslem řádku.

V ukázkovém režimu jsou volby, které ukládají, zablokované už v menu. Pro jistotu `Storage` v tomto režimu zápis odmítne i sám, aby ukázková data nikdy nepřepsala skutečná.

## Jak bylo řešení ověřené

| Co | Jak | Výsledek |
|---|---|---|
| kontrola IČO, EAN, účtu a výpočet IBAN | porovnání s nezávislou implementací v Pythonu na 19 013 případech | vše se shoduje |
| částka slovy | 27 108 částek proti Pythonu a 19 ručně zkontrolovaných tvarů | vše se shoduje |
| rekapitulace DPH a zaokrouhlení | ruční příklady včetně hraničních (2,625 Kč na 2,63 Kč, 0,50 Kč nahoru) | sedí |
| řazení | 500 faktur a 200 náhodných výběrů proti řazení v LINQ | stejné pořadí |
| měsíční přehled | součty za 12 měsíců a obě sazby proti nezávislému výpočtu | sedí na haléř |
| ukládání | uložení a znovunačtení, ručně poškozené soubory | data stejná, chybné řádky ohlášené |
| chybné vstupy | skriptovaný běh celé aplikace se všemi chybnými vstupy z [příručky](Uživatelská-příručka#chybné-vstupy) | program nespadl, každý vstup ohlásil |

Testy běžely v pomocném projektu mimo repozitář, se složkou dat přesměrovanou proměnnou prostředí `FAKTURKA_DATA`, aby nepřepsaly skutečná data.

## Možné otázky k obhajobě

**Proč `decimal` a ne `double`?** `double` ukládá čísla ve dvojkové soustavě a desetinné části jako 0,1 v ní nejdou zapsat přesně (`0.1 + 0.2` není `0.3`). U peněz by vznikaly chyby v haléřích. `decimal` počítá v desítkové soustavě.

**Proč program nespadne, když místo čísla napíšu písmena?** Každé číslo se čte přes `TryParse`, který při chybě vrátí `false` místo výjimky, a dotaz se v cyklu opakuje, dokud vstup není platný a v rozsahu.

**K čemu je 2D pole v rekapitulaci DPH?** Řádek je sazba (21 %, 12 %), sloupce jsou základ, DPH a celkem. Přidání další sazby znamená jen přidat číslo do pole `VatRates.All`, tabulka i výpočet se přizpůsobí.

**Proč se IBAN nepočítá přes `long`?** Číslo pro výpočet má 26 číslic a `long` pojme nejvýš 19. Zbytek po dělení se proto počítá postupně po cifrách.

**Proč se řadí kopie pole a ne evidence?** Evidence je hlavní záznam a v pořadí vystavení se ukládá do souboru. Kdyby ji každé řazení v přehledu přeházelo, přeházel by se i soubor. Kopie obsahuje jen odkazy na stejné faktury, takže je levná.

**Co se stane, když se faktura nepodaří uložit?** Faktura se z evidence zase odebere a program ohlásí chybu. Faktura, která není uložená, neexistuje, a číslo se nespotřebuje.

**Proč položka faktury kopíruje cenu z katalogu?** Aby pozdější změna ceny v katalogu nezměnila už vystavenou fakturu.
