Zápisnica  

Dátum: 13.10.2020 10:15  

Účasť: Všetci  

Dôvod neúčasti: -

1. prebranie aktuálneho stavu komunikácie so zadávateľom formou e-mail-u:
      - odoslaný email pánovi Šilhovi a Krajčovičovi ohľadom ďalšieho stretnutia formou online rozhovoru cez MS Teams
      - doručená odpoveď od zadávateľov: snažia sa nájsť vhodný termín, ktorý im bude vyhovovať a dajú nám vedieť prostredníctvom e-mailu

2. konzultovanie odpovedí na otázky z mailu:
* > Kedy bude pripravený okomentovaný JSON? Taktiež by bolo dobré jasne napísať v komentároch, ktoré údaje a akým spôsobom(text area, check box...) sa budú môcť meniť z grafického rozhrania. === Do konca budúceho týždňa vám pripravím okomentovaný JSON.

* > Bolo by dobré jasne popísať formát údajov, ktoré sa majú odosielať od nás na server pri zmene konfigurácie - či sa majú všetky údaje, ktoré budú zmenené vložiť taktiež do JSON-u a ak áno aký presne má byť jeho tvar(hodil by sa buď podobne okomentovaný ukážkový JSON ako pri odosielaní zo serveru alebo presné dvojice očakávaných JSON dát - názov/typ). Taktiež by to mohlo byť zahrnuté v emulátore, ktorý nám má byť poslaný. === JSON určený na komunikáciu sa odosiela len zo strany servera (čiže LLTC). Používateľ komunikuje so serverom pomocou grafického rozhrania sadou jednoduchých príkazov - ako sme sa dohodli na úvodnom stretnutí, tento protokol si bližšie zadefinujeme počas jeho riešenia. Napríklad, na pohyb RA motora by používateľ stlačil klávesu/tlačidlo a odoslal by sa charakter ‘e’, ktorý by si LLTC pozrel v tabuľke a zistil, čo má spraviť. 

* > Kedy bude pripravený “vystrihnutý” emulátor? === Emulátor sa posnažíme mať pripravený do konca budúceho týždňa.

* > Čo všetko sa bude dať nastavovať ? (v predošlom systéme - čo sa dalo písať do consoly?)  Akými hodnotami sa to bude nastavovať? (Je to nejaký interval, alebo množina znakov/stavov prípadne čísel? Táto otázka sa netýka filtrového kolesa, rozumieme, že pri ňom sa vyberá z množiny 5 stavov. ) === Popísané v prílohe.

* > Čo znamená v jednotlivých prípadoch informácia z enkóderu? === Je to interná, bezjednotková informácia samotného hardvéru. Výpovednejšie ako ona sama sú informácie v riadkoch pod nimi (čiže RA, DEC, atď.) 

* > Čo sa týka grafického zobrazenia ďalekohľadu + kupola (kam smeruje) - ktoré konkrétne parametre je potrebné zobraziť a ktoré z parametrov závisia na zobrazení grafiky. ? === Priblížime si na stretnutí.

* > Existuje nejaký zoznam klávesových skratiek? A ak áno, požiadali by sme o jeho uvedenie. === Ak myslíte klávesovú skratku na vykonanie nejakej zložitejšej akcie, tak nie sú. Všetky využité klávesy sú popísané v prílohe, ako skratku chápeme aj ’E’, keďže je to kombinácia kláves ‘Shift' a ’e’, ale z vášho hladiska je to asi jedno.
      

4. riešenie katalogu požiadaviek:
* > prejdenie si už vytvorených častí katalógu požiadaviek : Úvod, Opis, Zoznam požiadaviek
* > odsúhlasenie kapitoly číslo 1 a 2 (úvod a opis) všetkými členmi bez pripomienok
* > kapitola 3 (zoznam požiadaviek) potrebuje zistiť informácie od zadávateľov (viď. otázky ↓)

5. riešenie požiadaviek na úvod a skončenie programu ako všeobecne požiadavky
* > všeobecné požiadavky v kapitole 3 potrebujú detailnejší popis (čo presne sa má stať po spustení programu, kedy sa pripojí na server alebo či sa bude pripájať stlačením nejakého button-u)
* > podobne pri skončení programu je detailnejšie napísať, čo sa urobí a v akom poradí (pred úplným vypnutím aplikácie sa najprv aplikácia odpojí zo servera,... atd.)

6. riešenie klávesových skratiek a intervalov nastavovania jednotlivých nastaviteľných parametrov, ktoré boli doručené mailom
* > od zadávateľov bol doručený .rtf súbor, kde boli vypísané klávesové skratky a zároveň a intervaly hodnôt, ktoré sa môžu v jednotlivých príkazoch zadávať
* > súbor sa nachádza v referenciách katalógu požiadaviek ako: PopisBackend.rtf 
* > intervaly a hodnoty boli doplnené do katalógu požiadaviek a pri ostatných klávesových skratkách, kde nebola žiadna vstupná hodnota alebo interval, sa nepredpokladá žiaden ďalší vstup.

7. skúška gradle projektu všetkými členmi
* > všetci členovia si stiahli a vyskúšali pilotný projekt (gradle project) z branchu initial-setup
* > nastali komplikácie s inštaláciou a spustením projektu, ktoré ale boli vyriešené spoluprácou všetkých členov 
* > problém: JavaFX Runtime Error / riešenie: reinštalácia Intellij a následne pri inštalácii postupovať podľa bodov z minulo-semestrového predmetu Programovanie 4 (v L.I.S.T)

8. konzultovanie postupu pri rozdeľovaní úloh 
* > riešenie ďalšieho postupu formou delenia úloh
* > Daniel: dokončenie 1/2 časti katalógu (3 kapitola zoznam požiadaviek) a komunikácia so zadávateľmi
* > Andrej: dokončenie 2/2 časti katalógu (3 kapitola zoznam požiadaviek)
* > Miloš: dokončenie časti katalógu (1 kapitola Úvod) a všeobecné požiadavky (3 kapitola)
* > Vladislav: dokončenie časti katalógu (2 kapitola opis) a práca s gradle projectom (hľadanie vhodných knižníc,...)

9. tvorba ďalších otázok na zadávateľa a stretnutie
* > !! každý člen týmu si pripraví otázky na svoju pridelenú časť katalógu a budú doplnené do ďalšej zápisnice + následne prezentované na stretnutí so zadávateľmi 
