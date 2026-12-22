Wyrt & Wyrd website
===================

Plain HTML and CSS. No build step, nothing to install.

  index.html       home page
  herbarium.html   the series, one entry per plate
  about.html       about, stockists, contact
  css/style.css    all the styling (colours are at the top)
  img/             plate pictures and the mark

To edit: open any .html file in a text editor, change the words, save, refresh the browser.

To swap a picture: save your photo into img/ with the same name as the one it replaces
(e.g. img/plate-i02-rosemary.jpg), portrait, roughly 720 x 1080.

To add a plate: copy one <article class="entry"> block in herbarium.html and one
<a class="card"> block in index.html, then change the number, names and picture.

To put it online for free (Cloudflare Pages):
  1. dash.cloudflare.com > Workers & Pages > Create > Pages > Upload assets
  2. drag this whole folder in
  3. Custom domains > add wyrtandwyrd.co.uk
