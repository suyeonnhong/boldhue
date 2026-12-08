# Boldhue — website redesign

A redesign of the Boldhue site, built in HTML and CSS. Three pages: home, shop and more info.

Designed and coded by Suyeon Hong, King's College London, 2025.

## Running it

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Structure

```
index.html      home
shop.html       product page
more-info.html  brand story and customer reviews
style.css       all styles
img/            images
```

## What changed from the first version

The pages used to reference image files by names that did not match the files on
disk, for example `step1.JPG` against a file saved as `step1.jpg`. Windows and
macOS ignore that difference, so the site worked locally and broke on a web
server, where filenames are case-sensitive. Filenames are now lowercase and
hyphenated, the images sit in `img/`, and the originals were resized and
recompressed, taking the folder from 34 MB to 2.4 MB.
