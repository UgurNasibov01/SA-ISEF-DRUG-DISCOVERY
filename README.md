# SA-ISEF-DRUG-DISCOVERY
#  Wogonoside-in Ağciyər Xərçəngində (NSCLC) Çoxhədəfli (KRAS, MET və EGFR) İnhibisiya Mexanizminin İnteqrativ Hesablama və Rəqəmsal Patologiya Analizi

[![Python](https://shields.io)](https://python.org)
[![OpenMM](https://shields.io)](https://openmm.org)
[![AutoDock Vina](https://shields.io)](https://scripps.edu)
[![PySCF DFT](https://shields.io)](https://pyscf.org)
[![PyMOL](https://shields.io)](https://pymol.org)

---
MERHELELER

1. **Molekulyar Dokinq (`AutoDock Vina v1.2.7`):** Aktiv ciblərdə bağlanma affinliyi (Δ G) və konformasiya klasterləşməsi.
2. **Kvant-Kimyəvi Analiz (`DFT — B3LYP`):** Sərhəd molekulyar orbitalları (`HOMO/LUMO`), elektron sıxlığı və qlobal kimyəvi reaktivlik deskriptorları.
3. **Tam Atomlu Molekulyar Dinamika (`20.0 ns OpenMM MD`):** Fizioloji şəraitdə (`310 K`, `1 bar`, `TIP3P`, `0.15 M NaCl`) struktur sabitliyi (`RMSD`, `RMSF`, `Rg`, `SASA`, `H-Bonds`), əsas komponentlər analizi (`PCA`) və Gibbs sərbəst enerji landşaftı (`2D FEL`).
4. **3D/2D Struktur Vizuallaşdırma (`PyMOL` & `BIOVIA Discovery Studio`):** Hidrogen rabitələri, π-π stacking, hidrofobik təmaslar və PBC-düzəldilmiş trayektoriya animasiyaları.
5. **Rəqəmsal Patologiya / İmmunohistokimya (`HPA IHC`):** Sağlam ağciyər toxuması ilə ağciyər adenokarsinoması arasında hüceyrə sıxlığı və zülal ekspressiyasının kəmiyyət müqayisesi

## 📁 Repozitoriyanın Qovluq Strukturu

```text
Wogonoside-MultiTarget-NSCLC/
├── 01_Molecular_Docking/
│   ├── configs/                     # AutoDock Vina Grid Box konfiqurasiya faylları
│   ├── logs/                        # KRAS, MET və EGFR dokinq log nəticələri
│   └── docked_poses/                # Ən optimal liqand-reseptor kompleksləri
│
├── 02_DFT_Quantum_Chemistry/
│   ├── DFT_Report_Wogonoside.txt     # Tam kvant-kimyəvi deskriptorlar cədvəli
│   ├── Wogonoside_HOMO.cube          # 3D HOMO elektron sıxlığı faylı
│   ├── Wogonoside_LUMO.cube          # 3D LUMO elektron sıxlığı faylı
 
│
├── 03_MD_Simulations_20ns/
│   ├── MD_SIMULATION_CODES.txt       # OpenMM (AMBER ff14SB + GAFF-2.11) 20 ns MD və qrafik kodları
│   ├── KRAS_G12C_20ns_Plots/         # KRAS 20 ns RMSD, RMSF, Rg, H-Bond, SASA, PCA, FEL (300 DPI)
│   ├── MET_20ns_Plots/               # MET 20 ns RMSD, RMSF, Rg, H-Bond, SASA, PCA, FEL (300 DPI)

│
├── 04_Structural_Visualization/
│   ├── PYMOL_INTERACTION_CODES.txt   # KRAS, MET və EGFR 3D qarşılıqlı təsir və səth PyMOL skriptləri
│   └── PyMOL_Sessions_Movies/        # .pse sessiya faylları və 20.0 ns HD trayektoriya videoları 
│
├── 05_IHC_Digital_Pathology/
│   ├── ihc_pathology_analysis.py     # H-DAB rəng dekonvolyusiyası və hüceyrə sıxlığı skripti
│   ├── IHC_Cell_Density_Protein_Report.csv # Kəmiyyət patologiya hesabatı

```

---

## ⚙️ Quraşdırma və İstifadə Təlimatı

### 1. Lazımi Kitabxanaların Quraşdırılması
```bash
pip install numpy pandas scipy matplotlib rdkit pyscf mdtraj opencv-python-headless scikit-image
```
*(Molekulyar dinamika simulyasiyaları üçün GPU dəstəkli `OpenMM >= 8.0`, `OpenFF-Toolkit`, `OpenMMForceFields` və `PDBFixer` tövsiyə olunur).*

### 2. Kvant-Kimyəvi (DFT) Hesablamanın İcrası
```bash
python 02_DFT_Quantum_Chemistry/wogonoside_dft_calculation.py
python 02_DFT_Quantum_Chemistry/wogonoside_dft_plots.py
```

### 3. PyMOL-da 20.0 ns Trayektoriya Videosunun Hazırlanması
```bash
python 04_Structural_Visualization/generate_pymol_movie_pdbs.py
```
Yaranan `*_WOGO_MOVIE.pdb` faylını PyMOL-da açıb aşağıdakı əmrlərlə hamar spiral (`cartoon`) animasiya və `.mp4` video çıxara bilərsiniz:
```pml
hide everything
show cartoon, polymer.protein
color palecyan, polymer.protein
show sticks, organic
util.cbay organic
smooth all, passes=2, window=5
zoom all, 3
```

---

## 🔬 Metodoloji Standartlar və İstinadlar
* **Zülal Qüvvə Sahəsi:** AMBER `ff14SB` | **Liqand Parametrləşdirilməsi:** `GAFF-2.11` (Gasteiger/AM1-BCC yükləri) | **Həlledici Modeli:** `TIP3P` (`0.15 M NaCl`, `1.0 nm` bufer).
* **Simulyasiya Ansamblı:** `NPT` (`310 K` Langevin termostatı, `1 bar` Monte Carlo barostatı, `2 fs` inteqrasiya addımı, `PME` uzunmənzilli elektrostatika).
* **Kvant-Kimya:** Kohn–Sham `B3LYP` hibrid funksionalı (`PySCF`).
* **Patologiya Mənbəyi:** Human Protein Atlas (`HPA`) ağciyər adenokarsinoması və normal ağciyər toxuma mikromassivləri.

