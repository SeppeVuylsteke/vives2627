# Samenvatting Business Process Management / ERP (semester 1, 2026-2027)

**Bronnen:** Edumundo (V5R288) en de powerpoints van les 1 tot 3.

**Legende**

- 🎯 = staat expliciet als examenleerstof in de les, of werd in de les benadrukt
- ✏️ = je moet dit kunnen tekenen of toepassen
- 💡 = eigen voorbeeld of toelichting, staat niet zo in de cursus

> **Let op: twee tegels over supply chain.** Je opgave noemt "Supply chain management en het **productieproces**" en zegt dat 2.3 (leveranciers- en bedrijfsboekingsgroepen) en 3.2 (boekingsgroepen) wegvallen. Die paragrafen staan op Edumundo in de tegel "Supply chain management, het **inkoopproces** en het opslagproces". Die inkooptegel staat ook in de leesplanning (tegen les 5) en aankoop en opslag staan bij de examenleerstof. Daarom vind je hier **beide** tegels (hoofdstuk 5 en 6). De boekingsgroepen zijn weggelaten.

**Wat vraagt het examen (les 1)?** 🎯

1. **Terminologie** rond bedrijfsprocessen kennen (e-book, kernbegrippenlijsten).
2. **Standaardprocessen** verkoop, aankoop, opslag en productie kennen en **in BPMN kunnen tekenen**.
3. **Standaardsoftware** kennen: ERP-functionaliteiten kunnen situeren in de processen.
4. **Standaard wettelijke documenten** kennen (offerte, order, vrachtbrief, factuur, creditnota ...).
5. Uit je eigen lesnotities: **minstens 10 concrete processen** geven aan de hand van de value chain van Porter.

**Inhoud**

