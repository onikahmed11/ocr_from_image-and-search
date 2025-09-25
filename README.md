# OCR Image Search (PHP)

A tiny web app to OCR images in a folder and search text across them.

## Requirements
- PHP 7.4+ with SQLite3 enabled
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed and in PATH
- Web server user can execute `tesseract` and write to the project directory

## Setup
1. Unzip this folder on your PHP-enabled server (e.g., Apache, Nginx + PHP-FPM).
2. Create a folder named `images` next to `index.php` and drop your image files there.
3. Visit `index.php` in your browser.
4. Click **Index images** to OCR them, then use the search box.

> Supported image types by default: jpg, jpeg, png, webp, tif, tiff, bmp, gif, pbm, pgm, ppm.

## Config
Open `index.php` and adjust these if needed:
- `IMAGES_DIR` – absolute path to your images folder (default: `./images`).
- `OCR_LANG` – Tesseract languages, e.g., `eng`, `eng+deu`.

## Notes
- OCR text is stored in `data.sqlite`.
- Re-indexing skips images whose modified time hasn't changed.
- Thumbnails will show only if images are inside this project folder (so they can be served).

## Troubleshooting
- If you see "Tesseract is not available", ensure `tesseract -v` works for the web server user.
- On Linux you might need to install: `sudo apt-get install tesseract-ocr` and language packs like `tesseract-ocr-eng`.
