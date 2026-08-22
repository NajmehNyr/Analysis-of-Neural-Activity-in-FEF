# Analysis of Neural Activity in FEF — single-session MATLAB analysis

This repository contains the MATLAB Live Script and supporting code used to analyze and visualize LFP and spike data from a single session reported in:
Olson, C. R., et al., Cerebral Cortex (2018). DOI: https://doi.org/10.1093/cercor/bhy141

Important note about the data
- The raw/session dataset used for the analyses is NOT included in this repository and is not uploaded here. The analysis is implemented as a MATLAB Live Script (`analysis.mlx`) and includes saved output cells and exported figures — so anyone who downloads the repository and opens `analysis.mlx` in MATLAB's Live Editor can inspect the computed results and figures. Re-running the analysis locally requires the original session data (not provided).

What you will find here
- `analysis.mlx` — MATLAB Live Script (main analysis). The Live Script contains the code, sectioned workflow, and saved output cells (figures and summary tables).
- `function/` — helper functions used by the script (these helper functions were not written by me).
  - `mutualinformationx.m`
  - `ndass_smooth.m`
- `output-plots/` — exported PNG figures (AUC / MI / power / decoder comparisons / PSTHs).

Methods (with example figures inserted)

1. Preprocessing and trial alignment
- Load session variables (spike times, LFP traces, behavioral and event timestamps).
- Align neural signals (spikes and LFP) to task events (e.g., preparatory cue, target onset) to form trial-by-trial matrices.
- LFP pre-processing includes bandpass / notch filters and basic artifact detection (see script for filter bands and thresholds). Processed LFP is used for power and spectral estimates.

2. Spike-rate estimation and smoothing
- Convert spike times into binned spike-count matrices across trials and time.
- Smooth the binned counts to estimate instantaneous firing rate using `ndass_smooth.m` (this produces the PSTH / rate traces). Example PSTHs are saved in `output-plots/`.

3. Peristimulus time histograms (PSTHs)
- Compute PSTHs per neuron and condition by averaging smoothed rate traces across trials. The repository includes PSTHs for the top 4 distinct-response neurons; an example is shown below.

Example PSTH (one example from the top-4 distinct-response neurons)
![PSTH — neuron 6, radius 1](https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/psth_neuron-6_radius-1.png)

4. Information-theoretic analyses
- Use `mutualinformationx.m` to compute mutual information (MI) between neural responses and experimental conditions across time windows. MI results are summarized and visualized (see `output-plots/mi_*`).

Mutual information — three plots in a row (prep, target, correlation)
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/mi_prep.png" alt="MI - preparatory" width="300"><br>
      MI — preparatory epoch
    </td>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/mi_target.png" alt="MI - target" width="300"><br>
      MI — target epoch
    </td>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/mi_corr.png" alt="MI correlation" width="300"><br>
      Correlation of MI across epochs / neurons
    </td>
  </tr>
</table>

5. Discriminability / AUC (ROC)
- For each neuron and epoch, compute ROC-based discriminability (AUC) between two conditions of interest. The three AUC figures below show (left) preparatory-epoch AUC, (middle) target-epoch AUC, and (right) correlation/relationship of AUC values across epochs or neurons.
- These plots summarize which neurons best separate conditions in each epoch and how discriminability changes across epochs.

6. AUC — three plots in a row (prep, target, correlation)
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/auc_prep.png" alt="AUC - preparatory" width="300"><br>
      AUC — preparatory epoch
    </td>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/auc_target.png" alt="AUC - target" width="300"><br>
      AUC — target epoch
    </td>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/auc_corr.png" alt="AUC correlation" width="300"><br>
      Correlation of AUC across epochs / neurons
    </td>
  </tr>
</table>

7. Power / spectral analyses
- Estimate LFP power in chosen frequency bands (or time-frequency) for task epochs.
- The two stacked power plots below illustrate power during (top) preparatory epoch and (bottom) target epoch; compare across conditions as in the script.

Power — two plots stacked (prep top, target bottom)
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/power_prep.png" alt="Power - preparatory" width="600"><br>
      LFP power — preparatory epoch
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/power_target.png" alt="Power - target" width="600"><br>
      LFP power — target epoch
    </td>
  </tr>
</table>

8. Decoding
- Train a decoder (classifier) on neural features (firing rates, band power, or combined features) to predict task labels. Performance is compared to shuffled/dummy baselines (see `output-plots/decoder_vs_dummy.png`).
- Cross-validation and performance metrics are implemented inside `analysis.mlx`; consult the script for the exact classifier and CV scheme.

Decoder — decoder vs dummy baseline
![Decoder vs Dummy](https://github.com/NajmehNayyer/Analysis-of-Neural-Activity-in-FEF/blob/main/output-plots/decoder_vs_dummy.png)

Reproducibility / running locally
- The original session data are not included here. Opening `analysis.mlx` in MATLAB's Live Editor will show the saved output cells and exported figures so readers can inspect results without the raw data.
- To re-run the analysis you will need to supply the original session files in the locations expected by the script; then run the live script sections.
- Requirements: MATLAB (Live Editor). Optional toolboxes used for spectral analysis or classifiers will be mentioned in the script header comments if required.

Attribution of helper functions
- The functions in `function/` (for example `mutualinformationx.m` and `ndass_smooth.m`) were not authored by me — they are included as helper utilities. See the function source headers for original authorship and licensing/citation information.
