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
## Deze week stond in het teken van het prototype uitbouwen. Niet qua styling maar qua features. 
Voor de datumselectie heb ik een alternatieve datapicker gebouwd. Deze selecteert de datum op basis van 3 dropdowns. 
In de eerste dropdown selecteer je de maand, vervolgens de week en dan laat de laatste dropdown de beschikbare dagen voor die week zien.
Dit is gemaakt om het scenario van het Stedelijk museum te voorkomen. het zijn eigenlijk 2 filters die vervolgens de opties laten zien die je over hebt. Dit leverde echter wel bijzonder code op, maar ik heb wel veel geleerd van dit experiment.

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



