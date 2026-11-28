# Jewelry-Materials

Jewelry Materials is a browser-based inventory and pricing app that can be installed as a Progressive Web App (PWA).

## Run locally

Serve this folder over `localhost` (service workers do not work from a `file://` URL):

```sh
python3 -m http.server 4173
```

Open [http://localhost:4173/Materials_Pricing_Working_Demo_v139.html](http://localhost:4173/Materials_Pricing_Working_Demo_v139.html). The app shell is cached after its first successful load, so the inventory and QR generation remain usable offline. QR codes are generated on the device without sending their contents to a QR service. Rio Grande prices are not fetched automatically.

On a supported browser, use **Install** when it appears. On iOS, use the browser's **Add to Home Screen** option. For deployment outside localhost, serve the app over HTTPS.

## Publish an update at the same address

Publish the updated `Materials_Pricing_Working_Demo_v139.html`, `qrcode.js`, `sw.js`, `manifest.webmanifest`, and `icon.svg` to the same existing site and folder. Keep the HTML filename and its path unchanged, and deploy through the hosting project that already serves the app; do not create a replacement site or change its domain. For a Git-backed host, publish these files through the repository branch and deployment workflow already configured for that site.

The inventory remains in this browser's local storage when the app is opened at the same site address. A code update does not require restoring a backup. Do not clear the site's browser data or uninstall the app if you want to keep its local inventory. Keep downloaded backup files separate and unchanged.

## Refresh after publishing

Open the existing app address while online and reload the page (use a hard refresh if the old version remains visible). The service worker checks for the updated app files and activates the new version. For an installed app, close it fully and reopen it while online. Avoid clearing site data; if it still shows the old version, check that all five files were deployed to the same folder and reload again.

The local QR encoder is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, distributed under the MIT license in `qrcode.LICENSE`.

## Data and backups

Inventory data is saved in the browser's local storage on the device where it was entered; it is not synced to other devices. Local storage is typically limited to about 5 MiB per site, and browser storage can be cleared. Use **Backup** in the app to download a JSON backup. It includes saved product URLs, purchase details, attachment links, and notes. **Restore** replaces the data saved in that browser, so download a backup first if you need to preserve the current data. Keep backup files private because they may include inventory and purchase details.

The app stores attachment links only, not uploaded files. Links must use HTTPS. Files linked from another service remain subject to that service's access and retention rules.

## Purchase quantities and supplier prices

New purchases use the entered amount or dimensions once to calculate unit cost. Existing purchases retain their saved quantities for cost calculations, including when edited.

Use **Export** to download a supplier spreadsheet in this order: **Material Name**, **My Material ID**, **Material Size**, **Amount**, **Supplier**, **Supplier Item ID Number**, **Current Price**, and **URL**. Exported material IDs have trailing spaces for display; the app ignores those spaces when importing. Current Price is blank on export; enter the supplier's price for the listed amount to update it. Changed prices are dated automatically on import. Amount includes its unit (for example, `10 ft`) and is used to calculate unit cost. CSV files do not retain column widths or alignment; adjust those in your spreadsheet app. Older spreadsheet formats remain supported. The app does not fetch prices automatically. Import shows a preview and asks for confirmation; blank cells do not clear saved values and purchase history is unchanged.

For area materials, **Amount** shows length and width (such as `6 in x 12 in`) when matching dimensions are known. Enter a unit for each dimension. If only a supplier's total area is known, it remains a square-unit amount rather than guessed dimensions.

Add or change the **Rio Grande product page URL** on a material's Edit page, or use **Update** to save the URL and open that page alongside the last recorded purchase details. Choose **Record current price** to start a new purchase with the previous amount or dimensions prefilled; enter the price from Rio Grande to update the saved unit cost. The app cannot read prices from Rio Grande or fill in its website fields. Automatic lookup or site prefill would require a supplier-supported API or URL parameters; the app does not access Rio Grande account credentials.
