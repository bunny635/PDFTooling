# PDFTooling

### Free. Private. Simple PDF Tools.

PDFTooling is a free, browser-based PDF utility platform designed to make working with PDF documents simple, fast, and secure.

Merge, split, rotate, delete, and reorder PDF pages, or convert JPG images into PDF documents. All document processing happens locally in your browser, keeping your files on your device.

**No account required. No document uploads. No paid conversion APIs.**

---

## ✨ Features

### Available PDF Tools

| Tool | Description | Status |
|---|---|---|
| Merge PDF | Combine multiple PDF files into one document. | ✅ Available |
| Split PDF | Extract selected pages or split a PDF into separate documents. | ✅ Available |
| Rotate PDF | Rotate PDF pages to the desired orientation. | ✅ Available |
| Delete PDF Pages | Remove unwanted pages from a PDF document. | ✅ Available |
| Reorder PDF Pages | Rearrange pages into your preferred order. | ✅ Available |
| JPG to PDF | Convert one or multiple JPEG images into a PDF document. | ✅ Available |
| Word to PDF | Convert DOCX documents into PDF using a custom browser-based engine. | 🚧 In Development |

### Additional Capabilities

- Browser-based document processing.
- Multiple file selection.
- Drag-and-drop file handling where supported.
- Responsive user interface.
- Light and dark themes.
- PDF page manipulation.
- Local file downloads.
- Lazy-loaded processing modules.
- Input validation and error handling.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| Tailwind CSS | Styling and responsive design |
| React Router | Application navigation |
| pdf-lib | PDF creation and manipulation |
| fflate | ZIP archive processing for DOCX documents |
| DOMParser | Browser-native XML parsing |
| Vitest | Automated testing |
| Cloudflare Pages | Deployment platform |

---

## 🔒 Privacy & Security

Privacy is a core principle of PDFTooling.

We aim to process documents entirely on the user's device rather than uploading them to external conversion servers.

Our privacy-focused architecture includes:

- No backend document-processing server.
- No database required for document conversion.
- No external document-conversion API.
- Local browser-based PDF processing.
- Input file validation.
- File-size and processing limits.
- Protection against unsafe DOCX archive structures.
- No execution of document-provided macros or scripts.
- No fetching of external document resources.
- Lazy loading of processing modules.

**Your documents stay on your device during supported conversion workflows.**

Security protections are continuously being developed and tested. No software can guarantee absolute security.

---

## 📁 Project Structure

```text
PDFTooling/
│
├── public/
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │
│   ├── config/
│   │   └── toolRegistry.js
│   │
│   ├── pages/
│   │   └── ToolWorkspace.jsx
│   │
│   ├── processors/
│   │   ├── mergePdf.js
│   │   ├── splitPdf.js
│   │   ├── rotatePdf.js
│   │   ├── deletePages.js
│   │   ├── reorderPdf.js
│   │   ├── jpgToPdf.js
│   │   │
│   │   └── word/
│   │       ├── constants.js
│   │       ├── docxArchiveReader.js
│   │       ├── xmlParser.js
│   │       ├── documentModel.js
│   │       └── index.js
│   │
│   ├── hooks/
│   ├── utils/
│   ├── test/
│   └── App.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

*The structure above represents the main architectural areas. Exact filenames and folders may evolve as development continues.*

---

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS version recommended)
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/bunny635/PDFTooling.git
```

### 2. Open the Project

```bash
cd PDFTooling
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### 5. Create a Production Build

```bash
npm run build
```

### 6. Run Tests

```bash
npm run test
```

Check the project's `package.json` for the exact available test scripts.

---

## 🧪 Testing

PDFTooling uses Vitest for automated testing.

The reported development status after PDF-07A:

- **318 passing tests**
- **21 test suites**
- Production build completed successfully.
- Six existing PDF tools remain available.
- DOCX archive reader and normalized document model implemented.

These figures reflect the reported development test results and may change as new features are added.

---

## 🗺️ Development Roadmap

### Completed

- [x] Merge PDF
- [x] Split PDF
- [x] Rotate PDF
- [x] Delete PDF Pages
- [x] Reorder PDF Pages
- [x] JPG to PDF

### In Development

- [x] PDF-07A: Secure DOCX archive reader.
- [ ] PDF-07B: Text layout and basic PDF rendering.
- [ ] PDF-07C: Document pagination and page layout.
- [ ] PDF-07D: Images, lists, and tables.
- [ ] PDF-07E: Workspace integration and security verification.

### Future Improvements

- Real-browser compatibility testing.
- Performance optimization.
- Accessibility improvements.
- Additional PDF utilities.
- Improved document-format support.

---

## 🌐 Deployment

PDFTooling is designed for static hosting and is intended for deployment using Cloudflare Pages.

The production build is generated using:

```bash
npm run build
```

The resulting `dist` directory contains the production files.

No dedicated backend server is required for the supported browser-based processing features.

---

## 🤝 Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

Before contributing:

1. Review the existing project architecture.
2. Follow the established coding patterns.
3. Preserve the privacy-first architecture.
4. Avoid unnecessary dependencies.
5. Include tests for new functionality.
6. Run the production build before submitting changes.

---

## 📄 License

A repository license has not yet been specified here.

Before distributing or reusing this project, add an appropriate root-level `LICENSE` file and verify the licenses of all included dependencies.

---

## 🎯 Project Vision

Our goal is to build a free, reliable, privacy-focused document utility platform that makes everyday PDF operations accessible to everyone.

We believe document tools should be simple, secure, and accessible without requiring users to upload their private files to external servers.

**PDFTooling — Your Documents. Your Device. Your Control.**

---

**GitHub Repository:** https://github.com/bunny635/PDFTooling
