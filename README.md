# Advanced Chromatogram Analyzer v6

[![DOI](https://zenodo.org/badge/926739220.svg)](https://doi.org/10.5281/zenodo.21973380)

A powerful, browser-based tool for visualizing, analyzing and exporting chromatography data straight from ÄKTA (UNICORN) exports or any CSV/Excel table. No installation, no upload: everything runs in your browser.

**▶ Live tool: [anindya-karmaker.github.io/Advanced_chromatogram_analyzer](https://anindya-karmaker.github.io/Advanced_chromatogram_analyzer/)**

> **🔒 Privacy at a glance**
> - **Your data never leaves your computer.** Chromatograms, files and results are processed only in your browser. Nothing is uploaded, sold or shared.
> - **Internet connection:** needed when the page opens (to download the program libraries) and the first time in a session you import an Excel file. After that, calculations work offline.
> - **Cookies:** one optional visitor counter, used **only to count new and returning visitors**. It loads only after you accept the privacy notice, can be switched off at any time, and is never loaded when your browser sends a Global Privacy Control signal. Details: [Privacy](#-privacy).
> - **Commercial use** needs written permission from the developer, Anindya Karmaker ([anindyakarmaker1996@gmail.com](mailto:anindyakarmaker1996@gmail.com)).

![Advanced Chromatogram Analyzer v6 showing the sample session](docs/images/hero.png)

*The screenshots in this README all come from [`SAMPLE SESSION.json`](SAMPLE%20SESSION.json), which is included in this repository. Open the tool, click **📂 Load** and pick the file to follow along.*

## 🧬 Overview

This tool was created for researchers who need a fast, private and flexible way to analyze chromatography data without being tied to proprietary software. It runs entirely in your web browser, so your experimental data never leaves your computer. It is designed for daily lab use while providing the features needed for in-depth analysis and publication-ready figures.

## ✨ What's new in v6

-   **Compare two runs:** overlay them, stack them (top/bottom) or show them side by side. Shift Run B along X, or align the tallest peaks with one click, and get Area B and the B/A ratio over the same window.
-   **Multi-wavelength UV and ratios:** reads UNICORN exports with several UV channels (`UV 1_280`, `UV 2_260`, …). It plots up to three ratio or difference curves such as **A260/A280**, A260/A340 or A280 − A340, which also appear on peak labels and in the results.
-   **More accurate integration:** window edges are interpolated, and the UNICORN baseline is interpolated onto the UV points.
    -   New peak metrics: apex, FWHM, plates N, HETP, asymmetry (10 %) and USP tailing (5 %).
-   **Auto peak identification:** finds every peak above a cutoff and integrates each one valley to valley.
    -   Apexes and valleys are located on a lightly smoothed copy of the signal, so pump pulsation or detector noise is not mistaken for a peak or a valley.
    -   A plateau, such as a saturated flow-through, counts as one peak.
-   **Smoothing:** Savitzky–Golay, moving average, median (spike removal) or Gaussian. It is non-destructive, and the linear filters keep the area.
-   **Pick on the chart:** press <kbd>P</kbd> and click twice to set a range. Clicks can snap to elution fractions. Then *Calculate*, *Assign region*, *Assign fraction* or *Integrate only*.
-   **Edit labels:** click any label on the chart to edit it.
    -   Format text with **bold**, *italic*, underline, subscript (A₂₈₀), superscript (Ca²⁺), line breaks and symbols (α, µ, °, ±, →…).
    -   Drag labels with pink alignment guides.
    -   Every label type has its own Bold and Italic setting.
-   **Fraction labels without clutter:** choose *Between marks* (UNICORN style), *Stairs*, *Beside line*, *Rotated* or *Lines only*. Crowded fractions merge into a range such as "10–29" until you zoom in.
-   **Regions:** type or paste many regions at once (*Tabular input*). Colour schemes such as Viridis, Turbo and Distinct hues stay distinguishable up to 100 regions.
-   **Axes:** each curve has its own Min / Max / Major / Minor fields.
    -   pH defaults to 0–14.
    -   A dragged axis snaps to 0 when its bottom lands near zero, and the X axis snaps to the start and end of the run.
-   **Dark mode:** the interface and the on-screen chart turn dark, while exported images stay white.
-   **Works on any screen:** phones, tablets, laptops and 4K monitors at any resolution or DPI. Export as PNG (up to 4×), SVG or JPEG.
-   **Backward compatible:** sessions saved with v3–v5 (such as the sample session, saved with v3.0) open unchanged.

![Dark mode](docs/images/dark.png)

## 🚀 Key Features

-   **Smart data import**
    -   **ÄKTA / UNICORN:** tab- or comma-delimited `.txt`/`.csv` exports in UTF-8 or UTF-16. Units and curve names, including several UV wavelengths, are read automatically.
    -   **Baseline check:** negative UV values are detected on import, and the tool offers to zero the baseline.
    -   **Custom import wizard:** map the columns of any CSV or Excel (`.xlsx`, `.xls`) file.
    -   **Drag & drop:** drop a file anywhere. Dropping two files loads Run A and Run B.
-   **Session management:** save everything (data, annotations, integration window, ratios, styling) in one `.json` file and pick up where you left off.
-   **Interactive multi-axis plotting:** every curve gets its own axis, colour, line style, width and limits.
-   **Peak analysis & integration:** area, volume, apex, FWHM, plates, HETP, asymmetry, tailing and UV ratios. Optional subtraction of the UNICORN baseline or a manual one.
-   **Protein concentration calculator:** uses the Beer–Lambert law with a molar or mass extinction coefficient.
-   **Annotations:** fractions (imported or manual), coloured regions, and peak labels.
-   **Publication-ready styling:** fonts, sizes, bold and italic, minor ticks, legend placement, fixed plot size, and high-resolution export.
-   **100 % client-side:** nothing is uploaded, so your data stays private.

## ⚙️ How to Use

> **🎓 New here?** Click **🎓 Tour** at the top of the page for a one-minute guided tour of the main features (it also starts by itself on your first visit). The citation and DOI are at the bottom of the page.

No installation is needed:

1.  **Use the live tool:** [https://anindya-karmaker.github.io/Advanced_chromatogram_analyzer/](https://anindya-karmaker.github.io/Advanced_chromatogram_analyzer/)
2.  **Or download** `index.html` from this repository and open it in any modern browser (Chrome, Edge, Firefox, Safari).

### 1. Import your data

In the **📂 Import** tab:
-   **Open ÄKTA File** reads UNICORN exports.
-   **Custom Import** handles other CSV or Excel tables.
-   **Load** opens a saved session, such as `SAMPLE SESSION.json`.

### 2. Choose and style the curves

The **📊 Plot** tab lists every curve. Tick a curve to show it, and click its name to open its colour, style, width and axis limits.

The same tab also holds UV ratios, fraction label styles, region display and the X range. The sample run has a single UV channel. Multi-wavelength files unlock the ratio presets.

<img src="docs/images/plot_panel.png" width="358" alt="Plot tab with the data series, UV ratios and fraction label style">

### 3. Annotate

-   **Fractions:** the 🏷️ Fraction Manager, or *Pick range → Assign fraction*.
-   **Regions:** the 🎨 Region Manager. Add regions one at a time or paste a whole table. They are coloured automatically from the chosen scheme.

<img src="docs/images/regions.png" width="560" alt="Region Manager with the five phases of the sample run">

-   **Edit labels:** click **✏️ Edit labels** in the toolbar, then click any title, axis title, legend entry, fraction, region or peak label to edit it. Drag it to move it.

<img src="docs/images/label_editor.png" width="400" alt="Label editor with bold, italic, underline, subscript, superscript and symbol buttons">

### 4. Integrate and analyze peaks

In the **🔬 Analysis** tab, choose the signal, set **Start/End** (or press <kbd>P</kbd> and click twice on the chart), and tick **Show Region** to shade the area.

**📍 Find peaks** lists every peak above the cutoff, with its area and % of the total. The 🎯 button next to a peak makes it the integration window.

In the sample session, the elution peak (window 239.12–254.12 mL) gives:

| Result | Value |
|---|---|
| Apex | 242.90 mL · 236.3 mAU |
| Area | 1158.65 mAU·mL |
| Volume | 15.00 mL |
| FWHM | 3.53 mL |
| Asymmetry (As, 10 %) | 2.49 |
| USP tailing (5 %) | 1.97 |

![Integration of the elution peak in the sample session](docs/images/analysis.png)

### 5. Calculate the protein amount

Click **🧪 Concentration** (or choose *Pick range → Calculate*). Choose the signal and window, then enter the extinction coefficient, path length and molecular weight.

**Worked example (sample session):** a protein with **MW = 52,000 g/mol** and **ε₂₈₀ = 19,940 M⁻¹cm⁻¹**, a 0.2 cm (2 mm) UV flow cell, and the elution window 239.12–254.12 mL (area 1158.65 mAU·mL):

$$m\ [\text{mg}] = \frac{\text{Area}\ [\text{mAU·mL}] \times MW}{\varepsilon \times l \times 1000} = \frac{1158.65 \times 52000}{19940 \times 0.2 \times 1000} = 15.11\ \text{mg}$$

The average concentration in the pooled 15.00 mL is 15.11 mg ÷ 15.00 mL = **1.007 mg/mL**.

<img src="docs/images/concentration.png" width="560" alt="Protein concentration calculator: 15.11 mg and 1.007 mg/mL">

### 6. Compare two runs

Open the **🔀 Compare** tab and click **Load Run B**. Choose **Overlay**, **Stacked** or **Side**, then rename the runs, shift Run B along X, or align the tallest peaks. The **Analysis** tab reports Run B's area over the same window and the B/A ratio. Run B is saved inside the session file.

### 7. Fine-tune and export

**⚙️ Font & Style Settings** sets the chart title, font family and sizes, plus **B**old / *I*talic for titles, axes, fractions and regions. It also covers label angle and offsets, minor ticks, legend placement and a fixed plot size.

The **💾 Export** tab saves PNG (up to 4×), SVG or JPEG, copies the chart to the clipboard, exports the plotted data as CSV, and saves the session.

<img src="docs/images/fonts.png" width="480" alt="Font and Style Settings with Bold and Italic toggles">

## 🔬 Calculations

| Quantity | Definition |
|---|---|
| Area | Trapezoidal integral of the signal over the window, with linearly interpolated end points (mAU·mL) |
| Net area | Area of (UV − baseline). The baseline is the UNICORN baseline curve interpolated at each UV point, or a constant manual baseline |
| FWHM (W½) | Width at half height above a straight baseline joining the window end points |
| Plates N | 5.54 · (V<sub>R</sub>/W½)² ; HETP = L/N |
| Asymmetry As | b/a at 10 % of peak height |
| USP tailing T | (a+b)/2a at 5 % of peak height |
| Amount | m [mg] = Area · MW / (ε · l · 1000) (molar ε), or Area / (E<sub>0.1%</sub> · l · 1000) |
| Average concentration | Amount ÷ window volume |
| UV ratio | A<sub>λ1</sub>/A<sub>λ2</sub> point by point (blank where the denominator is below a threshold, 5 mAU by default); window value = ∫A<sub>λ1</sub> / ∫A<sub>λ2</sub> |

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| <kbd>Ctrl/⌘</kbd>+<kbd>O</kbd> | Open file |
| <kbd>Ctrl/⌘</kbd>+<kbd>S</kbd> | Save session |
| <kbd>Ctrl/⌘</kbd>+<kbd>Z</kbd> / <kbd>Shift</kbd>+<kbd>Z</kbd> (or <kbd>Y</kbd>) | Undo / redo |
| <kbd>P</kbd> | Pick a range on the chart |
| <kbd>R</kbd> | Fit view (full run, automatic Y) |
| <kbd>E</kbd> | Edit labels on / off |
| <kbd>Ctrl/⌘</kbd>+<kbd>B</kbd> / <kbd>I</kbd> / <kbd>U</kbd>, <kbd>Ctrl/⌘</kbd>+<kbd>=</kbd> / <kbd>Shift</kbd>+<kbd>=</kbd> | Bold / italic / underline, subscript / superscript (in the label editor) |
| <kbd>?</kbd> | Help |
| <kbd>Esc</kbd> | Close dialog / cancel picking |

## 🛠️ Built With

-   [Plotly.js](https://plotly.com/javascript/) for interactive charting.
-   [PapaParse](https://www.papaparse.com/) for robust in-browser CSV parsing.
-   [SheetJS (js-xlsx)](https://sheetjs.com/) for reading Excel files (loaded on demand).
-   Plain HTML, CSS and JavaScript in a single file, with no frameworks and no server.

## 🔒 Privacy

- **Your data never leaves your computer.** Chromatograms, files and results are processed only in your browser and are never uploaded or shared.
- **Internet connection:** needed when the page opens, to download the program libraries (Plotly and PapaParse from cdnjs.cloudflare.com), and the first time in a session you import an Excel file (SheetJS). After that, calculations keep working offline.
- **Cookies:** a third-party visitor counter (Busuanzi) may set a cookie and receives your IP address, browser type and the page address. It is used only to count new and returning visitors. It loads only after you accept the privacy notice, can be turned off at any time under *Privacy & cookies*, and is never loaded when your browser sends a Global Privacy Control or Do Not Track signal.
- **Local storage:** settings are saved in your browser on this device only and can be deleted under *Privacy & cookies*.
- We do not sell or share personal information, and we do not use advertising or profiling cookies.

## 📄 License

Developed by Anindya Karmaker. Free for academic, educational and non-profit use under the Academic and Commercial Use License; redistribution and distribution of modified versions are not permitted. See [LICENSE](LICENSE).

**Commercial usage needs written permission from the developer: Anindya Karmaker ([anindyakarmaker1996@gmail.com](mailto:anindyakarmaker1996@gmail.com)).**

For inquiries or feedback, please contact the [McDonald-Nandi Lab](https://mcdonald-nandi.ech.ucdavis.edu/).

## Citation

If you use **Advanced Chromatogram Analyzer** in your research, presentations or publications, please cite it as follows. See the Zenodo record for details:

[![DOI](https://zenodo.org/badge/926739220.svg)](https://doi.org/10.5281/zenodo.21973380)

Karmaker, A., Nandi, S., & McDonald, K. (2026). Advanced Chromatogram Analyzer v6.0 (Version ACA_v6) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25399187

GitHub's **"Cite this repository"** button (from [`CITATION.cff`](CITATION.cff)) also gives APA and BibTeX with the Zenodo DOI.

## ⚠️ Disclaimer

This tool is for research and planning purposes only. The user is solely responsible for verifying all calculations and results before use.

Claude Code (Anthropic) with Claude Opus 5 models was used to update and improve the underlying code of v6, including its features, automated tests and this documentation. The changes were tested against ÄKTA exports and sessions saved with earlier versions.
