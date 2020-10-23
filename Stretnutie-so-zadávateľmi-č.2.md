Stretnutie: 23.10.2020 o 10:00;
Účasť: všetci;
Dôvod neúčasti: -

1. Typ snímky v bloku Camera (ADDED)
* dá nastaviť na hodnoty : LIGHT, DARK, FLAT
* v prípade skratiek funguje na princípe loop - to znamená, že ak máme nastavený typ na FLAT a zadáme kláv.skratkou ďalší typ, tak sa nastaví na LIGHT

2. Mód bloku Camera (ADDED)
* dá sa nastaviť na 3 hodnoty: 1MHz low noise, 3.4MHz low noise, 1MHz high dynamic range
* podobne ako typ funguje na princípe loop

3. Klávesové skratky (ADDED)
* je potrebné zachovať všetky pôvodné klávesové skratky

4. Nastavenie parametrov cez GUI a funkcionalita SEND
* momentálne prebieha dohada medzi zadávateľmi, momentálne NEURČITÉ
* návrh: môžu byť master buttony ale jednotlivo pre každý blok (to znamená, že ak zmeníme viac parametrov v bloku, tak za zobrazí farebne, že daná hodnota bola zmenená a následne sa odošlú všetky hodnoty cez mater Button v každom bloku zvlášť)
* rekta. a deklinácia 1 gombík, Camera (rozdelit na nastavenie a spustenie 2 gombíky), kupola 1 gombík, filter 1 gombík

5. block Camera parameter Observer (ADDED)
* može byť zadaný ale aj nemusí - nie je povinný

6. FITS snímky (ADDED)
* cestu treba zobraziť aj posledný snímok
* cesta sa mení, je defaultne nastavená a BE sa stará o ukladanie. GUI len zobrazí cestu a snímku.

7. Obmedzenia
* Windows 7 64-bit

8. Komunikácia GUI -> BE
* každý príkaz má byť atomický
* tento bod sa podobne ešte prekonzultuje medzi zadávateľmi !

9. Design
* urobiť nástrel a poslať zadávateľom
* následne spoločnou prácou tvoriť GUI

10. Status a connected (ADDED)
* zadávatelia pošlú obrázok ako to vyzerá pri spustení (status jednotlivých blokov)
* zobrazenia pripojenia na BE - connected vpravo hore (vid.návrh) je schválený a zároveň status v každom bloku

11. Not connected (ADDED)
* poslať WARNING

12. Klávesové skratky (ADDED)
* budú sa nachádzať v manuály, ale aj v GUI pod nejakým novým rozklikávacím oknom

13. Čas (ADDED)
* zobraziť UTC čas, ktorý posiela BE

14. Emulátor a JSON
* zatiaľ nepripravený.
* zadávatelia majú pripraviť a poslať (kedy? - no info)
