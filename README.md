# ✂️ PDF Split & Rename

A free, privacy-focused web application that splits one large PDF into separate documents and automatically renames every result using text found inside the PDF.

## 🚀 Use PDF Split & Rename Online

**No installation, registration or account is required.**

[![Open PDF Split & Rename](https://img.shields.io/badge/Open%20PDF%20Split%20%26%20Rename-Use%20Online-b8f43e?style=for-the-badge&logo=googlechrome&logoColor=07111f)](https://bryanssss.github.io/pdf-split-and-rename/)

### 👉 [Open the free PDF splitter in your browser](https://bryanssss.github.io/pdf-split-and-rename/)

Your PDF document is processed locally inside your browser. It is not uploaded to a PDF Split & Rename server.

## ✨ Features

- **Split PDF by selected text area** — Draw a box around a name, invoice number, employee ID or another value.
- **Multiple filename fields** — Select several areas and use placeholders such as `{employeeName}-{payPeriod}`.
- **Automatic invoice-number detection** — Search every page for common invoice labels and references.
- **Automatic employee detection** — Detect employee IDs, staff IDs and labelled employee or recipient names.
- **Multi-page document detection** — Start a new file when the chosen identifier changes.
- **Carry-forward grouping** — Keep blank continuation pages with the previous detected document.
- **Split PDF by keyword** — Start a new output PDF whenever normal text or a regular-expression pattern appears.
- **Split by fixed page count** — Create one file every 1, 2, 3 or more pages.
- **One file per page** — Separate every page immediately.
- **Optional OCR fallback** — Read scanned PDFs when normal selectable text is unavailable.
- **Filename templates** — Use detected values, page ranges, document numbers, original filenames and dates.
- **Editable output names** — Review and change every filename before generation.
- **Duplicate and empty-name warnings** — Detect filename problems before downloading.
- **Automatic filename repair** — Fix empty, duplicate and Windows-incompatible filenames.
- **Preview and individual download** — Open or download any planned PDF before creating the ZIP.
- **ZIP download** — Receive all generated PDF files in one archive.
- **Reusable local templates** — Save text boxes and settings in the browser for recurring document layouts.
- **Page thumbnails** — Inspect every page and move quickly through the source PDF.
- **No account, watermark or subscription** — The complete tool remains free.
- **Responsive dark interface** — Works in modern desktop, tablet and mobile browsers.

## 🔐 Privacy

The app processes PDF content locally with browser-based JavaScript.

- The selected PDF is not uploaded to this project.
- Generated files are created on the user's device.
- Saved templates contain settings and box positions, not PDF documents.
- The website downloads pinned JavaScript libraries from jsDelivr.
- Optional OCR downloads a Tesseract language model and processes the page locally.

For highly sensitive work, use a trusted device and close the tab after downloading the results.

## 📖 How to Use

1. Upload one combined PDF.
2. Choose **Text or ID changes**, **Keyword**, **Fixed page count**, or **One file per page**.
3. Select a text area or choose an automatic detection rule.
4. Enter a filename template.
5. Analyse the PDF.
6. Review the page groups and output filenames.
7. Download all separate PDFs in a ZIP archive.

## 🧩 Filename Template Examples

```text
{value}
{employeeName}-{payPeriod}
Invoice-{invoiceNumber}
{originalName}-{documentNumber}-pages-{startPage}-{endPage}
```

Common placeholders:

- `{value}` — Main detected identifier
- `{match}` — Keyword or regular-expression match
- `{startPage}` and `{endPage}` — Source page range
- `{pageCount}` — Number of pages in that output document
- `{documentNumber}` — Output sequence number
- `{originalName}` — Original PDF filename without `.pdf`
- `{date}` — Current date in `YYYY-MM-DD` format
- `{yourFieldName}` — Any custom selected text area

## 💛 Support This Free Project

PDF Split & Rename is free and open source. Donations are optional and every feature remains free.

[![Donate with PayPal](https://img.shields.io/badge/Donate%20with-PayPal-ffc439?style=for-the-badge&logo=paypal&logoColor=111111)](https://www.paypal.com/donate/?hosted_button_id=YE9H5NCNLWU38)

## 🌐 Live Website

[https://bryanssss.github.io/pdf-split-and-rename/](https://bryanssss.github.io/pdf-split-and-rename/)

## 🛠️ Technology

| Library | Purpose |
|---|---|
| [PDF.js](https://mozilla.github.io/pdf.js/) | PDF rendering and browser text extraction |
| [pdf-lib](https://pdf-lib.js.org/) | Copying source pages into new PDF files |
| [Tesseract.js](https://tesseract.projectnaptha.com/) | Optional in-browser OCR for scanned pages |
| [JSZip](https://stuk.github.io/jszip/) | Creating the ZIP archive |
| [FileSaver.js](https://github.com/eligrey/FileSaver.js/) | Browser downloads |

The dependency versions are pinned in `index.html` and `app.js` so the static project requires no npm installation or build command.

## 📁 Project Structure

```text
pdf-split-and-rename/
├── .github/workflows/deploy.yml
├── assets/
│   ├── favicon.svg
│   └── social-preview.svg
├── .gitignore
├── .nojekyll
├── app.js
├── DEPLOY-GUIDE.md
├── index.html
├── LICENSE
├── manifest.webmanifest
├── README.md
├── robots.txt
├── SEO-KEYWORDS.md
├── sitemap.xml
└── styles.css
```

## 🚀 Deploying to GitHub Pages

The repository includes an official GitHub Pages Actions workflow. See [DEPLOY-GUIDE.md](DEPLOY-GUIDE.md) for exact beginner-friendly Windows instructions.

## 🤝 Contributing

Bug reports and improvements are welcome. Please avoid adding server uploads or tracking that would weaken the privacy-focused design.

## 📝 Licence

MIT Licence. See [LICENSE](LICENSE).

---

<p align="center"><strong><a href="https://bryanssss.github.io/pdf-split-and-rename/">Open PDF Split & Rename Online</a></strong></p>
<p align="center">No installation • Free to use • Open source</p>
