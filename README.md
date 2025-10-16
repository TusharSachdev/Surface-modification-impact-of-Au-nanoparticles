# Surface Modification Impact on Gold Nanoparticles: UV-Vis Analysis

This project investigates how surface modifications (PEGylation, Silica Coating) affect the optical properties (specifically UV-Vis absorbance) of gold nanoparticles. We simulate data to mimic real experimental outcomes and apply statistical analysis to identify significant differences between groups.

---

## 📌 Project Structure

This project is divided into **two steps**:

### ✅ Step 1: Characterized Data involves
- UV-Vis peak absorbance data for:
  - `PEGylated_Nano_Au`
  - `Silica_Coated_Nano_Au`
  - `Unmodified_Nano_Au`
- Data includes values for:
  - **Peak absorbance wavelength (nm)**
  - **Absorbance intensity (a.u.)**

### ✅ Step 2: Statistical Analysis
- Uploaded the CSV containing data into Google Colab
- Performed descriptive statistics, boxplots, and:
  - **One-way ANOVA** to assess group differences
  - **Tukey HSD** post-hoc test for pairwise comparisons

---

## 🎯 Objective

To statistically assess whether **surface modification** of gold nanoparticles alters their **UV-Vis absorbance properties**, which is crucial in nanomedicine, diagnostics, and materials science.

---

## 🧪 Tools & Techniques Used

| Category            | Tool/Library         |
|---------------------|----------------------|
| Programming         | Python (3.x)         |
| Data Handling       | Pandas, NumPy        |
| Visualization       | Matplotlib, Seaborn  |
| Statistical Testing | statsmodels, scipy   |
| Environment         | Google Colab         |

---

## 📈 Analysis Performed

### 1. Descriptive Statistics
- Count, Mean, Std, Min, Max of `Peak_Absorbance_nm` and `Absorbance_Intensity`

### 2. Boxplots
- Visualized absorbance wavelength distribution by material type

### 3. ANOVA (Analysis of Variance)
- Tested if peak absorbance differed significantly across the 3 nanoparticle types
- **Result:** p-value ≈ 7.03e-21 → ✅ **Significant differences exist**

### 4. Tukey HSD Post-hoc Test
- Identified which specific group pairs differ
- **All pairwise comparisons were statistically significant**

---

## 📊 Results

| Comparison                         | Mean Difference | p-value | Significant? |
|-----------------------------------|-----------------|---------|---------------|
| PEGylated vs Silica-Coated        | +5.09 nm        | 0.000   | ✅ Yes         |
| PEGylated vs Unmodified           | –6.64 nm        | 0.000   | ✅ Yes         |
| Silica-Coated vs Unmodified       | –11.72 nm       | 0.000   | ✅ Yes         |

- **Unmodified** nanoparticles had the **highest** absorbance peak.
- **Silica-coated** nanoparticles had the **lowest**.

---

## 📚 Interpretation

Surface modification **significantly alters the optical properties** of gold nanoparticles:

- **PEGylation** slightly reduces the peak absorbance.
- **Silica coating** causes a more pronounced red-shift.
- These effects are due to changes in the **dielectric environment** and **surface interaction**.

---

## 💾 Data

Characterized data includes:
- `Material_Type` — categorical label of nanoparticle
- `Peak_Absorbance_nm` — absorbance wavelength
- `Absorbance_Intensity` — simulated optical density

---

## 📌 Future Work

- Use real UV-Vis or FTIR spectra from lab instruments
- Add SEM/EDX feature-based analysis for morphology comparison
- Expand to more surface modifications (e.g., BSA-coated, citrate-capped)

---

**© 2013** — Project by *[Tushar Sachdev]*  
