# Analyseren

### De User story

Voor deze leertaak heb ik ervoor gekozen om mijn eigen user-story te schrijven, deze is als volgt: 

Wilhelmina en Paul (beide 70-plus) hebben een vraag over de website van Funda. Momenteel kunnen ze moeilijk een berichtje sturen naar Funda omdat er op de favorieten pagina alleen een e-mailadres te vinden is. De oplossing kan een contactformulier met interactieve elementen zijn, zo kunnen ze makkelijk een berichtje sturen en weten ze ook dat deze goed verstuurd is. 


# Ontwerpen

### De wireflow

Ik heb ervoor gekozen om een aparte pagina aan te maken voor het contactformulier. Hierbij heb ik ook een wireflow getekend, hieronder laat ik zien welke stappen er nodig zijn om het contactformulier te kunnen versturen:


![IMG_4248](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/4806ca1d-875c-4474-9c80-1b309287882b)


1. De gebruiker klikt op de 'contact' link zodat hij/zij op de contactpagina terecht komt.
2. Op de contact pagina heeft de gebruiker de optie om zijn/haar naam, email en bericht in te voeren. 
3. Hier moet de gebruiker op de 'verstuur' knop klikken om het formulier te versturen.
4. Dan komt de gebruiker in het laadscherm terecht waar het formulier naar Funda wordt gestuurd.
5. Als dat is gelukt dan krijgt de gebruiker een bevestiging dat het formulier goed is verzonden en aangekomen, en dat ze binnen een bepaalde tijdsperiode een bericht terug krijgen.


### Wireflow na feedback

Ook heb ik op mijn wireflow en het gebruik van JS feedback gekregen van zowel de gastdocent als eigen docent. Hierin kwam tevoren dat ik sommige onderdelen in mijn contactpagina al in de 'main' pagina kan verwerken in plaats een aparte pagina te maken. Ook is het misschien nog mogelijk een kleine interactie in de input te verwerken, zoals een kleurverandering of een kleine animatie.

Na deze feedback heb ik een nieuwe wireflow en breakdown schets gemaakt die ik hieronder heb ingevoegd: 


![IMG_4255](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/b3c02012-60b3-4ab7-8433-1a616d9e206d)
![IMG_4256](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/d7fa2fc1-91bb-4d4b-b173-116a351205f3)


### Breakdown schets

Ook heb ik nog een breakdownschets gemaakt van de contactpagina met HTML elementen. Hieronder heb ik er een foto van ingevoegd: 

![IMG_4257](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/6ae5238a-e915-4338-862b-e4f48a6fd733)


# Bouwen

Voor het bouwproces heb ik op het gebied van Javascript een stukje code geschreven zodat ik een dialog kan openen. Daarnaast heb ik ook nog dingen in mijn HTML aangepast zodat mijn ontwerp uit de wireflow nog beter tot leven komt. Hieronder heb ik de voorbeelden met wat uitleg neergezet:

### Dialog in JavaScript:

Ik heb dit idee al eens eerder gebruikt in mijn website voor het openen van een andere dialog. Nadat ik alles in HTML had neergezet liep ik tegen een probleem aan dat ik hem nog niet kon openen, ook niet nadat ik de code van de andere dialog had vergeleken. Toen ik hierna op internet verder ging zoeken kwam ik er achter dat er meerdere manieren waren om een dialog te openen. De code die ik nu gebruik is zonder het toevoegen van een classList. Omdat ik een 'click' eventlistener koppel aan de button en een showModal gebruik kan ik toch het dialog openen. Hieronder heb ik een snippet van mijn code neergezet:

