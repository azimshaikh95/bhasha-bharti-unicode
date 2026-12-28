# Bhasha Bharti fonts for Unicode

These are the Bhasha Bharti fonts, rebuilt so they work with standard Unicode text:

- **Gujarati** (144 fonts): Gopika Two, Akshar, Ajanta, Alap and others, in [fonts/gujarati](fonts/gujarati).
- **Hindi / Devanagari** (79 fonts): SangamTwo, Santosh, Kautilya, Sulabh, VedikTwo and others, in [fonts/devanagari](fonts/devanagari).

The letter shapes are the same as the old fonts, apart from a few letters that were wrong in the old files and have been corrected; the encoding is new. You type with any Unicode Gujarati or Hindi keyboard.

Each rebuilt font has the prefix **Uni**, so it can be installed next to the old one. For example, *Gopika Two* becomes **UniGopikaTwo**, file `Uni_GOTN____.TTF`, and *SangamTwo* becomes **UniSangamTwo**, file `Uni_SANGTN__.TTF`.

## Preview

Compare the fonts before downloading. Every font shows the same text at the same size, with its name, style and file name. Click an image, then zoom in to see it at full size.

Fonts are grouped by how they look, so some heavy fonts labelled "Regular" are under Bold and heavy. To see everything together, open [all 223 fonts in one image](preview.png).

### Regular

[![Regular fonts](previews/regular.png)](previews/regular.png)

### Bold and heavy

[![Bold and heavy fonts](previews/bold.png)](previews/bold.png)

### Italic

[![Italic fonts](previews/italic.png)](previews/italic.png)

### Decorative (outline, stripe, ornamental)

[![Decorative (outline, stripe, ornamental) fonts](previews/decorative.png)](previews/decorative.png)

## Install

1. Open [fonts/gujarati](fonts/gujarati) or [fonts/devanagari](fonts/devanagari) and download the files you want. Each family has one file per style, for example:
   - `Uni_GOTN____.TTF` regular
   - `Uni_GOTB____.TTF` bold
   - `Uni_GOTI____.TTF` italic
   - `Uni_GOTBI___.TTF` bold italic
2. Right-click the file and choose **Install**.
3. Type with a Unicode keyboard, for example the Windows Gujarati or Hindi keyboard.
4. In Microsoft Word, set the font in the **Complex scripts** box (Format > Font). Word uses that box for Gujarati and Hindi, not the Latin one.

**Digits:** as in the old fonts, the ordinary digits 0–9 (top row and numpad) draw the script's own digits: ૦–૯ in the Gujarati fonts, ०–९ in the Devanagari fonts.

## Found a problem?

Open an issue with the font file name and the word that looks wrong, and a screenshot if you can.

## Copyright

The letter shapes come from the Bhasha Bharti fonts, which carry the notice "Prepared by Oasis Systems, 1993"; the rebuilt fonts keep it. The rights to redistribute the original designs have not been confirmed. If you hold those rights, please get in touch.
