# Alice's Adventures in Wonderland

An interactive story site. A fairy-tale title page explains how to read it, then each of the twelve chapters of Lewis Carroll's book is one illustrated screen in black, grey and white with one pastel object. Follow the colours: clicking the coloured object scrolls down to the next chapter, and chapter XII loops back to the start. Free scrolling is turned off, so the colours are the only way through.

Each chapter shows its number and name at the top left with a few lines from the book.

Originally made by Christina Wang in 2021; rebuilt in 2026 with new chapter art made from the original images.

## Run it

Open `index.html` in a browser. No build step or server needed.

## Files

- `index.html` – the whole site (HTML, CSS and JavaScript)
- `img/gpt/chN.webp` – the chapter pictures, kept whole
- `img/gpt/chN-hit.png` – a hidden mask of each picture's coloured object; only clicks inside it move on
- `img/gpt/layers/cover-l*.webp` – the title page picture
- `img/gpt/cover.webp` – the title page
