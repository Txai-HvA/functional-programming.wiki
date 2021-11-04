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
