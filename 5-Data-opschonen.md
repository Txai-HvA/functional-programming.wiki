# Eerste dataset

De data wordt opgeschoond door middel van functies. Ik had al handmatig de dataset opgeschoond. Hierbij heb ik aangepast dat elk woord met een hoofdletter begint, door middel van de package camelcase.

![changeKey()](https://i.gyazo.com/b24503021371cc8769ec937c30fc1864.png)

![wijzigOogkleur()](https://i.gyazo.com/21db03d2906ae15a9f4f503c1461510a.png)

![wijzigKledingKleuren()](https://i.gyazo.com/22ce45796431d4d1fafd7b0129a1a120.png)

Lege velden worden vervangen met "Geen antwoord"

![vervangLegeVelden()](https://i.gyazo.com/39deb847504e7f05c4f52fd892fee9fd.png)

Woorden uit de gegeven string worden verwijderd als ze voorkomen in een lijst.

![verwijderWoorden()](https://i.gyazo.com/4f369894e1371c97e6460886bb461684.png)

Speciale karakters worden verwijderd.

![vervangRareChars()](https://i.gyazo.com/ec22bfb6ffab8c94cfb7b0407a979b47.png)

Elke oog kleur wordt op dezelfde manier genoteerd.

![noteerOogKleurOpDezelfdeManier()](https://i.gyazo.com/3c6a402037efe0d4e02414563e725327.png)

Lijstjes worden gesorteerd op alfabetische volgorde.

![sortList()](https://i.gyazo.com/95c5371e2259593c7c3f8acde73539f8.png)

# LastFM

In de functies getUserTopTracks() en getTopTracksFromGenre wordt correctSongNotation() gecalled. Deze functie zorgt ervoor dat woorden als "feat"/"ft"/"with"/etc worden verwijderd. Verder zorgt het er voor dat als een artiesten naam bij de naam van het liedje staat, dat die naast de eerste artiest wordt neergezet.

![correctSongNotation()](https://i.gyazo.com/1eade26720e9da388afed2784f9ee36d.png)