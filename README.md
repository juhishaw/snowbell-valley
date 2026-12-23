# Snowbell Valley

A playable 3D Christmas card. Open it to walk around a snowy village, sip cocoa, meet Grumbles, throw snowballs, find 10 hidden presents, skate, and ride with Santa.

- **The card:** https://snowbell-valley.vercel.app
- **The link maker:** https://snowbell-valley.vercel.app/make

![Snowbell Valley](preview.jpg)

## Send it to someone

Open the link maker, add a name, then write a note or pick a caption, and copy the link. The name and note are part of the link, so anyone who has it can read them.

You can also write a link by hand: `?to=Priya&note=Thank%20you%20for%20a%20lovely%20year`. Names can be up to 40 characters and notes up to 160.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole card: village, characters, sound and games |
| `make-links.html` | The link maker, with ready-made captions |
| `preview.jpg` | The picture shown when the link is shared |
| `vercel.json` | Makes `/make` open the link maker |

There is no build step. Three.js loads from a CDN, so the card needs an internet connection. The scenery is drawn in code and the sound is made in the browser.

## Run it

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The link maker is at http://localhost:8000/make-links.html.
