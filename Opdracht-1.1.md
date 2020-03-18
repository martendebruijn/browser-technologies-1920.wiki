# Inleiding
Voor opdacht 1.1 gingen we in een groep van 6 personen de volgende feauters onderzoeken:

* Afbeeldingen uitzetten
* Custom Fonts uitzetten
* Kleuren uitzetten & kleurenblindheid instellen
* Muis/Trackpad werkt niet
* Breedband internet uitzetten
* JavaScript volledig uitzetten
* Cookies niet accepteren
* LocalStorage doet het niet

Van deze acht features koos ieder er twee van uit. Ik had gekozen voor het onderzoeken van het uitzetten van JavaScript en als LocalStorage het niet doet.

# Bevindingen
## Gekozen features
* JavaScript uitzetten
* LocalStorage uitzetten

## JavaScript uitzetten
### Hoe?
**In chrome:**
1. open chrome devtools
1. cmd (/ctr) + shift + p
1. type javascript en select ‘disable javascript’
1. druk op enter

### Waarom?
Het kan gebeuren dat een gebruiker de website bezoekt op een locatie waar slecht internet is en dat hierdoor de JavaScript nooit binnenkomt. (Of als mensen expres JavaScript uitzetten) De website moet dan ook nog werkbaar zijn.

### Welke problemen kan dit opleveren?
> If we're talking about websites "working" or not with or without JavaScript, a site that is client-side rendered will 100% fail without JavaScript. 

### Onderzoek
#### svmaximus.nl
#### avans.nl
#### sculpturenLL.nl
#### Nixz.io
#### Aspektu.nl

## LocalStorage uitzetten
### Hoe?
Het is helaas niet gelukt om alleen LocalStorage uit te zetten. Wat wel werkte was het uitzetten van alle cookies én Local Storage.

### Onderzoek
#### svmaximus.nl
#### avans.nl
#### sculpturenLL.nl
#### Nixz.io
#### Aspektu.nl
