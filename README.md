# Font Picker

A fast, lightweight, privacy-conscious browser extension engineered to speed up your design workflow by inspecting, identifying, and analyzing typography and font families directly on any webpage.

Compatible with all major browsers: **Chrome, Brave, Edge, Opera, Vivaldi (Chromium-based)** and **Mozilla Firefox**.

<img width="6000" height="3375" alt="font-picker" src="https://github.com/user-attachments/assets/da8f99eb-065a-431a-bcda-bed3783127d0" />


### <a name="Features"></a> ⭐ Features

- **Instant Font Inspection:** Hover over or select elements on any webpage to inspect the active font family, weight, style, and rendering details in real time.
- **Deep Font Metadata Parsing:** Inspects loaded font resources (`TTF`, `OTF`, `WOFF`, `WOFF2`), OpenType tables, and CSS font declarations directly in your browser.
- **On-Demand Activation:** Runs only when you activate the extension on the active tab, keeping normal browsing fast and uninterrupted.
- **Clean & Non-Intrusive Overlay:** Displays font inspection details cleanly without breaking page layouts, scripts, or interactive elements.
- **Zero Tracking & Zero Ads:** Contains zero analytics SDKs, zero telemetry trackers, and zero advertisements.



### <a name="RepositoryStructure"></a> 📁 Repository Structure

```text
Font Picker/
├── chromium/          # Extension build directory for Chrome, Brave, Edge, Opera, Vivaldi
│   ├── icons/         # Extension logo & action icons (16px to 128px PNGs)
│   ├── background.js  # Manifest V3 service worker managing tab activation & font requests
│   ├── content.js     # Content script for DOM typography inspection and overlay rendering
│   └── manifest.json  # Chromium Manifest V3 configuration (Service Worker)
│
├── firefox/           # Extension build directory for Mozilla Firefox
│   ├── icons/         # Extension logo & action icons (16px to 128px PNGs)
│   ├── background.js  # Manifest V3 background script managing tab activation & font requests
│   ├── content.js     # Content script for DOM typography inspection and overlay rendering
│   └── manifest.json  # Firefox Manifest V3 configuration (with Gecko ID)
│
├── .gitignore         # Prevents tracking of temporary files and OS metadata
├── LICENSE            # Apache 2.0 open-source license
├── NOTICE             # Attribution and license notice
├── PRIVACY_POLICY.md  # Comprehensive dual-language privacy policy and data governance
├── README.md          # Project documentation, feature overview, and installation guide
└── SECURITY.md        # Security policy, CSP enforcement, and vulnerability reporting
```



### <a name="InstallationUsage"></a> ⚙️ Installation & Usage

### <a name="ForChromiumBasedBrowsers"></a> 🌐 For Chromium-Based Browsers (Chrome, Brave, Edge, Opera)

1. Open your Chromium-based browser and navigate to:
   - **Google Chrome / Brave / Opera:** `chrome://extensions/`
   - **Microsoft Edge:** `edge://extensions/`

2. Enable **Developer mode** (toggle located in the top-right corner).

3. Click **Load unpacked**.

4. Select the `chromium` directory:

```text
chromium/
├── icons/
├── background.js
├── content.js
└── manifest.json
```

5. The extension is now loaded and visible in your browser toolbar!

### <a name="ForMozillaFirefox"></a> 🦊 For Mozilla Firefox

1. Open **Mozilla Firefox** and navigate to `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on...**.
3. Select the `manifest.json` file inside the `firefox` directory:

```text
firefox/
└── manifest.json
```

4. The extension is now loaded and ready for immediate use.

> [!NOTE]
> For permanent installation in Firefox, the extension can be packaged and signed through [addons.mozilla.org](https://addons.mozilla.org) as an unlisted self-distributed add-on to generate a signed `.xpi` package.



### <a name="HowToUse"></a> 🖱️ How to Use

1. **Activate Font Picker:**
   - Navigate to any webpage whose typography you want to inspect.
   - Click the **Font Picker** icon in your browser toolbar.

2. **Inspect Typography:**
   - Move your cursor over any text element on the page to view its detected font family, weight, and style details.
   - Review the inspected font information to speed up your design and development workflow.

3. **Deactivate:**
   - Close the inspector or click the extension icon again when you are finished.



### <a name="Privacy & Safety"></a> 🛡️ Privacy & Safety

- **Local Storage Only:** User preferences and extension state are stored locally in your browser via `storage`.
- **Zero Behavioral Tracking:** Font Picker does not monitor or log your general browsing history, search queries, or form inputs.
- **Clean DOM Containment:** Inspection overlays are mounted cleanly without altering the underlying webpage data or persistent site content.
- **Scoped Permissions:** Uses `activeTab`, `tabs`, `storage`, `scripting`, `declarativeNetRequest`, and `webNavigation` strictly to inject the inspector on demand and read font stylesheets/resources on the active page.



### <a name="Copyright©2026"></a> Copyright © 2026

Thank you for engaging with us. For inquiries or collaboration, please contact:  
hamzabellouchcontact@gmail.com

Stay connected and follow us on:  
[WhatsApp](https://whatsapp.com/channel/0029Vb7MArw0LKZMpjjqOk2P) | [Facebook](https://facebook.com/hamzabellouch1) | [Instagram](https://instagram.com/hamzabellouch0) | [Twitter](https://twitter.com/hamzabellouch0) | [Telegram](https://t.me/hammzabellouch) | [LinkedIn](https://www.linkedin.com/in/hamzabellouch)
