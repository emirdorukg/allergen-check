Allergen Check

A mobile app that scans food labels or barcodes to check whether a product contains your selected allergens. Developed as a student research prototype.

> Disclaimer: This app does not replace reading the physical product label. Some allergens were missed during our testing. This is not medical advice.

Features
- **Custom Allergen Profile:** Select your allergens from the 14 major EU allergens (stored locally on your device only).
- **Barcode Scanning:** Scan a product barcode to fetch its ingredients via Open Food Facts.
- **Label Photo Fallback:** If a product isn't in the database, take a photo of the ingredients list to extract text using Google Gemini.
- **Cross-Platform:** Built for Android (and can be compiled for iOS).

How It Works
The app first scans the product barcode to look up its ingredients in the Open Food Facts database. If the product isn't found, you can snap a photo of the ingredient label for Google Gemini to transcribe. Finally, the app scans the extracted text and flags any matches against your saved allergen profile.

Installation
```bash
git clone <repository-url>
cd allergen-check
npm install
cp .env.example .env    # Add your Gemini API key inside
npx expo start
```

Build
```bash
npm i -g eas-cli
eas build -p android --profile preview   # Generates an APK
eas build -p ios --profile preview       # Requires an Apple Developer account
```

Usage
See [docs/USAGE.md](docs/USAGE.md) (update this link if your file remains named `KULLANIM.md`).

Limitations
- Keyword matching may miss certain ingredient phrasings or hidden derivatives.
- Reading ingredient labels from photos requires an active internet connection and a Gemini API key.
- Open-source product databases may contain incomplete or outdated information.

Privacy
Your allergen selections remain strictly on your device. Label photos are sent to Google Gemini solely for text extraction.

Data Sources & Acknowledgments
- Open Food Facts (ODbL License)
- Google Gemini
- Expo

Team
- (Doruk Görgülü, Ömer Faruk Göçmen)

License
MIT
