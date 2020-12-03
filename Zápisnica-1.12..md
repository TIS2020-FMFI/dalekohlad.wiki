# Zápisnica
### Dátum: 01.12.2020 o 13:00
### Účasť: Daniel,Vladislav,Miloš, Andrej
### Dôvod neúčasti: -


### Agenda:
0. Riešenie minulých úloh
1. Funkcia GoTo - old & new
2. Leapsec,p,T
3. Otazka na zadávateľa
4. Modul Graphics
5. Rozdelenie úloh

### Agenda:
0. Riešenie minulých úloh
* Daniel: finalizácia implementácie blokov Target a Axis; refaktorizácia Axis and Target
* Vladislav: vylepsenie modulu komunikacia: https://github.com/TIS2020-FMFI/dalekohlad/pull/47
* Miloš: testovacie scenáre
* Andrej: implementácia tlačidla Enter - potvrdenie vstupu; filterwheel - colors

1. Funkcia GoTo
* v aplikácii sa na starej kontrolnej jednotke používala funkcia GoTo s 2 vstupnými hodnotami a to typu double
* nová funkcia GoTo bude brat vstupné údaje ako string a to vo formáte: HH:MM:SS.S alebo DD.DDD
* stará funkcia GoTo zaniká a nahradí ju nová v bloku Target
* nová funkcia momentálne nie je v emulátore ani v BE

2. Leapsec,p,T
* momentálne subor, ktorý bol dorucený neobsahoval potrebné informácie.
* vznikla nová otázka na zadávateľa

3. Otazka na zadávateľa
* Vo vašej konzolovej aplikácii sa nezobrazovala posledná snímka, preto predpokladám, že sa cesta k nej doposiaľ neposielala (ako tomu nasvedčuje emulátor). Môžme sa dohodnúť, že v novej verzii sa bude v JSONe posielať aj cesta a to pod id napr. "FITSpath"?
* Z poslaného súboru Backend_Time.txt neviem zistiť, pod akým ID v JSONe sú uložené leapsec, p a T. Napr. UTC time je podľa emulátora posielané s id "TIMEUTC". Niečo podobné potrebujem pre tieto premenné. Vieme to nájsť, prípadne doplniť?

4. Modul Graphics
* je potrebné vytvoriť modul Graphics v kode
* jeho súčasťou budú 2 grafiky a to : sklon nad horizontom (0°-90°) spolu s validáciou podľa Elevation & smerovanie ďalekohľadu a štrbiny kupoly podľa azimuth

5. Rozdelenie úloh
* Daniel: Implementácia modulu Graphics (smerovanie kupoly a dalekhladu + sklon nad horizontom); Refaktorovanie Axis and Target 
* Vladislav: Refaktorizacia + namiesto opatovneho pokusu o odoslanie vyhod chybu
* Miloš: Implementácia modulu Others a refaktorizácia už spraveného
* Andrej: pokračovanie v moduloch camera, dome, fw

