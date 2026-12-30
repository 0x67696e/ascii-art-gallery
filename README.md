# ASCII Art Gallery

Small animations and pictures made only out of text characters.

Site: https://0x67696e.github.io/ascii-art-gallery/

## Animations

| Piece | Description |
| --- | --- |
| [Christmas Tree](https://0x67696e.github.io/ascii-art-gallery/pieces/christmas-tree.html) | A 3D Christmas tree made of about 30,000 points. It builds itself when the page opens, and you can drag to spin it. |
| [Spinning Donut](https://0x67696e.github.io/ascii-art-gallery/pieces/donut.html) | A spinning donut. Each character depends on how much light hits that spot. |
| [Campfire](https://0x67696e.github.io/ascii-art-gallery/pieces/fire.html) | A campfire. Heat drifts up from the bottom and cools on the way. |
| [Digital Rain](https://0x67696e.github.io/ascii-art-gallery/pieces/rain.html) | Columns of random characters falling down the screen. |
| [Plasma](https://0x67696e.github.io/ascii-art-gallery/pieces/plasma.html) | Four sine waves added together and turned into characters and colors. |
| [Warp Speed](https://0x67696e.github.io/ascii-art-gallery/pieces/warp.html) | Stars rushing past, as if you're flying at warp speed. |

## Text art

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

- It uses plain HTML, CSS and JavaScript, without any outside libraries.
- The animations share a tiny renderer in `assets/ascii.js` that draws a grid of characters onto a canvas. The Christmas tree has its own 3D point-cloud renderer.
- Adding `?embed` to a piece's URL switches it to the lighter thumbnail mode that the front page uses.

## Adding a piece

1. Create an HTML file in `pieces/` and place characters each frame with `Ascii.play({ title, frame(grid, t, dt) { ... } })` (`pieces/plasma.html` is the shortest one to copy from).
2. Add one line to the `ANIMS` array in `index.html`. For text art, add an entry to the `TEXTS` array instead.

## Run it locally

```sh
python3 -m http.server
# → http://localhost:8000
```
