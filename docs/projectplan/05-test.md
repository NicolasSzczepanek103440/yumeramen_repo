# Stap 5: test

Dit rapport bevat de resultaten van **Testronde 1** (Figma-prototype, week 1) en **Testronde 2**
(live app op Plesk, week 7) en wordt getest met **externe proefpersonen**.

**Hoewel het de beste methode was om met de telefoon de prototype te testen waren er toch computers gebruikt, maar dit weinig verschil in de testresultaten.**

**Dev note:** tot nu toe (08/12/2026) is alleen het eerste testronde gemaakt.

## Testprotocol bij testing

### Voor de afnemer:
- Leg het doel uit: je test de app, niet de proefpersoon.
- Vraag de proefpersoon **hardop te denken**.
- **Niet voorzeggen** en niet helpen: noteer waar iemand vastloopt.
- Eén teamlid begeleidt, een ander noteert.
- Vraag toestemming voor eventuele opnames en bewaar geen namen als dat niet nodig is (AVG).

## Testscenario's

<!-- Neem de scenario's T1–T5 over uit het projectplan. -->

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 | De tester heeft bepaalde opmerkingen over het structuur (verwijderen/meer toevoegen) | Er wordt besproken of het uiterlijk feitelijk veranderd moet worden |
| T2 | Van de tester zijn er zijn opmerkingen over de werkingen (verwijderen/meer toevoegen) | Er wordt na de test niet alleen besproken of de werkingen mogelijk zijn, maar ook of zij bij het website passen. |
| T3 | De tester maakt opmerkingen over de pagina's (verwijderen/meer toevoegen) | Deze worden met de team en er wordt bepaald of er werkingen moeten komen/worden verwijderd |
| T4 | De tester biedt bepaalde methodes (programmertalen, programma's) voor het maken van het project | Dit wordt met de team besproken.|
| T5 | De tester maakt overige commentaar (bijv. de naam van de prototype, de bedoeling van de prototype, enz.) | De beslissingen over deze keuzes zijn niet afhankelijk van YamYam Convenience, maar van de klant zelf. |

**Nadat deze scenario's met de team werd besproken, is het onze nummer 1 prioriteit om deze met de klant in overleg te komen wanneer het tot ons mogelijk is. Ongeacht of wij het met de klant het wel of niet mee eens zijn, moeten wij de keuzes van de klant respecteren en toepassen in het prototype en/of eindproduct.**

---

## Testronde 1: Figma-prototype

### Waarschuwing: Alle beslissingen gemaakt binnen dit gedeelte zijn nog niet goedgekeurd door de klant. Alle veranderingen moeten uiteindelijk met de opdrachtgever worden besproken.

**Afgenomen door:** Nicolas Szczepanek

### Proefpersonen

| # | Volledige naam | Leeftijd / achtergrond | Apparaat | Extern? | Extra commentaar |
| --- | --- | --- | --- | --- | --- |
| P1 | Maarten Tacoma | 45 | computer | ja | Extra toevoegpersoon |
| P2 | Senna Klijn | 21 | computer | ja | - |
| P3 | Nick Wijmans | 23 | computer | ja | - |
| P4 | Liever Anoniem | Artiest | computer | ja | - |

### Resultaten per scenario

### Maarten Tacoma (P1):
**Datum:** 03/12/2026

| Scenario('s) | Geslaagd? | Tijd |
| --- | --- | --- |
| T2, T3 | Ja | 15 min.

| Observaties | Commentaar | Positief/neutraal/negatief | Testscenario's |
| --- | --- | --- | --- |
| #1 | Het prototype bezit van een logische opbouw | positief | - |
| #2 | Mr. Tacoma vindt het structuur van de prototype overzichtelijk en netjes | positief | - |
| #3 | De proefpersoon vond het prototype handig opgesteld | positief | - |
| #4 | De proefpersoon vindt dat het handig is om een nieuwe pagina te maken wat de hoofdpagina wordt | negatief | T3 |
| #5 | Mr. Tacoma vindt dat de gebruiker naar de hoofdpagina moet na het tikken van de logo van het website | negatief | T2 | - |
| #6 | Mr. Tacoma werd verwaard door de gebruikte emoticons op het overzichtspagina en nam aan dat de pittigheid in recepten werd gemeten | negatief | - |
| #7 | De proefpersoon raadt aan om een systeem toe te voegen voor de meting van de pittigheid in recepten | neutraal | T2 |
| #8 | Mr. Tacoma raadt een filtersysteem aan voor welke recepten bijvoorbeeld vegetarisch zijn | neutraal | T2 |

<br>

### Bevindingen en vervolgacties onderzoek P1

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| #4 | hoog |  Hiermee zijn wij mee eens en wordt dit z.s.m. bij de allereerste prototype toegevoegd.  | #TC_PR1 |
| #5 | hoog |  Deze kan makkelijk worden toegevoegd en is meestal standaard bij websites.  | #TC_PR2 |
| #7 | laag |  Wij twijfelen om dit toe te voegen.   | #TC_PR3 |
| #8 | laag |  Wij weten niet of wij het functie kunnen toevoegen voor de inleveringstijd.  | #TC_PR4 |

### Conclusie en gemaakte keuzes

Een aantal verzoeken zijn zekert toegevoegd te worden, maar niet alles i.v.m. onzekerheden

---

### Senna Klijn (P2):
**Datum:** 06/12/2026

| Scenario('s) | Geslaagd? | Tijd |
| --- | --- | --- |
| T2 | Ja | 6 min.

| Observaties | Commentaar | Positief/neutraal/negatief | Testscenario's |
| --- | --- | --- | --- |
| #1 | De proefpersoon geeft aan dat de prototype goed werkt | neutraal | - |
| #2 | Mw. Klijn wilt graag dat er een functie op de winkelmandpagina komt om gebruikers terug naar de pagina van de gekozen gerecht te brengen. | negatief | T2 |

<br>

### Bevindingen en vervolgacties onderzoek P2

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| #2 | hoog | Wij kunnen dit makkelijk toevoegen.  | #KL_PR1 |

### Conclusie en gemaakte keuzes

De vraag van mw. Klijn wordt ingevoerd.

---

### Nick Wijmans (P3):
**Datum:** 03/12/2026

| Scenario('s) | Geslaagd? | Tijd |
| --- | --- | --- |
| T1, T2 | Ja | 20 min.

| Observaties | Commentaar | Positief/neutraal/negatief | Testscenario's |
| --- | --- | --- | --- |
| #1 | De proefpersoon vertelt dat er weinig aan fout is | positief | - |
| #2 | Mr. Wijmans vertelt dat er goede omschrijvingen zijn bij het lijst met eten | positief | - |
| #3 | Een aantal pagina's zijn volgens de proefpersoon netjes en duidelijk | positief | - |
| #4 | Mr. Wijmans vertelt dat de 'opnieuw bestellen' knop een goede toevoeging is | positief | - |
| #5 | De proefpersoon vindt dat er meer info kan op de menu | negatief | T1 |
| #6 | De proefpersoon vindt dat er meer info over de producten kan worden vertoond binnen de winkelmandpagina | negatief | T1 |
| #7 | Mr. Wijmans zou het handig vinden om bepaalde dingen weg te kunnen halen van de bestelling binnen de kom aanpaspagina | negatief | T2 |
| #8 | Mr. Wijmans denk dat een lijst van allergenen binnen de gerechtpagina een slimme keuze is | neutraal | T1 |
| #9 | Volgens de proefpersoon is het handig om de lijst gerechten weer te vertonen op de betaalpagina | neutraal | T1 |
| #10 | Mr. Wijmans vindt het handig om de mogelijkheid van het activeren van kortingscodes toe te voegen op het betaalpagina | neutraal | T2 |
| #11 | Mr. Wijmans vindt dat het toevoegen van een kaart op de bestelstatuspagina handig zou zijn | neutraal | T2 |


<br>

### Bevindingen en vervolgacties onderzoek P3

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| #5 | hoog | Dit is voor ons bereikbaar.  | #WM_PR1 |
| #6 | hoog | Voor ons is dit eis mogelijk.  | #WM_PR2 |
| #7 | hoog | Dit is een standaardfunctie bij webshops, dus wij gaan akkoord met deze eis.  | #WM_PR3 |
| #8 | hoog | Dit is mogelijk voor ons te doen met goede denkkracht en teamwork.  | #WM_PR4 |
| #9 | hoog | Het is erg handig en slim om dit toe te voegen, vooral voor degenen die allergieën hebben.  | #WM_PR5 |
| #10 | laag | Er zijn twijfels hierover, omdat wij niet weten of de klant hiermee akkoord gaat.  | #WM_PR6 |
| #11 | laag | Wij twijfelen hierover, omdat een GPS-systeem voor ons wellicht niet mogelijk is.  | #WM_PR7 |

### Conclusie en gemaakte keuzes

De meeste verzoeken van mr. Wijmans kunnen definitef worden toegevoegd, maar er blijven onzekerheden bij een paar.

---

### Anoniem (P4):
**Datum:** 07/12/2026

| Scenario('s) | Geslaagd? | Tijd |
| --- | --- | --- |
| T3 | Ja | 2 min.

| Observaties | Commentaar | Positief/neutraal/negatief | Testscenario's |
| --- | --- | --- | --- |
| #1 | De structuur van de prototype is standaard en netjes | positief | - |
| #2 | De winkelwagenknop moet klikbaar lijken (tekst toevoegen, knopvorm geven) | negatief | T1 |
| #3 | Bestel opnieuw knop is onhandig | negatief | T1 |
| #4 | De anonieme persoon geeft aan dat er aan de onderkant van de pagina nog iets kan worden toegevoegd als er nog plek is | neutraal | T1 |
| #5 | De opties voor het toevoegen van een naam, email en telefoonnummer bij het bestelpagina zou handig zijn volgens de proefpersoon | negatief | T2 |
| #6 | Naam kom aanpassen knop kan worden veranderd | negatief | T1 |

<br>

### Bevindingen en vervolgacties onderzoek P4

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| #1 | hoog | Dit is een basisstandaard, dus wordt het toegevoegd.  | #AN_PR1 |
| #2 | hoog | Voor ons is dit makkelijk te doen, vooral omdat er ons al verteld is wat wij moeten doen.  | #AN_PR2 |
| #3 | laag | Er zijn onzekerheden of dit wel of niet moet worden verwijderd aangezien mensen uit onderzoek hen vaste bestelling vaak opnieuw willen bestellen.  | #AN_PR3 |
| #4 | laag | Als er plek is om onder iets toe te voegen, wordt het toegevoegd, maar wij weten niet precies wat er onder zou kunnen staan. | #AN_PR4 |
| #5 | hoog | Dit is een standaard bij webshops. Dit wordt hierdoor naar het project toegevoegd.  | #AN_PR5 |
| #6 | hoog | Het naam aanpassen hiervan is voor ons mogelijk. | #AN_PR6 |

### Conclusie en gemaakte keuzes

Van het anonieme proefpersoon kunnen de meeste dingen wel worden toegevoegd, alleen blijven er onzekerheden bij een aantal verzoeken.

---

## Testronde 2: live app op echte telefoons

**Datum:** <!-- -->
**URL:** <!-- live Plesk-URL -->
**Afgenomen door:** <!-- -->
**Netwerk-throttling gecontroleerd in Chrome DevTools:** ja / nee

### Proefpersonen (5–6, extern)

| # | Leeftijd / achtergrond | Telefoon + browser | Extern? |
| --- | --- | --- | --- |
| P1 |  |  | ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 |  |  |  |

### Bevindingen, triage en verbeteringen

| Bevinding | Prioriteit | Verbetering in code | Issue / PR |
| --- | --- | --- | --- |
|  |  |  |  |

### Conclusie

<!-- Wat is er aantoonbaar beter geworden tussen Testronde 1 en 2? -->
