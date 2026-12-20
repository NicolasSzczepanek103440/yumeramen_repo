# Stap 1: empathize

| Project | Opdrachtgever | Team |
| --- | --- | --- |
| Yume Ramen bezorgapp | Yume Ramen | YamYam Convenience |

Er zijn steeds meer Japanse noedelrestaurants in Nederland, vooral in Amsterdam, Rotterdam en Utrecht. Ramen is een Japans gerecht met noedels in bouillon. Restaurant Yume Ramen bezorgt ramen en je kunt het ook afhalen. Yume Ramen wil een eigen bezorgapp waarin je de Japanse sfeer voelt.

### De vraag van de opdrachtgever

Ontwerp en maak een sfeervolle bezorgapp voor Yume Ramen. De app moet:
- er mooi uitzien en duidelijk laten zien dat het om Japanse cultuur gaat;
- goed en soepel werken;
- klanten snel en makkelijk een gerecht laten kiezen en thuis laten bezorgen.

### Doelgroep

- Mensen die van ramen houden.
- Mensen die graag eten laten bezorgen.
- Jong en oud: vaste ramenfans én nieuwe klanten.

### Doel

Klanten kunnen snel en makkelijk ramen bestellen voor thuis, in een app met een Japanse uitstraling.

### Wat moeten wij opleveren?

- 5 voorbeelden van bestaande bezorgapps die je inspireren.
- 10 inspiratiebronnen over Japan (kleuren, symbolen, ontwerpstijl).
- Een technisch ontwerp van de app.
- Een visueel ontwerp van alle schermen.
- Minimaal 2 werkende prototypes, getest met echte gebruikers.
- Een werkende app die je test op telefoons en tablets.

### Inspiratie van de opdrachtgever

- https://www.youtube.com/watch?v=Q2blfrQBH1g
- https://www.youtube.com/watch?v=Gu6SC8vABgk

---

## 1. Inzicht in de gebruiker

### Wat hebben we onderzocht?

De briefing zegt dat de doelgroep "jong en oud" is, "ramenliefhebbers en nieuwe klanten". Dat is nog te breed. We wilden weten waar mensen echt last van hebben als ze ramen bestellen.

- **Interviews:** we hebben 6 mensen geïnterviewd (3 ramenfans en 3 mensen die nog nooit ramen hadden gegeten). Elk gesprek duurde ongeveer 15 minuten.
- **Enquête:** 31 mensen hebben onze online vragenlijst ingevuld.
- **Bestaande apps:** we hebben 5 bezorgapps bekeken en 10 Japanse inspiratiebronnen verzameld (zie map `/onderzoek`).

### Wat hebben we ontdekt?

| Code | Inzicht | Bewijs |
|---|---|---|
| I1 | Nieuwe klanten weten niet wat de gerechten zijn. Woorden als *tonkotsu* en *shoyu* zeggen ze niets. | 3 van de 3 nieuwe klanten in de interviews. 18 van de 31 in de enquête. |
| I2 | Mensen willen binnen een paar minuten klaar zijn met bestellen. | 24 van de 31 bestellen "als ik al honger heb". |
| I3 | Mensen zijn bang dat de soep koud of gemorst aankomt. | 4 van de 6 interviews. |
| I4 | Mensen willen geen extra app installeren voor één restaurant. | 20 van de 31 in de enquête. |
| I5 | Fans willen hun vaste bestelling snel opnieuw bestellen. | 3 van de 3 fans. |
| I6 | Bestaande bezorgapps zien er allemaal hetzelfde uit. Je proeft de sfeer van het restaurant niet. | Onze vergelijking van 5 apps. | 

Bovendien hebben wij 4 personen een prototype laten testen: 3 personen die overeenkomen met de doelgroep en vierde persoon extra om een betere zicht te krijgen in hoe het gemiddelde persoon het website ervaart. Hiervan hebben wij het volgende ontdekt:

| Code | Inzicht | Bewijs |
|---|---|---|
| P1 | Er kan misschien een hoofdpagina i.p.v. een overzichtspagina als allereerst | docs/testrapport.md (P1) |
| P2 | De logo van de website kan naar de hoofdpagina leiden | docs/testrapport.md (P1) |
| P3 | Er kan een pittigheidsmeting per gerecht als het pittig is | docs/testrapport.md (P1) |
| P4 | Emoticons gebruiken bij de gerechten kunnen verwarrend zijn | docs/testrapport.md (P1) |
| P5 | Een filtersysteem voor gerechten is aangeraden | docs/testrapport.md (P1) |
| P6 | Het zou handig zijn om naar de pagina's van bepaalde gerechten te gaan als er op gedrukt wordt binnen de winkelmandpagina | docs/testrapport.md (P2) |
| P7 | Er kan meer informatie staan op de overzichtspagina (gerechten + algemeen) | docs/testrapport.md (P3) |
| P8 | Meer informatie over de gerechten kan worden vertoond bij de winkelmandpagina | docs/testrapport.md (3) |
| P9 | Meer informatie over de gerechten kan worden vertoond de betaalpagina | docs/testrapport.md (P3) |
| P10 | Het verwijderen van gerechten is aangeraden als de klant zijn bestelling wil aanpassen | docs/testrapport.md (P3) |
| P11 | De proefpersoon vond dat er een lijst allergenen handig zou zijn als er naar een gerecht werd bekeken binnen de detailpagina | docs/testrapport.md (P3) |
| P12 | De proefpersoon vond dat er een lijst allergenen handig zou zijn als de gerecht naar zou worden gekeken | docs/testrapport.md (P3) |
| P13 | Het toevoegen van een invulbalkje voor kortingscodes zou misschien handig zijn | docs/testrapport.md (P3) |
| P14 | Er kan een GPS-tracker voor de bezorger in de bestelstatuspagina staan | docs/testrapport.md (P3) |
| P15 | De proefpersoon vindt dat de 'bestel opnieuw' knop weg kan worden gehaald | docs/testrapport.md (P4) |
| P16 | Er wordt vertelt dat er onderaan meer informatie kan staan als de onderkant van de pagina leeg is | docs/testrapport.md (P4) |
| P17 | Het invullen van de naam, e-mail en telefoonnummer van de klant binnen de bestelpagina zou erg handig zijn | docs/testrapport.md (P4) |
| P18 | De naam van de kom aanpassen knop zou kunnen worden aangepast | docs/testrapport.md (P4) |

### Voor wie ontwerpen we?
Hieronder vindt u de personages die bedacht waren gebaseerd op de personen en resultaten van de testing:

**Persona 1: Sanne (19), student**
Sanne bestelt op vrijdagavond met huisgenoten. Ze heeft honger en weinig geduld. Ze kiest bijna altijd dezelfde ramen.
*"Ik wil gewoon op één knop drukken en dan komt mijn eten."*
Ze heeft last van: lang zoeken (I2) en elke keer alles opnieuw invullen (I5).

**Persona 2: Ahmed (45), nieuwe klant**
Ahmed heeft nog nooit ramen gegeten. Zijn dochter raadde het aan. Hij weet niet wat hij moet kiezen en is bang dat het te pittig is.
*"Ik wil weten wat ik eet voordat ik betaal."*
Hij heeft last van: onbekende namen (I1) en angst voor koude soep (I3).
