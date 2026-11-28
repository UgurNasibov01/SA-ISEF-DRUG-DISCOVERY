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
5. **Rəqəmsal Patologiya / İmmunohistokimya (`HPA IHC`):** Sağlam ağciyər toxuması ilə ağciyər adenokarsinoması arasında hüceyrə sıxlığı və zülal ekspressiyasının kəmiyyət müqayisəsi.

---

##  Əsas Elmi Nəticələr

### 1. Kvant-Kimyəvi Analiz (`DFT — B3LYP`)

| Parametr | Simvol | Hesablanmış Dəyər | Biokimyəvi Şərh |
| :--- | :---: | :---: | :--- |
| **Ümumi SCF Enerjisi** | \(E_{\text{SCF}}\) | `-1668.537207 Hartree` | Termodinamik cəhətdən sabit konformasiya |
| **Dipol Momenti** | \(\mu_{\text{dipole}}\) | `4.8704 Debye` | Yüksək polyarlıq; sulu mühitdə həllolma və elektrostatik yönəlmə |
| **HOMO Enerjisi** | \(E_{\text{HOMO}}\) | `-5.9582 eV` | Xromon A/C halqası üzərində elektron donor mərkəz |
| **LUMO Enerjisi** | \(E_{\text{LUMO}}\) | `-1.7875 eV` | 2-Fenil B-halqası və piron karbonili üzərində elektron akseptor zona |
| **HOMO–LUMO Enerji Aralığı** | Δ E | `4.1708 eV` | Optimal kinetik sabitlik və bioloji reaktivlik balansı |
| **İonlaşma Potensialı** | IP | `5.9582 eV` | Oksidləşməyə qarşı dayanıqlılıq |
| **Elektron Hərisliyi** | EA | `1.7875 eV` | Elektron akseptor qabiliyyəti |
| **Kimyəvi Potensial** | μ | `-3.8729 eV` | Elektronegativlik və yük ötürülməsi meyli |
| **Kimyəvi Sərtlik / Yumşaqlıq** | η / S | `2.0854 eV` / `0.2398 eV⁻¹` | Zülal aktiv ciblərinə uyğunlaşma elastikliyi |
| **Elektrofiliklik İndeksi** | ω | `3.5962 eV` | Güclü elektrofil xassə (ω > 1.5 eV); Asp/Glu qalıqları ilə güclü rabitə |

---

### 2. Molekulyar Dokinq və 20.0 ns Molekulyar Dinamika (MD) Nəticələri

| Hədəf Zülal | Dokinq Affinliyi (Δ G) | Zülal RMSD (20 ns) | Liqand RMSD (20 ns) | Orta RMSF | Orta \(R_g\) | Orta H-Rabitəsi | Orta SASA | Əsas Katalitik Təmaslar |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **KRAS (G12C/G12D)** | `-9.42 kcal/mol` | Sabit plato | `< 1.50 Å` | Aşağı | Sabit | Davamlı | Sabit | `THR58`, `ALA59`, `ARG68`, `MET72`, `TYR96` |
| **MET Kinaza** | Yüksək affinlik | Sabit plato | `< 1.50 Å` | Aşağı | Sabit | Davamlı | Sabit | `MET1160` (Hinge), `ASP1222` (DFG), `LYS1110`, `TYR1230` |
| **EGFR (T790M/L858R)** | Yüksək affinlik | `2.64 Å` | `1.33 Å` | `1.17 Å` | `20.65 Å` | `4.25` (maks. 9) | `162.8 nm²` | `GLU65` (3.52 Å), `MET69` (3.66 Å), `ASP158` (3.69 Å), `THR157` |

> **Qeyd:** EGFR (T790M/L858R) kompleksi üzrə Əsas Komponentlər Analizi (**PCA**: `PC1 = 36.1%`, `PC2 = 21.3%`) və **2D Gibbs Sərbəst Enerji Landşaftı (FEL)** 20.0 ns boyunca vahid, dərin enerji minimumu (Δ G = 0.0 kJ/mol) nümayiş etdirərək Wogonoside-in ikiqat mutant EGFR kinazasını aktiv cibdə dönməz şəkildə kilidlədiyini təsdiqləyir.

---

### 3. Rəqəmsal Patologiya — Human Protein Atlas (HPA) IHC Toxuma Analizi
H-DAB rəng dekonvolyusiyası (`OpenCV` + `Scikit-Image`) vasitəsilə sağlam ağciyər alveolyar toxuması ilə ağciyər adenokarsinoması müqayisə edilmişdir:

| Hədəf Zülal | Toxuma Vəziyyəti | Ümumi Hüceyrə Sıxlığı (`Cell_Density_%`) | Nüvə Sıxlığı (`Nuclear_Density_%`) | Zülal Ekspressiya Sahəsi (`Protein_DAB_Area_%`) | Orta DAB Optik Sıxlığı (`Mean_DAB_OD`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **KRAS** | Sağlam Ağciyər | `11.43%` | `4.82%` | `0.01%` | `0.0211` |
| **KRAS** | Ağciyər Xərçəngi | **`96.95%`** *(8.5× artım)* | **`10.97%`** *(2.3× artım)* | `0.02%` | `0.0155` |
| **MET** | Sağlam Ağciyər | `18.16%` | `2.80%` | `1.24%` | `0.0333` |
| **MET** | Ağciyər Xərçəngi | **`85.23%`** *(4.7× artım)* | **`23.45%`** *(8.4× artım)* | **`6.15%`** *(5.0× artım)* | `0.0369` |
| **EGFR** | Sağlam Ağciyər | `45.43%` | `7.34%` | `0.01%` | `0.0077` |
| **EGFR** | Ağciyər Xərçəngi | **`81.24%`** *(1.8× artım)* | **`16.64%`** *(2.3× artım)* | **`38.32%`** *(3832× artım)* | **`0.0882`** *(11.5× artım)* |

---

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

