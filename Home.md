# Fakturka

Konzolová aplikace v C#, která malému e-shopu vystaví fakturu. Z katalogu zboží sestaví položky, spočítá DPH a rekapitulaci po sazbách, vypíše částku k úhradě i slovy, zkontroluje IČO, EAN a číslo účtu, z čísla účtu vypočítá IBAN a uloží fakturu jako HTML dokument, který jde v prohlížeči vytisknout nebo uložit jako PDF. Vystavené faktury umí vyhledat, seřadit a ukázat z nich měsíční přehled tržeb a DPH s barevným grafem.

Semestrální projekt předmětu Informace a systémy (KIN/IS), Ekonomická fakulta TUL, zimní semestr 2026/27. Autor: Daniel Čeřovský.

![Měsíční přehled tržeb a DPH s barevným grafem](https://raw.githubusercontent.com/wiki/dcerovsky/fakturka-is-2026/images/17-mesicni-prehled.png)

## Dokumentace

| Část | Obsah |
|---|---|
| [1. Popis problému](https://github.com/dcerovsky/fakturka-is-2026/wiki/Popis-problému) | komu program slouží, co umí, výstupy, jak splňuje zadání, omezení |
| [2. Rozbor řešení](https://github.com/dcerovsky/fakturka-is-2026/wiki/Rozbor-řešení) | třídy a pole, diagram tříd, vývojový diagram vystavení faktury, klíčové algoritmy s ukázkami kódu, ověření |
| [3. Uživatelská příručka](https://github.com/dcerovsky/fakturka-is-2026/wiki/Uživatelská-příručka) | ovládání krok za krokem, ukázky běžného běhu i zachycení chybných vstupů |

## Rychlé spuštění

Potřeba je [.NET 10 SDK](https://dotnet.microsoft.com/download). V terminálu:

```bash
git clone https://github.com/dcerovsky/fakturka-is-2026.git
cd fakturka-is-2026
dotnet run --project Fakturka
```

Nebo otevřít `fakturka-is-2026.sln` v JetBrains Rider či Visual Studiu a spustit projekt `Fakturka`.

Kdo chce program jen vyzkoušet bez zadávání údajů, zvolí v menu **6 Ukázkový režim**, například 200 faktur a seed 42. Program vygeneruje ukázkový e-shop s fakturami za rok 2025 a nic z toho neuloží.

## Výsledná faktura

![HTML faktura v prohlížeči](https://raw.githubusercontent.com/wiki/dcerovsky/fakturka-is-2026/images/06b-faktura-html.png)

## Postup práce

Práce byla rozdělená do milníků, každý má issue v repozitáři: [#1 kostra a katalog](https://github.com/dcerovsky/fakturka-is-2026/issues/1), [#2 kontroly a dodavatel](https://github.com/dcerovsky/fakturka-is-2026/issues/2), [#3 vystavení faktury](https://github.com/dcerovsky/fakturka-is-2026/issues/3), [#4 přehledy a ukázkový režim](https://github.com/dcerovsky/fakturka-is-2026/issues/4), [#5 wiki a odevzdání](https://github.com/dcerovsky/fakturka-is-2026/issues/5).
