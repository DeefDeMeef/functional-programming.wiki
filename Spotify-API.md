## Spotify API
Zoals ik hierboven al vertelde heb ik gewerkt met de Spotify api. Hij handelt het inloggen en zorgt dat de data opgehaald kan worden vanaf de Spotify databases. \
Een voorbeeld van data ophalen van de Spotify server met de web sdk:
```js
   const getCurrentPlayingTrack = async (token) => {
    let response = await fetch("https://api.spotify.com/v1/me/player", {
      method: "get",
      headers: {
        Accept: "application/json, text/plain, */*",
        "Content-Type": "application/json",
        Authorization: "Bearer " + token,
      },
    });
    if (response.ok) return response.json();
    else return null;
  }
```
Dit stukje code returned het liedje dat op dat moment word afgespeeld op de user zijn Spotify. Een verwachte output zou als volgt kunnen zijn:
```json
actions: {disallows: {…}}
context: null
currently_playing_type: "track"
device: {id: '762ad308878c6de05333f9da6f37664ceae754bc', is_active: true, is_private_session: false, is_restricted: false, name: 'MacBook Air van Davey', …}
is_playing: true
item: {album: {…}, artists: Array(1), available_markets: Array(0), disc_number: 2, duration_ms: 314893, …}
progress_ms: 300684
repeat_state: "off"
shuffle_state: false
timestamp: 1636016074822
```