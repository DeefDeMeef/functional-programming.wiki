## Wat was de opdracht?

Werk met een externe API en vraag data uit met een endpoint om vervolgens iets te doen met deze data.

## Wat wilde ik maken?

Ik heb gekozen om met de Spotify API te werken omdat ik deze erg interessant vond. Ook heb ik gekozen om dit met React te gaan maken omdat ik meer wil leren over dit framework mede door me werk.

## Hoe heb ik dit gedaan?

Ik vind het makkelijker om code uit te leggen door het in de code te vertellen aan de hand van comments dus in de snippet hieronder de toelichting:

```js
useEffect(() => {
    if (hash.access_token) {
      if (count === 0) getData();
      const refreshData = tickerInterval();
      return () => clearInterval(refreshData);
    }
  }, []);

  const tickerInterval = () => {
    const interval = setInterval(() => {
      setCount((count) => count + 1);
      getData();
    }, 3000);
    return interval;
  };

  const getData = async () => {
    if (count === 0) setLoading(true);
    try {
      await spotifyProvider
        .getCurrentPlayingTrack(hash.access_token)
        .then((player) => {
          state.player = player;
          console.log(player);
          return player;
        })
        .then((res) => {
          const artist = spotifyProvider.getArtistData(hash.access_token, res.item.artists[0].id);
          return artist;
        })
        .then((data) => {
          let clean = cleanDataFunctions.integerSeperator(data);
          return clean;
        })
        .then((res) => {
          let percentage = cleanDataFunctions.getPopularityPercentage(res);
          return percentage;
        })
        .then((percentage) => {
          let popularity = cleanDataFunctions.getPopularityEmotion(percentage);
          state.artist = popularity;
          return popularity;
        });

      if (state.artist) {
        const relatedArtists = await spotifyProvider.getRelatedArtists(
          hash.access_token,
          state.player.item.artists[0].id
        );
        state.relatedArtists = relatedArtists;
      }

      setState(state);
      if (!loading) setLoading(false);
    } catch (err) {
      setLoading(false);
    }
  };
```

## Resultaat

Dit is het uiteindelijke resultaat van de tweede week:
[Week 2: resultaat](https://functional-programming-6oyx6.ondigitalocean.app/)

## 🪲 Bekende bugs

- Bij sommige mensen kan hij de playback niet terughalen, ik weet nog niet of dit met de scopes van Spotify te maken heeft en ik dus meer rechten moet vragen als mensen inloggen of dat het een bug is uit mijn code, ik denk eerder het laatste helaas.
- Wanneer een artiest geen profielfoto heeft bugged de app en kan hij bepaalde data niet laden.
- Wanneer een artiest niet bekend is kan hij geen relevante artiesten vinden om te laten zien, hier bugged hij ook.

## Wishlist
Er waren nog een paar dingetjes die ik graag had willen doen namelijk:
- Per kleur een kolom maken zodat je een soort bar chart krijgt.
- De functie colorToHex refactoren aangezien ik nu een nieuw object maak en deze return, volgensmij kan dit netter door me for loop te returnen maar dat weet ik niet zeker