[Dialog open JS](https://github.com/DamianR2004/fix-the-flow-interactive-website/blob/84fe7c22809f12cc151a89d0796b805b81dc5928/scripts/script.js#L28-L34)

### meta refresh

Ook liep ik aan het begin nog tegen een probleem aan dat site niet automatisch naar een andere pagina laadt als er niks gebeurd. Ik heb al meerdere malen buttons gebruikt om naar een andere pagina te switchen. Door een aanpassing in het meta tag (binnen de 'versturen' pagina) is het mogelijk om dit wel te kunnen doen. Hier heb ik de code neergezet: ``` <meta http-equiv="refresh" content="5;url=https://damianr2004.github.io/fix-the-flow-interactive-website/verzonden.html?" />``` 

Het stukje content=5 staat voor het aantal seconden dat er over gedaan moet worden voordat de volgende 'content', wat hier de url naar mijn verzonden pagina is wordt ingeladen.







# Integreren 

Hier staat de live-link van mijn website:

https://damianr2004.github.io/fix-the-flow-interactive-website/index.html?



# Testen

### Week 1 feedback

In de eerste week van de Interactive element opdracht hebben we feedback / issues van 2e-jaars gekregen. Ik had alleen nog maar de HTML af geschreven omdat ik weinig tijd had. Ik heb hier 5 issues gekregen die ik hieronder heb genoteerd:

* Gebruik H1 een keer
* Vergeet koppeling van label niet
* Classnamen staan nu in het Nederlands
* Input i.p.v. button
* B omzetten in CSS


### Week 1 Feedback omzetten

Van de 2e-jaars heb ik vorige week feedback gekregen, deze punten heb ik nu bijna allemaal opgelost. Hieronder beschrijf ik hoe ik dat heb gedaan:


* Gebruik H1 een keer

Ik heb nu geen gebruik meer gemaakt van de h1 in het dialog bestand, dit bleek niet nodig te zijn en daarom heb ik de H1 weggewerkt.

* Vergeet koppeling van label niet

In de code zag ik later ook dat ik een label element was vergeten af te sluiten, na het herlezen van de code heb ik nog een label toegevoegd en is het opgelost.

* Classnamen staan nu in het Nederlands

Dit puntje heb ik nog niet kunnen oplossen. Dat komt omdat dit over de footer gaat, ik ben van plan dit in de laatste week van de sprint te verwerken.

* Input i.p.v. button

Ook kreeg ik de tip om inputs te gebruiken in plaats van buttons. Dit heb ik ook aangepast door de buttons uit mijn dialog te verwijderen en inputs met submit te gebruiken. Hieronder heb ik een stukje code neergezet:

```    <form action="versturen.html">
       <input type="submit" value="versturen" name="versturen"/>
       </form>

       <form>
       <input type="submit" value="Annuleren" name="annuleren" formnovalidate/>
       </form>
                    
```

* B omzetten in CSS

Ook werd er nog aangeraden om B elementen niet te gebruiken en de styling voor de fonts binnen css te doen. Dit heb ik ook opgelost omdat ik had besloten dat een H1 niet meer nodig was.



## Testplan

### Taak: 

Neem contact op met Funda

### Scenario:

Paul (93) heeft een vraag over de website van Funda. Dit komt omdat hij niet begrijpt hoe hij een account moet aanmaken. Paul heeft belangst dus bellen is geen optie, dus hij wilt makkelijk contact opnemen met Funda zonder te hoeven bellen. 


### Proeftest

Ik heb mijn proeftest door Lisa laten uitvoeren, eerst heb ik het scenario uitgelegd en daarna heeft ze een test op mijn site gedaan. 
Alle stappen die moeten worden gevolgd zijn ook allemaal voldaan. Dus de proeftest is goed gegaan. 

### User test

Ik heb hiervoor een 2e jaars mijn site laten uittesten. Eerst heb ik het scenario laten zien en hem daarna de test laten doen, en daarbij niks gezegd wat hij moest doen. Uit de test bleek dat het erg duidelijk was wat er gedaan moest worden en hoe het allemaal werkte. Ook zag alles er heel netjes uit. Daarnaast was de switch tussen pagina's (versturen naar verzenden) ook heel leuk. 

Het enige ding wat nog niet helemaal werkte was dat je niet alles hoeft in te vullen om het formulier te kunnen versturen. Ik had al gebruik gemaakt van ```required``` in mijn code. Maar omdat ```  <form action="versturen.html"> ``` er ook instaat conflicten ze met elkaar. Ik probeer dit nog op te lossen.

## Feedback en Feedforward

Voor deze opdracht moesten we voor onze interactieve website kijken waar er gebruik gemaakt wordt van feedback, feedforward en progressive disclosure. In de foto's hieronder heb ik per event gezegd of het feedback/forward is en wat de gebruiker ziet of moet doen. 
![Untitled-8](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/9691a7f7-f707-4006-835a-a02aacd9b3d3)
![Untitled-7](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/2b70a5a0-a3a4-4098-900d-62f14cc9227e)
![Untitled-6](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/5211af7a-39e4-4a67-acf5-8dd59553a146)
![Untitled-5](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/73970a89-b61c-473b-8187-fa00e0555055)




## Zero state 
<img width="1512" alt="Scherm­afbeelding 2023-12-22 om 08 32 59" src="https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/fe168aee-7e3f-4427-8f46-25208584a48f">




### Wat is er?

leden lijst met een toevoerknop, met huizen advertenties

Waar ben je? 

Ledenlijst maar kan nog duidelijker worden uitgelegd 

Waar kan je naartoe?

Leden toevoegen, huizen en contact opnemen.


### Feedback 2ejaars:

Ook heb ik de site in zero state aan een 2e-jaars laten zien en heb ik ook nog wat tips gekregen. Wat ik nog in mijn site ga toevoegen zijn 'breadcrumbles zodat de gebruiker weet hoe hij weer terug naar de hoofdpagina of lijsten pagina toe kan. Ook kan ik nog een kleine tekst bij de filter balk neerzetten. 

Hieronder heb ik nog een image ingevoegd:
![IMG_4328](https://github.com/DamianR2004/fix-the-flow-interactive-website/assets/144007686/36117116-fb88-413a-94b8-9ba8848d8779)


### Feedback funda sprint 5

Ook voor deze keer heb ik nog wat feedback van Funda gekregen. En deze keer op 3 punten namelijk:

1. Maak de breadcrumbs iets duidelijker

Voor deze keer had ik de feedback van de vorige keer verbeterd door gebruik te maken van breadcrumbs. Dit komt omdat er de vorige keer was gezegd dat het niet heel makkelijk is om terug te gaan naar bijvoorbeeld een home of lijsten pagina. Door middel van de Breadcrumbs is dit wel mogelijk. Deze keer werd er gezegd dat het nog niet heel duidelijk is dat het breadcrumbs zijn. 

Ik ga dit aanpassen door een animatie toe te voegen als er over de breadcrumbs wordt gehoverd. 

2. Zorg voor makelaarslogos

Iets wat ik er ook nog in moet zetten is het gebruik van makelaarslogos. Ook werd er aangegeven dat makelaars het heel erg belangrijk vinden als er gebruik wordt gemaakt van hun logos, dit komt omdat ze dan op het gebied van marketing nog duidelijker zichtbaar willen zijn

Dit kan ik makkelijk aanpassen door de logos daadwerkelijk in de website te zetten.
