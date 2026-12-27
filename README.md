# Testing

## Plush Valley screen size test

A copy of Plush Valley Remastered with a panel for trying smaller screens. Produced by Jack Orville Rose Jr.

- **Full, Half the pixels, A quarter** change how much of the screen is drawn.
- **Edges** switches between a black border and stretching the picture to fill the screen.
- **Time all three** measures how long one frame takes at each size.
- **Heavy game test** plays a night storm on a crowded farm by itself for about two minutes, then shows the FPS and speed at each size. **Copy results** copies the numbers.

To try it on your own computer, run `python -m http.server` in this folder and open http://localhost:8000. Opening the file directly won't work, because browsers block that.

The game's credits and licenses are in `plush-valley/LICENSES.txt`.
