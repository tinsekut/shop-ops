# Shop operations

Offline web app for running a small retail shop: tap-to-sell till with barcode scanning, receipts, stock, money and launch tasks.

**Install on iPhone or iPad:** open the GitHub Pages address in Safari while online, tap Share, then **Add to Home Screen**. Open **Shop** from the Home Screen; after the first visit it works without internet.

- All shop data stays on the device (browser storage). Nothing is sent to this repository or any server.
- Bring data in with **Money → Restore from backup**, using a backup downloaded from the online app. Download a backup from here every week.
- **Sync** with the online app and other devices: Money → Sync. It goes through a Google Sheet in your own Drive and a small Apps Script you deploy from it (the online app shows the steps). Changes made offline wait and sync when you're back online.
- Printing uses the system print dialog (AirPrint on iPhone; its Share button can send the receipt to a Bluetooth printer app as a PDF).

These files are built by `shop-ops/build_local.py` in the source repository; edit the source there, not here.

Third-party: ZXing barcode reader (`@zxing/library`, Apache-2.0), bundled inside `index.html`.
