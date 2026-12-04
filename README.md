# SCG and GCG Cardiac Activity

This project contains notebooks and example recordings for exploring seismocardiography (SCG), gyrocardiography (GCG), signal processing, and heart-rate estimation.

---

## Project structure

- `Processing Methods/` — SCG signal quality comparison, segmentation, feature extraction, and PCA. The notebook reads recordings from `Processing Methods/dataset/`.
- `Heart Rate Detection/` — SCG/GCG inspection and an exploratory heart-rate estimation workflow based on wavelet features and autocorrelation.
  - `collected_data/` contains four example measurement workbooks.
  - `data_examples/` contains sample workbooks for exploring the notebook.

## Notebooks

- [SCG processing methods](Processing%20Methods/scg_processing_methods.ipynb)
- [Heart-rate detection](Heart%20Rate%20Detection/heart_rate_detection.ipynb)

## Requirements

The notebooks use Python with NumPy, pandas, Matplotlib, and SciPy. The SCG feature notebook also uses scikit-learn. The heart-rate notebook additionally uses NeuroKit2 and PyWavelets. Install any missing packages in your Python environment before running the notebooks.

Open each notebook with its own folder as the working directory; its data paths are relative to that folder. Confirm the sampling frequency, units, and channel names for your own recordings. Heart-rate estimates are exploratory and should be compared with a reference signal when accuracy is important.