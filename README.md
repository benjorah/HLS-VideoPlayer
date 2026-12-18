# HLS Video Player

A video player for HLS streams with its own controls, built with Angular and [hls.js](https://github.com/video-dev/hls.js).

It pairs with [HLS-Transcoder](https://github.com/benjorah/HLS-Transcoder), which turns a video file into streams this player can play.

## What it does

HLS is the format most video sites use for streaming. The video is cut into short pieces at several qualities, and the player picks a quality to match the viewer's connection. This is called adaptive bitrate streaming.

The browser's built-in video controls are replaced with custom ones:

- **Play and pause**, from the button or by clicking the video.
- **Seek bar** that you can click or drag. It also shows how much of the video has loaded.
- **Volume slider.**
- **Quality picker** that lists the qualities in the stream and shows the one playing now. The player switches quality by itself, and you can also choose one.
- **Time played and total time.**
- **Loading spinner** while the video is waiting for data.
- **Controls that hide** after three seconds without mouse movement.

Next to the player is a playlist of public test streams. Click one to play it. When a video ends, the next one starts.

If a stream hits a network or media error, the player tries to recover instead of stopping. In browsers that play HLS without help, such as Safari, it falls back to the browser's own support.

## Run it

You need Node.js. The project uses Angular 9, so an older Node version (12 or 14) works best.

```bash
npm install
npm start
```

Then open `http://localhost:4200/`.

## Other commands

| Command | What it does |
|---|---|
| `npm run build` | Builds the app into `dist/` |
| `npm test` | Runs the unit tests with Karma |
| `npm run lint` | Checks the code style |

## Play your own stream

The playlist is the `mediaItems` list in `src/app/media-player-page/containers/main/main.component.ts`. Add an entry with a name and a link to a `.m3u8` master playlist, for example one made with [HLS-Transcoder](https://github.com/benjorah/HLS-Transcoder).

## How the code is laid out

```
src/app/
  hlsplayer/            the player itself
    containers/screen/  holds the video element and talks to hls.js
    components/         control bar, seek bar, volume, quality picker, top bar
    services/           small helpers for the player
    models/             types
  media-player-page/    the page with the player and the playlist
  shared/               the slider used by the seek bar and volume, and a time format pipe
```

## Credits

Inspired by [html5-video-player-with-custom-controls](https://github.com/frontendfunn/html5-video-player-with-custom-controls).
