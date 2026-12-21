# Machine Learning for Materials

My work through Aron Walsh's *Machine Learning for Materials* course
(Imperial College London, MATE70026), followed by my own project.

Course: https://aronwalsh.github.io/MLforMaterials

## Progress
- [x] 1. Introduction – pandas, matplotlib, regression
- [ ] 2. Machine Learning Basics
- [ ] 3. Materials Data
- [ ] 4. Crystal Representations
- [ ] 5. Classical Learning
- [ ] 6. Deep Learning
- [ ] 7. Building a Model from Scratch
- [ ] 8. Accelerated Discovery
- [ ] 9. Research Challenge
- [ ] Own project: (coming soon)

## What I changed / explored

**Lecture 1 – Introduction: Arrhenius diffusion of dopants in silicon**

- Wrote all code myself and added my own notes explaining key concepts
  (`loc` vs `iloc`, how matplotlib figures work, why some cells break on re-run).
- Extended the course's Arrhenius example with an **Arrhenius plot (ln D vs 1000/T)**
  and a random-data regression baseline (R² ≈ 0) to see what "no trend" looks like.

**Own exercises on dopant diffusion in Si (Casey & Pearson, 1975 data):**

- Computed diffusivities at 1100 °C for 8 dopants: **Al diffuses fastest, Bi slowest**.
- Compared linear vs log-scale plots of D(T), where only the log scale shows all dopants.
- **Recovered activation energies from Arrhenius plots** using `np.polyfit`,
  matching the input values for all 8 dopants.
- Calculated **diffusion lengths for a 1-hour anneal at 1100 °C:
  0.06–0.73 µm**, the scale used to design doping depths in chips.
- Fitted **activation energy vs atomic mass** (R² = 0.70). Removing the outlier
  Bi dropped R² to 0.34, so the trend is suggestive, not conclusive.
  Atomic radius is likely the more physical factor.
- **Simulated noisy "experiments"** for boron and recovered Eₐ from them:
  error was 0.001% at 5% noise, 0.02% at 25% and 0.7% at 50%. Without a fixed
  random seed, results vary from run to run. A wide temperature range
  (500–1000 K) makes the fit very robust to noise.



  ## Credits
- Course: Aron Walsh, *Machine Learning for Materials*, Imperial College London
  (https://aronwalsh.github.io/MLforMaterials)
- Dataset: Casey & Pearson (1975), as provided in the course notebook
- The official in-class tasks aren't public, so the exercises were designed
  with help from Claude (AI). All code, analysis and conclusions are my own;
  AI was used as a tutor for explanations and debugging hints.
