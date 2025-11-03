# Installation Guide

## Chrome Extension Installation

### Method 1: Manual Installation (Developer Mode)

1. **Download the extension**
   - Download all files from this repository
   - Keep the folder structure intact

2. **Open Chrome Extensions page**
   - Go to `chrome://extensions/` in your Chrome browser
   - Or: Menu → More Tools → Extensions

3. **Enable Developer Mode**
   - Toggle "Developer mode" in the top-right corner

4. **Load the extension**
   - Click "Load unpacked"
   - Select the folder containing all the extension files
   - Make sure you select the folder with `manifest.json`

5. **Verify installation**
   - You should see "AF Queue Monitor" in your extensions list
   - The extension icon should appear in your Chrome toolbar

6. **Test the extension**
   - Visit [Arbetsförmedlingens kontaktsida](https://arbetsformedlingen.se/kontakt/for-arbetssokande)
   - Look for exact queue times instead of "lång kötid"
   - A floating indicator should appear showing current queue time

## Troubleshooting

### Extension not working?
- Make sure you're on the correct page: `arbetsformedlingen.se/kontakt/for-arbetssokande`
- Refresh the page after installation
- Check that JavaScript is enabled in your browser

### Can't see the extension icon?
- Pin the extension: Click the puzzle piece icon in Chrome toolbar → Pin AF Queue Monitor

### Still having issues?
- Open Developer Tools (F12) and check the Console for any error messages
- Make sure all files are in the correct locations as shown in the file structure

## File Structure

Your extension folder should contain:
```
AF-Queue-Monitor-Release/
├── manifest.json
├── content-script.js
├── page-hook.js
├── popup.html
├── popup.css
├── popup.js
├── icons/
│   └── AF_BEAR.png
├── README.md
├── PRIVACY.md
└── INSTALL.md (this file)
```

## System Requirements

- Google Chrome browser (version 88 or later)
- JavaScript enabled
- Internet connection for visiting Arbetsförmedlingen website

---

**Need help?** Check the README.md file for more information about the extension's features and functionality.