# project-pbi-adam-hrazdera
PBI Projekt: Mzdy, ceny potravin a Evropa v letech 2006-2018
Interaktivní report v Power BI, který ukazuje, jak se v České republice vyvíjely průměrné mzdy a ceny základních potravin a kolik jednotek jednotlivých potravin si lidé mohli za průměrnou mzdu koupit. Součástí je i srovnání České republiky s ostatními evropskými zeměmi.

Data
Report vychází z datových podkladů Datové akademie a z mého prvního projektu v SQL. Pracuje se dvěma finálními tabulkami:

primary_final: průměrné mzdy a ceny 27 kategorií potravin v ČR za roky 2006-2018,
secondary_final: HDP, GINI koeficient a počet obyvatel evropských zemí.
Tabulky jsou propojené přes dimenzi roků (Dim_Rok), která obsahuje i hierarchii období → rok.

Stránky reportu
Úvod: stručný popis projektu, navigační tlačítka a odkaz na zdrojová data na GitHubu.
Vývoj mezd a cen v čase: vývoj průměrné mzdy a cen vybraných potravin, s možností filtrovat podle kategorií a procházet hierarchii období a roků.
Dostupnost: kolik jednotek jednotlivých potravin lze koupit za průměrnou mzdu, se slicerem na roky a souhrnnými kartami.
Evropa: srovnání zemí na mapě (HDP) a v bodovém grafu (HDP, GINI a počet obyvatel), mezi kterými se přepíná záložkami. Filtrovat lze podle roku a země.
Použité prvky Power BI
vizuály: spojnicový graf, pruhový graf, karta, mapa, bodový graf, průřez (slicer),
interaktivita: slicery, záložky, navigace mezi stránkami, odkaz na web,
model: propojení tří tabulek, hierarchie, kalkulovaný sloupec dostupnost a míry (Prumerna_cena, Rust_ceny_YoY %, Max_dostupnost).
