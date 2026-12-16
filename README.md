# Timber labels and stocktake tools

Browser tools for stocktake at the Bunnings frame and truss (F&T) site. You print QR labels for timber packs and sheet products on a Niimbot B21S, scan them during a count, save the result for the official Excel sheet, and compare two counts.

Live site: **https://gabzilla1991.github.io/timber-labels/**

There is no server, no build step and no login. Each page is a single HTML file. The libraries are copied into the page itself, so nothing loads from a CDN. Data never leaves the device.

---

## Pages

| Page | File | Used on | What it does |
|---|---|---|---|
| Label printer | `index.html` | Android phone (Chrome), iPhone (Bluefy) | Pick the product from dropdowns, then print a QR label over Bluetooth |
| Scan log | `scan.html` | Zebra handhelds, phones | Scan labels, see totals by product, save for the Scan GI sheet |
| Compare | `compare.html` | PC or phone | Load two count CSVs and flag the differences per product |
| Desk scan sheet | `desk.html` | PC | Turn a count into a printable sheet of Code 128 code + qty barcodes for the console |

### Label printer (`index.html`)
- It has two tabs: **Timber** (size, grade, treatment, length) and **Sheets & items** (a product list where the pack qty fills in automatically).
- **Pieces in pack** is typed by hand. For items it is prefilled from the product list and can be edited.
- **Copies** prints several identical labels in one go.
- **Recent labels** lets you reprint any of the last 12 with one tap.
- **Label settings** covers label size, darkness, printer protocol, print direction, sideways shift, edge margin, and the editable dropdown lists.
- If Bluetooth isn't available, you can long-press the preview to save the label image and print it from the Niimbot app instead.

### Scan log (`scan.html`)
- **Scan input:** it accepts a scan that ends with Enter or Tab, or with nothing, and finishes on a 350 ms pause.
- **Packs (×N):** tap ×2, ×3, ×5, ×10 or ×20, or type a number in Packs, before scanning. One scan then adds N identical rows. The count resets to 1 after each scan. 50 or more asks for confirmation first.
- **Undo last** removes the whole last batch.
- **Totals by product** shows packs and pieces. Every individual scan is hidden under "Show all scans".
- Unknown barcodes are logged as `Other`, shown in red, and the device vibrates twice.
- Buttons:
  - **Save for Scan GI sheet** saves `scan-GI-YYYY-MM-DD-HHMM.csv` with **raw scans only, one per row, oldest first, no header**. Paste it into column A (from A2) of the *Scan GI* tab.
  - **Copy full table** copies tab-separated text, header included.
  - **Save CSV** saves `stocktake-YYYY-MM-DD.csv`, the full table. The compare page needs this one.
  - **Clear all** asks for a second tap to confirm.

### Compare (`compare.html`)
- Choose the **Count A** and **Count B** CSVs, both made with *Save CSV* from the scan log.
- Rows are matched by the **Product** column. It shows A packs, B packs, the difference (B − A) and pieces.
- Products only one person scanned are flagged **(A only)** or **(B only)**.
- "Show differences only" is on by default. **Copy for Excel** copies the full comparison.

### Desk scan sheet (`desk.html`)
- The scan log has a **Desk sheet** button that opens this page with that device's scans.
- Load the count: **Use scans on this device**, open the *Save CSV* or *Save for Scan GI sheet* files (several are added together), or paste raw scans.
- One line per product and length, grouped like the count sheets (STD Timber, Misc Timber, Flooring, Ply, DTL): description, then barcodes for the product code, the length in metres (timber only, e.g. `4.2`, `6`, `2.645`) and the total qty (pieces).
- Products and Prostix codes come from the *Barcode totals* and *Barcode mapping* tabs of the Excel sheet (the `PRODUCTS` constant). Matching follows the Scan GI formulas. Scans that don't match are listed at the end.
- Barcodes are Code 128 set B, drawn as SVG: 2 px per bar on screen so they scan off a monitor, 0.38 mm per bar when printed. No barcode font needed.

---

## Barcode / QR formats

| Type | QR content | Example |
|---|---|---|
| Timber | `size \| grade \| treatment \| length \| qty` (pipes **with** spaces) | `90x35 \| MGP10 \| H2 \| 4.2 \| 144` |
| Sheets & items | `ITEM\|code\|qty` (pipes **without** spaces) | `ITEM\|7209292409\|80` |

- Lengths are in metres. Whole numbers have no decimal (`6`, not `6.0`) and others have one (`4.2`).
- Product codes are kept as text, so leading zeros stay (`0710690`).
- **There are no per-pack serial numbers, and that's deliberate.** In high stacks, counters scan the eye-level pack once for each pack in the stack (or use ×N), so identical packs need identical labels.

### Excel: "Stocktake – barcode scanning – inline barcodes.xlsx"
- The **Scan GI** tab wants the raw scan in column A. Its formulas split the scan into Field 1–4, Quantity, Item ID, Occurrence key and Status.
- Identical scans count as separate packs. A `CHECK` status means the row didn't count safely.
- The sheet notes also mention a `TIMBER|product code|length|pieces` format for unmapped timber. **Still to confirm:** whether our timber format (with spaces) gives a clean Status for every timber product.

---

## Default lists

