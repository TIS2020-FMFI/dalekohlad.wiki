Zápisnica

Dátum: 21.10.2020 16:00

Účasť: Všetci

Dôvod neúčasti: -

1.  Rozdelenie úloh pri [návrhu](https://liveuniba-my.sharepoint.com/:w:/r/personal/uriga3_uniba_sk/_layouts/15/Doc.aspx?sourcedoc=%7B13970027-301E-49B9-A787-CD4889DAF45D%7D&file=N%C3%A1vrh%20rie%C5%A1enia.docx&action=default&mobileredirect=true).
* Daniel: Návrh použivateľského rozhrania
* Vladislav: Špecifikácia vonkajších interface-ov
* Miloš: Návrh implementácie 1/2
* Andrej: Návrh implementácie 2/2

2.  Objasnenie úloh pri vypracovávaní návrhu: kto má popisovať využité technológie a cieľové prostredie nasadenia do prevádzky?
* riešenie bodu D) z návrhu : Zrozumiteľný a jednoznačný návrh implementácie, podľa ktorého sa dá aplikácia vyvinúť a ktorý bude obsahovať: UML component diagram, UML class diagram, a aspoň jeden z dvojice UML state a UML sequence diagram, zrozumiteľne vysvetlenú architektúru, rozdelenie na časti (moduly) a ich interfejsy, využité technológie, cieľové prostredie nasadenia do prevádzky.
* otázka: je treba popisovať komunikáciu apk - server v tomto bode ?
* riešenie: nie, a ak to bude potrebné tak sa odkázať do bodu A) podrobná špecifikácia vonkajších interfejsov - ak aplikácia komunikuje s inými aplikáciami, súbormi, zariadeniami - tieto musia byť jasne a podrobne definované

3.  Katalóg požiadaviek. Úpravy bodov z predošlého stretnutia.

4. Ďalšie otázky na zadávateľa.
* Aké sú jednotlivé nastaviteľné typy parametrov? (módy kamery, typ kamery, atd..)?
* Čo sa týka návrhu, akú farbu preferujete ? Z predošlej konzolovej aplikácie sme videli "dark mode". Chcete v tomto duchu aj novú apk? (lepšia čitateľnosť v noci, keďže tmavé farby "netahaju" oči a nie sú príliš agresívne za tmy.)
* Aká verzia Javy beží na vašich počítačoch?
* Chceli by ste podporovat viacere rezimy komunikacie smerom k nam alebo iba 1 uz spominany, ktory by sa mal periodicky opakovat kazdych 60ms?
* Nebolo by jednoduchšie keby sa aj z našej strany odosielal JSON s danými nastaveniami?

5. Stretnutie so zadávateľom/-mi.
* tento týždeň sa majú ozvať zadávatelia s konkrétnym dátumom stretnutia. Dátum mal byť určený už minulý týždeň, ale z dôvodu vyťaženosti na strane zadávateľov sa stretnutie odložilo.
* na stretnutí sa budú preberať otázky (viď. hore ↑) a zároveň majú doručiť okomentovaný JSON súbor a emulátor.
* k dnešnému dňu (21.10.) neprišila zatiaľ žiadna odpoveď s konkrétnym termínom.

6. Návrh UI
* prebrali sa detaily prvej verzie UI navrhu (z issue) 

7. Rozdelenie GUI na moduly
* prva implementacia - https://github.com/TIS2020-FMFI/dalekohlad/pull/23
* v buducnosti by vsetky mohli obsahovat dalsiu metodu, ktora by zbierala zadavane udaje, zavisi od implementacie serveru zadavatela

8. Zamedzenie spustenia viacerych ako jednej instancie
* implementovane v https://github.com/TIS2020-FMFI/dalekohlad/pull/23
