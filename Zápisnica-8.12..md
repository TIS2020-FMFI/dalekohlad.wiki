# Zápisnica
### Dátum: 08.12.2020 o 13:00
### Účasť: Daniel,Vladislav,Miloš, Andrej
### Dôvod neúčasti: -


### Agenda:
0. Riešenie minulých úloh
1. Odpovede od zadávateľov na otázky
2. Refaktor modulov - pridanie funkcionality Operations
3. To do list
4. Rozdelenie úloh

### Riešenie:
0. Riešenie minulých úloh
* Daniel: Dokončenie graphics; refaktorizácia kódu; menšie úpravy screen-layout, etc...
* Vladislav: Uprava Communication a oprava bugov
* Miloš:  Implementácia modulu Others
* Andrej: stylesheet, malé opravy 

1. Odpovede od zadávateľov na otázky
* "Z poslaného súboru Backend_Time.txt neviem zistiť, pod akým ID v JSONe sú uložené leapsec, p a T. Napr. UTC time je podľa emulátora posielané s id "TIMEUTC". Niečo podobné potrebujem pre tieto premenné. Vieme to nájsť, prípadne doplniť?" -> V pôvodnom priečinku s emulátorom, v hlavnom súbore, v metóde, kde sa do JSONu vkladajú hodnoty, nájdete “TIMEUT1UTC”, kde sa tieto hodnoty posielajú všetky naraz.

* "Vo vašej konzolovej aplikácii sa nezobrazovala posledná snímka, preto predpokladám, že sa cesta k nej doposiaľ neposielala (ako tomu nasvedčuje emulátor). Môžme sa dohodnúť, že v novej verzii sa bude v JSONe posielať aj cesta a to pod id napr. "FITSpath"?" -> Jasné, avšak kvôli future-proofingu by som dal ID “LastFITSPath"

* "Čo sa týka tlačidla Correction (ďalekohľad), v Emulátore sa nám nepodarilo nájsť informáciu (resp. kód), ktorý by spustil korekciu. Je možné, že tam chýba? Poprípade, ak sme si ho nevšimli, viete nám poradiť, pod akým "názvom" ho hľadať?" -> Je to “case(84)” v metóde receive_respond. 84 je ASCII hodnota klávesy “T”.

2. Refaktor modulov - pridanie funkcionality Operations
* budu sa posielat spravy z backendu a tie sa budu zobrazovat v okienku (bloku) operations

3. To do list
* Kurzor na vsetky buttony dorobit
* pridat Add operations

4. Rozdelenie úloh
* Daniel: ***po stretnutí
* Vladislav: Riesenie problemov s komunikaciou
* Miloš: Implementácia schedulera, bug fix
* Andrej: refaktorizácia, graficke úpravy v okne shortcuts