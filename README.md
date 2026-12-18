# Happy Republic Day

An animated web page celebrating India's Republic Day. The saffron, white and green bands of the tricolour grow across the screen, and the Ashoka Chakra spins in the centre.

## Built with

- HTML
- CSS animations

No JavaScript and no build step — it is a plain static page.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page structure: the heading, the three colour bands and the Ashoka Chakra image. |
| `you.css` | The styling and animations — the bands growing to full width and the Chakra spinning. |
| `Ashok-chakra.jpg` | The Ashoka Chakra image shown in the centre of the page. |

## How it works

Each colour band starts at zero width and animates to the full width of the screen over two seconds, alternating the direction it grows from. The Ashoka Chakra then fades in at the centre and rotates continuously, using `mix-blend-mode: multiply` so it sits naturally over the white band.

## Run it

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
