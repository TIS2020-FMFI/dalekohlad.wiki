# Zápisnica
### Dátum: 10.11.2020 o 13:00
### Účasť: Daniel,Vladislav,Miloš, Andrej
### Dôvod neúčasti: -


### Agenda:
0. Riešenie minulých úloh
1. Diskusia k mailu od zadávateľa ku Katalógu požiadaviek
2. Diskusia k časti týkajúcej sa návrhu
3. Rozdelenie na moduly
4. Rozdelenie úloh

### Riešenie:
0. Riešenie minulých úloh
* Daniel: vyriešená časť návrhu používateľského rozhrania, doplnený dokument Návrh o časť použ.rozhrania, vymyslená logika vykresľovania grafík
* Andrej: pokračovanie v screen layout
* Vladislav: práca na module [Communication](https://github.com/TIS2020-FMFI/dalekohlad/pull/30); refaktorizácia a dokumentácia kódu; vypracovanie testu modulu Communication, ktorý môže byť rozšírený a zatiaľ používaný ako "emulátor", ktorý nám stále nebol dodaný
* Miloš: Nakreslený a podľa spätnej väzby upravený sekvenenčný diagram, v dokumente Návrh napísana kapitola o rozdelení na moduly

1. Diskusia k mailu od zadávateľa ku Katalógu požiadaviek
> Pri RA a DE (rektascenzii a deklinacii) budeme tiež používať funkciu "Go to". To je funkcia, kedy užívateľ zadá súradnice RA a DE kam by chcel ísť a následne náš program vypočíta na základe súčasnej polohy ako rýchlo a ako dlho sa ma hýbať v RA a DE, potom daný pohyb vykoná a dostane sa sám na požadovanú polohu. RA sa zadáva dvoma sposobmi, cez hodiny vo formáte HH:MM:SS.S (1 hodina = 15 stupňov), alebo stupňoch DD.DDD. Podobne to je pri DE, tá však len v stupňoch, teda buď DD:MM:SS.S, alebo DD.DDDD. 
* TO DO!
> Skratky 9 sú fajn. Je lepšie ich zobraziť, iba keď sa zavolajú.
* skratky sa zobrazia na samostatnom okne len ak ich user zavolá

2. Diskusia k časti týkajúcej sa návrhu
> Veľkosť last frame v GUI by mala byť štvorcová (označené 4).
* zapracujeme štvorcové zobrazenie last frame-u
> Aký je plán s grafikou 3? Máme totiž ešte jeden typ snímok, z AMOS celooblohových kamier. Tie sú v v JPG formáte a ak je jasno na AGO, tak nám dávajú celooblohovú snímku, podľa ktorej pozorovateľ môže okamžite zistiť aká je situácia vonku, či je polooblačno, jasno, či sa blíži front, atď. Tieto snímky sú tieť na tom istom servery ako snímka 4.
* zapracujeme ako grafiku 3 AMOS snímky 
> Filterwheel (11) - pri filtroch máme situcáiu, že keď sa nám prehadzuje jedna poloha na druhú, trvá to nejakú chvíľu, pár sekúnd. Vtedy náš porgram upozorní užívateľa, že sa filter stále hýbe "Changing...". Možno by to mal zobrazovať aj GUI. Inak pozorvateľ pozorouje počas zmeny filtra, čo nechceme. Možno pre zaujímavosť by mohli byť písmenká jednotlivých filtrov zodpovedajúce danej farbe, teda B - blue, V - green, R - red, I - infrared (orange) a C - clear (white).
* Changing pri zmene filtra sa zobrazí v operations
* farby zapracujeme podľa požiadavky
> Funkcie 13 pre slew. Myslím, že by bolo efektívnejšie dať pre RA Slew jedno okno a DE Slew jedno okno a znamienkom (-) v textfielde by užívateľ naznačil smer, ktorým chce ísť. 
* zapracujeme namiesto 4 inputov 2 inputy s +,- pri slew
> Predpokladám, že funkcie 1 a 2 ukazujú stav smerovania ďalekohľadu a kupoly, správne? To vyzerá dobre.
* sedí..
> Čo sa týka veľkosti GUI okna. Bude zafixovaná, alebo dynamická? Ak zafixovaná, aké dimenzia v pixeloch bude mať. Aj flexibilná, aké rozmery bude mať v "normálnom" stave?
* bude fixná veľkosť okna na 1200/700 px

3. Rozdelenie na moduly
* Rozdelenie modulov prezentované v Návrhu bolo schválené 

4. Rozdelenie úloh
* Daniel: finalizácia návrhu použi.rozhrania, mail zadávateľom ohľadom stretnutia a konzultácie
* Andrej: pokračovanie v screen layout
* Vladislav: TO DO!
* Miloš: úprava katalógu požiadaviek podľa spätnej väzby od zadávateľa, implementácia zobrazovania FITS snímky
