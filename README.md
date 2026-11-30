# historical-famine-radiocarbon-analysis
Historical analysis of European famine events (1200–1900 AD) in relation to atmospheric radiocarbon (Δ¹⁴C) variability using IntCal20 data. Includes historical famine chronology, Gaussian kernel density estimation (KDE), and Python-based visualization.

## Data Sources

### 1. Atmospheric Radiocarbon Data

The atmospheric radiocarbon data are obtained from the **IntCal20 Northern Hemisphere Radiocarbon Age Calibration Curve**.

**Reference:**

Reimer, P. J., et al. (2020). The IntCal20 Northern Hemisphere radiocarbon age calibration curve (0–55 cal kBP). *Radiocarbon*, 62(4), 725–757.

DOI: 10.1017/RDC.2020.41

Official dataset: https://intcal.org/

The dataset is accessed directly from the IntCal repository. Users should consult the original source for applicable data-use and licensing conditions.

### 2. Historical Famine Chronology

Historical famine years were compiled using the following publication:

Alfani, G., & Ó Gráda, C. (2018). The timing and causes of famines in Europe. *Nature Sustainability*, 1, 283–288.

DOI: 10.1038/s41893-018-0078-0

The historical chronology is used to examine the temporal distribution of famine events.

## Methodology

The analysis includes:

- Extraction of atmospheric Δ¹⁴C values from IntCal20.
- Conversion of radiocarbon calendar ages (cal BP) into calendar years AD.
- Visualization of historical famine years against atmospheric Δ¹⁴C.
- Estimation of famine-event frequency using Gaussian kernel density estimation.
- Highlighting of three major historical famine years: 1315, 1590, and 1693.

The analysis is descriptive and does not establish a causal relationship between radiocarbon variability and famine occurrence.

## Requirements

Python 3 and the following libraries:

- NumPy
- Pandas
- Matplotlib
- SciPy

Install dependencies using:

```bash
pip install numpy pandas matplotlib scipy
```

## Usage

Run the Python script:

```bash
python famine_analysis.py
```

The script retrieves the IntCal20 dataset and generates a high-resolution visualization:

`famine_c14.png`

An active internet connection is required to retrieve the radiocarbon dataset directly.

## License

### Code

The Python source code in this repository is released under the **MIT License**. Users are free to use, modify, distribute, and adapt the code according to the terms of that license.

### Data

The IntCal20 radiocarbon dataset remains subject to the terms and conditions established by its original providers. The MIT License does not extend to third-party datasets.

The historical famine chronology is attributed to Alfani and Ó Gráda (2018). Users should consult the original publication and its applicable terms when reusing the historical data.

Please cite the original publications when using these datasets.

## Citation

If you use this repository, please cite the original data sources:

1. Reimer et al. (2020), IntCal20.
2. Alfani and Ó Gráda (2018), The timing and causes of famines in Europe.

## Author

**Alamin Mustafa**
