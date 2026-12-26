<div align="center">
  <img src="assets/logo-banner3.png" alt="PIC LEANER" width="100%">
</div>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Canvas API](https://img.shields.io/badge/Canvas_API-E34F26?style=flat-square&logo=html5&logoColor=white)
![JSZip](https://img.shields.io/badge/JSZip-333333?style=flat-square&logo=javascript&logoColor=white)
![WebP](https://img.shields.io/badge/WebP-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

*A lightweight, browser-based image compression tool that helps reduce image file sizes while maintaining control over output quality and dimensions.*

***PIC Leaner*** *allows users to compress multiple images, compare original and compressed versions through an interactive preview, and download individual results or export everything as a ZIP archive.*

## Features

- **Multiple Image Uploads:** Upload multiple images using drag-and-drop or file browsing.
- **Adjustable Compression:** Control image quality from 5% to 100%.
- **Multiple Output Formats:** Export images as JPEG, WebP or PNG.
- **Image Scaling:** Resize images to 100%, 75%, 50% or 25% of their original dimensions.
- **Live Image Comparison:** Compare original and compressed images using an interactive comparison slider.
- **Compression Statistics:** View original size, compressed size and the percentage of space saved.
- **Individual Downloads:** Download the currently previewed compressed image.
- **Bulk ZIP Export:** Compress multiple images and package the results into a single ZIP archive.
- **Browser-Based Processing:** Process images locally using native browser APIs.

## Preview

*The application provides a side-by-side comparison interface with a draggable slider to inspect the differences between the original and compressed images.*

*Compression statistics are displayed alongside the preview to help evaluate the resulting file size.*

## Tech Stack

- **HTML5** – Application structure.
- **CSS3** – Responsive layout and interface styling.
- **JavaScript** – Image processing and application functionality.
- **Canvas API** – Image resizing and compression.
- **JSZip** – Generating ZIP archives for batch exports.
- **File API** – Handling uploaded images.
- **Blob API** – Creating downloadable compressed images.

## Compression Options

| Option | Available Settings |
|---|---|
| Quality | 5% – 100% |
| Output Format | JPEG, WebP, PNG |
| Scale | 100%, 75%, 50%, 25% |
| Upload | Multiple images |
| Export | Individual image or ZIP archive |

## Project Structure

```text
pic-leaner/
│
├── index.html
├── layout.css
├── app.js
└── README.md
```

## Getting Started

### Requirements

- A modern web browser.
- An internet connection to load the JSZip CDN dependency.

### Clone the Repository

```bash
git clone https://github.com/Vimal9RAM-NAP/pic-leaner.git
cd pic-leaner
```

### Run the Application

Open `index.html` in your browser.

*Alternatively, use a local development server:*

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## How to Use

1. Open PIC Leaner in your browser.
2. Upload one or more images using the upload area.
3. Adjust the compression quality.
4. Select your preferred output format.
5. Choose the desired image scaling percentage.
6. Inspect the original and compressed image using the comparison slider.
7. Review the compression statistics.
8. Download the compressed image or export all uploaded images as a ZIP archive.

## How It Works

1. PIC Leaner uses the browser's native Canvas API to process uploaded images.
2. The application loads an image, draws it onto a canvas at the selected dimensions, and exports the resulting image as a Blob using the selected output format.
3. The quality setting is passed to the browser's image encoder. Its effect depends on the selected format and browser implementation.
4. For batch exports, each uploaded image is processed using the selected settings and added to a ZIP archive through JSZip.
5. All image processing happens locally in the browser. Images do not need to be uploaded to an external image-processing server.

## License

This project is open source and available under the `MIT License`
