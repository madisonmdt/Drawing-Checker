# ASME Y14.5 Drawing Checker

A lightweight, browser-based prototype tool to help review engineering drawings against common ASME Y14.5 practices (primarily the 2018 edition). This is intended for educational purposes and not for profit. It is our first try using Grok.

## What it does 

- **Feature Control Frame (FCF) Validator** – Paste any GD&T frame and get immediate feedback on common rule issues (symbol applicability, datum usage, diameter symbol, material condition modifiers, retired symbols, etc.).
- **Interactive Checklist** – Structured review covering:
  - Title block & notes
  - Views
  - Dimensions
  - Datums
  - Feature control frames / GD&T
  - Inspectability
- **Findings Report** – Log issues by severity and export a simple summary.
- **Guidance section** – Short explanations of frequent drawing pitfalls.

## How to use

1. Open `index.html` in any modern browser (or visit the GitHub Pages link).
2. Use the **FCF Validator** tab to check individual feature control frames.
3. Work through the **Checklist** while reviewing a drawing.
4. Record problems in the **Report** tab and copy the summary when finished.

You can also drop a PDF onto the Upload tab to generate a simple review template (the tool itself does not perform automated visual extraction of the drawing).

## Important notes

This is an **expert-assisted prototype**, not a full automated drawing analysis system.  
True computer-vision extraction of geometry, dimensions, and GD&T from arbitrary PDF drawings requires specialized AI models. For production use on complete drawing packages, commercial tools that combine drawing OCR with Y14.5 rule engines are recommended.

The checks implemented here follow widely accepted ASME Y14.5-2018 principles and common industry review practice.

## License

Free to use and modify.
