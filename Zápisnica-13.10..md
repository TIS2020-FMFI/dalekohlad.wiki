Zápisnica  

Dátum: 13.10.2020 10:15  

Účasť: Všetci  

Dôvod neúčasti: -

* > prebranie aktuálneho stavu komunikácie so zadávateľom formou e-mail-u:
      - odoslaný email pánovi Šilhovi a Krajčovičovi ohľadom ďalšieho stretnutia formou online rozhovoru cez MS Teams
      - doručená odpoveď od zadávateľov: snažia sa nájsť vhodný termín, ktorý im bude vyhovovať a dajú nám vedieť prostredníctvom e-mailu

* > konzultovanie odpovedí na otázky z mailu:
      ** Kedy bude pripravený okomentovaný JSON? Taktiež by bolo dobré jasne napísať v komentároch, ktoré údaje a akým spôsobom(text area, check box...) sa budú môcť meniť z grafického rozhrania. => Do konca budúceho týždňa vám pripravím okomentovaný JSON.

      ** Bolo by dobré jasne popísať formát údajov, ktoré sa majú odosielať od nás na server pri zmene konfigurácie - či sa majú všetky údaje, ktoré budú zmenené vložiť taktiež do JSON-u a ak áno aký presne má byť jeho tvar(hodil by sa buď podobne okomentovaný ukážkový JSON ako pri odosielaní zo serveru alebo presné dvojice očakávaných JSON dát - názov/typ). Taktiež by to mohlo byť zahrnuté v emulátore, ktorý nám má byť poslaný. => JSON určený na komunikáciu sa odosiela len zo strany servera (čiže LLTC). Používateľ komunikuje so serverom pomocou grafického rozhrania sadou jednoduchých príkazov - ako sme sa dohodli na úvodnom stretnutí, tento protokol si bližšie zadefinujeme počas jeho riešenia. Napríklad, na pohyb RA motora by používateľ stlačil klávesu/tlačidlo a odoslal by sa charakter ‘e’, ktorý by si LLTC pozrel v tabuľke a zistil, čo má spraviť. 

      _Kedy bude pripravený “vystrihnutý” emulátor? => _ Emulátor sa posnažíme mať pripravený do konca budúceho týždňa.

      _Čo všetko sa bude dať nastavovať ? (v predošlom systéme - čo sa dalo písať do consoly?)  Akými hodnotami sa to bude nastavovať? (Je to nejaký interval, alebo množina znakov/stavov prípadne čísel? Táto otázka sa netýka filtrového kolesa, rozumieme, že pri ňom sa vyberá z množiny 5 stavov. ) => _ Popísané v prílohe.

      _Čo znamená v jednotlivých prípadoch informácia z enkóderu? =>_ Je to interná, bezjednotková informácia samotného hardvéru. Výpovednejšie ako ona sama sú informácie v riadkoch pod nimi (čiže RA, DEC, atď.) 

     _ Čo sa týka grafického zobrazenia ďalekohľadu + kupola (kam smeruje) - ktoré konkrétne parametre je potrebné zobraziť a ktoré z parametrov závisia na zobrazení grafiky. ? =>_ Priblížime si na stretnutí.

      _Existuje nejaký zoznam klávesových skratiek? A ak áno, požiadali by sme o jeho uvedenie. => _ Ak myslíte klávesovú skratku na vykonanie nejakej zložitejšej akcie, tak nie sú. Všetky využité klávesy sú popísané v prílohe, ako skratku chápeme aj ’E’, keďže je to kombinácia kláves ‘Shift' a ’e’, ale z vášho hladiska je to asi jedno.
      

* > skúška java súborov z branchu initial-setup
      - 
* > konzultovanie katalogu poziadaviek
* > riesenie poziadaviek na uvod a skoncenie programu ako vseobecne poziadavky
* > riesenie klavesovych skratiek a intervalov nastavovania jednotlivych nastavitelnych parametrov, ktore boli dorucene mailom
* > skuska gradle projektu vsetkymi členmi 
* > konzultovanie postupu pri rozdelovani uloh 
* > tvorba ďalších otázok na zadávateľa a stretnutie
