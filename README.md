# Zoom chain

Turn a set of photos into an endless zoom-out video. Every photo hides inside the next one, and the camera pulls back through all of them.

**Live:** https://zoomchain.ahm.et

![Demo](demo.gif)

**One HTML file, no build step, no server, no AI.** Photos never leave the browser: rendering is WebGL 2 and the MP4 is encoded on your device with WebCodecs.

## Use it

1. Open `index.html` (or the GitHub Pages link).
2. Upload two or more photos. Each one is placed inside the next automatically.
3. Pick a format, speed and look, and switch effects on.
4. Tap **Adjust** on any transition to drag the four corners of its hiding spot. Corners can follow perspective, so a photo can sit in a window, a door or a sign.
5. Hit **Export** to get an MP4.

The hosted site asks you once to paste the link to its announcement post on X before it opens. In your own copy, set `GATE` to `false` near the bottom of `index.html` to turn that off.

## Features

- **Auto spots.** The page looks for strong rectangular frames (windows, doors, signs), matches the hidden photo's border colour to its surroundings, and stays clear of the edges.
- **Order by colour.** The photos are sorted so each one flows into the next.
- **Perspective editor.** Drag the corners, move the spot, make it smaller or bigger, straighten it, or use a full-frame **match cut** with a dissolve.
- **Motion.** Exponential zoom (constant perceived speed), smooth, ease-out or linear curves, a pause on each photo, cut-before-landing, shake while zooming, FPS lag and real motion blur.
- **Blending.** Soft edge, colour match, contact shadow and an optional border.
- **Analogue effects.** VHS tape, colour fringe, bloom, grain, dust and scratches, light leaks, scan lines, lens bend, tape tear, glitch and vignette, with an option to run them only during transitions.
- **Output.** 9:16, 4:5, 1:1 or 16:9 at 720p or 1080p and 24, 30 or 60 fps, looping or not. Silent H.264 MP4.

## Hosting

The live site runs on **Cloudflare Pages**, deployed from `main` on every push.

To host your own copy: in Cloudflare go to **Workers & Pages → Create → Pages → Connect to Git**, pick your fork, set the production branch to `main`, framework preset **None**, and leave the build command and output directory empty. Add a custom domain under **Custom domains** if you want one.

It is a single static file, so any static host works too (GitHub Pages, Netlify, or just opening `index.html` locally).

## Browser support

- **Needed:** WebGL 2 for the preview, and WebCodecs `VideoEncoder` for MP4 export.
- **Works in:** current Chrome, Edge and Safari (16.4+), plus Firefox 130+ on desktop.
- **If 1080p export fails:** pick 720p under **Advanced → Output**.

## Credits

- Made by **Ahmet Bugra Avcilar** ([@abugra](https://github.com/abugra)).
- The analogue effects are original GLSL, modelled on the filters in [vhs-productions](https://github.com/dmitrykurash/vhs-productions) by Dmitry Kurash (MIT).
- MP4 muxing uses [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy (MIT), loaded from jsDelivr.
- Interface type is [Inter](https://rsms.me/inter/) by Rasmus Andersson (SIL Open Font License), served by Google Fonts.
- Inspired by the "every window opens onto another" photo edit trend.

## License

MIT © 2026 Ahmet Bugra Avcilar. See [LICENSE](LICENSE). Contributions and forks are welcome.
