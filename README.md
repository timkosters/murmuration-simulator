# Murmuration Simulator

**Birds of a feather.** Fly as one of ten thousand birds at sunset, then pull back and steer the whole flock. It runs in your browser.

**[Play it](https://www.timourkosters.com/explorations/murmuration-simulator)**

![Ten thousand starlings over a marsh at sunset](docs/whole-flock.jpg)

## Four birds, four places

| Bird | Place | Hunter | How it differs |
| --- | --- | --- | --- |
| Starling | Ham Wall, Somerset | Peregrine | Rolls into its turns, glides between bursts |
| Dunlin | The Wash, Norfolk | Merlin | Fast, low and tight; passes a turn on faster than it could react |
| Budgerigar | West MacDonnell Ranges, Australia | Two black falcons | Jinks without warning, dodges to the right |
| Red-billed quelea | Tsavo West, Kenya | Two lanner falcons | The flock rolls forward like smoke |

![A starling banking over the marsh](docs/one-bird.jpg)

## Controls

- **As one bird:** steer towards the pointer, or use the arrow keys. The blue ring is where your seven neighbours are going. Fly into it and stay there.
- **As the flock:** stroke across the birds to turn them. Press and hold, or hold space, to draw them in.
- **In between:** scroll, pinch or drag the scale on the right. Right-drag to look around.
- **Keys:** `1` one bird, `7` your neighbours, `0` everyone, `Tab` swap, `F` hunter, `B` birds, `M` the working, `S` sound (in the flock view), `C` hide the controls, `H` help.

## Run it yourself

You need [Node](https://nodejs.org) 20.11 or later.

```sh
npm start            # serves web/ at http://localhost:8000, nothing to install
```

To build the small, cacheable version for a website:

```sh
npm install
npm run build                                      # writes dist/
npm run preview                                    # serves dist/ at http://localhost:8000
npm run build -- https://example.com/some/folder   # for a real address, folder included
```

`dist/` is plain static files. Any host will do.

## How it works

- **The flock** is C compiled to WebAssembly with SIMD (`core/flock.c`). Every 50 ms or so each bird finds its seven nearest neighbours, feels the pull of the group, and may take up a neighbour's change of mind. Sixty times a second it flies, and it can only turn by rolling first.
- **The picture** is WebGL through three.js, with custom shaders for the birds, reeds, water, ground and sky.
- **The music** is made live in the browser. Each of your seven neighbours is one voice in the chord. There are no recordings.
- **The places** start from real map and elevation data. Birds, trees and reeds were made in Blender by script. The skies come from a small atmosphere and cloud renderer.

![A budgerigar over the Australian desert](docs/pick-budgerigar.jpg)

### What is real

- Seven neighbours by rank, whatever the distance: Ballerini et al., 2008
- Flight and social forces: Hildenbrandt, Carere and Hemelrijk, 2010
- How turns travel: Attanasi et al., 2014
- Alarm waves: Procaccini et al., 2011
- Dunlin passing a turn on faster than their reflexes: Potts, 1984
- Budgerigars dodging right: Schiffner et al., 2016

The remaining settings are estimates for each bird. The music and the wings beating in time around you are inventions.

## What is where

| Folder | What it holds |
| --- | --- |
| `web/` | The page itself. Works as it is, with no build step |
| `core/` | The flock in C. `npm run flock` recompiles it (needs `clang` with the wasm32 target, and `lld`) |
| `tools/` | Local server, website build, and tests that run the flock without pictures, such as `node tools/kindtest.mjs dunlin` |
| `static/` | Icons, share image and 404 page for the website build |
| `art/` | Scripts and data behind the birds, trees, reeds, skies and land. See [art/README.md](art/README.md) |

## Credits

Built with Claude Opus 5.6. Map data © OpenStreetMap contributors. Other data, code and fonts are listed in [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE) for the code and original art. The map data, elevation data, three.js and the font keep their own terms, listed in [CREDITS.md](CREDITS.md).
