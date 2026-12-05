# Alice's Adventures in Wonderland

An interactive story site. A fairy-tale title page explains how to read it, then each of the twelve chapters of Lewis Carroll's book is one illustrated screen in black, grey and white with one pastel object. After the title page comes a framed contents page: chapters you have read show in colour and open that chapter, and "Begin at Chapter I" starts the book. Follow the colours: clicking the coloured object moves on to the next chapter. After chapter XII comes the ending, "Wake Up, Alice Dear", where clicking the pink book (or HOME) goes back to the title page. Free scrolling is turned off, so the colours are the only way through.

Each chapter shows its number and name at the top left with a few lines from the book.

Originally made by Christina Wang in 2021; rebuilt in 2026 with new chapter art made from the original images.

## Run it

Open `index.html` in a browser. No build step or server needed.

## Files

- `index.html` – the whole site (HTML, CSS and JavaScript)
- `img/gpt/chN.webp` – the chapter pictures, kept whole
- `img/gpt/chN-hit.png` – a hidden mask of each picture's coloured object; only clicks inside it move on
- `img/gpt/layers/cover-l*.webp` – the title page picture
- `img/gpt/contents.webp` – the contents frame; `img/gpt/chN-thumb.webp` – its round chapter pictures
- `img/gpt/end.webp` – the ending page
- `img/gpt/cover.webp` – the title page
