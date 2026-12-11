# JPEG-konverter

Képeket és PDF-oldalakat alakít JPEG formátumba, az eredeti pixelméret megtartásával. Akárhány fájl vagy egész mappa behúzható, a kész képek egyenként vagy egy ZIP-ben tölthetők le.

Minden a böngészőben történik: a képek nem kerülnek fel semmilyen szerverre.

## Támogatott formátumok

PNG, WebP, GIF, BMP, AVIF, HEIC/HEIF, TIFF, SVG, ICO, JPEG és PDF.

- **PDF:** minden oldal külön JPEG lesz, a választott felbontással (72–600 DPI).
- **Átlátszó részek:** a JPEG nem ismeri az átlátszóságot, ezeket a választott színnel (alapból fehérrel) tölti ki.
- **Animált GIF / WebP:** az első képkocka lesz JPEG.

## Használat

- **Online:** a GitHub Pages címen, ha be van kapcsolva.
- **Saját gépen:** töltsd le az `index.html`-t, és nyisd meg böngészőben.

A PDF-, HEIC- és TIFF-dekódolót az oldal CDN-ről tölti be (cdnjs, jsdelivr), ezekhez internetkapcsolat kell. A többi formátum internet nélkül is működik.

## Felhasznált könyvtárak

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0)
- [heic2any](https://github.com/alexcorvi/heic2any) (MIT)
- [UTIF.js](https://github.com/photopea/UTIF.js) (MIT)
