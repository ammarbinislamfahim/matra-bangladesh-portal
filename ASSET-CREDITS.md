# Asset credits

Every moving plate in this design is real footage of Bangladesh, cut from
freely licensed sources. Both licences require attribution; the credit also
appears in the caption printed under each plate, so it survives into the PDF
and the exported artboards.

## Footage

**চিত্র ০১ — বাঁশের সাঁকো পেরিয়ে** (`band-counter`)
**চিত্র ০২ — সন্ধ্যার নদী** (`hero-delta`)

> *Cinematic BANGLADESH in 4K — DJI Mini 2 — Part 1* by **Nishaan Ahmed**
> Wikimedia Commons · CC BY 3.0 · 3840×2160
> https://commons.wikimedia.org/wiki/File:Cinematic_BANGLADESH_in_4K_-_DJI_Mini_2_-_Part_1.webm

**চিত্র ০৩ — পদ্মা সেতু** (`band-bridge`)

> *Padma River Bridge Drone View* by **Romance Post BD**
> YouTube · Creative Commons Attribution (reuse allowed) · 1920×1080
> https://youtu.be/VMiP4EFIYBo

The CC-BY status of the YouTube source is the licence flag YouTube itself
reports for the video, not a claim made in its title. `yt-dlp` prints it as
`Creative Commons Attribution license (reuse allowed)`.

## What was done to the footage

Cut to length, cropped to the plate's aspect ratio, denoised for the encoder,
scaled to 1440px wide, and dissolved into its own first second so the loop has
no visible cut. Nothing is sped up, slowed down, reversed or composited, and
no frame contains anything that was not in the source. The duotone is a CSS
filter applied at display time, so the clip, its poster frame and the printed
still can never disagree.

`scripts/fetch-footage.sh` downloads the sources; `scripts/make-plate-videos.sh`
cuts the clips and the matching stills from them.

## State symbols

`national-emblem.svg`, `national-flag.svg` and `gov-seal.svg` are the official
artwork, not redrawings.
