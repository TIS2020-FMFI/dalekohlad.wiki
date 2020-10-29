# Zápisnica
### Dátum: 27.10.2020 o 13:00
### Účasť: Daniel,Vladislav,Miloš
### Dôvod neúčasti: Andrej-technické problémy

1. Rozdelenie ďalších úloh:
* Daniel: Úprava katalógu, dokončenie návrhu používateľského rozhrania a zapracovanie nových bodov, odoslanie návrhu zadávateľom
* Miloš: Úprava katalógu, prichystať štrktúru dokumentu návrhu sw, vytvoriť sekvenčný diagram
* Vladislav: Úprava katalógu, prerobenie spracovávania vstupu z klávesnice
* Andrej: Úprava katalógu,

2. Konzultovanie branch - dev01
* Miloš spravil prvú verziu spracovávania vstupu z klávesnice. Konzultovali sme dôsledky takéhoto spracovania a došli k tomu, že pri rozdelení na moduly aké máme navrhnuté bude lepšie rozdeliť spracovávanie vstupu modulom. Túto úpravú spraví Vladislav 

3. Materiály
* preberali sme potrebné materiály na prácu, kt. neboli doručené - JSON & Emulátor
* zhodli sme sa, že dáme návrh na naše vlastné vyhotovenie formátu súborov
* oba súbory sú potrebné na začatie písania kódu - preberieme na ďalšom stretnutí s cvičiacim

4. Návrh GUI
* prešli sme si návrh používateľského rozhrania na moqup-e (viď. issues - https://app.moqups.com/pZfH0whacO/view/page/ad64222d5)
* zhodli sme sa na výmene check boxov za buttony
* pridanie okna, v ktorom sa zobrazí posledne vykonaná operácia
* čo sa týka klávesových skratiek, dohodli sme sa, že po stlačení určitej klávesovej skratky, ktorá v zápätí očakáva vstupnú hodnotu, použijeme focus na polia v GUI - to znamená, že napr. po stlačení ↑ a napísaní hodnoty napr. 1200 sa daná hodnota napíše do input-fieldu v GUI (z dôvodu prehľadnosti a lepšej využiteľnosti)

5. Odosielanie skupiny príkazov
* keďže odosielanie skupiny zadaných príkazov nie je momentálne schválené, ale malo sa to prekonzultovať medzi zadávateľmi, zatiaľ zaujmeme postoj odosielania samostatných príkazov (ako v predošlej apk)
* v prípade, že nám príde konkrétna požiadavka, kde bude jasne definované, že chcú odosielať určité skupiny príkazov, zakomponujeme to do riešenia

6. Otázky na zadávateľa
* Aký je výsledok konzultácie ohľadom odosielania skupiny príkazov?
* Aký je priebeh tvorby okomentovaného JSON a Emulátora? Nie je veľmi možné bez týchto 2 požiadaviek začať programovať.
