# Elena's Art

A website for my mother, Elena Gordon, who paints in Toronto. Press play on a painting and it starts to move, like snow
falling over a winter scene.

[elenas-art.vercel.app](https://elenas-art.vercel.app) &nbsp;·&nbsp; [Gallery](https://elenas-art.vercel.app/gallery)

![Moonlit Sakura, a painting by Elena Gordon](https://elenas-art.vercel.app/paintings/moonlit-sakura.jpeg)

## How a painting moves

1. The page shows a photo of the real painting.
2. Press play and a short video, made from that photo with Runway, Luma Dream Machine or Kling, plays in exactly the same place.
3. A React effect such as snow, ink or particles carries the movement past the frame and into the page, and the background changes
   colour to suit the painting.

It's all HTML, CSS and small videos, with no WebGL.

The site is in English and Russian. It uses Next.js, TypeScript and Tailwind CSS. There's no database: each painting is a photo, a
video and a small JSON file in this repository.

## Add a painting

1. Put the photo in `public/paintings/your-slug.jpeg` and the video in `public/paintings/your-slug.mp4`.
2. Copy one of the files in `content/paintings/`, such as `moonlit-sakura.json`, to `your-slug.json` and fill it in.
3. Push to `main` and Vercel publishes it.

## Run it locally

```bash
npm install
npm run dev
```
