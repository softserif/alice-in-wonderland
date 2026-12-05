# Alice's Adventures in Wonderland

An interactive story site. A fairy-tale title page explains how to read it, then each of the twelve chapters of Lewis Carroll's book is one illustrated screen in black, grey and white with one pastel object. Follow the colours: clicking the coloured object scrolls down to the next chapter, and chapter XII loops back to the start. Free scrolling is turned off, so the colours are the only way through.

Each chapter shows its number and name at the top left with a few lines from the book. On a desktop the scenes are cut into back, middle and front layers that drift slightly with the mouse, like a paper theatre.

Originally made by Christina Wang in 2021; rebuilt in 2026 with new chapter art made from the original images.

## Run it

Open `index.html` in a browser. No build step or server needed.

## Files

- `index.html` – the whole site (HTML, CSS and JavaScript)
- `img/gpt/chN-bg.webp` – chapter backgrounds; `img/gpt/chN-el.webp` – the clickable coloured objects (only their coloured pixels respond to clicks)
- `img/gpt/layers/` – the back, middle and front layers used for the parallax
- `img/gpt/cover.webp` – the title page
