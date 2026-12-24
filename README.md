<p align="center"><img src="assets/logo.svg" alt="LabelFit — Designed to fit. Printed to scale." width="640"></p>

<p align="center"><strong>Precision Label Designer</strong><br>Custom-size labels. Efficient A4 layouts. Offline printing.</p>
<p align="center"><a href="index.html">Source</a> · <a href="#installation-and-running-labelfit">Installation &amp; run</a> · <a href="#quick-start">Quick start</a> · <a href="#features">Features</a> · <a href="docs/PRINTING.md">Printing guide</a></p>

## Overview

LabelFit is a standalone browser-based tool for creating physical labels for shelves, storage boxes, inventory bins and retail products. Enter the dimensions and text, choose the quantity, and arrange mixed-size labels on A4 sheets without manually positioning each label. No account, server, package installation or internet connection is required once the HTML file is downloaded.

## Interface

![LabelFit workflow illustration](assets/workflow.svg)

*Illustrative workflow, not a screenshot. Page preview zoom is independent of printed dimensions.*

## Quick start

1. On GitHub, select **Code → Download ZIP** (or download the raw `index.html`). Extract the ZIP to a local folder such as Documents/LabelFit or Downloads/LabelFit.
2. Open `index.html` in a current desktop browser. No installer or administrator access is needed.
3. Enter the width and height, independently selecting mm, cm or inch.
4. Enter one or several lines of text, select the quantity and click **Add label**.
5. Review the A4 layout, adjust margins and cutting gaps, and choose **Print / Save PDF**.
6. Print a 50 × 50 mm calibration label before bulk printing.

### Minimum requirements

| Component | Requirement |
|---|---|
| Operating system | Windows, macOS, Linux or Android with a compatible browser |
| Browser | Modern Chrome, Edge, Firefox or equivalent supporting JavaScript, CSS print styles and local storage; browser execution has not been verified for this package |
| Hardware | No dedicated GPU or server required; RAM/CPU minimum has not been benchmarked |
| Storage | Small local HTML file; extra space for PDF output if used |
| Printer | A4-capable printer for physical labels; optional for saving PDFs |
| Network | None for local HTML operation |

On Android, extract the folder and open the HTML file in a compatible browser using a file manager. Local HTML and print support varies by browser and device; Android installation and printing have not been verified. Desktop use is recommended for printing. This is not an APK or installed native application.

## Installation and running LabelFit

