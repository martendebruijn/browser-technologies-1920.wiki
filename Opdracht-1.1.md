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
##### Normale website met JavaScript
[[/img/maximus-normaal.png]]
[[/img/max-normaal-2.png]]

##### Bepaalde afbeeldingen worden niet geladen en het wapen wordt niet geladen.
[[/img/maximus-zonder-js.png]]
[[/img/max-zonder-js-2.png]]
[[/img/max-zonder-js-3.png]]

#### Bevindingen
* Laad logo en bepaalde afbeeldingen niet
* Laad evenementen niet

#### Hoe op te lossen?
Deze website is statisch, daarom kunnen de afbeeldingen gewoon rechtstreeks in de HTML geladen worden. Wanneer men dit doet, worden alle afbeeldingen ook geladen zonder JavaScript.

#### avans.nl
##### Normale website met JavaScript
[[/img/avans-normaal.png]]

##### Website zonder JavaScript
##### Beveiligingswaarschuwing in Chrome
[[/img/avans-waarschuwing.png]]
[[/img/avans-zonder-js.png]]
[[/img/avans-zonder-js-2.png]]

#### Bevindingen
* De website van Avans werkt - afgezien van de beveiligingswaarschuwing - prima.

#### sculpturenLL.nl
##### Normale website met JavaScript
[[/img/ll-w-js.png]]

##### Website zonder JavaScript
[[/img/ll-z-js.png]]

#### Bevindingen 
De achtergrondkleur gaat weg. Dit is natuurlijk niet heel erg, maar kan erg gemakkelijk opgelost worden.

#### Hoe op te lossen?
Iedere keer dat de pagina geladen wordt, wordt een andere kleur geladen en gerenderd. Men kan een fallback kleur in de CSS zetten, zodat er zonder JavaScript ook een kleur gerenderd wordt. 

#### Nixz.io
##### Normale website met JavaScript
[[/img/nixz-w-js.png]]

##### Website zonder JavaScript
[[/img/nixz-z-js.png]]

#### Bevindingen 
De pop-up kan niet weg worden gedrukt als JavaScript niet geladen wordt.

#### Hoe op te lossen?
Dit kan opgelost worden door de addEventListener te veranderen naar een link of button.

#### Aspektu.nl
##### Normale website met JavaScript
[[/img/aspektu-w-js.png]]

##### Website zonder JavaScript
[[/img/aspektu-z-js.png]]

#### Bevindingen 
Zonder JavaScript wordt er niets meer geladen.

#### Hoe op te lossen?
Dit kan men oplossen door niet alle HTML te laten renderen door middel van JavaScript. Als men de website in statische HTML schrijft, wordt de pagina ook geladen, wanneer de gebruiker geen toegang heeft tot de JavaScript. 

## LocalStorage uitzetten
### Hoe?
Het is helaas niet gelukt om alleen LocalStorage uit te zetten. Wat wel werkte was het uitzetten van alle cookies én Local Storage.

### Onderzoek
#### svmaximus.nl
De pagina wordt geladen, maar wanneer men door de pagina gaat scrollen gaat hij steeds naar random plekken. Er zijn gedeeltes als men daar naar toe scrollt, dat hij automatisch weer naar boven of naar beneden scrollt. Wat dit precies met cookies te maken heeft, weet ik niet precies. Maar hierdoor kan men bijvoorbeeld niet het contact formulier weergeven.

#### avans.nl
De website van Avans werkt prima zonder LocalStorage.

#### sculpturenLL.nl
Deze website werkt ook prima zonder LocalStorage.

#### Nixz.io
Ook de Nixz website werkt prima zonder.

#### Aspektu.nl
En als laatste de Aspektu website werkt ook zoals het hoort.