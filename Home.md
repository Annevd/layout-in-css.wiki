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
Ik heb bij elke afgemaakte layout een commit uitgevoerd met de naam van de layout en deze vervolgens gepusht naar mijn github.

**[basic-layout-1](https://annevd.github.io/layout-in-css/src/basic/basic-layout-1.html)**

![basic-layout-1](https://github.com/Annevd/layout-in-css/assets/144004647/38006baf-fbf4-4f1f-8838-3438d5916946)

> In de schets heb ik 2 kolommen getekend, maar in de code heb ik er 4 van gemaakt omdat dat handiger was i.v.m de ruimteverdeling van de nav en main.

* Ik heb met grid-template-area aangegeven dat er 4 kolommen moeten zijn en 3 rijen. 
* Met grid-template-columns: 1fr 1fr 1fr 1fr; geef ik aan dat elke kolom 1 fraction van de beschikbare ruimte moet zijn, hierdoor is elke kolom even groot. 
* Met grid-template-rows: 5rem 1fr 5rem; geef ik de header en de footer een vaste grootte, terwijl de nav en main de overgebleven ruimte bezetten.
* Met gap: 1rem; maak ik ruimte tussen de elementen.


**[basic-layout-2](https://annevd.github.io/layout-in-css/src/basic/basic-layout-2.html)**

![basic-layout-2](https://github.com/Annevd/layout-in-css/assets/144004647/ec38fc8a-7504-4896-abfe-78693a686eb3)

* Ik heb met grid-template-area aangegeven dat er 1 kolom moet zijn en 4 rijen. 
* Met grid-template-columns: 1fr; geef ik aan dat de kolom alle beschikbare ruimte inneemt. 
* Met grid-template-rows: 2fr 1fr 6fr 1.5fr; geef ik ieder element zijn eigen grootte zodat de main het grootst is, daarna de header, dan de footer en daarna de nav.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-3](https://annevd.github.io/layout-in-css/src/basic/basic-layout-3.html)**

![basic-layout-3](https://github.com/Annevd/layout-in-css/assets/144004647/646ac963-678e-453e-b2f1-c1a890190813)

* Ik heb met grid-template-area aangegeven dat er 2 kolommen moeten zijn en 3 rijen. 
* Met grid-template-columns: 1fr 1fr; geef ik aan dat er 2 kolommen moeten komen, met elk dezelfde fraction van de beschikbare ruimte en dus dezelfde grootte.
* Met grid-template-rows: 4fr 1fr 1fr; geef ik aan dat de main 4 fractions moet innemen van de beschikbare ruimte, en de footer, nav en de header 1 fraction van de beschikbare ruimte.
* Met gap: 1rem; maak ik ruimte tussen de elementen.

**[basic-layout-4](https://annevd.github.io/layout-in-css/src/basic/basic-layout-4.html)**

![basic-layout-4](https://github.com/Annevd/layout-in-css/assets/144004647/942ae55f-e3b1-42d8-b6a8-64109bfec1b2)

**[basic-layout-5](https://annevd.github.io/layout-in-css/src/basic/basic-layout-5.html)**

![basic-layout-5](https://github.com/Annevd/layout-in-css/assets/144004647/1c644706-2a89-4810-8502-c1e7ca6d9c5a)

**[basic-layout-6](https://annevd.github.io/layout-in-css/src/basic/basic-layout-6.html)**

![basic-layout-6](https://github.com/Annevd/layout-in-css/assets/144004647/ffd29351-d89e-4cea-b592-f371eaf89e07)

**[basic-layout-7](https://annevd.github.io/layout-in-css/src/basic/basic-layout-7.html)**

![basic-layout-7](https://github.com/Annevd/layout-in-css/assets/144004647/9939d776-4bd0-473a-a851-7dd9836af5e4)

**[basic-layout-8](https://annevd.github.io/layout-in-css/src/basic/basic-layout-8.html)**

![basic-layout-8](https://github.com/Annevd/layout-in-css/assets/144004647/ad8994e6-e502-4bfd-9690-2620542a35d2)

**[basic-layout-9](https://annevd.github.io/layout-in-css/src/basic/basic-layout-9.html)**

![basic-layout-9](https://github.com/Annevd/layout-in-css/assets/144004647/b05aca1c-a97e-49d3-8b7a-cbf72e8cadf6)

**[advanced-layout-1](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-1.html)**

![advanced-layout-1](https://github.com/Annevd/layout-in-css/assets/144004647/bd30f2bc-5ef9-4af2-b146-d465b4de7c44)

**[advanced-layout-2](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-2.html)**

![advanced-layout-2](https://github.com/Annevd/layout-in-css/assets/144004647/8355debb-6b94-40c1-820c-3f928075e746)

**[advanced-layout-3](https://annevd.github.io/layout-in-css/src/advanced/advanced-layout-3.html)**

![advanced-layout-3](https://github.com/Annevd/layout-in-css/assets/144004647/500f83c4-5a91-46ee-8d78-945353f86759)

# Testen
Ik heb de pagina van mijn layouts online gezet via github pages en deze werkt zoals het hoort.