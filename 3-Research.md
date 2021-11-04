# Promises

Een Promise vertegenwoordigt de status van een asynchrone operation. Eerst is de status pending (niet afgerond en niet afgewezen). Tenslotte wordt de status fulfilled (succesvol) of rejected (mislukt). Wanneer een van deze opties plaatsvindt, worden de bijbehorende handlers in de wachtrij geplaatst door de toenmalige methode van een promise aangeroepen. Als de promise al fulfilled of rejected is wanneer een corresponderende handler is toegevoegd, wordt de handler geroepen, dus er is geen raceconditie tussen het voltooien van een asynchrone bewerking en het toevoegen van de handlers (MDN, 2021). 

Doordat de methoden Promise.prototype.then() en Promise.prototype.catch() promises retourneren, kunnen ze worden gechained (MDN, 2021).
![Voorbeeld van chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/promises.png)

## Tutorial

Ik had een [tutorial](https://www.youtube.com/watch?v=DHvZLI7Db8E) gekeken hoe je promises implementeert.

# Object.defineProperty()

De static method Object.defineProperty() definieert een nieuwe property direct op een object, of wijzigt een bestaande property op een object en retourneert het object (MDN, 2021).  

Hoe ik het toegepast heb:

```javascript
// Veranderd de waarde van het gegeven antwoord op een vraag
function changeKey(index, newValue) {
  new_key[Object.keys(new_key)[index]] = newValue;
  Object.defineProperty(dataset[i], new_key, {});
}
```

## Tutorial

Ik had een [tutorial](https://www.youtube.com/watch?v=1bdLPRzRACM) gekeken hoe je dit implementeert.

# .map()

De .map() methode maakt een nieuwe array die wordt gevuld met de resultaten van het aanroepen van een opgegeven functie voor elk element in de aanroepende array. 

Ik heb deze foreach loop vervangen met de .map() methode.

![Before](https://i.gyazo.com/b695610dde9165a69d1f40ec97f8623e.png)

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
