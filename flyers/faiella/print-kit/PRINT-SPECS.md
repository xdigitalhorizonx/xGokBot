# Print kit — Daniel J. Faiella Insurance Advisors flyer

One-page "Menu of Services" flyer. US Letter, single-sided, full color.

## Which file to use

| You are… | Send / print this file |
|---|---|
| Ordering online (Vistaprint, Staples, etc.) or emailing a print shop | `faiella-flyer_PRINT-SHOP_bleed.pdf` |
| A local shop that asks for crop marks | `faiella-flyer_PRINT-SHOP_bleed-cropmarks.pdf` |
| A shop that requires CMYK files | `faiella-flyer_PRINT-SHOP_bleed_CMYK.pdf` |
| Printing in the office or at home | `faiella-flyer_HOME-OFFICE_letter.pdf` |
| Email, text, social, website | `faiella-flyer_300dpi.png` |

`proof-cropmarks.png` is a preview of the crop-mark sheet, not a print file.

## Specs (checked on every file)

| Item | Value |
|---|---|
| Finished (trim) size | 8.5 × 11 in (US Letter), portrait |
| Bleed | 0.125 in on all sides (bleed file is 8.75 × 11.25 in) |
| Crop-mark sheet | 9.5 × 12 in, marks at the trim line, 1/16 in clear of the bleed |
| Safe zone | All text sits ≥ 0.23 in inside the trim; photo ≥ 0.44 in; QR ≥ 0.56 in |
| PDF boxes | TrimBox and BleedBox are set, so shop preflight reads the cut line |
| Fonts | All embedded as vector outlines (Newsreader, Public Sans, Caveat) |
| Photo resolution | 505–566 ppi in the RGB files; 300 ppi in the CMYK file |
| QR code | Vector; decodes to `https://faiellainsurance.com`, tested in the RGB and CMYK files |
| Max ink coverage | 276% (darkest navy), under the usual 300% limit |

## Brand colors

CMYK values are what the CMYK file uses, from a standard Ghostscript conversion. They are not tuned to a specific press.

| Use | HEX | CMYK |
|---|---|---|
| Header, footer navy | `#14213d` | 93 / 84 / 46 / 53 |
| Brand navy (headings, band) | `#1b2c55` | 98 / 88 / 38 / 33 |
| Gold accent | `#b48a3c` | 28 / 44 / 91 / 6 |
| Body text | `#1a2236` | 87 / 78 / 51 / 59 |
| Divider lines | `#e8e2d4` | 8 / 8 / 16 / 0 |
| Paper tint | `#fbfaf6` | 0 / 1 / 2 / 0 |

## Paper (general guidance, not a quote)

- **Handout or mailer insert:** 100 lb gloss or silk text weight.
- **Sturdier leave-behind:** 80–100 lb cover (about 12–14 pt).
- **People will write on it:** pick matte or silk; gloss smears pen ink.
- The large navy areas print best on coated paper. Uncoated stock will look duller and softer.

## Office or home printing

- Print at **Actual size / 100%**, not "Fit."
- Most desktop printers can't print to the edge. Expect a thin white border where the navy meets the paper edge.
- If the bottom fine-print line gets clipped, switch to **Fit to printable area**. It shrinks the page slightly.
- Use the best quality setting and the heaviest bright-white paper the printer takes.

## Sign-off before ordering

- [ ] Daniel confirms the four starred services should be highlighted (Medicare Supplement, Final Expense, both annuity lines).
- [ ] Daniel confirms `daniel@faiellainsurance.com` replaces the Assurance Group email.
- [ ] Estate Planning list is complete. The screenshot it came from looked cropped at the top.
- [ ] Legal items (wills, powers of attorney, "24/7 legal support"): add "through our legal partner" or similar if an attorney or legal plan provides them. Daniel's license is for insurance only.
- [ ] "300+ companies" wording is accurate.
- [ ] Medicare marketing review, if a carrier or FMO requires it before distribution.
- [ ] Print one proof, scan the QR code with a phone, and check that the fine print is readable.

## Editing

`source/` has the editable flyer (`faiella-flyer.html` + `assets/`). Open it in a browser to see it. Add `?bleed` to the URL for the bleed layout, or `?marks` for the crop-mark sheet.
