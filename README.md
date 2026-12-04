# DWG Viewer: open 2D DWG and DXF drawings in your browser

![Version](https://img.shields.io/badge/version-1.0.0-blue) ![Users](https://img.shields.io/badge/users-402-green) ![Rating](https://img.shields.io/badge/rating-not%20rated%20yet-lightgrey) ![License](https://img.shields.io/badge/license-GPL--3.0-informational)

DWG Viewer is a Chrome extension that opens .dwg and .dxf drawings in a browser tab and renders them on your own machine. Parsing and drawing happen locally, so the file never leaves the computer. It is built for quick checks of plans and technical drawings, for people who don't have CAD software at hand, and it requires Chrome 116 or newer.

> **📦 Install DWG Viewer from Chrome Web Store** — free, one click, no sign-up: https://chromewebstore.google.com/detail/dwg-viewer/hnggijihdepajfkjoeglkpjgionnpeoj

<p align="center">
  <img src="dwg-viewer-floor-plan.png" alt="cad viewer showing a colored floor plan in Chrome">
</p>

<!-- СКРИН: открытый план этажа в табе Chrome на тёмном фоне: цветные линии, штриховка, размеры и текст; вкладка развернута, интерфейс расширения виден целиком -->

## What it does

Files open through the toolbar button or by drag and drop. Clicked .dwg and .dxf links on web pages open the same way. The extension renders model space with colors, linetypes, text, dimensions and hatches, the way the drawing was authored. Pan and zoom work freely. The layer panel toggles single layers and can show or hide everything at once, which helps when a drawing arrives crowded with annotations. The background switches between dark and light, and the current view can go to a printer or into a PDF.

Several things stay out of scope, and the listing says so plainly. There is no editing or measuring. 3D models and format conversion are not supported. External references and embedded images are not loaded, fonts missing from the system are replaced with fallbacks, and large or damaged files may fail to open. The PDF export captures the view as a picture, so text inside it cannot be selected or edited.

## How it works

Drop a file on the tab or pick it through the icon. The third path matters when drawings arrive as links: click a .dwg or .dxf link on any page and DWG Viewer fetches that link with the site's own cookies. This explains the broad install warning; the extension reads the address of the clicked link, nothing else from the page. Closing the tab clears the drawing from memory.

<p align="center">
  <img src="screenshots/dxf-viewer-layer-panel.png" alt="dwg reader layer panel with dark background">
</p>

<!-- СКРИН: панель слоёв поверх чертежа: часть слоёв выключена, рядом кнопки show all и hide all, внизу статус-бар с количеством объектов -->

## Features

- Opens .dwg and .dxf files from the toolbar button or by drag and drop
- Opens .dwg and .dxf links clicked on any web page
- Free pan and zoom across the drawing
- Layer panel: toggle single layers, show all, hide all
- Dark and light background
- Status bar with object counts, plus a banner listing skipped object types
- Print or save the current view to PDF with the visible layers you had on screen; the file name and the date are added to the export
- Interface translated into 52 languages
- Runs wherever Chrome 116 or newer runs: macOS, Windows, Linux, ChromeOS

## Who it's for

Contractors opening an emailed drawing before replying. Buyers checking a supplier catalog. Machinists confirming a CNC export before cutting. Students reading a plan handed out in class. The pattern is a drawing that needs to be seen once, on a machine where CAD is not installed or cannot be installed.

## Who should skip it

Working drafters should stay in their CAD application. This extension does not edit drawings or take measurements, and there is no 3D view or format converter. If a drawing depends on external references, expect gaps, because references are not loaded. Custom fonts fall back to defaults. Drawings behind Google Drive or Dropbox share links do not open directly, and a damaged file cannot be repaired here.

## FAQ

**How to open dwg file in Chrome without installing CAD?**
Install the extension once from the Chrome Web Store. After that, pick the file through the icon or drag it onto the tab. A .dwg link on a web page opens with one click as well. No account and no sign-up are involved at any step.

**Does it read DXF too?**
Yes. The same tab works as a dxf reader for exports from CNC machines and other CAD software. Layer toggling and PDF export behave the same way.

**Where do my drawings go?**
Nowhere. They are rendered locally and never uploaded. Closing the tab clears them; only your settings are stored.

<p align="center">
  <img src="screenshots/dwg-file-viewer-print-pdf.png" alt="dxf file viewer printing the current view to PDF">
</p>

<!-- СКРИН: диалог печати или сохранения PDF поверх чертежа: виден текущий масштаб, включенные слои, имя файла и дата в имени экспорта -->

## Privacy

The store listing declares no data collection, and the code follows it. Drawings stay on the machine and no account is involved; the only stored data is your UI settings. The developer states that data is neither collected nor sold and that the extension is not used for purposes unrelated to viewing drawings. The broad host permission exists to fetch a clicked drawing link with that site's cookies, and page content is never read. The code is published under GPL-3.0 in this repository, so the claims above can be checked directly. The privacy page linked below covers each case in detail.

## Links

- **Install** — Chrome Web Store: https://chromewebstore.google.com/detail/dwg-viewer/hnggijihdepajfkjoeglkpjgionnpeoj — free, one click, no sign-up.
- **Privacy** — what DWG Viewer does and doesn't collect: https://pinwisp.com/dwg-viewer/privacy/
- **More free tools** — [pinwisp.com](https://pinwisp.com) — other small, useful utilities from the same developer.

If DWG Viewer helped you check a drawing without CAD, a short review on the store page helps the next user find it faster than any store search.
