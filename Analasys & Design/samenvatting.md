# Samenvatting Analysis & Design (semester 1, 2026-2027)

Deze samenvatting volgt de volgorde van het leerstofoverzicht. Geen examenstof, en dus niet opgenomen: 1.1 (inhoud van de cursus), objectgeoriënteerd werken (1.8 en verder) en hoofdstuk 2 (casussen).

**Legende**

- 🎯 = werd letterlijk gevraagd op het voorbeeldexamen
- ✏️ = je moet dit kunnen tekenen of toepassen
- 💡 = eigen voorbeeld of toelichting, staat niet zo in de cursus

**Hoe wordt er gevraagd?** Het voorbeeldexamen bevat korte open vragen (2 tot 6 punten: "wat is", "waarom", "noem", "schets en leg uit") en een casus waarbij je een domeinmodel tekent en eisen identificeert. Bijna elke theorievraag heeft een *waarom*-deel. Leer dus bij elk begrip de definitie én de reden.

**Inhoud**

1. [Inleiding](#hoofdstuk-1-inleiding)
2. [Vooronderzoek (hoofdstuk 3)](#hoofdstuk-3-vooronderzoek)
3. [Analysefase (hoofdstuk 4)](#hoofdstuk-4-analyse--of-specificatiefase)
4. [Realisatiefase (hoofdstuk 6)](#hoofdstuk-6-realisatiefase)
5. [Voorbeeldexamen: casus Hotelreservatie](#voorbeeldexamen-casus-hotelreservatie)
6. [Zelftest](#zelftest)
7. [Antwoorden zelftest](#antwoorden-zelftest)

---

# Hoofdstuk 1. Inleiding

## 1.1 Wat is systeemanalyse?

**Definitie.** Systeemanalyse is een verzamelnaam voor technieken en methodes om:

- de informatiebehoefte van de gebruiker **ondubbelzinnig in kaart te brengen** (analyse), en
- het informatiesysteem **op hoog (logisch) niveau te ontwerpen** (ontwerp).

### Verschil tussen analyse en ontwerp

| | Analyse | Ontwerp |
|---|---|---|
| Vraag | **WAT** moet er ontwikkeld worden? | **HOE** zal de oplossing eruitzien? |
| Inhoud | Domeinanalyse + vereistenanalyse | Conceptuele voorstelling van de oplossing: hoe is ze logisch gestructureerd? |
| Verband | Is de basis voor het ontwerp | Moet omgezet kunnen worden in een concrete implementatie |

Analyse bestaat uit twee delen:

- **Domeinanalyse**: het probleem uiteenrafelen en structureren, zodat je het goed genoeg begrijpt om er een systeem voor te bouwen. Het *domein* is het onderwerp van het systeem.
- **Vereistenanalyse**: beschrijven welke functies de software moet hebben en aan welke andere eisen ze moet voldoen.

### De analist als brugfunctie 🎯

**Tussen wie?** Tussen de opdrachtgever/eindgebruikers en de ontwikkelaars (informatici).

**Waarom nodig?** Beide partijen kennen elkaars kennisdomein niet en gebruiken elk hun eigen jargon. Daardoor ontstaat een communicatiekloof:

| Opdrachtgever / gebruiker | Ontwikkelaar |
|---|---|
| Kent het probleem en het bedrijf, maar kan het niet oplossen | Kan het probleem oplossen, maar begrijpt het niet |
| Weet niet goed wat technisch mogelijk is en wat het kost | Kan technische zaken moeilijk uitleggen aan leken |
| Vergeet dat anderen de bedrijfstermen en -procedures niet kennen | Focust op techniek en vergeet dat informatica geen doel op zich is |

**Wat doet de analist?**

- Behoeften achterhalen en vertalen naar exacte technische specificaties.
- Bewaken dat opdrachtgever en eindgebruiker centraal blijven staan.
- Het management (mogelijke derde partij, de financier) informatie geven om het project te controleren.

### Nadelen van teksten, belang van modellen

Een **model** is een vereenvoudiging van de realiteit vanuit een bepaald perspectief.

| Nadelen van teksten | Voordelen van modellen |
|---|---|
| **Niet overzichtelijk**: te veel informatie om in één oogopslag te zien | **Visueel en overzichtelijk** |
| **Vaak dubbelzinnig**: vage termen, synoniemen (klant, cliënt, customer) | **Ondubbelzinnig**: symbolen hebben een vaste definitie |
| **Vaak onvolledig**, en dat merk je moeilijk | **Verbergen irrelevante details**: elk model toont één aspect |
| | **Goed communicatiemiddel** in het team, minder misverstanden |
| | **Ontwerpfouten worden sneller ontdekt** |

Let op: modellen alleen volstaan niet. Je vult ze aan met tekst om het systeem volledig te beschrijven.

### Vaardigheden van een analist

- Analytisch denken (een probleem uiteenrafelen)
- Abstractie maken (hoofdzaken van details onderscheiden)
- Synthetisch denken (resultaten als één geheel zien)
- Communiceren (praten met alle betrokkenen, interviewen, conflicten oplossen)
- Schriftelijk rapporteren
- Presenteren
- Vergaderen
- Kennis van en interesse voor recente IT en trends

## 1.2 Belang van systeemanalyse

### Kenmerken van een goed informatiesysteem (in volgorde van belang)

1. **Bruikbaar**: het heeft nut voor de gebruiker.
2. **Betrouwbaar**: niet te veel fouten, correcte resultaten.
3. **Gebruiksvriendelijk**: gemakkelijk te bedienen en te begrijpen.
4. **Onderhoudbaar**: onderhoud kan snel en goedkoop.
5. **Flexibel**: aanpasbaar aan nieuwe behoeften, overdraagbaar naar andere platformen, integreerbaar.
6. **Efficiënt**: de kosten zijn in verhouding tot kwaliteit en voordeel.

### Waarom is analyse belangrijk?

Vroeger werkte men met *trial and error*. Dat bleek niet effectief. Een goede analyse en een goed ontwerp verhogen de kans op succes sterk, om drie redenen:

1. **De klant stuurt de ontwikkeling, niet de technologie.** Een systeem slaagt alleen als het aan de behoeften voldoet, en die moeten dus precies vastliggen.
2. **Software is complexer geworden** (netwerken, internet, cloud, veiligheid, teams met veel specialisten). Een gestructureerde aanpak in beheersbare stappen is nodig.
3. **De kosten zijn groter geworden.** Loonkost weegt zwaarder dan hardware. Analyse maakt ontwikkelen doelmatiger en het systeem beter onderhoudbaar. Ook slecht werkende software kost geld.

Extra argument: 50 tot 80% van de totale kost van een applicatie gaat naar onderhoud en aanpassing.

## 1.3 De fasen in softwareontwikkeling

- **Mijlpaaldocument (milestone report)**: rapport na elke fase, met de resultaten van die fase en een vooruitblik op de volgende. Het management volgt er de voortgang mee op en beslist: doorgaan, bijsturen of annuleren.
- **Software Development Life Cycle (SDLC)**: de Engelse term voor het volledige ontwikkelingsproces van software. Een *procesmodel* (waterval, Scrum, ...) beschrijft in welke fasen dat verloopt en welke taken in elke fase gebeuren.

## 1.4 Het watervalmodel ✏️

De fasen volgen elkaar strikt op. Een afgelopen fase wordt niet meer hernomen of aangepast, zoals water dat van een helling stroomt.

```text
┌───────────────┐
│ Vooronderzoek │
└───────┬───────┘
        └──►┌─────────────┐
            │ Analysefase │
            └──────┬──────┘
                   └──►┌─────────────┐
                       │ Ontwerpfase │
                       └──────┬──────┘
                              └──►┌────────────────┐
                                  │ Realisatiefase │
                                  └───────┬────────┘
┌────────────────┐                        └──►┌────────────────┐
│ Onderhoudsfase │                            │ Integratiefase │
└────────────────┘                            └────────────────┘
```

In de cursus staat de onderhoudsfase los van de rest, zonder pijl.

| Fase | Wat gebeurt er? |
|---|---|
| **Vooronderzoek** | Haalbaarheidsstudie: huidige werking, globale wensen, randvoorwaarden, mogelijke oplossingen, kosten en baten, globale planning |
| **Analyse (specificatie)** | Beschrijven **WAT** er ontwikkeld wordt: vereisten, structuur van het domein (klassendiagram), bedrijfsgebeurtenissen, bedrijfsregels |
| **Ontwerp** | Beschrijven **HOE**: architectuur, database, gebruikersinterface, modules, veiligheidsplan, programmeer- en integratieplan |
| **Realisatie** | Programmeren, hardware aankopen en configureren, handleidingen uitwerken, modules testen |
| **Integratie** | Componenten samenvoegen, systeemtest en acceptatietest, installatie en ingebruikname bij de klant |
| **Onderhoud** | Aanpassingen om het systeem bruikbaar te houden |

**Waarom is er geen testfase?** Omdat je in *elke* fase moet testen. Testen uitstellen tot alles gecodeerd is, is gevaarlijk.

## 1.5 Iteratieve ontwikkeling: Scrum

- **Iteratie**: periode met een min of meer vaste duur (bv. drie weken) waarin een deel van het ontwikkelwerk gebeurt. Op het einde kijk je of het project op schema zit en of je moet bijsturen.
- **Sprint**: de naam voor een iteratie in Scrum.
- **Daily standup**: kort dagelijks overleg tijdens de sprint over de voortgang.

Scrum is **een** iteratieve methode, maar niet de enige. Andere voorbeelden zijn Kanban en RUP.

**Drie rollen in een scrumteam**: squad (ontwikkelaars), product owner, scrum master. De details staan in [hoofdstuk 6](#64-agile-en-scrum).

## 1.6 Waterval, Scrum en de relatie met de opdrachtgever

| | Scrumstijl | Watervalstijl |
|---|---|---|
| Basis | **Vertrouwen** | **Duidelijke afspraken vooraf** |
| Resultaat | Ontstaat tijdens het werk, ligt vooraf niet vast | Wat, hoelang en hoeveel liggen bij het begin vast |
| Rol opdrachtgever | Geeft de ontwikkelaars een soort volmacht | Weet precies wat te verwachten |
| Duur en kost | Vooraf niet gekend | Vooraf afgesproken |
| Documentatie | Weinig aandacht | Veel aandacht, eventueel volgens een kwaliteitssysteem (bv. ITIL) |

**Besluit:** laat je keuze mee bepalen door de relatie met de opdrachtgever. Veel vertrouwen: eerder Scrum. Nood aan zekerheid: eerder waterval. In de praktijk gebruikt men vaak een mengvorm: iteraties met vooraf vastgestelde doelen en veel aandacht voor documentatie.

---

# Hoofdstuk 3. Vooronderzoek

## 3.1 Doel van het vooronderzoek

**Doel (tweeledig):**

1. een globaal inzicht krijgen in de **wensen van de klant**;
2. zicht krijgen op de **haalbaarheid** van het project.

Het is in essentie een haalbaarheidsstudie (*feasibility study*).

**Waarom nodig?** Software ontwikkelen is duur, en de analysefase alleen al kost veel tijd. Je wil nutteloze kosten vermijden.

**Wanneer nodig?** Vóór de analysefase, als er twijfel is over de haalbaarheid of wenselijkheid. Is er geen twijfel, dan is het niet nodig. Het is beknopt en duurt hoogstens enkele dagen.

**Welke beslissing moet het management erna kunnen nemen?**

- het systeem **zelf realiseren** (de analyse mag starten);
- **uitbesteden** (bestaand pakket of extern softwarebureau);
- **uitstellen of afgelasten**.

**Stappen:**

1. Informatie verzamelen over de **huidige situatie**.
2. **Doel en beperkingen** van het project uitzoeken.
3. Globaal beeld van de **oplossingsalternatieven** krijgen en kiezen.
4. **Haalbaarheid evalueren** van de gekozen oplossing: baten, kosten, risico's, planning, personeel.

**Mijlpaaldocument:** het *rapport vooronderzoek*. Daarna volgt een formele beslissing of het project verdergaat.

## 3.2 Analyse van de huidige situatie

**Waarom noodzakelijk?** Achter een concrete vraag naar software zit een diepere behoefte, zoals een werkstroom die niet goed loopt of dreigend verlies van marktaandeel. Om de echte oorzaak te vinden en een precieze doelstelling te formuleren, moet je de organisatie en haar context begrijpen.

**Onderdelen:**

1. Analyse van de huidige organisatie
2. Formuleren van de probleemstelling
3. Inzicht krijgen in de huidige workflow

### Analyse van de huidige organisatie

**A. Het bedrijfsbeleid**

| Aspect | Wat? | Belang |
|---|---|---|
| **Strategische doelstellingen** | Hoofddoelen, liefst met meetbare subdoelen (bv. marktaandeel +10%) | Een project dat ze ondersteunt, is zinvoller en maakt meer kans. Zonder bijdrage wordt het waarschijnlijk afgewezen. |
| **Sleutels tot succes** (*critical success factors*) | Basisvoorwaarden om de doelstellingen te halen (bv. hogeschool: docenten die hun vak beheersen) | Een project kan belangrijk zijn omdat het deze voorwaarden garandeert, ook als het niet rechtstreeks aan een doel bijdraagt. |
| **Strategieplannen** | Automatiserings-, organisatie-, personeels-, marketingplan, ... | Ze bepalen de grenzen waarbinnen je kunt werken. Het project mag er niet tegen indruisen. |
| **Andere beperkingen** | Bv. standaarden of architectuur opgelegd door het moederbedrijf | Best van bij het begin gekend. |

**B. De structuur van de organisatie**

- Welke afdelingen zijn er, hoe verhouden ze zich (hiërarchisch, projectgebonden, ...) en hoe verloopt de communicatie?
- **Belang:** zo kun je het *onderzoeksgebied* aanduiden: de afdelingen met problemen en hun raakvlakken met andere afdelingen.

## 3.3 Formuleren van de probleemstelling

**Bedoeling:** vastleggen wat de opdrachtgever verlangt, met de grenzen en beperkingen. Ze bevat:

- **Doel van het project**: de verbetering die men wil bereiken (bv. klantrelaties verbeteren). Dit verschilt van het **projectresultaat**: het systeem dat men verwacht (bv. een CRM-systeem). Voor hetzelfde doel kan een betere oplossing bestaan. Beschrijf dit op hoogstens één A4-kant.
- **Stakeholders**
- **Projectgrenzen**: tijd, budget, personeel, hardware, software, organisatie
- **Beëindigingscriteria**: het minimale resultaat en de criteria voor go/no go
- **Samenstelling van het projectteam**

### Stakeholders 🎯

**Definitie.** Een stakeholder is een persoon of organisatie die het project kan **beïnvloeden**, of er voordeel of nadeel van kan **ondervinden** (bewust of niet).

**Belangrijkste stakeholders:**

- **De opdrachtgever**
- **De gebruikers**: niet altijd dezelfden als de opdrachtgever, en ze willen vaak iets anders
- **Het projectteam / de ontwikkelaars** (de leverancier)
- **Andere**: externe financiers (bv. de overheid), organisaties waarmee informatie wordt uitgewisseld, technologieleveranciers, standaardiseringsorganisaties, de IT-afdeling die de servers onderhoudt, klanten

Bij grote projecten is er een **stuurgroep** die de opdrachtgever bijstaat bij beslissingen en controle.

**Waarom een lijst maken?** Voor het slagen van het project moet je vooraf weten welke partijen het kunnen beïnvloeden. 💡 Vergeet je iemand, dan mis je eisen of krijg je later weerstand.

Voorbeeld (De Likkebaard, maaltijden aan huis): de eigenaar is opdrachtgever; de administratief medewerker, boodschapper, bezorger en chefs zijn gebruikers; de klanten zijn andere stakeholders.

## 3.4 Inzicht krijgen in de huidige workflow

**Waarom belangrijk?**

- Je spoort de **knelpunten** op, en die zijn meestal de aanleiding voor de vraag.
- Je krijgt inzicht in de precieze informatiebehoeften.
- Je kunt het **probleemgebied afbakenen**. Veel projecten stranden door een onduidelijke scope.

Een workflowanalyse kan ook tonen dat een reorganisatie efficiënter is dan nieuwe software.

**Stappen in een workflowanalyse:**

1. **Huidige toestand (IST) in kaart brengen**: welke acties, door wie, in welke volgorde, met welke communicatie? Bv. met een activiteitendiagram.
2. **Problemen identificeren**: knelpunten zoals moeilijk beschikbare informatie of tijdrovend werk, en wie erbij betrokken is.
3. Nagaan in hoeverre **organisatorische wijzigingen** de problemen kunnen oplossen.
4. Vaststellen welke knelpunten **automatisering** kan oplossen of verlichten, en zo het **probleemgebied afbakenen**.

IST = huidige situatie. SOLL = gewenste of ideale situatie.

## 3.5 Beschrijving van de behoeften

**Wat?** Een beknopt maar duidelijk overzicht van de basisbehoeften van de klant, op basis van de problemen in de huidige situatie. Hulpmiddelen:

- een tabel met de W-vragen;
- een use-casesdiagram met de belangrijkste use-cases;
- een workflowmodel van de SOLL-situatie.

| Wat | Wie | Waar | Wanneer | Waarom |
|---|---|---|---|---|
| Automatische leveringslijst | Bezorger, administratie | Administratie | Dagelijks | Is nu te tijdrovend en niet gesorteerd per straat |

**Waarom zo beknopt?** De gedetailleerde vereistenanalyse hoort in de analysefase. Hier wil je alleen de haalbaarheid beoordelen. Het is nog niet zeker dat het project doorgaat, dus te veel detail kan een nutteloze kost zijn.

## 3.6 Korte beschrijving van de oplossingsalternatieven

**Wat?** Nagaan welke oplossingen aan de basisbehoeften voldoen, en per alternatief beschrijven:

- benodigde **software** (zelf ontwikkelen, pakket kopen, basissoftware);
- benodigde **infrastructuur** (computers, netwerk, cloud);
- **organisatorische veranderingen**;
- **economische haalbaarheid** (kosten en baten);
- **technische haalbaarheid**;
- **planning**.

**Belang:**

- Het management kan zich een oordeel vormen en het beste alternatief kiezen.
- De oplossing die de opdrachtgever in gedachten heeft, is niet altijd de beste of haalbaar.
- Vaak bestaat er al een oplossing op de markt, zodat je niets nieuws moet ontwikkelen.

## 3.7 Selectie van de beste oplossing

**Wat?** Het meest wenselijke alternatief kiezen door de alternatieven te vergelijken met selectiecriteria.

**Situering:** na de beschrijving van de alternatieven, vóór de evaluatie van de gekozen oplossing.

**Werkwijze (scoringstabel):**

1. Bepaal de relevante criteria.
2. Splits ze verder op waar mogelijk (bv. eenmalige en terugkerende kosten).
3. Geef elk criterium een **gewicht**, in overleg met de gebruikers. Risico's krijgen een negatief gewicht.
4. Geef elke oplossing per criterium een **score**.
5. Bereken de totaalscore: som van gewicht × score.
6. Kies de hoogste score, en ga na of kleine wijzigingen de keuze veranderen.

**Criteria per stakeholder:**

| Gebruiker | IT-afdeling | Topmanagement |
|---|---|---|
| Betrouwbaarheid | Technische resources voor ontwikkeling | Ondersteuning van de bedrijfsdoelstellingen |
| Gebruiksgemak | Wijzigingen aan de infrastructuur | Kost en terugbetalingsperiode |
| Performantie | Onderhoudbaarheid | Beheersbaarheid |
| Flexibiliteit | Overdraagbaarheid | Steun aan het informatieplan op lange termijn |
| Veiligheid, beschikbaarheid | Past bij de technische langetermijnplannen | Impact op de werking van de organisatie |

## 3.8 Evaluatie van de oplossing

**Wat?** De **gekozen** oplossing uitwerken met planning, kosten, baten en risico's.

**Situering:** laatste inhoudelijke stap. Op basis hiervan beslist de stuurgroep of het project kan starten.

### Globale planning

Bevat minstens een tijdschema per fase, de nodige mankracht en de hulpmiddelen.

**Waarom maar globaal?** De vereisten zijn nog niet in detail gekend. Tijd schatten is moeilijk door de moeilijkheidsgraad van het project en de kennis van de medewerkers. Alleen de eerstvolgende fase kun je preciezer plannen.

*Fulltime arbeid* (mandagen) is niet hetzelfde als *doorlooptijd* (einddatum min begindatum). 32 uur werk duurt 1 week voor één voltijdse persoon, een halve week voor twee personen, en twee weken voor één halftijdse.

### Kosten-batenanalyse (een raming)

- **Kosten:** eenmalig (ontwikkeling, installatie, opleiding, hardware) en terugkerend (licenties, onderhoud, energie, personeel).
- **Baten:** eenmalige opbrengsten (verkoop van oud materiaal), besparingen (minder administratief werk), niet-kwantificeerbare baten (betere informatie, betere service).

### Risicoanalyse

**Omvang van een risico = kans × schade.** Concentreer je op risico's met een grote kans, grote schade of beide. Beschrijf per ernstig risico het risico zelf, het belang ervan en een strategie.

**De vier risicobeheersingsstrategieën** (voorbeeld: risico's van een nieuwe technologie)

| Strategie | Betekenis | Voorbeeld |
|---|---|---|
| **Afwenden** | Zorgen dat het risico niet optreedt of het project niet raakt | Alleen technologie gebruiken waar je ervaring mee hebt |
| **Overdragen** | Iemand anders draagt het risico | Uitbesteden aan een consultant, of een verzekering nemen |
| **Beperken** | De kans of de schade verkleinen | De ontwikkelaars een opleiding laten volgen |
| **Aanvaarden** | Het risico is onvermijdbaar, of maatregelen zijn te duur | *Passief*: niets doen en hopen. *Actief*: een noodplan klaar hebben |

**Voorbeelden van risico's per fase** (💡 de verdeling over de fasen is eigen werk; de soorten risico's komen uit de cursus)

| Fase | Voorbeeld | Soort |
|---|---|---|
| Vooronderzoek | Kosten of duur worden te laag ingeschat | Kost- / planningsrisico |
| Analyse | Slechte of onvolledige specificaties | Technisch risico |
| Ontwerp | Fout ontwerp, slechte algoritmes | Technisch risico |
| Realisatie | Medewerkers vallen weg, werk loopt uit | Planningsrisico |
| Integratie | Gebruikers aanvaarden de software niet, gegevens overzetten loopt fout | Invoeringsrisico |
| Onderhoud / gebruik | Hacking, stroom- of netwerkuitval, te hoge werklast | Uitbatingsrisico |

## 3.9 Verificatie van het vooronderzoek

**SQA = Software Quality Assurance.** Een SQA-team is een **onafhankelijk** team dat de kwaliteit van projecten controleert en zelf niet meewerkt aan de ontwikkeling. Kwaliteit controleer je in elke fase, niet pas op het einde.

In het vooronderzoek is er nog geen programma om uit te voeren. Bruikbare technieken zijn:

- **Walkthrough**: een kleine groep (4 tot 6 personen, max. 2 uur) overloopt een document om fouten te **vinden**, niet om ze te verbeteren. Weinig formeel.
- **Inspectie**: formeler en uitgebreider, in vijf stappen: overzicht, voorbereiding, inspectie, herziening, follow-up.
- **Rapid prototyping**: snel een voorlopige versie maken om wensen of beslissingen te toetsen.

## 3.10 Technieken om informatie te vergaren

| Techniek | Wat? | Voordeel | Nadeel |
|---|---|---|---|
| **Gestructureerd interview** | Vooraf opgestelde gesloten vragen overlopen | Snel basisgegevens verzamelen, 💡 antwoorden goed vergelijkbaar | Levert vaak minder nuttige info op, 💡 geen ruimte voor onverwachte problemen |
| **Ongestructureerd interview** | Informeel gesprek vanuit enkele basisvragen, daarna een rapport | Meer en nuttigere informatie, ergernissen komen boven | 💡 Tijdrovend, moeilijker te verwerken |
| **Enquête** | Schriftelijke vragenlijst | Geschikt voor grote organisaties | Minder goed dan een ongestructureerd gesprek, 💡 je kunt niet doorvragen |
| **Observatie** | Het werk bekijken, zelf of met een camera | Je ziet de echte manier van werken en de problemen zelf | Mensen kunnen zich bedreigd voelen (privacy); vooraf informeren is verplicht |
| **Scenario's** | Stap voor stap een situatie overlopen met gebruikers | Je spreekt de taal van de gebruiker | 💡 Vraagt voorbereiding: eerst interviews of observaties nodig |
| **Rapid prototyping** | Snel (*quick and dirty*) een deel van de applicatie maken | Misverstanden en ontbrekende functies worden vroeg ontdekt | Verleiding om het prototype als eindproduct te gebruiken; gebruikers denken dat het bijna af is |

## 3.11 Activiteitendiagrammen ✏️

**Wat?** Een UML-diagram dat de opeenvolging van acties in een activiteit beschrijft.

**Waarvoor, en in welke fase?**

| Fase | Gebruik |
|---|---|
| Vooronderzoek | De **workflow** van een bedrijf modelleren |
| Analyse | De uitvoering van een complexe **use-case** tonen |
| Ontwerp | Een **manuele procedure** ontwerpen (bv. noodinterventie) |
| Realisatie | De **programmastructuur** van een operatie tonen (flowchart) |

### Notatie

| Element | Symbool | Regels |
|---|---|---|
| **Startmarkering** | Zwart bolletje ● | Hier vertrekt de eerste stroom |
| **Stopmarkering** | Zwart bolletje met cirkel ◉ | Er mogen er meerdere zijn |
| **Actie** | Rechthoek met **ronde** hoeken | De naam bevat een werkwoord |
| **Object** | Gewone rechthoek | Optioneel. Toestand tussen vierkante haken: `verlofkaart [ingevuld]` |
| **Stroom** (flow) | Pijl | *Control flow* tussen acties, *data flow* van of naar een object |
| **Beslissingsruit** | Kleine ruit **zonder tekst** | 1 stroom in, 2 of meer uit. Precies één wordt gevolgd. Bij elke uitgaande stroom een **guard**: `[voorwaarde]`, eventueel `[else]` |
| **Merge node** | Ook een ruit | 2 of meer stromen in, 1 uit |
| **Fork** | Dikke balk | 1 in, 2 of meer uit: start van parallelle acties |
| **Join** | Dikke balk | 2 of meer in, 1 uit: gaat pas verder als **alle** acties klaar zijn |
| **Zwembanen** (swimlanes) | Kolommen of rijen met een naam | Groepeert acties, bv. per uitvoerder. Aanbevolen bij een workflow |

### Voorbeeld met beslissing en merge (💡 op basis van de use-case Reserveren)

```text
                 ●
                 ▼
         ( Hotel selecteren )
                 ▼
     ( Reservatiegegevens invoeren )
                 ▼
     ( Beschikbaarheid controleren )
                 ▼
                 ◇ ──[geen kamer vrij]──► ◉
                 │
            [kamer vrij]
                 ▼
      ( Klantgegevens invoeren )
                 ▼
                 ◇ ──[klant bestaat niet]──► ( Klant creëren )
                 │                                  │
          [klant bestaat]                           │
                 ▼                                  │
           (merge) ◇ ◄──────────────────────────────┘
                 ▼
           ( Reserveren )
                 ▼
                 ◉
```

### Voorbeeld met fork en join (wortelkwaliteit)

```text
                       ●
                       ▼
            ( Primaire beeldanalyse )
                       ▼
            ═══════════════════════          fork
               ▼               ▼
     ( Kleur analyseren )  ( Vorm analyseren )
               ▼               ▼
            ═══════════════════════          join
                       ▼
         ( Kwaliteitscategorie bepalen )
                       ▼
                       ◉
```

### Veelgemaakte fouten

- Tekst in de ruit zetten. De beslissing hoort in de actie **ervoor**.
- Guards vergeten bij de uitgaande stromen.
- Een ruit gebruiken voor parallelle acties (dat is een fork), of een balk voor een keuze.
- Een fork zonder bijhorende join tekenen.

## 3.12 Samenvatting: het rapport vooronderzoek

1. **Analyse van de huidige situatie**
   - huidige organisatie (bedrijfsbeleid en structuur)
   - probleemstelling
   - huidige manier van werken, met knelpunten en afbakening van het probleemgebied
2. **Beschrijving van de behoeften** (beknopt maar duidelijk)
3. **Voorstel van een oplossing**
   - korte beschrijving van de alternatieven
   - selectie van de beste oplossing, met argumentatie
4. **Evaluatie van de oplossing**: globale planning, kosten-batenanalyse, risicoanalyse

Daarna beslist het management: doorgaan, annuleren, of het vooronderzoek opnieuw uitvoeren omdat de informatie onjuist of onvolledig is.

---

# Hoofdstuk 4. Analyse- of specificatiefase

**Situering.** In deze fase ga je in detail na **wat** er ontwikkeld moet worden, nog niet hoe. Taken: de vereisten analyseren, het probleemdomein modelleren (statische structuur, business events, bedrijfsregels), en planning en kostenschatting verfijnen.

## 4.1 Conceptuele lagen 🎯 ✏️

```text
WORKFLOWLAAG
  ● ──► (Actie 1) ──► (Actie 2) ──► (Actie 3) ──► (Actie 4) ──► ◉
            │                             │
            │               ┌─────────────┴────┐
══════════════════════════════════════════════════════════════════════════════
FUNCTIELAAG ▼               ▼                  ▼
       (Functie A)     (Functie B)        (Functie C)       (Functie D)
            │               │                  │                 │
            │       ┌───────┴────┐         ┌───┴──────────┐      │
══════════════════════════════════════════════════════════════════════════════
EVENTLAAG   ▼       ▼            ▼         ▼              ▼      ▼
          [  Event 1  ]     [ Event 2 ][ Event 3 ]     [  Event 4  ]
                │                │          │                │
                │       ┌────────┘       ┌──┴─────────┐      │
══════════════════════════════════════════════════════════════════════════════
DOMEINLAAG      ▼       ▼                │            ▼      ▼
              [  Object X  ]─────────────┼──────────[  Object Y  ]
                    │                    ▼
                    └──────────────[  Object Z  ]
```

Zo lees je het: acties in de workflow gebruiken functies, functies voeren events uit, en events wijzigen objecten. Actie 2 en 4 gebruiken geen functie: niet alle werk gebeurt met het systeem.

| Laag | Wat zit erin? | Analysetaak | Model |
|---|---|---|---|
| **Workflowlaag** | De activiteiten (bedrijfsprocessen) in de omgeving van het systeem | Workflowanalyse | Activiteitendiagram |
| **Functielaag** | De functionaliteiten die het systeem aanbiedt om de workflow te ondersteunen | Analyse van de functionele vereisten | Use-casesdiagram en -beschrijvingen |
| **Eventlaag** | De bedrijfsgebeurtenissen: atomaire wijzigingen aan domeinobjecten | Analyse van de dynamische systeemstructuur | Object Event Table, pre- en postcondities |
| **Domeinlaag** | De objecten uit de omgeving van het systeem en hun samenhang | Analyse van de statische systeemstructuur | Klassendiagram (domeinmodel), klasseninvarianten |

**Belangrijke begrippen**

- **Inputfunctie**: start events en wijzigt objecten (bv. bestelling toevoegen).
- **Outputfunctie**: raadpleegt alleen en veroorzaakt geen events (bv. rekening afdrukken).
- **Functie of event?** Een functie is een taak die je *met het systeem* uitvoert en kan meerdere events veroorzaken. Een event is één ondeelbare wijziging en bestaat ook zonder informatiesysteem.
- **Bedrijfsregels**: beperkingen op objecten, processen en gebeurtenissen (bv. "elk menu heeft een unieke naam").

**Voorbeeld: een student inschrijven**

| Laag | Voorbeeld |
|---|---|
| Workflow | Gegevens noteren, inschrijven, blad afdrukken, laten ondertekenen, map meegeven |
| Functie | Student inschrijven, inschrijvingsblad afdrukken |
| Event | creërenStudent, creërenInschrijving |
| Domein | Student, Inschrijving, Opleiding |

Het domein is vrij stabiel, de workflow verandert vaak. Een systeem dat de domeinstructuur in zijn kern draagt, is daarom beter aanpasbaar.

## 4.2 Statische systeemstructuur: het domeinmodel

**Definitie.** Een domeinmodel is een model van de statische structuur van het probleemdomein: de **domeinklassen**, hun **attributen** en hun onderlinge **associaties**. Je tekent het als een UML-klassendiagram.

**Situering:** het beschrijft de **domeinlaag**, de onderste conceptuele laag.

### Niveaus van een klassendiagram

| Niveau | Inhoud |
|---|---|
| **Analyse** (conceptueel) | Domeinklassen, attributen en associaties. **Hier zitten we in dit hoofdstuk.** |
| **Ontwerp** | Hoe we de applicatie realiseren: klassen uit alle lagen, richting van associaties, operaties met parameters en returntype |
| **Implementatie** | Hoe de applicatie gerealiseerd *is*, vaak via reverse engineering uit de code |

Een klasse in een domeinmodel stelt een ding of idee voor, geen stuk code. **Een klassendiagram is ook geen databasediagram**: geen primary keys en geen foreign keys.

### UML-notatie ✏️

```text
┌──────────────────────────┐                      ┌──────────────────────┐
│          Klant           │ 1                0..*│      Bestelling      │
├──────────────────────────┤──────────────────────├──────────────────────┤
│ naam : String            │     plaatst >        │ datum : Date         │
│ telefoon : String [0..1] │                      │ aantal : Integer     │
└──────────────────────────┘                      └──────────────────────┘
```

- **Klasse**: rechthoek met twee vakken (naam en attributen). Naam met **hoofdletter**, zelfstandig naamwoord in het **enkelvoud**.
- **Attribuut**: begint met een kleine letter, dan camelCase, dan `: datatype`. Bv. `rekeningEigenaar : String`.
- **Datatypes**: Integer, Float, Money, String, Text, Boolean, Date, Time, of een eigen type. Altijd onafhankelijk van een programmeertaal.
- **Multipliciteit van een attribuut**: `voornamen : String [1..*]`, optioneel is `[0..1]`.
- **Associatie**: volle lijn tussen twee klassen ("heeft een").
- **Naam en rollen** bij een associatie: alleen als het nodig is voor een goed begrip.

**Multipliciteiten** teken je altijd, aan **beide** kanten:

| Notatie | Betekenis |
|---|---|
| `1` of `1..1` | precies één |
| `0..1` | nul of één |
| `*` of `0..*` | nul of meer |
| `1..*` | één of meer |
| `2..6` | twee tot zes |

Leesregel: het getal bij klasse B zegt met hoeveel objecten van B **één** object van A verbonden is. Hierboven: één klant heeft 0 of meer bestellingen, één bestelling hoort bij precies 1 klant.

### Stereotypes en enumeraties

Een **stereotype** is tekst tussen `<< >>` die de lezer bijkomende informatie geeft: dit symbool betekent iets anders dan je op het eerste zicht denkt. Bv. `<<abstract>>`, `<<enumeration>>`.

Een **enumeration** gebruik je voor een attribuut met een beperkte, vaste lijst van waarden:

```text
┌───────────────────┐      ┌────────────────────────────────────┐
│  <<enumeration>>  │      │               Recept               │
│    Complexiteit   │      ├────────────────────────────────────┤
├───────────────────┤      │ beschrijving : Text                │
│ Hoog              │      │ complexiteitsfactor : Complexiteit │
│ Medium            │      └────────────────────────────────────┘
│ Laag              │
└───────────────────┘
```

Teken **geen lijn** tussen de enumeratie en de klasse die ze gebruikt. De enumeratie is gewoon het datatype van het attribuut.

### Bestaansafhankelijkheid (Merode) ✏️

**Definitie.** Klasse P is bestaansafhankelijk van klasse Q als het leven van elk object p ingebed is in het leven van **precies één en altijd hetzelfde** object q.

Er zijn dus twee voorwaarden:

1. de multipliciteit aan de kant van Q is **1**;
2. p verandert zijn hele leven **nooit** van q.

Voorbeeld: Bestelling is bestaansafhankelijk van Klant. De klasse aan de "veel"-kant is meestal de afhankelijke klasse.

**Merode-regel: elke associatie in het domeinmodel moet een bestaansafhankelijkheid zijn.** Is dat niet zo, dan voeg je een **tussenklasse** toe. Dat doe je in twee gevallen:

**Geval 1: veel-op-veel**

```text
FOUT:   Menu ──*────────────*── Schotel

GOED:   Menu ──1────────1..*── MenuSchotel ──0..*────────1── Schotel
```

MenuSchotel is bestaansafhankelijk van Menu én van Schotel. Gegevens over de relatie zelf (zoals de hoeveelheid van een ingrediënt in een schotel) worden attributen van de tussenklasse.

**Geval 2: de relatie kan veranderen in de tijd**

```text
FOUT:   Student ──*────────1── Klas            (student kan van klas veranderen)

GOED:   Student ──1────────1── KlasToewijzing ──*────────1── Klas
```

Verandert de student van klas, dan verdwijnt de oude KlasToewijzing en komt er een nieuwe.

### Generalisatie / specialisatie

- "Is een"-relatie, getekend als een **holle pijl die naar de superklasse wijst**. Subklassen erven de attributen.
- `<<abstract>>` boven de naam: van de superklasse zelf bestaan geen objecten.
- **Twee waarschuwingen:**
  1. Een object behoort tot **één** klasse, niet tot twee subklassen.
  2. Een object kan **niet van klasse veranderen**.
- Foutief voorbeeld: Kotstudent en Pendelstudent als subklassen van Student. Een pendelstudent kan op kot gaan en blijft toch dezelfde student.

```text
                 ┌───────────────────┐
                 │       Order       │
                 ├───────────────────┤
                 │ nummer : Integer  │
                 │ datum : Date      │
                 └─────────△─────────┘
              ┌────────────┴────────────┐
┌─────────────┴───────┐      ┌──────────┴─────────────┐
│ TelefonischOrder    │      │ EmailOrder             │
├─────────────────────┤      ├────────────────────────┤
│ telefonist : String │      │ afzenderadres : String │
└─────────────────────┘      └────────────────────────┘
```

### Xor-constraint

Twee associaties sluiten elkaar uit. Teken een streeplijn tussen beide associaties met `{xor}` erbij. Voorbeeld: een exemplaar is ofwel van een boek, ofwel van een tijdschrift.

```text
  Boek ──1───────────*──┐
              ┊         │
            {xor}   Exemplaar
              ┊         │
  Tijdschrift ──1────*──┘
```

### Aggregatie en compositie

Beide zijn bijzondere associaties tussen een **geheel** en zijn **onderdelen**.

| | Aggregatie | Compositie |
|---|---|---|
| Betekenis | Geheel-deelrelatie | Sterke aggregatie: het geheel is **eigenaar** van de delen. Verdwijnt het geheel, dan ook de delen. |
| Symbool | **Open** ruit ◇ aan de kant van het geheel | **Gevulde** ruit ◆ aan de kant van het geheel |
| Voorbeeld | Gezin en gezinsleden | Schaakbord en zijn vlakken |

In een domeinmodel hoef je ze niet te gebruiken. Bij twijfel is een gewone associatie altijd correct.

### Klasseninvarianten ✏️

**Definitie.** Een klasseninvariant is een uitspraak die **altijd waar** is voor **elk** object van de klasse. Precies Nederlands volstaat, OCL is niet nodig.

- Verplicht: "Elke bestelling heeft een datum" (`datum <> null`).
- Bereik: "Het aantal is groter dan 0."
- Vergelijking: "De einddatum valt later dan de begindatum."
- Uniciteit: "Het studentennummer is uniek."

Je noteert ze tussen accolades bij het attribuut, in een note, of als tekst in bijlage.

### Stappenplan voor een domeinmodel op het examen

1. **Onderstreep de zelfstandige naamwoorden.** Dat zijn je kandidaat-klassen.
2. **Schrap** wat geen klasse is:
   - synoniemen en vage woorden;
   - metataal ("systeem", "gegevens");
   - attributen (een kenmerk zonder eigen eigenschappen);
   - het bedrijf zelf, als het er maar één is;
   - informatiedragers ("bestelformulier");
   - personen die alleen handelingen uitvoeren en van wie je niets bijhoudt;
   - gebeurtenissen, **tenzij** ze eigen attributen of associaties hebben (zoals een reservatie).
3. **Zoek de werkwoorden** tussen de klassen ("klant *plaatst* bestelling"). Dat zijn de associaties.
4. Voeg **attributen met datatypes** toe. Gebruik de woorden van de opdrachtgever.
5. Zet **multipliciteiten** aan beide kanten.
6. **Controleer elke associatie**: staat er aan één kant een 1, en blijft dat object altijd hetzelfde? Zo niet: tussenklasse.
7. Overweeg enumeraties, Xor en (voorzichtig) generalisatie.
8. **Laat weg**: verwijssleutels, operaties, GUI- en databaseklassen, afgeleide associaties. Neem alleen identifiers op die in de realiteit bestaan (bv. studentennummer).

## 4.3 Vaststellen van de vereisten

### Doelstellingen van de vereistenanalyse

- **Duidelijke overeenstemming** bereiken tussen opdrachtgever en uitvoerder over het te ontwikkelen systeem.
- De **scope** vastleggen, zodat duidelijk is wanneer het project af is.
- **Fouten en vaagheden vroeg ontdekken.** Hoe later je een fout corrigeert, hoe duurder.

Het proces heeft drie fasen: analyse, specificatie en validering van de vereisten.

### Waarom is vereistenanalyse zo moeilijk?

- Betrokkenen weten vaak **niet precies wat ze willen**.
- Ze beseffen de **kosten** niet en hebben onrealistische verwachtingen.
- Ze gebruiken **eigen termen** en veronderstellen impliciete kennis.
- Verschillende betrokkenen hebben **verschillende, soms tegenstrijdige** eisen.
- Er kan een **verborgen agenda** meespelen.
- Vereisten **veranderen** tijdens het project.

### Functionele en niet-functionele vereisten 🎯

| | Functioneel | Niet-functioneel |
|---|---|---|
| Wat? | Diensten of functies die het systeem moet leveren: **wat het systeem doet** | Beperkingen en eigenschappen waaraan het systeem moet voldoen |
| Voorstelling | Elke functionele vereiste is een **use-case** | Lijst met **meetbare** eisen |
| Voorbeeld | "Een klant kan een kamer reserveren." | "Een eenvoudige zoekopdracht geeft binnen 2 seconden resultaat." |

**Drie types niet-functionele vereisten:**

1. **Productvereisten**: performantie, gebruikersinterface, betrouwbaarheid, overdraagbaarheid (platformen, browsers), hardware, security, beschikbaarheid.
2. **Organisatorische vereisten**: te volgen procesmodel, standaarden, programmeertaal, opleidingsniveau van de beheerders.
3. **Externe vereisten**: wetgeving, ethiek, noden van andere systemen.

### Vereisten goed formuleren ✏️

- **Functioneel**: "De [actor] kan [actie] [object]", bv. "De bediende kan een overzicht van de vrije kamers bekijken."
- Schrijf duidelijk en volledig, zonder "enzovoort" of "...".
- Zet **geen ontwerpbeslissingen** in een vereiste. Niet "de gebruiker klikt op de knop", wel "de gebruiker bevestigt".
- Formuleer **één vereiste per keer**. "Producten beheren" is te vaag; splits in toevoegen, wijzigen en schrappen.
- **Niet-functioneel**: maak het **meetbaar**, anders kun je het niet testen.

| Te vaag | Meetbaar |
|---|---|
| "Het product moet gebruiksvriendelijk zijn." | "Een gebruiker met basiskennis tekstverwerking gebruikt de basisfuncties vlot na 10 minuten verkennen, zonder opleiding." |
| "De responstijd moet optimaal zijn." | "Een complexe zoekopdracht geeft na maximaal 8 seconden resultaat." |

### Use-cases in het kort

Het leerstofoverzicht noemt use-cases alleen in de titel van dit onderdeel, zonder apart leerdoel. Ken wel de basis:

- Een **use-case** stelt één functionele vereiste voor. Hij wordt gestart door een actor, levert die actor een waarneembaar resultaat en is compleet.
- Een **actor** is een rol (mens of ander systeem) die in interactie is met het systeem.
- **Tekenen**: het systeem is een rechthoek, use-cases zijn ellipsen erbinnen, actors zijn poppetjes erbuiten.
- Je beschrijft het systeem als een *black box*: wat het doet, niet hoe.

### Prioriteiten en MoSCoW 🎯

**Waarom prioriteiten geven?**

- Meestal zijn er **meer eisen dan het budget toelaat**. Prioriteiten bepalen wat eerst gerealiseerd wordt.
- Als eisen **wijzigen** tijdens de ontwikkeling, helpen ze om de **scope te herdefiniëren**.
- Komt de deadline in gevaar, dan kun je gemakkelijker **onderhandelen** over wat uitgesteld wordt.
- Alternatieven zijn meestal slechter: extra personeel moet ingewerkt worden, en minder kwaliteit of schuivende deadlines zetten je op een hellend vlak.

| MoSCoW | Betekenis |
|---|---|
| **M**ust have | Fundamenteel: zonder deze eis is het systeem nutteloos |
| **S**hould have | Verhoogt de waarde aanzienlijk, maar het systeem is bruikbaar zonder |
| **C**ould have | Beperkte waarde, kan zonder problemen weg |
| **W**ant to have but will not have this time round | Waardevol, maar kan wachten tot er tijd over is of tot een volgend project |

**Bij een nieuwe eis:** komt er een *must have* bij, dan schuift een andere *must have* naar een lagere categorie. Zo groeit het project niet ongemerkt.

---

# Hoofdstuk 6. Realisatiefase

## 6.1 De watervalaanpak ✏️

Alle activiteiten gebeuren in volgorde. Pas op het einde is er een afgewerkt product. Het schema staat bij 1.4 en moet je kunnen tekenen.

| Voordelen | Nadelen |
|---|---|
| Duidelijke aandacht voor analyse en ontwerp | **Het resultaat is pas op het einde zichtbaar**, als bijsturen te laat is (belangrijkste nadeel) |
| Duidelijk procesmodel met goed gedefinieerde mijlpalen | Te weinig communicatie tussen de teams ("over de muur gooien") |
| | Te veel aandacht voor te uitgebreide mijlpaalrapporten |
| | Moeilijk als de specificaties vooraf niet duidelijk zijn |

De nadelen wegen zwaarder. Een zuivere watervalaanpak wordt daarom bijna nooit gebruikt.

## 6.2 Het V-model ✏️

Variant van het watervalmodel: de fasen volgen elkaar ook op, maar er zijn er meer, en elke analyse- of ontwerpactiviteit heeft een bijhorende testactiviteit.

```text
( Gebruikersbehoefte )                              ( Gebruik en exploitatie )
          ▼                                                    ▲
   [ Analysefase ] ◄────────────────────────────────► [ Acceptatietest ]
             ▼                                              ▲
   [ Architectuurontwerp ] ◄────────────────────► [ Systeemtest ]
                ▼                                      ▲
         [ Detailontwerp ] ◄──────────────► [ Integratietesten ]
                   ▼                             ▲
          [ Moduleontwerp ] ◄────────► [ Unit-/moduletesten ]
                         ▼               ▲
                         └─► [ Coderen ] ┘
```

**Hoe verloopt het?** Je begint linksboven bij de gebruikersbehoefte, daalt links af via analyse en ontwerp tot het coderen, en gaat rechts weer omhoog via de testen tot het gebruik. De horizontale pijlen tonen welke test bij welke activiteit hoort:

| Test | Controleert of ... | Test van |
|---|---|---|
| **Unit-/moduletest** | elke module op zich correct werkt | Moduleontwerp |
| **Integratietest** | modules correct samenwerken | Detailontwerp |
| **Systeemtest** | het systeem werkt volgens de specificaties | Architectuurontwerp |
| **Acceptatietest** | het systeem voldoet aan de wensen van de gebruiker | Analyse |

Je kunt elke test al ontwerpen en plannen **tijdens** de bijhorende activiteit links.

**Voor- en nadelen:** volgens de cursus dezelfde als bij de watervalaanpak.

**Geschikt als:**

1. er strikte contractuele eisen zijn (lucht- en ruimtevaart, energie, medische zorg);
2. de requirements niet zullen veranderen;
3. de technologieën stabiel en bekend zijn;
4. alles in één keer opgeleverd moet worden.

> Let op: in de cursusfiguur wijst de pijl bij "Gebruik en exploitatie" naar beneden. Volgens de cursustekst eindigt het proces daar, dus hier wijst de pijl naar boven.

## 6.3 De iteratieve aanpak

**Wat?** Het project verloopt in iteraties met een vaste duur. Elke iteratie bevat wat analyse, ontwerp, realisatie en integratie, en levert liefst iets werkends op. De opdrachtgever geeft na elke iteratie feedback, en de functionaliteit groeit tot het systeem af is.

**Verschil met waterval:**

| | Waterval | Iteratief |
|---|---|---|
| Indeling | **Fasen**: eindigen als de taak klaar is | **Iteraties**: eindigen na een vast aantal dagen |
| Activiteiten | Eén soort per fase | Alle soorten in elke iteratie |
| Vereisten | Volledig vast bij het begin | Hoeven nog niet volledig vast te staan |
| Feedback | Op het einde | Na elke iteratie |

Ook hier leg je bij het begin de grote lijnen vast: het doel, de voornaamste use-cases, een eerste domeinmodel en de basisarchitectuur.

**Voordelen** 🎯

- De klant ziet telkens een **werkende versie**, zodat **specificatiefouten vroeg** ontdekt en verbeterd worden.
- Feedback geven op een werkend programma is **gemakkelijker** dan op analysedocumenten.
- **Nieuwe vereisten** komen sneller aan het licht.
- Het is **motiverender** voor het team door de regelmatige positieve feedback.

**Gevaren**

- **Te snel beginnen coderen**, zonder grondige analyse en ontwerp.
- **Iteraties lopen uit de hand**: de opdrachtgever stelt steeds nieuwe eisen, waardoor duur en kosten toenemen. Bewaak de basisovereenkomst.

**Hoe verloopt één iteratie?**

1. **Selecteer** de volgende feature of use-case.
2. Maak een grondige **analyse**.
3. Maak een **detailontwerp**.
4. **Codeer en test**.
5. **Integreer** de module in de bestaande applicatie en test grondig.
6. Laat de klant het resultaat **evalueren**.

Daarna evalueer je de iteratie en plan je de volgende. Dreigt de iteratie uit te lopen, dan schuif je liever werk door dan de iteratie te verlengen.

**Feature-driven of use-case driven**

| | Feature-driven | Use-case driven |
|---|---|---|
| Omvang | Heel kleine stapjes | Grotere gehelen, meer in de diepte |
| Keuze | Features uit een lijst (bv. "lijst exporteren naar pdf") | Eén of meer use-cases (bv. "bestelling plaatsen") |
| Kenmerk | 💡 Snel zichtbare kleine verbeteringen | Erg gebruikersgericht: de gebruiker kan na de iteratie een nieuwe **taak** uitvoeren |

**Volgorde:** *hoogste prioriteit eerst* (snel nuttig) of *moeilijkste eerst* (risico's vroeg weg).

## 6.4 Agile en Scrum

### Het Agile Manifesto

In 2001 opgesteld door 17 softwareontwikkelaars (de *Agile Alliance*), omdat watervalachtige methodes hen hinderden om goede resultaten te halen. Het vat de essentie van Agile samen in vier waarden:

1. **Mensen en interactie** boven processen en gereedschappen
2. **Werkende software** boven uitgebreide documentatie
3. **Samenwerking met de klant** boven contractonderhandelingen
4. **Reageren op verandering** boven vasthouden aan een plan

Agile is een verzameling ideeën. Scrum is een concrete iteratieve methode die erop gebaseerd is.

### Wanneer is Agile aangewezen?

- De opdrachtgever weet nog **niet exact wat hij wil**.
- Er is **snel een eerste resultaat** gewenst.
- De **vereisten zullen wijzigen**.
- Het team wil **snel kennis delen**.

Minder geschikt als de bedrijfscultuur niet openstaat voor vertrouwen en verandering, de opdrachtgever niemand kan vrijmaken voor feedback, veel documentatie nodig is, of het team weinig ervaring heeft.

### Rollen in een scrumteam 🎯

| Rol | Verantwoordelijkheid |
|---|---|
| **Squad** | De ontwikkelaars. Voeren het programmeerwerk uit. Best een klein team. |
| **Product owner** | **Vertegenwoordigt de opdrachtgever.** Zorgt dat de squad de vereisten kent, beheert de **product backlog** en geeft feedback op het resultaat. |
| **Scrum master** | Ziet toe dat het team volgens de **scrummethode** werkt (standups, plannings, reviews). Houdt zich niet bezig met techniek en is **geen projectmanager**: het team stuurt zichzelf. |

### Onderdelen van een sprint

Een sprint duurt 2 tot 4 weken. Alle sprints duren even lang, en daar wijk je niet van af.

| Onderdeel | Wanneer | Wat | Max. duur |
|---|---|---|---|
| **Sprint planning** | Begin | Het team bepaalt de doelen van de sprint | 2 uur per sprintweek |
| **Daily standup** | Elke dag, vast tijdstip | Elk squadlid: wat deed ik gisteren, wat doe ik vandaag, waar zit ik vast? | 15 minuten |
| **Backlog grooming** | Enkele dagen voor de volgende planning | De product backlog bijwerken | – |
| **Sprint review** | Einde | De squad toont het werkende **resultaat** en krijgt feedback, ook van de opdrachtgever | 1 uur per sprintweek |
| **Sprint retrospective** | Einde | Alleen het scrumteam: de **werkmethode** evalueren en verbeteren | 1 uur per sprintweek |

Niet verwarren: de *review* gaat over het product, de *retrospective* over de manier van werken.

### Product backlog

- Opsomming van **alle werk dat nog gedaan moet worden**, meestal user stories en features.
- **Geordend volgens prioriteit**: het dringendste eerst.
- Beheerd door de **product owner**.
- **Evolueert voortdurend**: items komen erbij, veranderen of verdwijnen.
- *Grooming*: de voorste items uitwerken tot kleinere taken en de hoeveelheid werk schatten.

### Burn-down chart ✏️

**Wat?** Een grafiek die toont hoeveel werk er nog te doen is in een sprint. **Waarvoor?** Om de voortgang van de sprint overzichtelijk op te volgen.

```text
 Resterend werk
 (story points)
  30 │*
     │ `  *
     │   `   *
  20 │     `   *         * = werkelijke voortgang (volle lijn)
     │       `    *      ` = ideale lijn (streeplijn)
  10 │         `    *
     │           `    *
   0 └─────────────`────*──►  Dagen in de sprint
```

- **Horizontale as**: de dagen van de sprint. **Verticale as**: resterend werk, in story points of uren.
- **Diagonale streeplijn**: het ideale verloop, elke dag evenveel werk.
- **Volle lijn**: het echte verloop, dagelijks bijgewerkt bij de daily standup.
- Volle lijn **onder** de diagonaal = **voorsprong**. **Boven** de diagonaal = **achterstand** (zoals in deze schets).

---

# Voorbeeldexamen: casus Hotelreservatie

## Domeinmodel (6 p.)

Dit is de modeloplossing uit het voorbeeldexamen, in compacte vorm:

```text
      ┌─────────────┐                          ┌─────────────┐
      │    Hotel    │                          │    Klant    │
      └──────┬──────┘                          └──────┬──────┘
           1 │                                      1 │
             │                                        │
        0..* │                                   0..* │
      ┌──────┴──────┐ 1                 0..* ┌────────┴────┐
      │  KamerType  │────────────────────────│ Reservatie  │
      └──────┬──────┘                        └────────┬────┘
           1 │                                      1 │
             │                                        │
        0..* │                                   0..* │
      ┌──────┴──────┐ 1                 0..* ┌────────┴────┐
      │    Kamer    │────────────────────────│  Toewijzing │
      └─────────────┘                        └─────────────┘
```

| Klasse | Attributen (modeloplossing) | Bestaansafhankelijk van |
|---|---|---|
| Hotel | id : Integer; naam, straat, postcode, gemeente, land, telefoon, status : String | – |
| Klant | id : Integer; naam, straat, postcode, gemeente, land, status, paswoord, emailadres, telefoonnummer : String | – |
| KamerType | code, naam, status : String; beschrijving : Text | Hotel |
| Kamer | id : Integer; status : String | KamerType |
| Reservatie | begindatum, einddatum : Date; aantalKamers : Integer; status : String | Klant en KamerType |
| Toewijzing | datum : Date; status : String | Reservatie en Kamer |

**Waarom ziet het er zo uit?** (💡 toelichting)

- **Reservatie is verbonden met KamerType, niet met Kamer**: "Reserveren voor specifieke kamers kan niet."
- **Toewijzing is een tussenklasse** tussen Reservatie en Kamer. Een reservatie kan meerdere kamers krijgen en een kamer komt in de loop van de tijd in meerdere reservaties voor.
- **Geen lijn tussen Hotel en Reservatie**: dat verband is af te leiden via KamerType.
- **De hotelbediende is geen klasse**: die voert alleen handelingen uit en er worden geen gegevens over bijgehouden.
- **De hotelketen is geen klasse**: er is er maar één, het is het probleemgebied zelf.
- De cursus raadt aan om `id`'s zonder betekenis in de realiteit weg te laten. De modeloplossing neemt ze toch op.

**Mogelijke klasseninvarianten** (💡 eigen formulering)

- Hotel: de naam is uniek.
- Klant: het e-mailadres is verplicht; het telefoonnummer is optioneel.
- Reservatie: de einddatum valt later dan de begindatum; het aantal kamers is groter dan 0.

## Niet-functionele eisen (4 p.)

Modelantwoord:

1. Het is een webapplicatie.
2. Ze is eenvoudig.
3. Ze is bruikbaar in Internet Explorer, Firefox, Safari en Chrome.
4. Ze voldoet aan de wetgeving over internetverkoop.

💡 "Eenvoudig" volstaat hier omdat je eisen *identificeert* uit de casus. Moet je eisen *formuleren*, maak ze dan meetbaar.

## Functionele eisen (💡 niet gevraagd op dit examen, wel een leerdoel)

- Een klant kan een klantnummer aanvragen.
- Een klant kan een reservatie plaatsen.
- Een klant kan een reservatie aanpassen zolang er nog geen kamers toegewezen zijn.
- Een klant kan een reservatie bevestigen.
- Een klant kan een reservatie annuleren.
- Een bediende kan kamers voorlopig toewijzen aan een reservatie.
- Een bediende kan een overzicht van de vrije kamers bekijken.
- Een bediende kan een overzicht van de bezette kamers op één dag bekijken.
- Een bediende kan dat overzicht afdrukken.

---

# Zelftest

Beantwoord deze vragen zonder te kijken. De antwoorden staan in het [volgende deel](#antwoorden-zelftest). Vragen met 🎯 stonden op het voorbeeldexamen.

**Hoofdstuk 1**

1. 🎯 Tussen welke partijen heeft de analist een brugfunctie, en waarom is die nodig?
2. Wat is het verschil tussen analyse en ontwerp?
3. Geef drie nadelen van teksten en drie voordelen van modellen.
4. Waarom is analyse belangrijker geworden? Geef drie redenen.
5. Wat is een mijlpaaldocument en wat doet het management ermee?
6. Teken het watervalmodel en beschrijf elke fase in één zin.
7. Wanneer kies je eerder voor een Scrumstijl, wanneer voor een watervalstijl?

**Hoofdstuk 3**

8. Wat is het doel van een vooronderzoek? Welke beslissingen volgen erop?
9. 🎯 Wat zijn stakeholders? Noem er enkele. Waarom maak je er een lijst van?
10. Welke vier stappen heeft een workflowanalyse?
11. Geef per stakeholdergroep twee criteria om een oplossing te kiezen.
12. Noem de vier risicobeheersingsstrategieën met telkens een voorbeeld.
13. Waar staat SQA voor, en welke technieken gebruik je om een vooronderzoek te testen?
14. Vergelijk gestructureerde en ongestructureerde interviews.
15. Teken een activiteitendiagram van een bibliotheekbezoek waarbij je een boek terugbrengt, met een mogelijke boete.

**Hoofdstuk 4**

16. 🎯 Schets het conceptuele lagenmodel en leg elke laag uit.
17. Welk model hoort bij welke laag?
18. Wat is bestaansafhankelijkheid? Wanneer voeg je een tussenklasse toe?
19. Waarom zijn Kotstudent en Pendelstudent geen goede subklassen?
20. Wat is het verschil tussen aggregatie en compositie?
21. Waarom is vereistenanalyse moeilijk? Geef vier redenen.
22. 🎯 Waarom geef je prioriteiten aan functionele vereisten?
23. Leg MoSCoW uit. Wat doe je als er een nieuwe must have bijkomt?

**Hoofdstuk 6**

24. Teken het V-model en leg uit welke test bij welke activiteit hoort.
25. 🎯 Geef twee voordelen van de iteratieve aanpak tegenover waterval. Geef ook twee gevaren.
26. Uit welke stappen bestaat één iteratie?
27. Wat is het verschil tussen feature-driven en use-case driven?
28. Wat is het Agile Manifesto? Wanneer is Agile aangewezen?
29. 🎯 Wat is de verantwoordelijkheid van de product owner? En van de andere twee rollen?
30. Wat is het verschil tussen een sprint review en een sprint retrospective?
31. Hoe zie je op een burn-down chart dat een sprint achterstand heeft?

---

# Antwoorden zelftest

De antwoorden zijn kort gehouden, zoals op het voorbeeldexamen.

## Antwoorden hoofdstuk 1

**1. 🎯 Brugfunctie van de analist**

Tussen de ontwikkelaars en de gebruikers/opdrachtgever. Die partijen kunnen niet goed met elkaar communiceren, omdat ze elkaars kennisdomein niet kennen en elk een eigen jargon gebruiken. De analist vertaalt de behoeften naar exacte technische specificaties.

**2. Analyse en ontwerp**

Analyse beschrijft **wat** er ontwikkeld moet worden (domeinanalyse en vereistenanalyse). Ontwerp beschrijft **hoe** de oplossing er zal uitzien, op basis van de analyse.

**3. Teksten en modellen**

- Nadelen van teksten: niet overzichtelijk, vaak dubbelzinnig, vaak onvolledig.
- Voordelen van modellen (drie volstaan): visueel en overzichtelijk, ondubbelzinnig, verbergen irrelevante details, goed communicatiemiddel, ontwerpfouten worden sneller ontdekt.

**4. Waarom analyse belangrijker is geworden**

1. De klant stuurt de ontwikkeling, niet meer de technologie.
2. Software is complexer geworden.
3. De kosten van software zijn groter geworden.

**5. Mijlpaaldocument**

Een rapport na elke fase met de resultaten van die fase en een vooruitblik op de volgende. Het management volgt er de voortgang mee op en beslist of het project doorgaat, bijgestuurd wordt of geannuleerd wordt.

**6. Watervalmodel**

Tekening: zie 1.4.
- **Vooronderzoek**: nagaan of het project haalbaar is.
- **Analyse**: beschrijven wat er ontwikkeld moet worden.
- **Ontwerp**: beschrijven hoe het ontwikkeld moet worden.
- **Realisatie**: programmeren en de modules testen.
- **Integratie**: componenten samenvoegen, systeem en acceptatie testen, in gebruik nemen bij de klant.
- **Onderhoud**: het systeem aanpassen zodat het bruikbaar blijft.

**7. Scrumstijl of watervalstijl**

- **Scrumstijl**: als er veel vertrouwen is tussen opdrachtgever en ontwikkelaars. Duur, kost en resultaat liggen vooraf niet vast.
- **Watervalstijl**: als de opdrachtgever duidelijke afspraken vooraf wil over inhoud, duur en kost.

## Antwoorden hoofdstuk 3

**8. Doel van het vooronderzoek**

Een globaal inzicht krijgen in de wensen van de klant, en zicht krijgen op de haalbaarheid van het project. Daarna beslist het management: zelf realiseren, uitbesteden, of uitstellen/afgelasten.

**9. 🎯 Stakeholders**

- **Wat**: personen of organisaties die een project kunnen beïnvloeden of er invloed van kunnen ondervinden, al dan niet bewust.
- **Voorbeelden**: de opdrachtgever, de gebruikers, de ontwikkelaars, externe financiers.
- **Waarom een lijst**: voor het slagen van het project is het belangrijk vooraf na te gaan welke partijen het kunnen beïnvloeden.

**10. Stappen van een workflowanalyse**

1. De huidige toestand (IST) in kaart brengen.
2. De problemen identificeren.
3. Nagaan of organisatorische wijzigingen ze kunnen oplossen.
4. Vaststellen wat automatisering kan oplossen, en zo het probleemgebied afbakenen.

**11. Selectiecriteria** (twee per groep volstaan)

- **Gebruiker**: betrouwbaarheid, gebruiksgemak.
- **IT-afdeling**: onderhoudbaarheid, nodige wijzigingen aan de infrastructuur.
- **Topmanagement**: kost en terugbetalingsperiode, ondersteuning van de bedrijfsdoelstellingen.

**12. Risicobeheersingsstrategieën**

- **Afwenden**: alleen technologie gebruiken waar je al ervaring mee hebt.
- **Overdragen**: het werk uitbesteden aan een consultant, of een verzekering nemen.
- **Beperken**: de ontwikkelaars een opleiding laten volgen.
- **Aanvaarden**: passief (niets doen en hopen) of actief (een noodplan klaar hebben).

**13. SQA**

*Software Quality Assurance*: kwaliteitscontrole door een onafhankelijk team dat zelf niet meeontwikkelt. Technieken voor het vooronderzoek: walkthroughs, inspecties en rapid prototyping.

**14. Interviews vergelijken**

| | Gestructureerd | Ongestructureerd |
|---|---|---|
| Vorm | Vooraf opgestelde, gesloten vragen | Informeel gesprek vanuit enkele basisvragen |
| Voordeel | Snel basisgegevens verzamelen | Meer en nuttigere informatie, ook ergernissen |
| Nadeel | Vaak minder nuttige informatie | 💡 Tijdrovend en moeilijker te verwerken |

**15. Activiteitendiagram: boek terugbrengen** (💡 eigen uitwerking van oefening 3.9.3.1)

```text
                  ●
                  ▼
          ( Boek invoeren )
                  ▼
      ( Teruggave registreren )
                  ▼
     ( Inleverdatum controleren )
                  ▼
                  ◇ ──[op tijd]──► ◉
                  │
             [te laat]
                  ▼
      ( Boete berekenen en melden )
                  ▼
         ( Betaling vragen )
                  ▼
                  ◇ ──[klant weigert]──► ( Niet-betaling aanduiden )
                  │                                  ▼
          [klant betaalt]             ( Doorverwijzen naar bibliothecaris )
                  ▼                                  ▼
       ( Betaling registreren )                      ◉
                  ▼
     ( Ontvangstbewijs afdrukken )
                  ▼
                  ◉
```

Meerdere stopmarkeringen zijn toegelaten. Er is geen fork nodig, want er gebeurt niets parallel.

## Antwoorden hoofdstuk 4

**16. 🎯 Conceptueel lagenmodel**

Tekening: zie 4.1.
- **Workflowlaag**: de activiteiten die plaatsvinden in de omgeving van het systeem.
- **Functielaag**: de functionaliteiten die het systeem aanbiedt om de workflow te ondersteunen.
- **Eventlaag**: de wijzigingen aan de domeinobjecten.
- **Domeinlaag**: de objecten uit de omgeving van het systeem en hun onderlinge samenhang.

**17. Model per laag**

- **Workflowlaag**: activiteitendiagram.
- **Functielaag**: use-casesdiagram met beschrijvingen.
- **Eventlaag**: Object Event Table, met pre- en postcondities.
- **Domeinlaag**: klassendiagram (domeinmodel) met klasseninvarianten.

**18. Bestaansafhankelijkheid**

P is bestaansafhankelijk van Q als elk object van P zijn hele leven verbonden is met precies één en altijd hetzelfde object van Q. Is een associatie geen bestaansafhankelijkheid, dan voeg je een tussenklasse toe: bij een veel-op-veel-associatie, of als het verbonden object in de loop van de tijd kan veranderen.

**19. Kotstudent en Pendelstudent**

Een object kan niet van klasse veranderen, maar een pendelstudent kan wel op kot gaan en blijft dan dezelfde student. Je zou de student moeten verwijderen en opnieuw aanmaken, en dat klopt niet met de werkelijkheid.

**20. Aggregatie en compositie**

Beide zijn een relatie tussen een geheel en zijn onderdelen. Bij compositie is het geheel eigenaar van de delen: verdwijnt het geheel, dan verdwijnen de delen mee. Symbool: open ruit bij aggregatie, gevulde ruit bij compositie, telkens aan de kant van het geheel.

**21. Waarom vereistenanalyse moeilijk is** (vier volstaan)

- Betrokkenen weten niet precies wat ze willen.
- Ze beseffen de kosten niet en hebben onrealistische verwachtingen.
- Ze gebruiken eigen termen en veronderstellen impliciete kennis.
- Verschillende betrokkenen hebben tegenstrijdige eisen.
- Er kan een verborgen agenda meespelen.
- Vereisten veranderen tijdens het project.

**22. 🎯 Prioriteiten**

Meestal zijn er meer functionele eisen dan het budget toelaat. Met prioriteiten selecteer je welke eisen eerst gerealiseerd worden. Als de eisen wijzigen tijdens de ontwikkeling, helpen prioriteiten om de scope van het project te herdefiniëren.

**23. MoSCoW**

- **Must have**: fundamenteel, zonder deze eis is het systeem nutteloos.
- **Should have**: verhoogt de waarde aanzienlijk, maar het systeem is bruikbaar zonder.
- **Could have**: beperkte waarde, kan zonder problemen weggelaten worden.
- **Want to have but will not have this time round**: waardevol, maar kan wachten.

Komt er een nieuwe must have bij, dan schuift een andere must have door naar een lagere categorie. Zo blijft de scope beperkt.

## Antwoorden hoofdstuk 6

**24. V-model**

Tekening: zie 6.2.
- **Analyse**: acceptatietest.
- **Architectuurontwerp**: systeemtest.
- **Detailontwerp**: integratietesten.
- **Moduleontwerp**: unit- en moduletesten.

**25. 🎯 Iteratieve aanpak**

- **Voordelen** (twee volstaan): de klant ziet telkens een werkende versie, zodat specificatiefouten vroeg ontdekt en verbeterd worden; nieuwe vereisten komen gemakkelijker aan het licht; het werkt motiverender voor het team.
- **Gevaren**: te snel beginnen coderen zonder grondige analyse en ontwerp; iteraties die uit de hand lopen door steeds nieuwe eisen.

**26. Stappen van één iteratie**

Feature of use-case selecteren, analyseren, detailontwerp maken, coderen en testen, integreren en opnieuw testen, laten evalueren door de klant.

**27. Feature-driven en use-case driven**

Feature-driven werkt in heel kleine stapjes, met features uit een lijst. Use-case driven werkt met grotere gehelen die meer in de diepte gaan. Dat is erg gebruikersgericht, omdat de gebruiker na de iteratie een nieuwe taak kan uitvoeren.

**28. Agile Manifesto**

Een tekst uit 2001 van 17 softwareontwikkelaars met de essentie van Agile:
- mensen en interactie boven processen en gereedschappen;
- werkende software boven uitgebreide documentatie;
- samenwerking met de klant boven contractonderhandelingen;
- reageren op verandering boven vasthouden aan een plan.

Agile is aangewezen als de opdrachtgever nog niet exact weet wat hij wil, er snel een eerste resultaat nodig is, de vereisten zullen wijzigen, of het team snel kennis wil delen.

**29. 🎯 Rollen in een scrumteam**

- **Product owner**: vertegenwoordigt de opdrachtgever, houdt de backlog up-to-date en geeft de squad feedback over het product.
- **Squad**: de ontwikkelaars, die het programmeerwerk uitvoeren.
- **Scrum master**: ziet erop toe dat het team volgens de scrummethode werkt.

**30. Sprint review en sprint retrospective**

In de **review** toont de squad het resultaat en krijgt ze feedback, ook van vertegenwoordigers van de opdrachtgever. In de **retrospective** evalueert alleen het scrumteam zijn eigen werkmethode. De review gaat dus over het product, de retrospective over de manier van werken.

**31. Achterstand op een burn-down chart**

De volle lijn (werkelijk resterend werk) ligt **boven** de diagonale streeplijn (ideaal verloop). Er is dan meer werk over dan gepland.
