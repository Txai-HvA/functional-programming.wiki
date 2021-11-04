# Data verzamelen

## Eerste dataset

De data komt van een Google form die door elke student van de Tech track is ingevuld. Hierbij heb ik gekeken naar de oogkleur en de kleur van de kleding van de gebruikers.

![Dataset](https://i.gyazo.com/a49e7ecf802b07e5c48e7dd8f11b34f8.png)

## LastFM

Bij de tweede dataset heb ik data opgehaalt van de [LastFM API](https://www.last.fm/api). Hierbij haal ik algemene gebruikers informatie op, zijn/haar favoriete artiesten en nummers, en de favoriete artiesten en nummers van een specifiek genre. 

![Data van de API](https://i.gyazo.com/f778029dfed9ded355437d21d649b439.png)

# Data opschonen

## Eerste dataset

De data wordt opgeschoond door middel van functies. Ik had al handmatig de dataset opgeschoond. Hierbij heb ik aangepast dat elk woord met een hoofdletter begint, door middel van de package camelcase.

```javascript
// Veranderd de waarde van het gegeven antwoord op een vraag
function changeKey(index, newValue) {
  new_key[Object.keys(new_key)[index]] = newValue;
  Object.defineProperty(dataset[i], new_key, {});
}
```
```javascript
//Wijzigt de oogkleur
function editEyeColor() {
  //Als het amountOfUsers lager is dan de lengte van de dataset, ga verder
  if(amountOfUsers < dataset.length) { 
    eyeColor = String(old_key[Object.keys(old_key)[1]]).toLowerCase();
    filterOutWords(eyeColor);
    //Veranderd de eerste letter van eyeColor naar een hoofdletter
    changeKey(1, camelCase(eyeColor, {pascalCase: true}));
    writeEyeColorTheSameWay ();
    amountOfUsers++;
  }
}
```
```javascript
//Wijzigt kleding kleuren
function editClothesColors() {
  //Als amountOfUsers lager is dan de lengte van de dataset, ga verder
  if(amountOfUsers < dataset.length) {
    clothesColor = String(old_key[Object.keys(old_key)[8]]).toLowerCase();
    clothesColor = sortList(clothesColor);
    //Telt het aantal kleren van de huidige gebruiker op bij het totaal aantal kleren
    totalAmountOfClothes += clothesColor.length;

    changeKey(8, String(clothesColor));
  }
}
```

Lege velden worden vervangen met "Geen antwoord"

```javascript
//Vervangt lege velden met "Geen antwoord"
function replaceEmptyFields () {
  for(j = 0; j < Object.keys(old_key).length; j++) {
    field = old_key[Object.keys(old_key)[j]];
    if(field == null || field == "") {
      changeKey(j, "Geen antwoord");
    }
  }
}
```

Woorden uit de gegeven string worden verwijderd als ze voorkomen in een lijst.

```javascript
let filterList = ["donker", "licht"]
//Kijkt of de gegeven waarde een woord bevat uit filterList en verwijderd deze
function filterOutWords(string) {
  filterList.forEach(word => {
    if(string.includes(word)) {
      sortedList = string.split(word);
      eyeColor = sortedList[1];
      changeKey(1, eyeColor);
    }
  });
}
```

Speciale karakters worden verwijderd.

```javascript
let filterChars = /[@#$%^&*()_+\=\[\]{};':"\\|<>]+/;
//Vervangt bovenstaande karakters met ""
function replaceSpecialCharacters() {
  for(j = 0; j < Object.keys(old_key).length; j++) {
    field = old_key[Object.keys(old_key)[j]];

    if(filterChars.test(field)) {
      field = field.replace(filterChars, '');
      changeKey(j, field);
     }
  }
}
```

Elke oog kleur wordt op dezelfde manier genoteerd.

```javascript
//Noteert oogkleur op dezelfde manier als er 2 kleuren zijn, bijv. "Blauw - Groen" in plaats van "groen blauw"
function writeEyeColorTheSameWay () {
  //Loop langs alle mogelijke oogkleuren 
  possibleEyeColors.forEach(possibleEyeColor => {
    //Als de gegeven oogkleur een bestaande oogkleur is, voeg toe aan array
    if(eyeColor.indexOf(possibleEyeColor) >= 0) { 
      userEyeColors.push(possibleEyeColor);
      increaseAmountOfEyesColor(possibleEyeColor);
    }
  });

  //Als er meerdere oogkleuren zijn, zet er een streepje tussen
  if(userEyeColors.length > 1) {
    newEyeColorNotation = camelCase(userEyeColors[0], {pascalCase: true}) + " - " 
        + camelCase(userEyeColors[1], {pascalCase: true});

    eyeColor = newEyeColorNotation;
    changeKey(1, eyeColor);
  }

  userEyeColors.length = 0;
}
```

Lijstjes worden gesorteerd op alfabetische volgorde.

```javascript
//Sorteert een string op alfabetische volgorde en zet het om naar een array
function sortList(string) {
  //Kijkt of het gegeven antwoord komma's bevat en dus een array is
  if(string.indexOf(',') >= -1) {
    //Split antwoorden op komma
    sortedList = string.split(", ");
    //Zorgt ervoor dat elk woord begint met een hoofdletter
    sortedList = sortedList.map(item => camelCase(item, {pascalCase: true}));
    //Sorteert op alfabetische volgorde
    sortedList.sort();

    return sortedList;
  }
}
```

## LastFM

In de functies getUserTopTracks() en getTopTracksFromGenre wordt correctSongNotation() gecalled. Deze functie zorgt ervoor dat woorden als "feat"/"ft"/"with"/etc worden verwijderd. Verder zorgt het er voor dat als een artiesten naam bij de naam van het liedje staat, dat die naast de eerste artiest wordt neergezet.

```javascript
//Corrigeert de notatie van de artiest(en) en het liedje
function correctSongNotation(arr) {
  let wordsToBeRemoved = ["with", "ft", "feat", "Feat"];
  let songNameList, extractedSongName, extractedArtistName;
  //Als de song titel een artiest bevat verplaats dit naar de artiest naam en haal "with"/"feat."/etc. weg
  arr.forEach(item => {
    wordsToBeRemoved.forEach(wordToBeRemoved => {
      if (item.songName.includes(wordToBeRemoved)) {
        songNameList = item.songName.split(`${wordToBeRemoved}`)
        //Verwijder haakjes van het liedje
        extractedSongName = songNameList[0].replace("(", "");

        //Check als het laatste character een spatie is en verwijder dit
        if(extractedSongName.substring(extractedSongName.length-1) == " ")
        {
          extractedSongName = extractedSongName.substring(0, extractedSongName.length-1);
        }

        //Verwijder haakjes, spaties en punten van de artiesten naam
        extractedArtistName = songNameList[1].replace(")", "").replace(" ", "").replace(".", "");

        item.songName = extractedSongName;
        item.artistName = `${item.artistName}, ${extractedArtistName}`;
      }
    });
  });
}
```

