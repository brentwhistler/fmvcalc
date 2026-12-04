**Ecovillage Fair Market Value (FMV) Calculator**  
A lightweight, zero-backend web calculator for estimating a suggested Fair Market Value (FMV) sale price for homes in an ecovillage or land trust community.  
- **No server or database required:** Runs entirely in the browser from two static files (index.html and fmv-config.csv).  
- **Easy annual updates:** All scoring rubrics, feature weights, and baseline pricing parameters live in a single CSV file (fmv-config.csv).  
- **Formatted Excel (** **.xlsx** **) export & reload:** Exports a styled spreadsheet with live Excel formulas (SUMPRODUCT, MEDIAN, SUM) and embeds a hidden spec fingerprint so previously saved assessments can be reloaded—and automatically rejected if community weights or baseline parameters have changed since the file was created.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCkJfE1pYGfHAiAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse4dwF6o2O55YAAAAASUVORK5CYII=)  
**Repository Structure**  
.  
 ├── index.html       # Complete single-page calculator, CSV parser, and Excel (.xlsx) generator  
 ├── fmv-config.csv   # Editable community rubric: feature weights, instructions, max scores, and baseline parameters  
 └── README.md        # Documentation  
  (plus a license file – just the unlicense)  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAM0lEQVR4nO3KsQ0AIRAEsUW6Qij1KvnevhMSYmKQ7GiCGd09k3wBAOAVf+2o4wYAwE1qAdYuAy151mgcAAAAAElFTkSuQmCC)  
**Quick Start (Local Testing)**  
Because modern browsers block fetch('./fmv-config.csv') when opening an HTML file directly via file://, index.html includes a bundled fallback copy of the default configuration.  
To test live changes to fmv-config.csv locally, either:  
1. Click **⚙️ Load Config CSV** in the top toolbar of index.html and select your edited .csv file,  **or**  
2. Serve the folder with any simple static server:  
3. # Python 3  
 python3 -m http.server 8000  
   
 # Node.js  
 npx serve .  
   
4.   
 Then open http://localhost:8000 in your browser.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsScYxpg/h5VMYARvRrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA224BcUMk6pDAAAAAElFTkSuQmCC)  
**Customizing & Updating (**fmv-config.csv **)**  
You do not need to edit any HTML or JavaScript to update your community's valuation criteria. Open fmv-config.csv in any spreadsheet editor (Excel, Google Sheets, LibreOffice Calc) or plain-text editor.  
**CSV Columns**  
| | | |  
|-|-|-|  
| **Column** | **Required** | **Description** |   
| RowType | Yes | Must be either FEATURE (a scored building attribute) or PARAM (a global valuation parameter). |   
| Key | PARAM only | Leave blank for FEATURE rows. For PARAM rows, must match one of the three required system keys (top_price_per_sqft, baseline_sqft, per_sqft_modifier). |   
| Name | Yes | The feature title (for FEATURE) or human-readable label (for PARAM). |   
| Weight_or_Value | Yes | Numeric multiplier weight (for FEATURE, e.g., 0.5, 1, 1.5) or parameter value (for PARAM). |   
| TopScore | FEATURE only | Maximum possible score for that feature (e.g., 5). Leave blank for PARAM rows. |   
| Instructions_or_Notes | Optional | Scoring rubric shown to the user and exported into the .xlsx sheet. |   
   
**Adding, Removing, or Reweighting Features**  
- **Change weights or rubrics:** Edit Weight_or_Value, TopScore, or Instructions_or_Notes on any FEATURE row.  
- **Add or remove features:** Insert or delete FEATURE rows. The calculator and exported .xlsx formulas automatically adjust to any number of features.  
**Updating Baseline Pricing Parameters (**PARAM ** rows)**  
Three PARAM rows control the dollar valuation math:  
1. **top_price_per_sqft***(default: * *100* *)* — The realistic top price per square foot for a regular-sized, top-scoring home in the community.  
2. **baseline_sqft***(default: * *400* *)* — Typical home square footage. Homes smaller than this receive a higher price/sq ft; larger homes receive a lower price/sq ft.  
3. **per_sqft_modifier***(default: * *0.000375* *)* — Rate at which price/sq ft scales up or down per square foot of variance from baseline_sqft.  
***Optional — Syncing the *** ***file://*** *** Fallback:*** * If people in your community frequently download * *index.html* * and double-click it offline rather than visiting a hosted URL, click * ***Download Active CSV*** * in the app (or copy your updated * *fmv-config.csv* * contents) and update the * *EMBEDDED_DEFAULT_CSV* * constant near the top of the * *<script>* * tag in * *index.html* *.*  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsSfYxZo/jzlMYQLPJrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA4q7Bc870TqdAAAAAElFTkSuQmCC)  
**How the Valuation Math Works**  
1. **Weighted Score & Percentile Ranking:**  
 \text{Percentile} = \frac{\sum (\text{Weight}_i \times \text{Score}_i)}{\sum (\text{Weight}_i \times \text{TopScore}_i)}  
