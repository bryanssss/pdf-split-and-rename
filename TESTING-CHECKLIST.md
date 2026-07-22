# Testing Checklist

## Basic Upload

- [ ] A normal PDF opens and shows the correct page count.
- [ ] Drag and drop works.
- [ ] Non-PDF files are rejected.
- [ ] All page thumbnails can be selected.

## Text Area Mode

- [ ] A box can be drawn with a mouse.
- [ ] A box can be drawn on a touch screen.
- [ ] Multiple fields can be added and removed.
- [ ] The split-key field can be changed.
- [ ] Blank continuation pages stay with the previous file when carry-forward is enabled.
- [ ] Filename placeholders use selected fields.

## Automatic Detection

- [ ] Invoice number detection works on labelled invoices.
- [ ] Employee ID detection works on labelled payslips.
- [ ] Employee name detection works on labelled documents.
- [ ] Custom regular expressions work and show a friendly error when invalid.

## Other Split Modes

- [ ] Keyword mode starts a new file on each match.
- [ ] Regular-expression keyword mode works.
- [ ] Fixed page count creates correct page groups.
- [ ] One-file-per-page mode creates the expected number of files.

## Review and Download

- [ ] Every output filename can be edited.
- [ ] Empty names are highlighted.
- [ ] Duplicate names are highlighted.
- [ ] Automatic filename fixing produces unique valid names.
- [ ] Preview opens the correct pages.
- [ ] Individual download works.
- [ ] ZIP download contains every expected PDF.

## OCR

- [ ] OCR engine and language model load successfully.
- [ ] A scanned text region is detected.
- [ ] Full-page OCR works in automatic and keyword modes.
- [ ] OCR progress is visible.

## Deployment

- [ ] GitHub Actions finishes with a green tick.
- [ ] The live GitHub Pages URL loads without a blank page.
- [ ] The PayPal donation button opens the correct hosted button.
- [ ] The GitHub source link opens the correct repository.
