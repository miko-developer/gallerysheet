# Aperture: Image & Video Gallery (Gallery Sheet)

A responsive gallery styled like a photographer's contact sheet, built with plain HTML, CSS and JavaScript. I built it during my CodeAlpha Frontend Development Internship.

**[Live demo](https://gallerysheet.netlify.app/)**

## Features

- Masonry gallery with reveal-on-scroll animation
- Category filters and live search by title, tag or category
- Full-screen viewer with previous and next, keyboard arrows and swipe
- Ten visual filters for photos
- Favorites saved in the browser
- Share, copy link and open the original file
- Dark and light mode, remembered between visits
- Video previews on hover
- Cards can be opened from the keyboard

## How it works

The media list lives in `script.js`. JavaScript builds the gallery from that list, then filters and searches it without reloading the page. Favorites and the theme are stored in `localStorage`.

## Project structure

```
index.html     Page structure
styles.css     Design and responsive layout
script.js      Data, rendering and interactions
netlify.toml   Deployment settings
```

## Run it locally

No installation or build step is needed. Clone the repository and open `index.html` in your browser.

## Credits

Sample photos come from [Lorem Picsum](https://picsum.photos). Sample videos are loaded from MDN shared assets. *Sintel* and *Tears of Steel* are by the Blender Foundation (CC BY 3.0). Titles and descriptions are placeholder text.

## Author

Michael Addisu, Front-End Engineer
