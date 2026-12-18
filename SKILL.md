---
name: attached-sheet
description: Installs and explains "ATTACHED SHEET" - a one-file offline page (Attached.html) for making the *AS PER ATTACHED SHEET* page that goes with a B/L or D/O when the SHIPPING MARK or DESCRIPTION is too long. Type VESSEL, BL NO., SHIPPING MARK and DESCRIPTION, press PRINT ATTACHED for an A4 sheet in the standard layout (VESSEL / BL NO. 11pt bold, headings 9.7pt bold underlined, text 9pt Times New Roman), long text goes on to more pages with "PAGE 1/2" at the top right. Pictures (screenshots) can go in either box; SAVE PDF saves "Attached BL-NO.pdf" where the user picks in a Save As window. Works offline in Chrome or Edge; reads no portal / SVMS data and sends nothing anywhere. Use whenever the user says "attached", "ATTACHED SHEET", "AS PER ATTACHED SHEET", "ทำใบ attached", "ใบแนบ shipping mark", "description ยาวเกิน", "พิมพ์ attached", or wants a program to print the attached sheet.
---

# ATTACHED SHEET (offline page)

Web: https://rattanao.github.io/Attached/ (repo Rattanao/Attached = this skill folder). `index.html` is the web page;
`assets/Attached.html` is the same page with the logo embedded, for offline use. After changing `index.html`, rebuild
`assets/Attached.html` from it (replace `assets/hal-logo.png` with a `data:image/png;base64,` URI of that file).

`assets/Attached.html` is the whole program: one HTML file, opened by double-click. No install, no server, no internet,
no portal / SVMS. VESSEL and BL NO. are remembered in that browser on that PC (Clear keeps them); SHIPPING MARK, DESCRIPTION
and pictures are not kept anywhere. SAVE PDF asks where to save every time (Save As window, showSaveFilePicker).

## Steps

1. Copy `assets/Attached.html` to `%USERPROFILE%\Documents\Attached Sheet\Attached.html` (make the folder; if the file is
   already there, replace it - it holds no data, the remembered VESSEL / BL NO. live in the browser).
2. Put a shortcut on the Desktop named **ATTACHED SHEET** that opens that file:
   ```
   $f = "$env:USERPROFILE\Documents\Attached Sheet\Attached.html"
   $s = (New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Desktop'))\ATTACHED SHEET.lnk")
   $s.TargetPath = $f; $s.Save()
   ```
   (skip this if the user does not want a Desktop shortcut).
3. Open it once (`Start-Process $f`) and tell the user how to use it (below).

## How to use (tell the user)

1. Double-click **ATTACHED SHEET** on the Desktop (opens in the default browser, Chrome or Edge).
2. Type **VESSEL** (e.g. `VESSEL NAME V.0000S`) and **BL NO.** - they stay filled next time; Clear does not empty them.
3. Paste **SHIPPING MARK** and / or **DESCRIPTION** (line breaks are kept). An empty box is not printed.
   **Pictures**: under each box is a picture area - take a screenshot (PRT SC), click the area and press Ctrl+V,
   or drag a picture file onto the box, or press **Choose file**. Ctrl+V straight into the text box also works when the
   clipboard holds only a picture (copied Excel cells stay text). Pictures print under that box's text, as big as on
   screen but shrunk to fit the column / one page; × on a thumbnail removes it.
   Under each thumbnail: **Original / Darker / B/W**. Darker (the default) enlarges the picture up to 3x, sharpens it and
   darkens the text on white paper; B/W makes it pure black on white, for very faint scans; Original prints it as pasted.
   The printed size stays the same. Pictures are not kept after closing.
4. Press **PRINT ATTACHED**. A print window opens with the A4 sheet(s); in it set **Scale: Default / 100%** and print.
   Long text goes on to more pages, each with VESSEL / BL NO. and **PAGE x/N** at the top right.
5. **SAVE PDF** writes the same sheet(s) as **`Attached <BL NO.>.pdf`** (e.g. `Attached HASLC03260602093.pdf`) : every
   press opens the Windows **Save As** window with that name filled in (starting in the last folder used); the user
   picks the folder and presses Save - it never goes straight to Downloads. Windows asks before replacing a file;
   Cancel = not saved. BL NO. must be filled. Chrome / Edge only. The PDF pages are pictures
   at 240 dpi (same look as the print), about 0.1-0.3 MB a page.
6. **Clear** empties SHIPPING MARK and DESCRIPTION (text and pictures) for the next B/L; VESSEL and BL NO. stay.

- "Allow pop-ups" message: allow pop-ups for this page in the browser (the sheet opens in a new window).
- The printed sizes stay the same even if the browser has a large "minimum font size" setting.

## Notes

- Layout and sizes are fixed in the `CSS` string in `Attached.html`, used by both PRINT and SAVE PDF (the sheet is drawn at 2x and
  shown at half size, so the numbers there are double the printed points).
- Nothing in this file reads the portal, SVMS, Outlook or any server; it can be used on a PC without the SVMS dashboard.