Users can edit these on each phone under *Label settings → Dropdown lists*. That stores the lists in localStorage on that one phone only. To change the defaults for everyone, edit the constants near the top of the `<script>` in `index.html`. Do the same in `scan.html` (the `ITEMS` constant), which turns codes into product names.

- **Sizes:** 190x45, 90x70, 70x35, 90x35, 90x45, 70x45, 120x35, 140x35
- **Grades:** MGP10, MGP12, F5, F7, F4
- **Treatments:** H2, H3, UT
- **Lengths:** 1.8 to 7.2 m in 0.3 m steps

| Code | Product | Size | Pack qty |
|---|---|---|---|
| 71007360822 | Red Tongue | 3600x800x22 | 30 |
| 7100630819 | Yellow Tongue | 3600x800x19 | 30 |
| MAG270060018 | Magnum Board | 2700x600x18 | 15 |
| 405592 | Scyon (Green corner) | 2700x600x19 | 20 |
| 405593 | Scyon (Grey corner) | 2400x600x22 | 20 |
| 0710690 | Scyon interior (black/grey) | 2400x600x22 | 10 |
| 6307270619 | Scyon Interior (Concrete grey) | 2700x600x19 | 10 |
| 6307270620 | Scyon exterior (Blue) | 2700x600x19 | 10 |
| 7209292409 | OSB | 2440x900x6mm | 80 |
| 7209292412 | OSB | 2440x1200x6mm | 80 |
| 7209292709 | OSB | 2745x900x6mm | 80 |
| 7209292712 | OSB | 2745x1200x6mm | 80 |
| 7209293009 | OSB | 3050x900x6mm | 80 |
| 7209293012 | OSB | 3050x1200x6mm | 80 |
| 7203240940 | Hardwood brace ply | 2440x900x4mm | 80 |
| 7203270940 | Hardwood brace ply | 2745x900x4mm | 80 |
| 7203271240 | Hardwood brace ply | 2745x1200x4mm | 80 |
| 7205241212 | CD Structural Ply | 2400x1200 12mm | 10 |
| 7207241218 | T&G Ply Flooring | 2400x1200 17mm | 10 |

---

## Printer: Niimbot B21S

| Setting | Value |
|---|---|
| Printer protocol | **B1**. Auto-detect picks D110, which **times out** on this printer. |
| Label | 50 × 30 mm, 8 dots/mm, so a 400 × 240 px canvas |
| Print direction | top |
| Edge margin | 2.5 mm, which keeps text clear if the roll drifts sideways |
| Sideways shift | 0 mm. Adjust in 0.5 mm steps if labels print off-centre. |
| Darkness | 3 |

If labels print shifted, check the roll first: it must sit snug against its guides.

## Browsers and devices

- **Android:** Chrome works. Allow "Nearby devices" the first time. It uses niimbluelib's own `client.connect()`.
- **iPhone/iPad:** no iOS browser supports Web Bluetooth (they all run on Safari's engine), so use **Bluefy**, which is free and confirmed working. It uses a separate code path:
  - It searches by name prefix (`B21`, `B1`, …) with the printer service in `optionalServices`, and falls back to `acceptAllDevices`.
  - It looks up the printer's data channel directly with `getPrimaryService`.
  - It sends packets 20 ms apart.
- **Don't** open the page inside the Claude viewer or as a local file. Bluetooth needs the https GitHub Pages link.
- **niim.blue doesn't support iPhone** on purpose, so it's no use as an iPhone test. To check whether Bluefy itself works, use https://iscarelli.github.io/niimbot-web-bluetooth/demo/ instead.
- **Zebra handhelds:** DataWedge needs keystroke output on and an Enter (or Tab) at the end of each scan. IT currently blocks Excel/SharePoint on the Zebras. The scan log is the workaround, if the Zebra's browser can reach GitHub Pages.

## Tech notes

- Libraries copied into `index.html`:
  - **niimbluelib 0.49.1** (MIT, MultiMote), the printer protocol. That version has no static `isAvailable()`, so don't call it, because doing so broke Connect once.
  - **qrcode-generator 1.4.4** (MIT, Kazuhiko Arase), error correction level M.
- localStorage keys:
  - Label printer: `tl_sel`, `tl_lists`, `tl_recent`, `tl_mode`
  - Scan log: `sl_rows`. Each row is `{ts, type, code, product, size, grade, treat, len, qty, raw, b}`, where `b` is the batch id used by ×N and Undo. Rows saved before ×N have no `b`.
  - **Keep these keys and row fields compatible when changing pages.** Counters may have a count in progress.
- Deployment: GitHub Pages from `main` / root. A push goes live in about a minute.

## Working rules for changes

1. Test with simulated scanner input before pushing. A mocked `navigator.bluetooth` covers connect flows.
2. Don't change the Android connect path without a reason. It's the version proven on the B21S.
3. Ask counters to **Save for Scan GI** before an update goes out during a live count.
4. Don't use the protocol auto-detect default on the B21S.

## Ideas / backlog
- Confirm the timber format against the Scan GI formulas, and the `TIMBER|code|length|pieces` alternative.
- More product types (flooring, OSB and other categories with their own fields).
- An iPhone "Send to Niimbot app" share button, as a fallback if Bluefy isn't available.
- Counter name and location fields (not wanted yet).
