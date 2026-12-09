# Hourly Traffic Volume Forecasting: Exhibition Poster

**Project:** A Multivariate Analysis and Time Series Forecasting Model for Hourly Traffic Volume
**Team:** Abdullah Tawhari · Ibrahim Alezi · Naif Suhluli
**Supervisor:** Dr. Alaa Masrahi
**Year:** 2026

## Files
| File | Notes |
|---|---|
| `Traffic_Forecasting_Exhibition_Poster.pptx` | Editable, 1 slide, 23.8 × 56 in (60.45 × 142.24 cm), exactly the 85 : 200 ratio; passed structural validation |
| `Traffic_Forecasting_Exhibition_Poster_Print.pdf` | 1 page at the same size |
| `Traffic_Forecasting_Exhibition_Poster_Preview.png` | 140 dpi preview |

**Print size.** PowerPoint cannot make a slide taller than 56 in (142.24 cm), so the poster is built at that height with the exact 85 : 200 proportion. Ask the printer to scale it to **140.6%**, which gives exactly **85 × 200 cm** with no distortion.

## Structure
1. **Abstract:** problem, need, aim and data scope; the three objectives; dataset facts (48,187 valid records · 40,575 hourly timestamps · Oct 2012–Sep 2018 · 9 variables).
2. **Methodology:** a six-step workflow (cleaning → exploration → regression → hourly series → SARIMA forecasting → evaluation) and five native, editable equations (regression, SARIMA, seasonal-naive benchmark, MAE, RMSE).
3. **Experimental investigation:**
   - native chart of median traffic by weather (report Table 4.1)
   - regression key figures: R² = 0.0428, DW = 0.202, VIF 1.00–1.60
   - native chart of Pearson correlations
   - the largest weather coefficients
4. **Results:**
   - **4A Forecasting:** report Fig. 4.9; native chart of MAE and RMSE (SARIMA 297.75 / 458.03 vs seasonal-naive 522.14 / 934.84); −42.98% MAE and −51.00% RMSE; Ljung–Box Q* = 1369.9 (residual autocorrelation remains).
   - **4B MASAR:** three screenshots I captured from the live site in English (operations room, scenario laboratory, analytical laboratory), labelled "simulation, not field data".
5. **Conclusions:** four findings, limitations and next steps for Jazan.

Every number is taken from the report *Graduation_Project_Report_FR.pdf*. The poster states clearly that the data are from I-94 in Minnesota and are not Jazan data, as the report does.

## Changes
- The template's low-resolution logo was replaced with the official high-resolution logo you supplied (1254 × 1571 px).
- Fonts are Arial and Cambria Math only.
- Colours: the template's navy and blue, plus the defence deck's teal.

## To check before printing
1. **Forecast figure:** report Fig. 4.9 is only 862 px wide inside the PDF, so it prints at about 73 ppi at 85 × 200 cm and will look soft. If you have the original image from R/jamovi, or a larger export, send it and I'll swap it in.
2. **Report version:** the PDF is labelled "Developed Draft"; it was treated as final, as agreed.
3. **MASAR numbers:** the indicators in the MASAR screenshots (e.g. 14.1 min, 30.8 vehicles) are a live simulation snapshot taken on 9 Dec 2026 and change continuously.
4. **Equations:** open the file once in Microsoft PowerPoint to confirm the equations appear as editable equations, then export the print PDF from it. The PDF here was rendered with LibreOffice, which shows picture copies of the equations.