[**Download LabelFit (ZIP)**](https://github.com/jhelum-debug/LabelFit/archive/refs/heads/main.zip)

LabelFit does not require an installer, account, build step, Python or Node.js for normal desktop use.

### Windows

1. Download the ZIP using the link above.
2. Right-click `LabelFit-main.zip` and select **Extract All**.
3. Open the extracted `LabelFit-main` folder.
4. Double-click `index.html`, or right-click it and choose **Open with → Chrome / Edge**.
5. The application opens in your browser and can be used offline.

### macOS and Linux

1. Download and extract the ZIP into your Documents or Downloads folder.
2. Open `LabelFit-main/index.html` in a modern browser.
3. Alternatively, from a terminal with Git installed:

```bash
git clone https://github.com/jhelum-debug/LabelFit.git
cd LabelFit
```

Open `index.html` using your file manager. No build is necessary.

### Android phone or tablet

1. Download and extract the ZIP using your file manager.
2. Open `LabelFit-main/index.html` with a compatible browser.
3. If local HTML opening is unsupported, use the Termux method below.

### Android — Termux method

Install Termux from its [official distribution sources](https://github.com/termux/termux-app#installation), then run:

```bash
pkg update
pkg install git python -y
git clone https://github.com/jhelum-debug/LabelFit.git
cd LabelFit
python -m http.server 8080 --bind 127.0.0.1
```

Open **[http://127.0.0.1:8080](http://127.0.0.1:8080)** in your Android browser. Keep the Termux server running while using LabelFit. Stop it with Ctrl+C.

For subsequent sessions:

```bash
cd ~/LabelFit
python -m http.server 8080 --bind 127.0.0.1
```

To update a previously cloned copy, stop the server and run `git pull` from the LabelFit folder, provided you have no conflicting local edits.

### First use and printing

Measure your target surface, enter width and height, choose the units, enter label text and quantity, then select **Add label**. Review the A4 preview and choose **Print / Save PDF**. Set A4 portrait, 100% / actual size, no margins, and disable headers and footers. Measure a 50 × 50 mm test print before bulk printing.

### Troubleshooting

| Problem | Action |
|---|---|
| HTML opens as text | Use Open with and select a browser, not a text editor. |
| Android cannot open a local file | Use the Termux local server instructions. |
| Localhost page does not load | Confirm the server is running and the URL uses port 8080. |
| Address already in use | Stop the previous server or use another port in both the command and URL. |
| Printed size is wrong | Disable fit-to-page and driver scaling; print and measure the test label. |
| Saved labels are missing | Use the same browser and URL or file location; check whether site data was cleared. |

Android browser compatibility and actual printer output remain unverified for this package. Termux is optional and the application is not a native APK.

## Features

| Feature | What it does |
|---|---|
| Custom dimensions | Independent width and height in mm, cm or inch; internal geometry uses millimeters. |
| Multi-line labels | Multiple names or text lines inside a single label. |
| Live preview | See dimensions and text formatting before adding a label. |
| Text case | Uppercase by default, lowercase or original capitalization. |
| Alignment | Auto (single line centered, multiple lines left), left or center. |
| Automatic text fitting | Adjusts font size and horizontal scaling to fit available space; warns about small text. |
| Typography | Optional font-size limit in points; bold sans-serif rendering. |
| Borders | Adjustable 0–2 mm border. |
| Size presets | 30×30, 30×40, 50×50, 75×38 and 100×100 mm. |
| Calibration | Add a 50×50 mm test label to verify actual printed size. |
| Quantity | 1–500 copies per entry. |
| Editing | Edit an existing label from the list or click its page preview. |
| Duplicate protection | Warns about matching text and dimensions before adding another entry. |
| Duplicate / remove | Copy or remove entries directly. |
| Undo / clear | Up to 30 in-session checkpoints; confirmation before clearing. |
| Paper-saving packing | Tries several ordering heuristics, with optional rotation, to reduce sheet count. Not a proof of globally optimal packing. |
| Easy cutting | Alternative rectangular splitting strategy for simpler cutting layouts. |
| Printer margin | Configurable 0–30 mm. |
| Cutting gap | Configurable 0–10 mm. |
| Rotation | Optional 90° rotation for mixed-size packing. |
| Multi-page preview | Page dimensions, page navigation and print-area guides. |
| Zoom | Fit page, 50%, 75%, 100% and 150%. |
| Layout statistics | Label count, sheet count and percentage of total A4 area occupied. |
| Light / dark mode | System, light and dark appearance; paper remains white. |
| Local persistence | Label entries and theme are saved in browser local storage when available. |
| Print / PDF | Uses the browser print dialog; PDF saving depends on browser/OS support. |
| Keyboard shortcut | Ctrl+Enter adds or updates the current label. |

## Printing accurately

Use A4 portrait, 100% / actual size, no browser margins, and disable headers and footers. Configure physical printer margins inside LabelFit. Print and measure the calibration label with a ruler. Printer drivers may apply scaling or have non-printable margins. See [printing guide](docs/PRINTING.md).

## Privacy and architecture

The application is one HTML file with embedded CSS and JavaScript. It contains no external libraries, remote API calls or analytics. The browser's local storage is best-effort and may differ for local files; moving the file or clearing browser data may remove access to saved labels. Undo history is session-only. No customer or shop data is bundled. Printer software and browser settings are outside the application's control.

## Project structure

```
LabelFit/
  index.html          Standalone application
  README.md           Product and setup documentation
  assets/             Branding and workflow illustration
  docs/PRINTING.md     Calibration and printing guide
  CHANGELOG.md         Release history
  .gitignore           Local and sensitive file exclusions
```

## Development

Open `index.html` in a browser; edit HTML, CSS and JavaScript in a text editor. No build step. Optionally serve locally with `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000`. Python is optional, not a runtime requirement for opening the file directly.

## Known limitations and roadmap

- A4 portrait only; packing uses heuristics and cannot guarantee minimum waste.
- No built-in portable project export/import, barcode generation, photo-to-label measurement or mobile photo inbox in this source version.
- No native APK, direct printer-driver integration or automated physical calibration.
- Large batches may take longer to lay out; performance limits are not benchmarked.
- Future candidates: reusable templates, portable projects, additional paper formats and local photo-assisted workflow.

## License

No open-source license has been selected by the owner. Publication does not itself grant redistribution or modification rights.