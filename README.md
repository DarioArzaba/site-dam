<br />
<div align="center">
    <h3 align="center">DAM - Arte y Vida</h3>
    <p align="center">
        Online gallery for the drawings, paintings and photographs of Dario Arzaba Mosqueda.
        <br />
        <a href="https://art.darioarzaba.com"><strong>Visit the site »</strong></a>
        <br />
    </p>
</div>

## About

A minimal, image-first gallery built with React, Vite and Tailwind CSS, deployed as a Cloudflare Worker. The artwork and photos are stored in Cloudflare R2 instead of the repo, so the collection can grow without bloating the build.

## Installation

1. Clone the repo
   ```sh
   git clone https://github.com/DarioArzaba/site-dam
   cd site-dam
   ```
2. Install dependencies
   ```sh
   npm install
   ```
3. Run the development server (uses the sample data in `public/data` and `public/photosdata`)
   ```sh
   npm run dev
   ```
4. Build and deploy to Cloudflare (requires the `dam-data` R2 bucket bound as `PAINTINGS_BUCKET`)
   ```sh
   npm run build
   npx wrangler deploy
   ```

## Usage

The Worker (`worker.js`) serves four routes from the R2 bucket and lets every other path fall through to the single-page app:

| Route | R2 prefix | Content |
|---|---|---|
| `/images/*` | `images/` | Artwork images |
| `/photos/*` | `photos/` | Photographs |
| `/data/data-N.json` | `data/` | Artwork metadata, in chunks of 100 |
| `/photosdata/photosdata-N.json` | `photosdata/` | Photo metadata, in chunks of 100 |

To add a piece, upload the image to the matching prefix and add an entry to the last chunk:

```json
{
  "id": 1,
  "title": "Abstracto",
  "year": "",
  "medium": "Dibujo Lapiz",
  "description": "Boceto",
  "imageUrl": "/images/Abstracto1.avif",
  "palette": ["#242423", "#484846", "#363635", "#6C6C6A", "#C4C4C3"]
}
```

## License

Distributed under the [MIT License](https://mit-license.org/).

## Contact

Dario Arzaba - [dario.arzaba@gmail.com](mailto:dario.arzaba@gmail.com)
