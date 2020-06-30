# Week 1
In de eerst week heb ik mij vooral gericht op wat de standaard oplossingen waren om een website accessible te maken.
Dit helpt tot een zekere hoogte, het zijn vooral regeltjes die ervoor zorgen dat de basis werkt. Maar voor een opdracht zo specifiek en complex als het Rijksmuseum ging dat natuurlijk niet werken. Ik ben dus erg bezig geweest met wat is de huidige staat en waarom is dit niet of of wat ontbreekt er? 
## Competitie analyse 
Ook heb ik samen met Rick onderzoek gedaan naar hoe andere bedrijven dit probleem oplossen, leuke is, dat doen ze niet. Grote bedrijven als walibi, het stedelijk museum, de efteling en zelfs Disneyland Parijs hebben soortgelijke problemen, namelijk dat de website niet 100% toegankelijk is. Je komt op elke website wel iets tegen wat niet lekker werkt of verwarrend is voor een bepaalde groep gebruikers. Waar de focus van ons nu op lag was het uitvogelen wat het geen was dat precies niet lekker werkt of wat een pijnpunt is(note: dit onderzoek staat op de github page van ons project [hierzo](https://github.com/charder001/meesterproef-rijksmuseum/wiki/Competitie-analyse) ).
Hier schrok ik wel van, dat gaan wij beter doen!
Naast dit onderzoek ben ik bezig geweest met de eerste schetsen/wireframes/debrief om de eerste ideeën visueel te maken.

1e wireframe 

![wire1](https://user-images.githubusercontent.com/43336468/85730014-991abe00-b6f9-11ea-9274-1837d426891f.png)
![wire2](https://user-images.githubusercontent.com/43336468/85730009-98822780-b6f9-11ea-8c6e-167745f72a94.png)

Wat ik voor volgende week wil meenemen is dat de planning beter kan/moet. Alles was nu erg chaotisch en dingen stonden niet in verband. 


# Week 2
We zijn in deze week begonnen met ons eerste prototype om onze ideeën en wireframes tot leven te wekken. mooi is het niet maar het geeft wel duidelijk de flow aan waar we mee bezig zijn. Ook kan ik omdat het prototype uit HTML, CSS en JS bestaat technieken toepassen en testen waardoor het prototype beter werkt met een screenreader/toetsenbord. Ik heb voor Larissa al een website ontwikkeld die goed met een screenreader werkt, dus wat ik daar geleerd heb heb ik in grote lijnen ook toegepast op dit prototype. Wat me wel tegenviel is dat het vrij lastig is om voor anderen te denken wat de beste flow is. Hier wil ik me meer in verdiepen omdat ik van mening ben dat inleven in de gebruiker zeer waardevol is voor het design.

Screenshot homepagina 1e versie prototype.
![Screenshot_1](https://user-images.githubusercontent.com/43336468/82735265-a7ec0a80-9d20-11ea-988b-e10be4c1fec8.png)

# Week 3
In week 2 hebben we goede feedback ontvangen van het team van Q42 waarmee we verder zijn gegaan. Dit zette ons aan het denken. Ik heb de flow in m'n hoofd wel 100x veranderd en in het echt heb ik dit minstens ook wel voor de helft gedaan. Een goede ticket flow maken viel nog best tegen, enorm veel haken en ogen en kans op dead ends.
In deze week heb ik vooral veel in andere schoenen moeten staan, hoe zouden zij dit gebruiken, hoe pakken ze dit aan etc.


# Week 4
Prototype was aan een nieuwe styling toe, maar ook de flow moest aangepast worden. Hier hebben we feedback op gekregen en zodoende ben ik dus aan de slag gegaan met het ontwikkelen van een nieuwe flow. Ook heb ik de styling verbeterd zodat de designers beter konden meekijken. Het voorgaande prototype was qua flow en functionaliteit zoals ik het wilde maar qua styling liet het wat liggen, wat jammer was want zo kon ik niet veel feedback ontvangen van de designers. 

Deze week ben ik ook aan de slag geweest met localstorage, dit was compleet nieuw voor mij. Na overleg met Joost bleek dit een goede optie te zijn om het prototype "echt" te laten werken. Nu worden alle gegevens van de ticketstraat opgeslagen en gebruikt verder in het proces. 

Iteraties styling:

### Home pagina
Oud:
![home - old](https://user-images.githubusercontent.com/43336468/85735322-da14d180-b6fd-11ea-9db5-442fa8bebc0e.png)
Nieuw:
![home - new](https://user-images.githubusercontent.com/43336468/85735309-d8e3a480-b6fd-11ea-8c47-f844a4a958a9.png)

### Tour pagina
Oud:
![tour - old](https://user-images.githubusercontent.com/43336468/85735305-d84b0e00-b6fd-11ea-8f12-9653bccd2b6a.png)
Nieuw:
![tour - new](https://user-images.githubusercontent.com/43336468/85735288-d6814a80-b6fd-11ea-8502-3e89a3d3cb73.png)

### Ticket pagina
Oud:
![ticket - old](https://user-images.githubusercontent.com/43336468/85735331-daad6800-b6fd-11ea-961a-767ab24eb949.png)
Nieuw:
![ticket - new](https://user-images.githubusercontent.com/43336468/85735324-da14d180-b6fd-11ea-90ac-985eeb78f3bf.png)

# Reflectie op basis van de rubrics

| Course| Achieved| Explanation|
| :------------- |:-------------| :-----|
| Web-App-From-Scratch | yes/no |In mijn ogen is dit vak goed goed geïmplementeerd in de meesterproef los van dat mijn app niet een single page app is. De code is vrij netjes alleen zou consistenter kunnen. Dit kwam deels omdat ik het project met een andere student samen deed. Hier heb ik veel van geleerd. Verder gebruikt de app enkele librarys zoals chrono. Localstorage is gebruikt om het prototype daadwerkelijk te laten werken.|
| CSS-To-The-Rescue | Yes      |De styling is voor meer gebruiks dan slechts styling, zo worden kleuren en vormen gebruikt om de hiërarchie aan te duiden. Ook is er gedacht aan kleurenblinden en zijn de knoppen om het gebruik vriendelijker te houden.  Er wordt in de CSS veel gebruik gemaakt van cascading en nieuwe technieken als flexbox etc. om de focus van elementen aan te duiden is in sommige gevallen gebruik gemaakt van animaties.     |
| Progressive-Web-Apps     | Yes/no |De voor en nadelen van een client side en server side app zijn bekeken en ik heb met mijn team besloten dat een server side applicatie meer voordelen had dan een client side voor de case. Zo kon er met NodeJS & EJS eenvoudig een templating engine gemaakt worden. Draaide we website beter zonder JS & de overall performance is beter. Ook is het project zo meer schaalbaar. Er is geen server worker draaiende op het huidige prototype, al waren hier wel plannen voor om offline support te bieden. Wel is er voor gedaan aan optimalisatie om het develop process maar vooral de website performance te verhogen. Zo worden files gebundeled en geminized om voor de live versie te gebruiken.    |
| Browser-Technologies | Yes      |Voor browser tech is het van belang dat je de use case goed kan doorgronden, voor het Rijksmuseum was die vrij simpel: De ticketflow moet voor iedereen beschikbaar zijn, je actors zijn dus iedereen. Wat het eigenlijk ook weer lastig maakt want wie is iedereen? In ons geval betekende het dat ieder individu die een ticket wilt bestellen bij het Rijksmuseum hier in moet kunnen slagen. Toegankelijk staat op #1 waardoor er veel tijd in toegankelijk is gestoken, De website is volledig getest voor gebruik met toetsenbord, met of zonder screenreader. Maar ook is er gewerkt met Crono om natuurlijke invoer van datums mogelijk is. Ook hebben we gewerkt met progressive disclosure om de cognitieve lading te beperken. Wat niet gelukt is is om de website zonder JS te draaien, de huidige ticketflow kan dit helaas ook niet. Hier zou teveel tijd in gaan zitten voor een te klein gedeelte gebruikers, wellicht als er meer tijd was had dit nog toevoegt kunnen worden.
| Web-Design     | yes |Dit is in mijn ogen het belangrijkste vak voor de Rijksmuseum case. Hier lag de meeste focus op, de app moet toegankelijk zijn voor iedereen. Wat verschillende is is dat web design focus had op een individu. Dat was wel even schakelen.  De website is volledig getest voor gebruik met toetsenbord, met of zonder screenreader. Er zijn diverse technieken toegepast om de website zo toegankelijk mogelijk te maken zonder dat het voor iemand hinder kan geven. |
| Real-Time-Web     | no | De website is gedeployed en staat volledig werkend live. Er zijn geen real-time functionaliteiten omdat dit niet relevant is voor de case. |