2. **Square-Footage Size Adjustment (Capped at \pm 30\%):**  
 \text{Size Diff} = \text{Subject Sq Ft} - \text{Baseline Sq Ft}  
 \text{PSF Modifier} = \text{MEDIAN}\big(-30\%,\; -(\text{Size Diff} \times \text{Per Sq Ft Modifier}),\; +30\%\big)  
   
 Smaller homes receive a positive price-per-square-foot bump (up to +30\%), while larger homes receive a reduction (down to -30\%).  
3. **Subject Target Price / Sq Ft:**  
 \text{Target PSF} = (\text{Top Price / Sq Ft} \times \text{Percentile}) \times (1 + \text{PSF Modifier})  
4. **Subject Target Sale Price:**  
 \text{Target Sale Price} = (\text{Subject Sq Ft} \times \text{Target PSF}) + \sum \text{Flat Dollar Modifiers}  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OMQ0AIAwAwZIgBKn1gjJsdGLBABMhuZt+/JaZIyJmAADwi9VP1NMNAABu1AaU4gUeBSGW2wAAAABJRU5ErkJggg==)  
**Spec Fingerprinting & Reload Validation**  
Every time index.html loads fmv-config.csv, it computes a deterministic **Spec ID** (e.g., FMV-13-A4B91C2D) from all feature names, weights, max scores, and baseline parameters.  
- When a user clicks **⬇️ Export to .xlsx**, the spreadsheet saves a veryHidden worksheet (_FMV_Spec) containing that Spec ID and their form inputs.  
- When a user clicks **📂 Load Saved .xlsx**, the app verifies that the file's Spec ID matches the active fmv-config.csv. If the community board has updated weights, added/removed features, or changed baseline pricing since that spreadsheet was exported, the file is rejected with a clear mismatch message so outdated valuations aren't accidentally reused.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhwgJe0PYTKpnRgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrseaIEEMYtKmi4AAAAASUVORK5CYII=)  
**Deployment**  
Because this project consists purely of static files, you can deploy it for free in under two minutes:  
**GitHub Pages**  
1. Push index.html and fmv-config.csv to a public GitHub repository.  
2. Go to **Settings → Pages**.  
3. Under **Build and deployment**, select  **Deploy from a branch**, choose main and / (root), and click  **Save**.  
4. Your calculator will be live at https://<username>.github.io/<repo-name>/. Whenever you edit fmv-config.csv in GitHub, the live calculator updates automatically.  
**Netlify / Cloudflare Pages / Vercel**  
1. Connect your repository (or drag-and-drop the folder into Netlify Drop).  
2. Leave the build command blank and set the publish directory to . (root).  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OMQ2AABAAsSNBCkLfFR7wwIgHRiywEZJWQZeZ2ao9AAD+4lyruzq+ngAA8Nr1AOIEBeX8aGZPAAAAAElFTkSuQmCC)  
**Adapting the Code (**index.html **)**  
- **Branding & Colors:** Edit the CSS custom properties (--primary, --accent, --bg) inside :root at the top of index.html.  
- **Score Step Granularity:** By default, score inputs allow 0.25 increments (step="0.25"). Change step="0.25" to step="1" or step="0.5" inside renderFeatures() if you prefer whole or half-point scores.  
- **ExcelJS Dependency:**index.html loads exceljs@4.4.0 from jsDelivr CDN (https://cdn.jsdelivr.net/npm/exceljs@4.4.0/dist/exceljs.min.js). For 100% air-gapped environments, download exceljs.min.js into the repository and update the <script src="..."> tag to point to ./exceljs.min.js.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAM0lEQVR4nO3OMQ0AIAwAwZKQ6kBqjSAOJywYYCIkd9OP36pqRMQMAAB+sfqJfLoBAMCN3NYoAzBA+QG0AAAAAElFTkSuQmCC)  
**License**  
Released for public and community use. Adapt freely for your ecovillage, housing cooperative, or community land trust.  