1. [Bedrijfsfuncties, bedrijfsprocessen en ERP](#1-bedrijfsfuncties-bedrijfsprocessen-en-erp)
2. [SIPOC en BPMN](#2-sipoc-en-bpmn)
3. [ERP nader toegelicht](#3-erp-nader-toegelicht)
4. [Marketing en verkoopproces (O2C)](#4-marketing-en-verkoopproces-o2c)
5. [Inkoopproces (P2P) en opslagproces](#5-inkoopproces-p2p-en-opslagproces)
6. [Productieproces](#6-productieproces)
7. [Documentenoverzicht](#7-documentenoverzicht)
8. [Zelftest](#8-zelftest)

---

# 1. Bedrijfsfuncties, bedrijfsprocessen en ERP

## 1.1 Van bedrijfsfunctie naar bedrijfsproces 🎯

| Begrip | Definitie |
|---|---|
| **Bedrijfsfunctie** (= afdeling, *department*) | Organisatorische eenheid waarbinnen veelal gelijksoortige activiteiten worden uitgevoerd |
| **Bedrijfsproces** | Verzameling samenhangende activiteiten die start met een vraag van een klant (**trigger**) en eindigt bij het opleveren van een of enkele producten met waarde voor de afnemer |
| **Trigger** | Gebeurtenis waardoor het proces begint te lopen |
| **Klant** | Kan **extern** zijn, maar ook **intern** (bv. inkoop levert een bureaustoel aan een collega) |

Diensten gelden ook als product.

**Voorbeeld verkooporder:** verkoop registreert, magazijn verpakt en verzendt, administratie factureert en volgt de betaling op. Eén proces loopt dus door meerdere afdelingen, met overdrachtsmomenten ertussen.

### Lijn-staforganisatie

- Hiërarchisch: leidinggevenden en uitvoerenden, weergegeven in een **organigram**.
- **Lijn** = afdelingen van het primaire proces (waarmee het bedrijf geld verdient).
- **Staf** = ondersteunend, bv. administratie & ICT, secretariaat.
- **Delegatie** = taken met bijbehorende bevoegdheden en verantwoordelijkheden doorgeven aan een lager niveau. De uitvoerder legt daarna verantwoording af.
- Andere vormen: matrixorganisatie, projectorganisatie.

### Functiegericht tegenover procesgericht

| | Functiegericht (afdelingen) | Procesgericht |
|---|---|---|
| Focus | Producten die men maakt | Wens van de klant |
| Werkwijze | **Aanbodgericht** | **Vraaggericht** |
| Schema | Organigram | Value chain, procesketens |
| Overdrachtsmomenten | Veel | Zo weinig mogelijk |

**Waarom is procesgericht beter?** Het volgt de logische weg van vraag tot product, heeft minder overdrachten, is effectiever en efficiënter, en toont meteen de samenhang tussen afdelingen. Afdelingen verdwijnen niet: naast het afdelingshoofd komt er een **procesverantwoordelijke**. De overstap is een **strategische beslissing** (grote impact, jarenlang merkbaar). Grondleggers: **Michael Porter** en **Michael Hammer**.

## 1.2 Value chain van Porter 🎯✏️

Model (1985) dat de keten van handelingen toont die het concurrentievoordeel van de organisatie weergeeft.

| Primaire activiteiten (verdienen geld) | Ondersteunende activiteiten (nodig, maar geen directe omzet) |
|---|---|
| Inbound logistics | Infrastructure |
| Operations | Human resource management |
| Outbound logistics | Technology development |
| Marketing & sales | Procurement (soms ook als primair gezien) |
| Service | |

**Marge** = verkoopopbrengst − totale kosten. De Nederlandse variant heet het *waardekringloopmodel*.

**Voorbeeld jeansfabrikant** (uit je lesnotities, bruikbaar als "10 processen"):

| Schakel | Concrete processen |
|---|---|
| Inbound logistics | Kwaliteitscontrole bij toekomen stof, planning binnenkomende camions |
| Operations | Productieproces jeansbroek, ontwerpproces jeansbroek, onderhoudsproces machines |
| Outbound logistics | Uitleveringsproces jeans, ophalen afval |
| Marketing & sales | Verkoopproces jeans, ontwerpproces website of logo |
| Service | Klachtenafhandelingsproces |
| Procurement | Aankoopproces jeansstof, productiemachines, verlichting, wc-papier |
| HRM | Aanwervings-, opleidings- en ontslagproces arbeiders |
| Infrastructure | Boekhouding, kostprijsberekening, GDPR, naleving werkwetgeving |

💡 **Tip:** schrijf altijd een echt *proces* ("aankoopproces jeansstof") en niet enkel een afdeling ("aankoop").

## 1.3 Cycles

In Angelsaksische literatuur heet een groot proces een **cycle**.

| Cycle | Proces | Van ... tot ... |
|---|---|---|
| **O2C** order-to-cash | Verkoop | Bestelling/offerte tot betaling door de klant |
| **P2P** purchase-to-pay | Inkoop | Bestelling tot betaling aan de leverancier |
| **H2R** hire-to-retire | Personeel | Sollicitatie tot vertrek of pensioen |

## 1.4 Processen vastleggen en herontwerpen

- **BPR** staat voor twee dingen: *business process **redesign*** (productlijnen en processen aanpassen) en *business process **reengineering*** (ingrijpende omslag van de hele bedrijfsvoering).
- **Event-driven process chain (EPC):** proces aangestuurd door gebeurtenissen (events). Bij elke gebeurtenis kun je vooraf de gevolgen bepalen.
- **Process mining** (bv. Celonis): software leidt het werkelijke proces af uit data in het ERP-systeem, inclusief varianten.
- **Tools:** Visio, Bizagi, Visual Paradigm, Mavim Rules, Engage.

### De 7 stappen om processen vast te leggen 🎯

1. Informatie **structureren** (inzicht in procesketens)
2. Processen **beschrijven**
3. **Relaties** tussen de processen vastleggen
4. Het te bespreken proces in detail **analyseren**
5. Het detailproces **modelleren**
6. Het detailproces **publiceren**
7. Het detailproces **verbeteren**

### Hiërarchie in vastlegging

| Niveau | Vastgelegd in |
|---|---|
| Kaders en normen | Beleidsdocumenten, wetten, doelen |
| Procesketens | Procesmodellen (macro) |
| Processen | Procedures (gedetailleerde BPM) |
| Activiteiten | Werkopdrachten, instructies |

### Waarom eerst processen vastleggen, dan pas ERP? 🎯

Het ERP-systeem wordt afgesteld op de processen. Zonder beschrijving kan het ze niet ondersteunen. Ezelsbrug **USa: Understand – Simplify – automate/act**. De hoofdletters tonen wat het belangrijkst is: eerst begrijpen en vereenvoudigen.

## 1.5 ERP en businessmanagement

**ERP** = *enterprise resource planning*: de middelen (resources) van de hele onderneming (enterprise) op elkaar afstemmen (planning).

| Zonder ERP: **eilandautomatisering** | Met ERP |
|---|---|
| Elke afdeling een eigen systeem | Eén geïntegreerd systeem, **één centrale database** |
| Dubbele registratie, verschillen, misverstanden | "Eén waarheid" voor iedereen |

**ERP tegenover businessmanagement:** in de cursus bijna synoniemen, met een nuance. *ERP* legt de nadruk op inrichting en ICT, *businessmanagement* op besturen en beslissen, omgaan met verandering, mensen, kosten en klanttevredenheid. Het zijn twee kanten van dezelfde medaille.

**Bedrijfsbeheersing** = het bedrijf leiden en tijdig bijsturen om de doelen te halen.

**Mvo (duurzaam ondernemen)** is geen kostenpost maar een kans: meer omzet, nieuwe markten, efficiënter werken, meer vertrouwen in het merk.

**Ontwikkelingen**

- **AI:** automatisering die zelf gegevens analyseert, aangeeft waar problemen (gaan) ontstaan en soms zelf een deel oplost.
- **IoT:** sensoren op apparaten sturen via internet gegevens door naar andere systemen.

---

# 2. SIPOC en BPMN

## 2.1 Soorten modellen

| Model | Kenmerk |
|---|---|
| Flowchart / systeemstroomschema | Stroom van stappen of gegevens |
| UML | Software-gebaseerde systemen analyseren, ontwerpen, implementeren |
| **SIPOC** | Basisdiagram met de belangrijkste elementen, voorbereiding op detail |
| **BPMN** | Zwembanendiagram: rollen en relaties met andere processen |

Andere: EPC, IDEF, Petrinetten.

## 2.2 SIPOC 🎯✏️

| **S**upplier | **I**nput | **P**rocess | **O**utput | **C**ustomer |
|---|---|---|---|---|
| Wie levert de input? | Wat is nodig? | Hoofdstappen, **max. 7** | Resultaat | Wie werkt met de output? |

**Werkwijze: van binnen naar buiten**

1. Geef het proces een **naam**.
2. Benoem de **proceseigenaar**.
3. Eerst de **processtappen** (macro), dan outputs met klanten, dan inputs met leveranciers.
4. Denk niet in detail en noteer geen uitzonderingen.
5. Benoem **alle belanghebbenden**, intern én extern, met hun data.

Formuleer elke stap als **werkwoord + zelfstandig naamwoord** ("dossier goedkeuren").

**Voorbeeld uit de les:** procesketen rond het ISP: ECTS opstellen → docenten toewijzen → uurroosters opstellen → ISP-dossiers openen → **ISP invullen bij start academiejaar** → ISP-voorstel (mail) verwerken → ISP goedkeuren.

💡 Mogelijke SIPOC voor "Invullen ISP start academiejaar" (eigenaar: student):

| S | I | P | O | C |
|---|---|---|---|---|
| Opleiding | ECTS-fiches, modeltraject | 1. Mail openen | Ingediend ISP-dossier | Trajectbegeleider |
| Studentenadministratie | Uitnodigingsmail, geopend dossier | 2. Vakken selecteren | Goedgekeurd studieprogramma | Student |
| Trajectbegeleider | Advies | 3. Voorstel mailen | Inschrijvingsgegevens | Administratie, docenten |
| | | 4. Feedback verwerken | | |
| | | 5. Dossier indienen | | |

De uitzondering "dossier afgekeurd" (minder dan 5%) hoort **niet** in de SIPOC, wel in de BPMN.

## 2.3 BPMN 2.0 🎯✏️

*Business Process Model and Notation*: internationale standaard (**ISO/IEC 19510**), beheerd door de **Object Management Group (OMG)**.

**Troeven:** (1) onafhankelijk van technologie en leverancier, dus herbruikbaar; (2) makkelijk te communiceren, betere afstemming business–ICT; (3) beperkte set basiselementen, dus eenvoudig.
**Nadeel:** gevaar voor te veel detail, waardoor het overzicht verdwijnt.

| Binnen de scope | Buiten de scope |
|---|---|
| Trigger, wie (rol), wat (activiteit), wanneer (flow), resultaat | Organisatiestructuur, data-architectuur, softwarearchitectuur |

### Symbolen

| Groep | Symbool | Betekenis |
|---|---|---|
| **Events** (cirkel) | Dunne rand | **Start** |
| | Dubbele rand | **Tussentijds**: beïnvloedt de flow maar start of stopt niet |
| | Dikke rand | **Einde** (er mogen er meerdere zijn) |
| | Envelop in de cirkel | **Message**: brief, telefoon, mail, signaal |
| | Klok in de cirkel | **Timer**: vast moment of cyclus |
| **Activities** (afgeronde rechthoek) | Gewoon | **Taak**: meest gedetailleerd |
| | Met **+** | **Subproces**: verzameling taken, elders uitgewerkt |
| | Dikke rand | **Call activity**: hoort bij de keten maar valt buiten de scope, werk je niet uit |
| **Gateways** (ruit) | X (of leeg) | **Exclusief**: ja of nee, precies één pad |
| | + | **Parallel (EN)**: alle paden |
| | O | **Inclusief**: één of meer paden |
| **Connections** | Volle pijl | **Sequence flow**: binnen één pool, verplicht volledig doorlopend |
| | Stippellijn met open pijl | **Message flow**: altijd **tussen pools** |
| | Puntjeslijn | **Association**: koppelt extra info |
| **Swimlanes** | Pool | Deelnemer (bedrijf, klant, leverancier) |
| | Lane | Afdeling of rol binnen een pool |
| **Artifacts** | Data object, group, annotation, data store | Document, groepering (geen effect op flow), toelichting, blijvende opslag (database) |

### Regels van de cursus

- Beslis eerst over **starttrigger** (klantverzoek) en **eindresultaat** (product).
- Eén baan per afdeling of team. **Vergeet de klant niet.**
- Werk van links naar rechts, met hoekige lijnen en zonder kruisingen.
- Gebruik een gateway **alleen als er een controle nodig is**, zowel om te splitsen als om samen te voegen.
- Zet onder elk event een korte omschrijving.
- Is er een extra handeling nodig bij een bericht, gebruik dan een taak en geen message-event.
- Model op **level 2 (analytical modeling)**: het hele proces in één oogopslag. Focus op **administratieve** stromen, niet op goederenstromen.

---

# 3. ERP nader toegelicht

## 3.1 Van MRP naar ERP II 🎯

| Fase | Periode | Betekenis | Wat plant het? |
|---|---|---|---|
| **MRP I** | jaren 60-70 | *Material requirements planning* | **Materialen** voor productie op basis van verwachte verkoop |
| **MRP II** | jaren 80 | *Manufacturing resource planning* | Materialen **+ capaciteit** (mensen, machines) |
| **ERP** | jaren 90 | *Enterprise resource planning* | **Alle interne** processen in één systeem |
| **ERP II / x-ERP** | vanaf 2000 | *Extended ERP* | Processen **tussen** ondernemingen |

CRP = capaciteiten plannen (resources = mens en machine).

💡 Let op de valkuil: de M staat bij MRP I voor *material* en bij MRP II voor *manufacturing*.

### Stuklijst en MRP-berekening ✏️

**Stuklijst** = alle materialen voor **één** eindproduct.
`Te bestellen = (aantal eindproducten × aantal per stuk) − voorraad` (nooit negatief)

Voorbeeld uit het boek, uitgewerkt voor **30 fietsen**:

| Per fiets | Component | Nodig | Voorraad | Te bestellen |
|---|---|---|---|---|
| 1 | Frame | 30 | 5 | 25 |
| 2 | Wiel | 60 | 0 | zelf maken, zie onder |
| 1 | Stuur | 30 | 0 | 30 |
| 1 | Zadel | 30 | 60 | 0 |
| 2 | Spatbord | 60 | 0 | 60 |
| 2 | Remsysteem | 60 | 0 | 60 |
| 1 | Montagesetje | 30 | 0 | 30 |

Tweede niveau, 60 wielen: 60 velgen, 60 × 30 = **1.800 spaken**, 60 assen.
In de praktijk tellen ook **levertijd** en **minimale bestelhoeveelheid** mee.

## 3.2 ERP als pakket en als concept 🎯

| ERP als **pakket** | ERP als **concept** |
|---|---|
| Standaardsoftware met sterk geïntegreerde functionaliteit over alle bedrijfsprocessen, met **centrale database** | Ondernemingsbreed geïntegreerd **plannings- en besturingsconcept** dat alle processen in relatie tot elkaar ondersteunt, plus de relaties met klanten, leveranciers en partners |

**De 4 denkstappen van event-driven process chains**

1. Deel het totale bedrijfsproces op in samenhangende bedrijfsprocessen.
2. Bepaal welke gebeurtenissen zich daarin voordoen.
3. Stel per gebeurtenis de gevolgen vast.
4. Neem dit op in de functionaliteit van het ERP-systeem.

| Voorbeeld | Financieel | Logistiek | Personeel |
|---|---|---|---|
| Goederen**ontvangst** | Voorraadwaarde stijgt, schuld aan leverancier | Locatie en aantal vastleggen | Personeel inplannen om weg te zetten |
| 💡 Goederen**afgifte** | Voorraadwaarde daalt | Aantal daalt, locatie komt vrij | Personeel inplannen om te picken |

Dit werkt vooral voor **routinematige** processen.

**ERP-modules (les 3):** boekhouden/financials, HRM, SCM (magazijn en toeleverketen), CRM (marketing), PLM (productlevenscyclus).

**Brancheoplossing** (*industry solution*): aanvulling voor één sector. Voorbeelden: autobedrijf (kenteken), kleding (maten, kleuren, seizoenen), voeding (houdbaarheid, korte planning), nutsbedrijven (tellerstanden).

## 3.3 ERP II (extended ERP)

- **Intra**-enterprise collaboration = binnen de eigen onderneming (ERP).
- **Inter**-enterprise collaboration = met andere ondernemingen (ERP II).
- Voorbeeld: een leverancier kijkt mee in het planningssysteem van een vrachtautofabriek en levert onderdelen precies wanneer ze nodig zijn.
- **Beveiliging** is cruciaal: sommige delen openstellen voor partners, andere hermetisch afsluiten.
- ERP invoeren was een ICT-project, ERP II is een **strategische** opdracht.
- Klanten zoeken zelf informatie op (track & trace), dat scheelt telefoontjes.

| Aandachtsgebied | Kern |
|---|---|
| **CRM** | Klanten steeds beter leren kennen en die kennis gebruiken |
| **SCM** | Invloed uitoefenen op je plaats in de **supply chain** (= bedrijfskolom: oerproducent → opkoper → exporteur → importeur → fabriek → grossier → ... → consument) |

## 3.4 ERP of best of breed (BOB)? 🎯

**BOB** = per bedrijfsfunctie een apart systeem, op een of andere manier gekoppeld (functionele benadering).

| | ERP | BOB |
|---|---|---|
| Integratie | Eén database, naadloos | Koppelingen, soms zelfs manueel overtypen |
| Past bij | Standaardprocessen | Zeer afwijkende processen (ziekenhuis, belastingdienst, gemeente) |
| Functionaliteit | Breed | Vaak de beste op maat per functie |
| Organisatie | Moet zich vaak aanpassen | Weinig verandering nodig |
| Kosten | Verdeeld over het hele bedrijf | Kan duurder zijn door minder gebruikers |

In één organisatie kan het samen: een ziekenhuis gebruikt BOB voor patiënten en ERP voor financiën en inkoop. Het management kiest in de eerste plaats ERP voor **betere controle** op processen, kostenbesparing komt daarna.

**Suite** = verzameling bij elkaar horende softwareprogramma's van één leverancier (ERP + CRM + SCM).

### Voordelen van ERP 🎯

| Voordeel | Uitleg |
|---|---|
| **Integratie** | Eén database, gegevens maar één keer invoeren, overal dezelfde naam |
| **Efficiency** | Bv. just-in-time leveren, dus minder voorraad; klant ziet zelf de voorraad |
| **Procesgerichtheid** | Proces staat centraal, betrouwbaardere info, betere besluiten |
| **Gebruiksgemak** | Overal dezelfde interface, koppeling met Word, Excel, Outlook, Teams |
| **Openheid** | Makkelijk gegevens uitwisselen met andere systemen |
| **Eén leverancier** | Niet van het kastje naar de muur. Keerzijde: afhankelijkheid (*vendor lock-in*) |
| **State-of-the-art** | Leverancier investeert in R&D en volgt markt en wetgeving |
| **Internationalisering** | Meerdere locaties, munten en vestigingen |

### Nadelen van ERP 🎯

| Nadeel | Uitleg |
|---|---|
| **Lange implementatietrajecten** | Vroeger jaren, nu korter. Voorgeconfigureerd gaat sneller maar past minder goed |
| **Complexiteit** | Consultant nodig, implementatie kan mislukken (Lidl stopte in 2018 na zeven jaar) |
| **Geen maatwerkoplossing** | Standaardsoftware is maar beperkt aanpasbaar |

**Menselijk handelen:** ERP staat of valt met juiste invoer. Een onbestaande maat kan het systeem melden, maar een foute maat die *wel* bestaat niet. Voor veel gebruikers is ERP een **black box**.

## 3.5 Gegevensverwerkend proces en AVG

`Gegevensinvoer → gegevensverwerking (↔ database) → informatie`

**AVG/GDPR** (2018): Europese verordening die persoonsgegevens beschermt en het vrije verkeer ervan binnen de EU waarborgt. Geldt voor elke organisatie ter wereld die gegevens van personen in de EU verwerkt.

## 3.6 Leveranciers

| Leverancier | Typisch |
|---|---|
| **SAP** | Leider bij multinationals, biedt zelf veel brancheoplossingen |
| **Microsoft Dynamics** | Sterk in kmo/mkb en nationale bedrijven, branches via partners |
| **Exact**, **AFAS** (veel bij overheid), **Oracle** | Rest van de Nederlandse top vijf |

Voorbeelden uit de les: Nine altitudes (maakindustrie, BC365), Navitrans (transport, BC365), Odoo. Aanpassen gebeurt bij **BC365 in AL-code** en bij **Odoo in Python** (volgens de slide ook Java, 💡 in de praktijk gaat het daar om JavaScript).

## 3.7 Proces aanpassen of software aanpassen? 🎯

| **Organiseren** | **Automatiseren** |
|---|---|
| Proces past zich aan het ERP aan | ERP past zich aan het proces aan |
| *Plain vanilla* / *zero customization* | Maatwerk |
| Snel, goedkoop, updates zonder problemen, best practices | Behoudt eigenheid en concurrentievoordeel |
| Sluit soms slecht aan op bedrijf en personeel | Duur, en bij elke update opnieuw werk |

- **Best practices** = beproefde beste manier om een proces te laten verlopen.
- **Wanneer afwijken?** Als het eigen proces een **concurrentievoordeel** is of het bedrijf uniek is opgezet.
- Onderzoek: mkb past vaker de software aan, grote bedrijven vaker het proces, of gebruiken een **workaround** (bv. Excel ernaast).
- Bij **SaaS** (cloud) is aanpassen af te raden: updates kunnen aanpassingen ongedaan maken. Gebruik dan **extensions**.

## 3.8 Selectie en implementatie

1. **Pakketselectie**: welk pakket, welke aanbieder, welke kost?
2. Implementatie, met **verandermanagement**: andere manier van werken, dus draagvlak nodig.
3. **Training**: key-users leren het van de leverancier en leiden daarna collega's op.

**Stakeholders:** onafhankelijke ERP-consultant, partnerconsultants, **key-users per proces**, IT (beveiliging, programmeren), directie, projectleiders aan beide kanten.
**Krachtenveldanalyse** = wie is betrokken en welk belang heeft die?
**Typische fout** (casus Kozan): personeel pas informeren als alles beslist is.

---

# 4. Marketing en verkoopproces (O2C)

Drie groepen processen: **marketingprocessen** (orders verkrijgen), het **O2C-proces** (de verkoop zelf) en **CRM-processen** (klantenbinding). Alleen O2C komt in de BPMN-oefeningen van semester 1.

## 4.1 De klant

| Stamgegevens (min of meer vast) | Transactiegegevens (variabel) |
|---|---|
| Naam, adres, contactpersonen | Offertes, orders, facturen |
| Valuta, klantgroep | Betalingen |
| Kortingsafspraken, condities | Verleende kortingen, openstaande vorderingen |

Alles staat op de **klantkaart**.

**Lead → prospect → klant → debiteur** 🎯

| Begrip | Betekenis |
|---|---|
| **Lead** | Nog geen relatie, kan prospect of klant worden |
| **Prospect** | Relatie die klant kan worden |
| **Klant** | Commercieel begrip: iemand aan wie we verkopen |
| **Debiteur** | Klant aan wie we **op rekening** verkochten, dus met een openstaande vordering |

- **Normalisatie:** een relatie leg je maar op één plaats vast.
- **Controletechnische functiescheiding:** wie orders invoert mag klantgegevens niet aanpassen (fraude, bv. rekeningnummer wijzigen). Alle wijzigingen worden **gelogd** en periodiek nagekeken.
- **Sjablonen** maken aanmaken sneller en verkleinen de foutenkans.

### Betalingscondities

- **Kredietwaardigheid:** hoe groot is de kans dat de klant niet betaalt? Twee aspecten: limiet qua **bedrag** en limiet qua **termijn**.
- Niet kredietwaardig → vooruitbetaling, contant of **rembours** (betalen bij levering).
- `1M(8D)`, 2% = binnen een maand betalen, 2% korting bij betaling binnen 8 dagen.
- Spanningsveld: verkoop wil snel uitbreiden, financiën is voorzichtig.

### Leveringscondities en Incoterms

**Incoterms** (ICC) regelen drie vragen: wie zorgt voor het **vervoer**, wie draagt het **risico**, wie betaalt de **kosten**?

| Code | Betekenis |
|---|---|
| EXW | Ex Works, af magazijn (minst voor de verkoper) |
| FCA | Free Carrier, vrachtvrij tot vervoerder |
| CPT / CIP | Carriage (and Insurance) Paid to |
| DAP / DPU | Delivered at Place / en gelost |
| DDP | Delivered Duty Paid, incl. invoerrechten (meest voor de verkoper) |
| FAS / FOB | Langszij / aan boord schip |
| CFR / CIF | Kosten en vracht / plus verzekering |

💡 De tabel in het boek vermeldt ook DAT. In Incoterms 2020 is die vervangen door DPU.

### Prijzen en kortingen

Korting kan per **klantenprijsgroep**, **klant**, **artikel** of **order**. Een **staffel** geeft meer korting bij grotere orders. Een **omzetbonus** wordt achteraf gegeven op basis van de jaarafname.

- **Beste prijsregel** (Business Central): het systeem kiest de combinatie met de **laagste nettoprijs**.
- De **directie** bepaalt prijs- en conditiebeleid, de verkoopstaf voert het uit. Reden: verkopers willen vooral veel verkopen, de directie wil winst.

### E-commerce en retail

- **B2B** (bedrijf aan bedrijf, zeker tien keer groter) en **B2C** (aan consument, meestal vooruitbetaald, dus geen kredietrisico).
- Webshop (bv. Sana Commerce) haalt realtime artikel- en klantgegevens uit het ERP. Orderkosten liggen zo'n 30% lager.
- **POS** (*point of sale*) = kassasysteem: verkopen en afrekenen in één handeling, voorraad wordt meteen bijgewerkt.

## 4.2 Het verkoopproces stap voor stap 🎯✏️

`Klantcontact → Offerte → Order vastleggen & verwerken → Leveren → Factureren → Incasseren`

| Stap | Wie | Wat gebeurt er | Document |
|---|---|---|---|
| 1. **Klantcontact** | Verkoop / marketing | Klant neemt contact op, of reclame, bezoek, CRM | – |
| 2. **Offerte uitbrengen** | Verkoop | Offertekop (klant) + offerteregels (artikelen). Controle krediet en beschikbaarheid. Bij hoog bedrag **goedkeuringsprocedure** | Offerte |
| 3. **Order vastleggen** | Verkoop | Offerte omzetten naar order, prospect wordt klant. **Wil ik leveren?** **Kan ik leveren?** Daarna **vrijgeven** | Orderbevestiging |
| 4. **Leveren** | Magazijn | Picking, controle, verzenden, boeken: voorraadwaarde daalt | Picklijst, vrachtbrief, pakbon |
| 5. **Factureren** | Administratie (verantwoordelijkheid verkoop) | Factuur op basis van de order, omzet en winst geboekt | Verkoopfactuur |
| 6. **Incasseren** | Financiën | Openstaande posten opvolgen, betaling afpunten (**reconciliatie**) | Herinnering, aanmaning |

**Belangrijke begrippen**

- Een offerte is meestal **juridisch bindend**, dus alleen bevoegden mogen ze maken. Verlopen offerte → historisch bestand.
- Bij capaciteit reserveren reken je met de slaagkans: 20 machine-uren × 75% = 15 uren.
- **Wil ik leveren?** = kredietwaardigheid. **Kan ik leveren?** = beschikbaarheid:
  - **ATP** (*available to promise*): goederen zijn aanwezig.
  - **CTP** (*capable to promise*): goederen kunnen er zijn via normale inkoop of productie.
- **Vrijgeven** = laatste stap van verkoop, teken voor het magazijn om te starten. Controle vooraf: juiste prijzen, juiste condities, klant kredietwaardig, artikelen beschikbaar.
- **WMS** (*warehouse management system*) stuurt locaties en transportopdrachten in het magazijn.
- **Vrachtbrief** = vervoersovereenkomst, moet in het voertuig aanwezig zijn. De ontvanger tekent.
- **Cross-docking:** goederen gaan van losdock naar laaddock zonder opslag. Voordelen: minder opslag, lagere transportkost en -tijd, minder voorraad, vrachten combineren. **Groepage** = vervoerders combineren transporten.
- **Matchingbeginsel:** omzet en kostprijs boek je in dezelfde periode, die van de factuur.
- Automatisch bijgewerkt bij boeken: verplichtingen, klantsaldo, grootboek, voorraad, btw, rapporten.

**Tijdlijn van de vordering:** `factuurdatum —(krediettermijn: openstaande post, not due)→ vervaldatum —(vervallen termijn, overdue)→`
Een **ouderdomsanalyse** toont openstaande en vervallen posten.

💡 **BPMN-basis voor O2C** (pools: Klant en Bedrijf, lanes: Verkoop, Magazijn, Administratie):

```mermaid
flowchart LR
  A((Offerte-<br/>aanvraag)) --> B[Offerte opmaken] --> C[Offerte versturen] --> D{Klant<br/>akkoord?}
  D -- nee --> E((Offerte<br/>gearchiveerd))
  D -- ja --> F[Order registreren] --> G{Kredietwaardig<br/>en leverbaar?}
  G -- nee --> H((Order<br/>geweigerd))
  G -- ja --> I[Order vrijgeven] --> J[Goederen picken] --> K[Zending controleren<br/>en verzenden] --> L[Factuur versturen] --> M{Betaald voor<br/>vervaldatum?}
  M -- nee --> N[Aanmaning sturen] --> M
  M -- ja --> O[Betaling afpunten] --> P((Order<br/>afgehandeld))
```

### Bijzondere gevallen

- **Vooruitbetaling:** order kan niet vrijgegeven worden voor de betaling geboekt is.
- **Raamcontract:** afspraken voor een langere periode, één offertetraject vooraf, daarna **afroepen**.
- **Retour (RMA**, *return material authorisation***):** 1. retouraanvraag → 2. goedkeuring en vastlegging (RMA-nummer) → 3. ontvangst retourzending → 4. creditnota.
- **Creditnota** = factuur met negatief bedrag, verlaagt de vordering. Alleen bevoegden, met functiescheiding ten opzichte van bank, goederen en facturen.
- Online geldt in de EU **14 dagen bedenktijd**.

## 4.3 CRM

**CRM** = marketingstrategie om klanten te identificeren, aan te trekken en te behouden, met als doel meer winst en hogere klanttevredenheid.

- Een nieuwe klant werven kost ongeveer **tien keer** zoveel als een bestaande behouden.
- **Voordelen:** lagere kosten, hogere omzet door betere segmentatie, betere strategie en meetbare acties.
- **Segmenteren** = klanten indelen volgens gemeenschappelijke kenmerken (marketingmix: product, prijs, promotie, plaats).
- **SRM** = hetzelfde voor leveranciers, **xRM** = voor alle relaties.
- **Klantenpiramide (Jay Curry):** onderaan starters, bovenaan topklanten. *Get them in – Move 'em up the pyramid – Keep 'em in.*
- **CE** (*customer engagement*) = moderne CRM rond de hele **klantreis**, met mobiele apps, Teams en chatbots.
- **Aftersales** = garantie, service, retouren, contracten, planning van monteurs.

ERP bewaart orders en facturen; CRM ook contactpersonen, gesprekken, leads, salesplanning en klachten.

## 4.4 Analyses

- **Dimensies** = kenmerken op een transactie (afdeling, project, regio) om later op te analyseren. Genoeg, maar niet te veel.
- **BI** (*business intelligence*) = gegevens uit ERP en andere bronnen combineren en analyseren. Draait vaak op een nachtelijke kopie (**business information warehouse**), want anders vertraagt het ERP. Tool: **Power BI**, resultaat in **dashboards**.
- Voorbeelden: verkoopbudget, verkoopanalyserapport, slaagkans van offertes, kost per klantbezoek.

## 4.5 Casus handelsbedrijf IT BV ✏️

**Situatie (chatgesprek in de opgave):** B2B-verkoop van computers in België, Odoo met de apps voorraad, inkoop, verkoop en boekhouding. Geen WMS, dus magazijn werkt op papier. Cindy doet de verkoopadministratie en is de enige die contactkaarten aanmaakt. Ongeveer 10% van de verkopen start met een offerte, 90% komt rechtstreeks per telefoon of mail.

💡 **SIPOC: "Van offerteaanvraag prospect tot bestelling klant uitgeleverd"** (eigenaar: verkoopverantwoordelijke Anja)

| S | I | P | O | C |
|---|---|---|---|---|
| Prospect / klant | Offerteaanvraag | 1. Contact registreren | Offerte | Prospect |
| Cindy (administratie) | Contactkaart | 2. Offerte opmaken en versturen | Orderbevestiging | Klant |
| ERP-database | Prijzen, voorraad, kredietlimiet | 3. Offerte converteren naar order | Picklijst, vrachtbrief, routelijst | Magazijn, chauffeur |
| Magazijn | Goederen | 4. Order controleren en bevestigen | Geleverde goederen | Klant |
| | | 5. Documenten afdrukken | Verkoopfactuur (2×) | Klant, boekhouding |
| | | 6. Goederen picken en leveren | KPI's | Management |

💡 **Debiteurenadministratie, stappen voor je BPMN** (lanes: Cindy, Verkoper; pools: Bank KBC, Klant):

1. Cindy haalt betalingen op via de KBC-software en geeft ze manueel in Odoo in.
2. *Timer wekelijks:* signaallijst van vervallen posten genereren en per verkoper afdrukken.
3. Verkoper noteert per klant een beslissing en bezorgt de lijst binnen 3 dagen terug.
4. Gateway *rappel sturen?* Ja → Cindy verstuurt het rappel via Odoo. Nee → geen actie.
5. Cindy bewaart de lijst als bewijs (faillissement).

**Verbeterpunten die je kunt noemen:** geen bankkoppeling, geen WMS, verkopers mogen de kredietlimiet negeren (functiescheiding!), orders worden manueel overgetikt.

---

# 5. Inkoopproces (P2P) en opslagproces

*Zonder 2.3 en 3.2 (boekingsgroepen).*

## 5.1 De leverancier

- Stamgegevens op de **leverancierskaart**. Een mogelijke leverancier is eerst een **contact** en wordt pas bij de eerste order leverancier.
- Zelfde functiescheiding: wie leveranciers aanmaakt of wijzigt, voert geen inkooporders in.
- **JIT** (*just in time*): leverancier kijkt mee in je orders en levert precies op tijd.
- **Duurzaam inkopen (mvi)** = ketenverantwoordelijkheid: ook letten op arbeidsomstandigheden, milieu en herkomst.
- **NEVI-stappen:** mvi-beleid ontwikkelen → inkooporganisatie aanpassen → keten in kaart brengen en vragen stellen → risicoanalyse en prioriteiten → samenwerken met ketenpartners → keten controleren → rapporteren.

## 5.2 Het handelsartikel (artikelkaart)

**Handelsgoederen** = ingekocht en onveranderd doorverkocht.

| Gegeven | Betekenis |
|---|---|
| **Maten** | Nodig voor WMS en transport |
| **Basiseenheid** | Maat waarin je telt (stuk, doos, liter). **Conversieverhouding**: 1 doos = 6 flessen |
| **Aanvullingsmethode** | **Koopdeel** (inkopen) of **maakdeel** (produceren). Handelsbedrijf: alleen koopdelen |
| **Veiligheidsvoorraad** | Minimale voorraad om verkoop of productie niet te laten stilvallen |
| **Waarderingsmethode** | Hoe je de waarde van de voorraad bepaalt, beïnvloedt de kostprijs. Keuze van de controller. **VVP** = vaste verrekenprijs |
| **Artikelleverancier** | Bij wie je het artikel normaal koopt, basis voor het inkoopvoorstel |
| **Artikeltracering** | Lot- en serienummers volgen, bv. voor terugroepacties |
| **SKU** (*stock keeping unit*) | Combinatie artikel + vestiging, met eigen kenmerken |

- **MDM** (*master data management*): stamgegevens centraal op concernniveau beheren, zodat hetzelfde artikel niet twee nummers krijgt.
- **E-procurement** = elektronisch inkopen via catalogi, vaak met raamcontracten.

## 5.3 Het inkoopproces stap voor stap 🎯✏️

`Behoefte bepalen → Offerte & leveranciersselectie → Inkooporder plaatsen → Goederen ontvangen → Inkoopfactuur controleren → Leverancier betalen`

| Stap | Wie | Wat | Document |
|---|---|---|---|
| 1. **Behoefte** | Inkoop / ERP | Op klantorder of op voorraad (prognose). ERP maakt **inkoopvoorstel** | Inkoopvoorstel |
| 2. **Offerte** (RFQ) | Inkoop | Meerdere leveranciers, vergelijken volgens **vierogenprincipe**, prijs, kwaliteit, levertijd, ervaring | Offerteaanvraag |
| 3. **Inkooporder** | Inkoop | Brondocument, het ordernummer is de sleutel. Daarna **vrijgeven** | Inkooporder, orderbevestiging |
| 4. **Ontvangen** | Magazijn | Vergelijken met de **order**, niet enkel met de pakbon. Wegzetten, dan boeken | Pakbon, ontvangstmelding |
| 5. **Factuurcontrole** | Financiën | **Three-way match** | Inkoopfactuur |
| 6. **Betalen** | Financiën | Selectie op vervaldatum, twee personen autoriseren, reconciliatie | Betaalopdracht |

### Three-way match 🎯

`Inkooporder = goederenontvangst = inkoopfactuur` → goedgekeurd en geboekt.
Bij verschil onderzoekt **inkoop** de oorzaak. Kleine verschillen onder een grens worden aanvaard.

### Welke boeking wanneer? 🎯

| Moment | Financieel gevolg |
|---|---|
| Inkooporder plaatsen of vrijgeven | **Geen** boeking |
| Goederen ontvangen | Voorraadwaarde ↑, **voorwaardelijke** schuld |
| Factuur goedgekeurd | Schuld wordt **definitief**, btw geboekt |
| Betalen | Schuld weg, order krijgt status "betaald" |

💡 **BPMN-basis voor P2P**

```mermaid
flowchart LR
  A((Voorraad<br/>te laag)) --> B[Inkoopvoorstel maken] --> C[Offertes aanvragen] --> D[Leverancier kiezen] --> E[Inkooporder plaatsen<br/>en vrijgeven] --> F[Goederen ontvangen<br/>en controleren] --> G{Goederen<br/>in orde?}
  G -- nee --> H[Retour sturen] --> I((Creditnota<br/>ontvangen))
  G -- ja --> J[Ontvangst boeken] --> K[Factuur controleren] --> L{Three-way<br/>match?}
  L -- nee --> M[Verschil uitzoeken] --> L
  L -- ja --> N[Factuur boeken] --> O[Leverancier betalen] --> P((Leverancier<br/>betaald))
```

### Andere begrippen

- **Selfbilling:** afnemer betaalt op basis van order en ontvangst, zonder op de factuur te wachten. Aantallen controleren is dan cruciaal.
- **EDI:** gestandaardiseerde berichten tussen systemen zonder menselijke tussenkomst (nu vaak XML). **Peppol** = netwerk voor e-facturen en orders.
- **SEPA / IBAN:** Europees betalen, met SCT (overschrijving) en SDD (domiciliëring). **EFT** = elektronisch bankieren.
- **Raamcontract:** grote inkooporder in fasen, met mogelijke boete als je het volume niet haalt.
- **Retour + creditnota:** controleren op juistheid en volledigheid.

## 5.4 Diensten en vaste activa inkopen

| | Goederen | Diensten | Vaste activa |
|---|---|---|---|
| Initiatief | Inkoop | **Budgethouder** | Technische afdeling |
| "Ontvangst" | Melding magazijn | **Akkoord budgethouder** na uitvoering | Akkoord afdelingshoofd, bij dure zaken directie |
| Boeking | Voorraad | Kostenrekening / kostenplaats | **Geactiveerd** op de balans, daarna afschrijven |

Gebouwen of grond: levering = eigendomsoverdracht via de notaris.

## 5.5 Opslagproces 🎯

Verweven met inkoop (**inbound deliveries**) en verkoop (**outbound deliveries**), maar met eigen activiteiten:

- **Kitting:** losse producten samenvoegen tot een set (geen productie).
- **Verplaatsing / transportopdracht:** binnen of tussen magazijnen.
- **Kwaliteitscontrole**, zeker bij beperkt houdbare goederen.
- **Inventarisatie:** werkelijke voorraad vergelijken met de administratieve, minstens één keer per jaar.

**Verloop:** ontvangstruimte → controle → transportopdracht → wegzetten op locatie → (verplaatsen, tellen) → picken → expeditie.

- **VMI** (*vendor managed inventory*): externe partij beheert de voorraad, in ERP een "extern magazijn".
- **VAS** (*value-added services*): extra diensten van die partij, bv. ompakken of ontdooien.

## 5.6 Supply chain management

- **Supply chain** = keten van oerproducent tot consument. **SCM** = je plaats daarin veiligstellen of uitbreiden (schakels overnemen, exclusiviteit, systemen koppelen).
- Partners zijn tegelijk concurrent en strategische relatie. Voorkeur voor duurzame samenwerking die beide partijen voordeel geeft.
- **RFID** = chip met antenne, opvolger van de barcode. Hele zending in één keer scannen. *Actieve* tags lokaliseren en meten, *passieve* tags voor toegang en kassa. Werkt slecht bij veel metaal.

**KPI's** ✏️

- `Omloopsnelheid = omzet / gemiddelde voorraadwaarde` (beide tegen inkoopprijs)
- **Servicegraad** = % orderregels geleverd binnen de gewenste termijn
- % inkooporders over tijd, % derving, artikelen zonder beweging

---

# 6. Productieproces

`Product ontwerpen → materialen en andere inputs inkopen → omzetten in onderhanden werk (OHW) → omzetten in eindproducten → verkopen`

## 6.1 Materiaal en eindproduct

| Begrip | Betekenis |
|---|---|
| **Materiaal** (grondstof) | Input, meestal niet verkocht, dus geen verkoopprijs |
| **Halffabricaat** | In eigen bedrijf bewerkt, nog geen eindproduct (ragout voor kroketten) |
| **Eindproduct** | Output, niet ingekocht, dus geen inkoopprijs of leverancier |
| **Koopdeel / maakdeel** | Inkopen / zelf maken |

### Drie dingen nodig om te produceren 🎯

| | Bevat |
|---|---|
| **Artikelrecord** | Alle kenmerken, plus welke stuklijst en bewerkingslijst gelden |
| **Stuklijst** (BOM) | Alle materialen voor één eindproduct |
| **Bewerkingslijst** | Alle handelingen met insteltijd, bewerkingstijd, wachttijd, transporttijd |

**Volgorde in Business Central:** 1. artikelrecords voor materialen en eindproduct → 2. stuklijst en bewerkingslijst → 3. beide koppelen aan het eindproduct.

**Single-level** stuklijst: alles onder het eindproduct. **Multilevel**: hiërarchisch, met halffabricaten.

### Kostprijs ✏️

| Soort | Onderdeel | Hoeveelheid × prijs |
|---|---|---|
| **Direct** | Materialen | stuklijst × artikelkaart |
| | Arbeidsuren | bewerkingslijst × resourcekaart |
| | Machine-uren | bewerkingslijst × resourcekaart |
| | Uitbesteding | vast bedrag per handeling |
| **Indirect** | Overhead (huur, afschrijving) | opslagpercentage |

- **Voorcalculatie** = norm vooraf, **nacalculatie** = werkelijke kosten. Het verschil is de basis voor bijsturen.
- **Uitval** = afgekeurde *eindproducten*. **Afval** = onbruikbaar *materiaal*, technisch onvermijdbaar.
- **GRI-standaard** = internationale standaard voor duurzaamheidsrapportering (energie, water, uitstoot ...).

## 6.2 KOOP: klantorderontkoppelpunt 🎯

**Definitie:** het punt in het productieproces vanaf waar rekening wordt gehouden met de wensen van de klant. **Ervoor** wordt op voorraad ingekocht en geproduceerd, **erna** op basis van de klantorder.

| | KOOP 1 **MTS** | KOOP 2 **ATO** | KOOP 3 **MTO** | KOOP 4 **ETO** |
|---|---|---|---|---|
| Voluit | Make-to-stock | Assemble-to-order | Make-to-order | Engineer-to-order |
| Productontwerp | Marktconform | Marktconform | Marktconform | **Klantspecifiek** |
| Sturing | Voorraad | Deels order | Order | Order |
| Voorraad van | Eindproduct | Halffabricaat | Materialen | Niets |
| Invloed klant | Geen | Afwerking / samenstelling | Keuze uit varianten | Volledig, ook ontwerp |
| Voorbeeld | Diepvriezer, candybar | Zetel in stof of leer | Inbouwkeuken, bankstel | Luxejacht, maatkledij |
| Nadeel | Voorraadkost, onverkoopbaar | Halffabricaten op voorraad | Langere levertijd | Langste levertijd, ontwerptraject |

> **Let op met computers.** Je lesnotities gebruiken een laptop als voorbeeld van **KOOP 2** (onderdelen op voorraad, assembleren op bestelling). Het e-book zet Dell-computers bij **KOOP 3**. Motiveer dus altijd met *wat er op voorraad ligt*.

💡 Fiets samenstellen op een website uit 66 wielen en 23 frames is geen ETO: je kiest uit bestaande componenten.

- **MTS** start vanuit het **hoofdproductieplan (HPP)**, afgeleid van de verkoopverwachting.
- **KCOP** = zelfde idee voor dienstverleners (klantcontactontkoppelpunt).
- **Productconfigurator** = klant stelt via vragen zelf een product samen, de tool levert stuklijst en bewerkingslijst.

**Financiële indeling:** klantspecifiek (voorcalculatie per order) tegenover marktconform (analyse per periode).
**Logistieke indeling:** voorraadgestuurd tegenover ordergestuurd.

## 6.3 Productievoorbereiding

### Statussen van een productieorder 🎯

| Status | Betekenis | Fase |
|---|---|---|
| **Gesimuleerd** | Voor offertes en kostprijs, telt niet mee in de planning | Voorbereiding |
| **Gepland** | Prognose op middellange termijn | Voorbereiding |
| **Vast gepland** | Planning op korte termijn, ligt vast | Voorbereiding |
| **Vrijgegeven** | Productie is bezig | Uitvoering |
| **Gereedgemeld** | Afgesloten, geen boekingen meer | Uitvoering |

Financiële boekingen gebeuren alleen in **vrijgegeven** en **gereedgemeld**.

- **Vraagvoorspelling** → HPP → maandplan → weekplan (van globaal naar detail).
- **Bewerkingsplaats** = machine(s) met bijhorend personeel. Niveaus: afdelingsgroep → afdeling → bewerkingsplaats.
- Bij klantspecifieke productie onderscheid je **voorraadmaterialen** (standaard) en **specials** (alleen voor die order, vaak het knelpunt).

### MRP-run 🎯

Berekent welke materialen wanneer nodig zijn. Resultaat: **inkoopvoorstellen** en **productievoorstellen**, die na bevestiging inkooporders en productieorders worden. Draait vaak 's nachts omdat het systeem traag wordt. Kleine **grijpvoorraden** (moertjes) blijven erbuiten.

## 6.4 Casus dropfabrikant: MRP-run berekenen ✏️

Gegeven: zak 250 g, 20 zakken per doos = **5 kg**. Zout/zoet = 40/60. Groei 2%. Suiker: zout 55%, zoet 65%. Levertijd suiker 2 weken, bestellen per 100 kg.

**Stap 1. Verkoopprognose** = vorig jaar × 1,02 + campagne.
Januari: 9.200 × 1,02 = **9.384** dozen.

**Stap 2. Capaciteit per dag**

| | Berekening | Dozen/dag |
|---|---|---|
| Kneden (2 pers.) | 40 min per 100 kg → 150 kg/u × 8 u × 2 = 2.400 kg ÷ 5 | **480** |
| Vormen (1 pers.) | 10 min per 100 kg → 600 kg/u × 8 = 4.800 kg ÷ 5 | **960** |
| Verpakken (3 pers.) | 240 dozen × 3 | **720** |

Kneden is de **bottleneck**. Bezetting maximaal 95%.

**Stap 3. Benodigd** = prognose − beginvoorraad + eindvoorraad.
Januari: 9.384 − 1.200 + 1.800 = **9.984**. Bezetting: 9.984 ÷ (480 × 22 dagen) = **94,55%**. De eindvoorraad (veelvoud van 100) is wat je bijstelt.

**Stap 4. Per week en per smaak**
Zout januari: 9.984 × 40% = 3.994. Week met 5 van 22 werkdagen: 3.994 × 5/22 = **908**.

**Stap 5. Suikerbehoefte**
Week 2: 908 × 5 × 0,55 = 2.497 kg en 1.361 × 5 × 0,65 = 4.423 kg, samen ongeveer **6.920 kg** (het boek geeft 6.921 door afronding).

**Stap 6. Bestellen**: `eindvoorraad = begin + ontvangen − productie`, niet negatief. Bestel **2 weken eerder**, afgerond naar boven op 100 kg.
Week 1: 200 + 4.000 − 4.152 = 48, dus 4.000 kg bestellen in week 51.

💡 In tabel 5 van het boek staat bij mei een productievolume van 1.472. Dat is een tikfout: het moet 10.472 zijn.

## 6.5 Productie-uitvoering 🎯

Vastgelegd worden: materialen, tijd, uitbesteed werk, aantal eindproducten.

### Drie manieren om materiaalverbruik te boeken

| Methode | Wanneer | Hoeveelheid | Gebruik |
|---|---|---|---|
| **Handmatig** | Tijdens productie | **Werkelijk** verbruik | Meest exact en meest gebruikt |
| **Forward flushing** | Bij **vrijgeven** (start) | Norm × **verwacht** aantal | Goedkope grijpvoorraad |
| **Backward flushing** | Bij **einde** | Norm × **werkelijk** aantal | Standaardproducten, nauwkeuriger dan forward |

Bij automatisch boeken moet je de voorraad regelmatig tellen.

- **Verbruiksdagboek** = materialen, **outputdagboek** = uren en aantallen (veel orders tegelijk). **Productiedagboek** = alles voor één order.
- **Tijd** kan alleen handmatig geboekt worden.
- **Uitbesteed werk** (bv. poedercoaten): inkooporder, goederen naar "extern magazijn" en terug, vaste prijs.
- **Niet gereedmelden** is een slecht idee: dan is onduidelijk welke orders nog actief zijn.

💡 **BPMN-basis voor productie (MTO)**

```mermaid
flowchart LR
  A((Verkooporder<br/>ontvangen)) --> B[Productieorder maken] --> C[MRP-run uitvoeren] --> D{Materiaal op<br/>voorraad?}
  D -- nee --> E[[Inkoopproces]] --> F[Order vrijgeven]
  D -- ja --> F --> G[Materialen picken] --> H[Produceren] --> I[Verbruik en uren boeken] --> J{Kwaliteit<br/>oké?}
  J -- nee --> K[Uitval registreren] --> H
  J -- ja --> L[Eindproduct wegzetten] --> M[Order gereedmelden] --> N((Product<br/>klaar))
```

## 6.6 Projecten

Unieke opgave, begrensd in tijd en middelen, met een duidelijk begin en einde. **Fasen:** planning → offerte → order → afgesloten.

| Productieorder | Project |
|---|---|
| Vaak herhaalbaar | Uniek |
| Eén eindproduct of serie | Meerdere onderdelen, in fasen |
| Verbruiks-, output- of productiedagboek | **Projectdagboek** |

Registreer niet te gedetailleerd: te veel meetpunten kost tijd en geeft meer fouten (nut tegenover kosten).

## 6.7 R&D, PDM en PLM

- **Research** = nieuwe mogelijkheden onderzoeken, resultaat onzeker, vast budget. **Development** = marktklaar maken, kosten stuurbaar via een projectkaart en terugverdiend in de kostprijs.

| Systeem | Doel |
|---|---|
| **CAD** | Digitaal tekenen |
| **EDM** | Tekeningen en stuklijsten digitaal beheren |
| **PDM** | Productgegevens geïntegreerd, wijzigingen meteen zichtbaar voor iedereen |
| **PLM** | Alle gegevens over de **hele levensduur**, ook na productie (onderhoud, sloop) |

ERP is sterk in fabricage en distributie, PLM in productgegevens, varianten en innovatie. Ideaal is een tweezijdige koppeling.

## 6.8 Service management en analyses

- **Servicecontract** bij verkoop: extra omzet, klantentrouw en betere planning van monteurs en onderdelen.
- Rapportgroepen: productontwerp, capaciteiten, planning, uitvoering, waardering.
- Verschillen tussen voor- en nacalculatie eerst **verklaren** (ziekte, uitzendkrachten, slechte grondstof) voor je iemand ter verantwoording roept. Structureel verschil → norm aanpassen. Vooral belangrijk bij klantspecifieke orders.

---

# 7. Documentenoverzicht

| Document | Van → naar | Functie | ERP-module |
|---|---|---|---|
| Offerteaanvraag (RFQ) | Koper → verkoper | Prijs en condities vragen | Inkoop |
| Offerte | Verkoper → koper | Bindend aanbod | Verkoop |
| Order / bestelling | Koper → verkoper | Aankoop vastleggen | Inkoop / verkoop |
| Orderbevestiging | Verkoper → koper | Misverstanden vermijden | Verkoop |
| Picklijst | Verkoop → magazijn | Wat verzamelen | Voorraad / WMS |
| Pakbon | Verkoper → koper | Inhoud van de zending | Voorraad |
| Vrachtbrief | Verkoper → vervoerder → koper | Vervoersovereenkomst, bewijs van levering | Voorraad |
| Factuur | Verkoper → koper | Vordering | Boekhouding |
| Creditnota | Verkoper → koper | Vordering verlagen | Boekhouding |
| Herinnering / aanmaning | Verkoper → koper | Betaling vragen | Boekhouding |
| Stuklijst, bewerkingslijst, productieorder | Intern | Productie sturen | Productie |

---

# 8. Zelftest

1. Wat is het verschil tussen een bedrijfsfunctie en een bedrijfsproces?
2. Geef voor een bakkerij per schakel van Porter één proces.
3. Waarom moet je processen vastleggen voor je een ERP invoert?
4. Leg het verschil uit tussen een sequence flow en een message flow.
5. Wanneer gebruik je een call activity in plaats van een subproces?
6. Wat voegt MRP II toe aan MRP I, en ERP II aan ERP?
7. Een notariskantoor heeft zeer specifieke processen. ERP of BOB?
8. Wat is plain vanilla en wanneer wijk je ervan af?
9. Wat is het verschil tussen klant en debiteur?
10. Wat betekenen ATP en CTP?
11. Welke drie documenten vergelijk je in een three-way match? En bij diensten?
12. Wanneer ontstaat de definitieve schuld aan de leverancier?
13. Plaats: standaardschroeven, een brug, een zetel met gekozen stof.
14. Wat is het verschil tussen forward en backward flushing?
15. 50 tafels, 4 poten per tafel, 30 poten op voorraad. Hoeveel bestellen?

<details><summary><b>Antwoorden</b></summary>

1. Functie = afdeling met gelijksoortige taken. Proces = activiteiten over afdelingen heen, van trigger tot product.
2. Bv. inbound: ontvangst bloem; operations: bakproces; outbound: levering aan horeca; marketing & sales: winkelverkoop; service: klachtenafhandeling; HRM: aanwerving bakkers; procurement: aankoop ovens.
3. Het systeem wordt op de processen afgesteld (USa: eerst begrijpen, dan vereenvoudigen, dan automatiseren).
4. Sequence flow: volgorde binnen één pool. Message flow: communicatie tussen pools.
5. Als het deel wel tot de keten hoort maar buiten de scope van je uitwerking valt.
6. MRP II voegt capaciteit (mensen, machines) toe. ERP II voegt samenwerking tussen ondernemingen toe.
7. BOB voor de kernprocessen, eventueel ERP voor boekhouding. Motivatie: standaard past niet en maatwerk is te duur.
8. Implementatie zonder aanpassingen. Afwijken bij een uniek proces dat concurrentievoordeel geeft.
9. Debiteur = klant met een openstaande vordering, want op rekening gekocht.
10. ATP: nu aanwezig. CTP: kan tijdig ingekocht of geproduceerd worden.
11. Inkooporder, goederenontvangst, inkoopfactuur. Bij diensten vervangt het akkoord van de budgethouder de ontvangst.
12. Bij het boeken van de goedgekeurde inkoopfactuur. Bij ontvangst is ze nog voorwaardelijk.
13. MTS, ETO, ATO.
14. Forward: bij start, norm × verwacht aantal. Backward: op het einde, norm × werkelijk aantal.
15. 50 × 4 − 30 = 170.

</details>
