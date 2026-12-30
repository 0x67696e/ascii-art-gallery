# ASCII Art Gallery

Animations and pictures drawn entirely with text characters.

**▶ Visit the site: https://0x67696e.github.io/ascii-art-gallery/**

## Animations

| Piece | Description |
| --- | --- |
| [Christmas Tree](https://0x67696e.github.io/ascii-art-gallery/pieces/christmas-tree.html) | A 3D tree of 30,000 points that conjures itself into being. Twinkling lights, falling snow; drag to spin. |
| [Spinning Donut](https://0x67696e.github.io/ascii-art-gallery/pieces/donut.html) | A spinning donut whose characters change with the light. |
| [Campfire](https://0x67696e.github.io/ascii-art-gallery/pieces/fire.html) | A flickering fire: heat rises, drifts and cools. |
| [Digital Rain](https://0x67696e.github.io/ascii-art-gallery/pieces/rain.html) | Falling streams of glyphs with glowing heads and fading trails. |
| [Plasma](https://0x67696e.github.io/ascii-art-gallery/pieces/plasma.html) | Four overlapping waves in slowly shifting colors. |
| [Warp Speed](https://0x67696e.github.io/ascii-art-gallery/pieces/warp.html) | Punch through the stars at warp speed. |

## Text Art

### Mountains

```text
        *           .                    *          .
   .          /\               .
             /  \        /\                   /\        *
     *      /    \      /  \     /\          /  \
           /  /\  \    /    \   /  \   /\   /    \
      /\  /  /  \  \  /  /\  \ /    \ /  \ /  /\  \
     /  \/  /    \  \/  /  \  \      /    \  /  \  \
 ___/___/__/______\__\_/____\__\____/______\/____\__\___
   ~~    ~~~   ~    ~~~   ~~    ~   ~~~   ~~   ~~~   ~~
```

### Night Sail

```text
                          ___
        *       .       .'   '.        *
                       /  .-'  \
     .        *       |  /      |   .
                       \  '-.  /
           .            '.___.'        *
                  |\
                  | \          .
      *           |  \
                  |   \
                  |____\
         _________|_________
         \                 /
  ~~~~~~~~\_______________/~~~~~~~~~~~~
    ~~~~      ~~~~~~~~        ~~~~~
```

### Rocket

```text
           /\
          /  \
         /    \
        |  ()  |
        |      |
        |  ||  |
       /|  ||  |\
      / |      | \
     /__|______|__\
         /_/\_\
        ( (  ) )
         ) )( (
        ( (  ) )
          '  '
```

### Cactus

```text
            .-.
            | |
        .-. | |
        | | | | .-.
        | '-' | | |
        '-.   '-' |
          |   .---'
          |   |
      .---'   '---.
      |  \_____/  |
      '-----------'
```

### Cat

```text
      /\___/\
     (  =^.^= )
      )       (
     (  |   |  )
      \_|   |_/~~
```

(The Mandelbrot set is computed in your browser when the page loads.)

## How it works

- No external libraries: just HTML, CSS and JavaScript.
- The animations share a tiny renderer in `assets/ascii.js` that draws a grid of characters onto a canvas. The Christmas tree has its own 3D point-cloud renderer.
- Add `?embed` to any piece's URL for the lightweight thumbnail mode used on the front page.

## Adding a piece

1. Create an HTML file in `pieces/` and place characters each frame with `Ascii.play({ title, frame(grid, t, dt) { ... } })` (`pieces/plasma.html` is the shortest example).
2. Add one line to the `ANIMS` array in `index.html`. For text art, just add an entry to the `TEXTS` array.

## Run it locally

```sh
python3 -m http.server
# → http://localhost:8000
```
