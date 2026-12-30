POCKET WALLET — local prototype

WHAT IT DOES
- Wallet-style stacked card list and card detail screen
- Add, edit and delete simulated cards
- Upload custom front and optional back artwork
- Automatically center-crops uploaded images to 1536 × 969
- Choose full-image front or image with overlaid details
- Optional back text and simulated barcode display
- Stores cards in this browser's IndexedDB; no server or account is used
- Optional 4–6 digit app PIN

IMPORTANT LIMITATIONS
- This is a browser-based prototype, not a native iOS app.
- The PIN is only an app-level privacy screen. It is not Face ID and is not equivalent to iPhone security.
- Data stays in the browser storage on this device. Clearing Safari website data, deleting browser data, or changing devices can erase it. There is no cloud backup.
- For an iPhone home-screen installation, the app needs to be hosted over HTTPS and then added to Home Screen from Safari. A local HTML file opened from Files is useful for testing, but iOS may not offer the full installed-app experience.
- All cards, barcodes, balances and tickets are simulated. No payments or real ticket validation.

TO TRY
Open index.html in a modern browser. On iPhone, save the file to Files and open it in Safari if offered. For a durable Home Screen app, deploy the contents to a private HTTPS host, then in Safari choose Share → Add to Home Screen.
