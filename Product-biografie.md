Dit is mijn product biografie voor de meesterproef | Ticketflow voor het Rijksmuseum
# Week 1
##  Vergelijking diverse ticket flows
In de eerst week zijn we gelijk begonnen met een competitie analyse om te kijken hoe grote bedrijven dit probleem aanpakken. Wat al snel naar voren kwam was dat geen van de onderzochte websites een perfect flow had. Wel Interessante features die we meegenomen hebben in een volgende stap, de wireframe.
Hieronder enkele voorbeelden websites die ik onderzocht heb om mijn eerste wireframe mee te maken.

### Walibi
Slimme manier hoe de tickets gescheiden werden, de abonnementhouders hadden een aparte tab. Op deze manier was een een duidelijk overzicht van de tickets. 

![Screenshot_2](https://user-images.githubusercontent.com/43336468/82891190-9dfb1f00-9f4d-11ea-899e-2f0ab73a5890.png)

### Disney
Disney werkte vooral met kleuren, door deze slim te koppelen aan bepaalde data schepte dit een verband. Echter werd de pagina wel erg druk en wat minder overzichtelijk.

![Screenshot_1](https://user-images.githubusercontent.com/43336468/82891192-9f2c4c00-9f4d-11ea-9fc1-48e1bc21db94.png)

### Stedelijk museum
Het stedelijk museum hanteerde een zeer minimalistisch design. Wat eerst erg fijn werkte werd later een stuk minder omdat er een enorme dropdown  naar voren kwam. Dit was voor mij al vrij storend dus kan me niet voorstellen wat iemand met een screenreader van deze website vindt.

![Screenshot_4](https://user-images.githubusercontent.com/43336468/82891193-9f2c4c00-9f4d-11ea-84fd-36fc8d83232d.png)

### Efteling
Efteling heeft een erg fijne layout, duidelijk stappen en een goede hiërarchie. Echter was deze niet volledig te bedienen met een toetsenbord. Wellicht dat we hier wat mee kunnen.

![Screenshot_3](https://user-images.githubusercontent.com/43336468/82891194-9fc4e280-9f4d-11ea-8628-267156e6b1c6.png)

## Wireframe
Op basis van de info die we hebben gekregen van Q42 & het Rijksmuseum en de competitie analyse heb ik deze wireframe gemaakt.
Hier laat ik zien hoe ik de flow wil vormgeven en wat ik per pagina wil laten zien. Deze hebben we ook gebruikt om aan Q42 te presenteren.

Wireframes:

![wire1](https://user-images.githubusercontent.com/43336468/85730014-991abe00-b6f9-11ea-9274-1837d426891f.png)
![wire2](https://user-images.githubusercontent.com/43336468/85730009-98822780-b6f9-11ea-8c6e-167745f72a94.png)


# Week 2
## 1e werkende prototype
Vanuit de wireframes en de feedback van Q42 is het eerste prototype gemaakt. 
Deze week is de planning om het prototype uit te bouwen naar een volledige flow zodat we de volgorde kunnen analyseren en optimaliseren.
Ook wil ik expirimenteren met verschillende manieren om een datum te selecteren. Q42 gooide een interessant balletje hierover op, maar voor nu is het werken aan de flow.
![Screenshot_1](https://user-images.githubusercontent.com/43336468/82735265-a7ec0a80-9d20-11ea-988b-e10be4c1fec8.png)


# Week 3
Deze week stond in het teken van het prototype uitbouwen. Niet qua styling maar qua features. 
Voor de datumselectie heb ik een alternatieve datapicker gebouwd. Deze selecteert de datum op basis van 3 dropdowns. 
In de eerste dropdown selecteer je de maand, vervolgens de week en dan laat de laatste dropdown de beschikbare dagen voor die week zien.
Dit is gemaakt om het scenario van het Stedelijk museum te voorkomen. het zijn eigenlijk 2 filters die vervolgens de opties laten zien die je over hebt. Dit leverde echter wel bijzonder code op, maar ik heb wel veel geleerd van dit experiment.
Ook is de flow een aantal keer verschoven deze week, zo was ik steeds aan het puzzelen welke volgorde de minste dead-ends opleverde. Dit viel nog zwaar tegen om goed in kaart te brengen. We hebben hier met z'n tweeën veel tijd aan besteed om uiteindelijk tot een optimale flow te komen.

Voorbeeld hoe de JavaScript dit afhandelde:

```javascript
let week2 = {
    1: 'Maandag 8',
    2: 'Dinsdag 9',
    3: 'Woensdag 10',
    4: 'Donderdag 11',
    5: 'Vrijdag 12',
    6: 'Zaterdag 13',
    7: 'Zondag 14',
    8: 'Maandag 8',
    9: 'Dinsdag 9',
    10: 'Woensdag 10',
    11: 'Donderdag 11',
    12: 'Vrijdag 12',
    13: 'Zaterdag 13',
    14: 'Zondag 14',
};
let week3 = {
    1: 'Maandag 15',
    2: 'Dinsdag 16',
    3: 'Woensdag 17',
    4: 'Donderdag 18',
    5: 'Vrijdag 19',
    6: 'Zaterdag 20',
    7: 'Zondag 21',
    15: 'Maandag 15',
    16: 'Dinsdag 16',
    17: 'Woensdag 17',
    18: 'Donderdag 18',
    19: 'Vrijdag 19',
    20: 'Zaterdag 20',
    21: 'Zondag 21',
};
```

# Week 4
## Chrono 
In deze week is Chrono in de app definitief geïmplementeerd. Eerder hebben we testen gedaan en deze waren goed verlopen waardoor Chrono nu de 3 dropdowns heeft vervangen om de natuurlijke input voor datums te voorzien. Dit betekend dat bezoekers in een invoerveld termen als: 'morgen, volgende week, next friday etc.' kunnen invoeren waarna de Chrono library deze koppelt aan de juiste datum. Dit werkte erg goed en ook in diverse talen. Q42 was hier ook erg enthousiast over maar was het met ons eens dat we ook een 'reguliere' date picker moesten implementeren. Mensen die moteriek beperkt zijn kunnen namelijk wel hun toetsenbord gebruiken voor bediening maar wat lastiger om termen te typen. Hier waren wij het mee eens en dus hebben we dat zo gemaakt. 
De planning voor volgende week is testen, testen en testen. En op basis van deze testen de flow optimaliseren.

Datum selectie: 
![datum](https://user-images.githubusercontent.com/43336468/85734677-79859480-b6fd-11ea-92a3-c39cf0e2f214.png)

## Broodnodige styling
Wat we zelf al vonden werd bevestigd door Vasilis. De styling was verschrikkelijk. De focus lag volledig op de flow en functies, de css files waren al 2 weken niet aangeraakt. Deze week heb ik de styling dus volledig op de schop gegooid. Ik heb de flow en functies niet aangeraakt maar derest van het project is volledig veranderd. Zie hieronder enkele voorbeeld van before & afters.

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

# Week 5
## Testen
Nu de nieuwe styling overal is toegepast is het tijd om te testen. Testen op gebruik van een screenreader, testen op gebruik van enkel toetsenbord, testen op een logische flow. Helaas waren de testpersonen van Q42 & Larissa niet beschikbaar deze week om te testen. Dus hebben we zelf tot in de puntjes getest om te zorgen dat de screenreader op elke pagina optimaal werkt. Ook heb ik deze week een hoop zorg besteed aan het verbeteren van de flow met een toetsenbord. Verder zijn er testen gedaan met mensen die vaker een museum bezoeken om te testen of de flow inderdaad goed werkte. Achter de schermen zijn er op de website deze week veel dingen veranderd, zelf ben ik erg tevreden met het eindresultaat.
