# Analyseren
Om te beginnen heb ik goed de opdracht doorgelezen en alvast gekeken naar de verschillende layouts die ik ga maken.

# Ontwerpen
Voor elke layout heb ik een (breakdown)schets gemaakt en daarin de grid-lijnen getekend. In elk vlak staat wat voor element het is.

**Schetsen:**

![IMG-8639](https://github.com/Annevd/layout-in-css/assets/144004647/dba2fc4c-b95a-42a3-b77c-9d7f0f5c5b41)
![IMG-8640](https://github.com/Annevd/layout-in-css/assets/144004647/de19ce17-c610-4226-b94b-a88a3e123ce1)
![IMG-8641](https://github.com/Annevd/layout-in-css/assets/144004647/0a287dc5-0cc6-488a-a10b-97f99b9c8c8c)
![IMG-8642](https://github.com/Annevd/layout-in-css/assets/144004647/8259ed8c-4042-4496-8ced-dd15fcd9b01c)

# Bouwen
De styling van de layouts heb ik in het <style></style> element gezet in de desbetreffende html file.

# Integreren
Ik heb bij elke afgemaakte layout een commit uitgevoerd met de naam van de layout en deze vervolgens gepusht naar mijn GitHub.

**[basic-layout-1](https://annevd.github.io/layout-in-css/src/basic/basic-layout-1.html)**

![basic-layout-1](https://github.com/Annevd/layout-in-css/assets/144004647/38006baf-fbf4-4f1f-8838-3438d5916946)

> In de schets heb ik 2 kolommen getekend, maar in de code heb ik er 4 van gemaakt omdat dat handiger was i.v.m de ruimteverdeling van de nav en main.

* Ik heb met grid-template-area aangegeven dat er 4 kolommen moeten zijn en 3 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr 1fr 1fr; geef ik aan dat elke kolom 1 fraction van de beschikbare ruimte moet zijn, hierdoor is elke kolom even groot. 
* Met grid-template-rows: 5rem 1fr 5rem; geef ik de header en de footer een vaste grootte, terwijl de nav en main de overgebleven ruimte bezetten.
* Met gap: 1rem; maak ik ruimte tussen de elementen.


**[basic-layout-2](https://annevd.github.io/layout-in-css/src/basic/basic-layout-2.html)**

![basic-layout-2](https://github.com/Annevd/layout-in-css/assets/144004647/ec38fc8a-7504-4896-abfe-78693a686eb3)

* Ik heb met grid-template-area aangegeven dat er 1 kolom moet zijn en 4 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr; geef ik aan dat de kolom alle beschikbare ruimte inneemt. 
* Met grid-template-rows: 2fr 1fr 6fr 1.5fr; geef ik ieder element zijn eigen grootte zodat de main het grootst is, daarna de header, dan de footer en daarna de nav.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-3](https://annevd.github.io/layout-in-css/src/basic/basic-layout-3.html)**

![basic-layout-3](https://github.com/Annevd/layout-in-css/assets/144004647/646ac963-678e-453e-b2f1-c1a890190813)

* Ik heb met grid-template-area aangegeven dat er 2 kolommen moeten zijn en 3 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr; geef ik aan dat er 2 kolommen moeten komen, met elk dezelfde fraction van de beschikbare ruimte en dus dezelfde grootte.
* Met grid-template-rows: 4fr 1fr 1fr; geef ik aan dat de main 4 fractions moet innemen van de beschikbare ruimte, en de footer, nav en de header 1 fraction van de beschikbare ruimte.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-4](https://annevd.github.io/layout-in-css/src/basic/basic-layout-4.html)**

![basic-layout-4](https://github.com/Annevd/layout-in-css/assets/144004647/942ae55f-e3b1-42d8-b6a8-64109bfec1b2)

* Ik heb met grid-template-area aangegeven dat er 2 kolommen moeten zijn en 2 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 2.5fr 1fr; geef ik aan dat er 2 kolommen moeten komen, de eerste 2.5fr en de tweede 1fr, iets kleiner dus.
* Met grid-template-rows: 1fr 1fr; geef ik aan dat er 2 rijen moeten komen, met elk dezelfde fraction van de beschikbare ruimte en dus dezelfde grootte.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-5](https://annevd.github.io/layout-in-css/src/basic/basic-layout-5.html)**

![basic-layout-5](https://github.com/Annevd/layout-in-css/assets/144004647/1c644706-2a89-4810-8502-c1e7ca6d9c5a)

* Ik heb met grid-template-area aangegeven dat er 2 kolommen moeten zijn en 3 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr; geef ik aan dat er 2 kolommen moeten komen, met elk dezelfde fraction van de beschikbare ruimte en dus dezelfde grootte.
* Met grid-template-rows: 1fr 4fr 1fr; geef ik aan dat er 3 rijen moeten komen, waarvan de middelste rij 4 fractions in beslag neemt, en de bovenste en onderste rij maar 1.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-6](https://annevd.github.io/layout-in-css/src/basic/basic-layout-6.html)**

![basic-layout-6](https://github.com/Annevd/layout-in-css/assets/144004647/ffd29351-d89e-4cea-b592-f371eaf89e07)

* Ik heb met grid-template-area aangegeven dat er 3 kolommen moeten zijn en 2 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 2fr 1fr; geef ik aan dat er 3 kolommen moeten komen, waarvan de 1ste kolom 1 fraction bezet, de 2de kolom 2 fractions en de 3de kolom ook 1 fraction. De 2de kolom is dus twee keer zo groot.
* Met grid-template-rows: 1fr 5fr; geef ik aan dat er 2 rijen moeten komen, waarvan de 1ste rij 1 fraction bezet, en de 2de rij 5 fractions.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-7](https://annevd.github.io/layout-in-css/src/basic/basic-layout-7.html)**

![basic-layout-7](https://github.com/Annevd/layout-in-css/assets/144004647/9939d776-4bd0-473a-a851-7dd9836af5e4)

* Ik heb met grid-template-area aangegeven dat er 4 kolommen moeten zijn en 3 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr 1fr 1fr; geef ik aan dat elke kolom 1 fraction van de beschikbare ruimte moet zijn, hierdoor is elke kolom even groot.
* Met grid-template-rows: 1fr 5fr .5fr; geef ik aan dat er 3 rijen moeten komen, waarvan de 1ste rij 1 fraction bezet, de 2de rij 5 fractions en de 3de rij een halve fraction.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-8](https://annevd.github.io/layout-in-css/src/basic/basic-layout-8.html)**

![basic-layout-8](https://github.com/Annevd/layout-in-css/assets/144004647/ad8994e6-e502-4bfd-9690-2620542a35d2)

* Ik heb met grid-template-area aangegeven dat er 3 kolommen moeten zijn en 2 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr 1fr; geef ik aan dat elke kolom 1 fraction van de beschikbare ruimte moet zijn, hierdoor is elke kolom even groot.
* Met grid-template-rows: 1fr 3fr; geef ik aan dat er 2 rijen moeten komen, waarvan de 1ste rij 1 fraction bezet en de 2de rij 3 fractions.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-9](https://annevd.github.io/layout-in-css/src/basic/basic-layout-9.html)**

![basic-layout-9](https://github.com/Annevd/layout-in-css/assets/144004647/b05aca1c-a97e-49d3-8b7a-cbf72e8cadf6)

* Ik heb met grid-template-area aangegeven dat er 4 kolommen moeten zijn en 3 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr 1fr 1fr 1fr; geef ik aan dat elke kolom 1 fraction van de beschikbare ruimte moet zijn, hierdoor is elke kolom even groot.
* Met grid-template-rows: 1fr 3fr 1fr; geef ik aan dat er 3 rijen moeten komen, waarvan de 1ste rij 1 fraction bezet, de 2de rij 3 fractions en de 3de rij ook 1 fraction.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[advanced-layout-1](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-1.html)**

![advanced-layout-1](https://github.com/Annevd/layout-in-css/assets/144004647/bd30f2bc-5ef9-4af2-b146-d465b4de7c44)

* Ik heb met grid-template-area aangegeven dat er 3 kolommen moeten zijn en 4 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-column-start: 2; heb ik bij de header, main en footer aangegeven dat dit element moet beginnen vanaf column-lijn 2.
* Met grid-column-end: 3; heb ik bij de nav aangegeven dat dit element moet eindigen op column-lijn 3.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[advanced-layout-2](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-2.html)**

![advanced-layout-2](https://github.com/Annevd/layout-in-css/assets/144004647/8355debb-6b94-40c1-820c-3f928075e746)

* Ik heb met grid-template-area aangegeven dat er 2 kolommen moeten zijn en 8 rijen. Met ". ." maak ik een lege rij aan, dit doe ik voor witruimte.
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: 1fr; geef ik aan dat de kolom alle beschikbare ruimte inneemt.
* Met grid-template-rows: repeat (8, 1fr); geef ik aan dat er 8 rijen zijn van elk 1 fraction.
* Met rotate: 30deg; op de header roteer ik het header element 30 graden.
* Met rotate: -30deg; op de nav roteer ik het nav element -30 graden
* Met grid-area: header; op de nav zorg ik ervoor dat ze in het midden overlappen.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[advanced-layout-3](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-3.html)**

![advanced-layout-3](https://github.com/Annevd/layout-in-css/assets/144004647/500f83c4-5a91-46ee-8d78-945353f86759)

* Ik heb met grid-template-area aangegeven dat er 3 kolommen moeten zijn en 5 rijen. 
* Met grid-area geef ik op elk element aan waar het zich in het grid bevindt.
* Met grid-template-columns: repeat(3, 1fr); geef ik aan dat er 3 kolommen zijn van elk 1 fraction.
* Met grid-template-rows: repeat (5, 1fr); geef ik aan dat er 5 rijen zijn van elk 1 fraction.
* Met grid-column: 1/3; op de header, nav en footer geef ik aan dat ze beginnen op column-lijn 1, en eindigen op column-lijn 3.
* Met z-index: 1; op header, nav en footer zorg ik ervoor dat ze óver de main overlappen.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

Als je op de link van mijn GitHub pages klikt wordt je doorgeleid naar de website, daar klik je vervolgens op "the-client-layout-in-css". Als je dan naar beneden scrolt kan je vanuit daar op elke layout klikken om te bekijken wat ik gemaakt heb.

Wat heel goed ging waren de basic-layouts. Zodra ik de eerste layout goed begreep, kon ik heel goed en makkelijk alle 8 andere op dezelfde manier implementeren. De advanced-layouts waren een stuk lastiger. De tweede advanced layout is bijvoorbeeld niet helemaal perfect, omdat het lastig was om de elementen mooi op de pagina neer te zetten.

# Testen
Ik heb de pagina van mijn layouts online gezet via GitHub pages en deze werkt zoals het hoort.