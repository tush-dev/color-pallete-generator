# Color Palette Generator

A simple browser-based color palette generator built with HTML, CSS, and JavaScript.

## Features

- Generates 5 random colors at a time
- Supports `HEX` and `RGB` color formats
- Filters palette generation by tone:
  - `All Colors`
  - `Light`
  - `Dark`
- Updates the palette with one click

## Project Files

- `index.html` - app structure and controls
- `style.css` - page and palette styling
- `main.js` - color generation logic

## How to Run

1. Open `index.html` in your browser.
2. Choose a color format:
   - `HEX`
   - `RGB`
3. Choose a tone:
   - `All Colors`
   - `Light`
   - `Dark`
4. Click `Generate` to create a new palette.

## How It Works

- The app creates random RGB values.
- Tone selection limits the RGB range:
  - `Light` uses higher values
  - `Dark` uses lower values
- The selected format decides whether the color label is shown as `HEX` or `RGB`.

## Preview

Each generated palette shows 5 color cards with:

- The visual color
- The matching color code

## Future Improvements

- Copy color code to clipboard
- Add more palette sizes
- Save favorite palettes
- Add HSL support
