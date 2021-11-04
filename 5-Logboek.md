# Week 1 (25 oktober t/m 29 oktober)

## Dag 1 (25 oktober)
- Tweedelige intake form ingevuld voor instapniveau en om een oefen dataset te genereren
- Github pagina aangemaakt
- Dataset gedownload, bekeken en opgeschoond.
- Begonnen met js, html

Het bleek niet de bedoeling dat je de JSON file ging aanpassen, maar ik kan dit wel als referentie gebruiken van waar ik naar toe wil. 

Ik ga iets doen met de vragen "Wat is je oogkleur?" en "Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)" en kijken of mensen dezelfde oogkleur hebben als een kledingstuk dat zij dragen.


## Dag 2 (26 oktober)
- Node geinitialized
- Express, Nodemon & Camelcase geïnstalleerd
- package.json toegevoegd
- Begonnen met filteren
- Kledingkleuren sorteren op alfabetische volgorde
- Elk antwoord beginnen met een hoofdletter

Maylinn heeft mij laten zien hoe Object.defineProperty werkt, maar ik kwam er nog niet uit.

## Dag 3 (27 oktober)
Ik zat vast met Object.defineProperty, maar nadat ik een [Tutorial](https://www.youtube.com/watch?v=1bdLPRzRACM) had gekeken begreep ik het beter.
Verder heb ik de functies changeKey(), sortList(), wijzigOogkleur(), wijzigKledingKleuren() en vergelijkKleuren() aangemaakt. Ik heb geprobeerd data in HTML te weergeven, maar ik heb daar nog geen oplossing voor gevonden.

![Before](https://i.gyazo.com/56537fcd45039873641cdd39acb68c29.png)
![After](https://i.gyazo.com/124536294b1eb8f8c27a1878230040f8.png)

## Dag 4 (28 oktober)
for loop in de sortList() functie vervangen met map functie, omdat het niet goed werkte met camelcase.

![Before](https://i.gyazo.com/b695610dde9165a69d1f40ec97f8623e.png)
![After](https://i.gyazo.com/f844b558e198f0c07aa3351e77d3f588.png)

De functies berekenOvereenkomsten(), vervangLegeVelden() en vervangRareChars() toegevoegd. wijzigOogkleur() functie onderdelen opgesplits in de verwijderDonkerLicht() en noteerOpDezelfdeManier() functies. verwijderDonkerLicht() veranderd nu niet alleen "donkerbruin" naar "bruin".

![Before](https://i.gyazo.com/d17dc3e24aa4bf54e53b7db28ee327a9.png)
![After](https://i.gyazo.com/c5faed719ebe710d62701addcbb31569.png)

![Before](https://i.gyazo.com/7e68af8be8c4d4b19871e54fa408e17f.png)
![After](https://i.gyazo.com/2f24db5715803d1c0263d7a46bb7e709.png)

## Dag 5 (29 oktober)

Oogkleuren die onmogelijk zijn worden er nu uitgefilterd. Het probleem wat ik tegen kwam was dat elke keer als ik de pagina refreshte, dan werden het totaal aantal kleren verhoogt en het aantal oogkleuren.

# Week 2 (1 november t/m 5 november)

## Dag 6 (1 november)

Ik heb gekeken naar de API's die werden aangeraden. Ik ga gebruik maken van de [Last.fm API](https://www.last.fm/api#getting-started). Aangezien ik gebruik maak van node, heb ik een [package gevonden bij npm](https://www.npmjs.com/package/last.fm.api). Hierbij haal ik algemene informatie op over een gebruiker en zijn/haar meest beluisterde liedjes en artiesten van de afgelopen 12 maanden. Verder haal ik ook op wat de top artiesten en liedjes zijn van een bepaald genre. 

Ik heb Christiaan en Maylinn laten kijken naar het probleem wat ik vorige week had. Het probleem was dat het aantal totaal kleren steeg nadat ik de pagina refreshte. Het viel hun op dat dat precies steeg met 34, het totaal aantal gebruikers in de de dataset. Na wat proberen heb ik dit gebruikt als oplossing.

![Voor](https://i.gyazo.com/4a48e5d4af49bc3cd0c28d6520b854f0.png)
![Na](https://i.gyazo.com/f542fae3fca9c53ae856ce6d5b15daed.png)

verhoogOogKleurAantal() en toonAantalOgenPerKleur() functies toegevoegd.

## Dag 7 (2 november)

vergelijkKleuren() functie opgesplits in telAantalKleurOvereenkomsten() en vergelijkKleuren(). verwijderDonkerLicht() vervangen met verwijderWoorden().

![Voor](https://i.gyazo.com/00420903a7e69d2b0ba43490cea2bb88.png)
![Na](https://i.gyazo.com/ca3ff3f7d26e2e9cdaa5cb94904265b4.png)

Optellen aantal kleuren verplaats van sortList() naar wijzigKledingKleuren(). LastFM functies opgesplitst en correctSongNotation aangemaakt.
Verder ben ik met promises aan de gang gegaan met de LastFM API.

## Dag 8 (3 november)

Ik heb aan de wiki gewerkt. Met Christiaan ben ik gaan kijken naar compareArtists() en waarom de lijst leeg blijft, ook al wordt die gevuld. Het blijkt dat buiten de then er niks gebeurt. Ik heb vervolgens compareArtists() veranderd naar compareLists(), zodat ik deze kan gebruiken om artiesten EN nummers te vergelijken en niet opnieuw dezelfde functie moet schrijven. compareLists() wordt opgeroepen aan het einde van getUserTopArtists(), getTopArtistsFromGenre(), getUserTopTracks() en getTopTracksFromGenre().

```javascript
let listsToBeCompared = []; 
//Vergelijkt 2 lijsten
function compareLists(arrOfLists) {

  //Voegt een lijst toe om die later te vergelijken met een andere lijst
  listsToBeCompared.push(arrOfLists)

  //Als er 2 lijsten zijn om te vergelijken...
  if(listsToBeCompared.length == 2) {

    let list1 = listsToBeCompared[0];
    let list2 = listsToBeCompared[1];
    let sameArtists = [];
    let sameSongs = [];
    
    list1.forEach(item1 => {
      list2.forEach(item2 => {
        //Als item1 en item2 een liedje is...
        if ('songName' in item1 && 'songName' in item2 ) {
           //Als beide nummers dezelfde naam hebben, voeg toe aan sameSongs
          if(item1.songName == item2.songName) {
            sameSongs.push(item1.songName)
          }
        } else {
          //Als beide artiesten dezelfde naam hebben, voeg toe aan sameSongs
          if(item1.artistName == item2.artistName) {
            sameArtists.push(item1.artistName)
          }
        }
      });
    });

    //Leegt listsToBeCompared, zodat die bij de volgende vergelijking gebruikt kan worden
    listsToBeCompared.length = 0;

    console.log(`\n--- Artiesten die zowel in jouw top ${limit} staat, als in de ${genre} top ${limit} ---------------------------------------------------------`);
    if(sameArtists.length > 0) {
      console.log(sameArtists);
    } else {
      console.log("Geen overeenkomsten gevonden.");
    }

    console.log(`\n--- Nummers die zowel in jouw top ${limit} staat, als in de ${genre} top ${limit} ---------------------------------------------------------`);
    if(sameSongs.length > 0) {
      console.log(sameSongs);
    } else {
      console.log("Geen overeenkomsten gevonden.");
    }
  }
}
```

## Dag 9 (4 november)

Ik heb Christiaans project [gepeerreviewed](https://github.com/christiaanbraun/functional-programming/issues/16). Ik ben [gepeerreviewed](https://github.com/Txai-HvA/functional-programming/wiki/8-Peer-Review) door Maylinn. Met de feedback heb ik:
- dotenv package geïnstalleerd en geïmplementeerd, om de API Key & Secret apart te zetten
- Datums bij logboek dagen toegevoegd
- Functies en variabelen van Nederlands naar Engels veranderd
- Comments gechecked voor spellingsfouten
- Aantal code screenshots omgezet naar markdown
- Bronnenlijst toegevoegd
- Wiki aangevuld


## Dag 10 (5 november)





