# Spotify App Guideline 

INK editor plugin architecture is divided into two APIs i.e. `core` and `draw`. Both APIs contains number of methods for Plugin Developer to use for performing different functionalities.

Used to create form elements.

**Available in** : `draw`

**Credentials**

```js
const CLIENT_ID = '94d397db951549bbae0e8996e31aafc3';
const CLIENT_SECRET = '58037c60e9cd4e30b35cbd0eb09d49e9';
```



**Get access token**
```js

fetch('https://accounts.spotify.com/api/token', {
  method: 'POST',
  body: 'grant_type=client_credentials',
  headers: {
    'Content-Type': 'application/x-www-form-urlencoded',
    Authorization: 'Basic ' + btoa(CLIENT_ID + ':' + CLIENT_SECRET),
  },
}).then((response) => {
  response.json().then((data) => {
    console.log(data.access_token);
  });
});

```

**Get tracks data**
```js

function getTrackData(query) {
  fetch(`https://api.spotify.com/v1/search?q=${query}&type=track`, {
    method: 'GET',
    headers: { Authorization: 'Bearer ' + token },
  }).then((response) =>
    response.json().then((data) => {
      console.log(data);
    })
  );
}

```



**Audio Constructor**
```js

const audio = new Audio( 'preview-url' );

audio.play();
audio.pause();

```
---

