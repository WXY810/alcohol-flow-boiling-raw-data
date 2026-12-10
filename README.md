# Alcohol–water flow boiling and critical heat flux

This repository contains low-pressure experimental records and the numerical source data for the figures in the English V1.0 manuscript.

## Raw measurements

The [raw-data archive](https://github.com/WXY810/alcohol-flow-boiling-raw-data/releases/download/english-v1.0/raw-measurements-low-pressure.zip) contains 914 original files collected in 13 dated batches from 29 June to 24 July 2025. It preserves the acquisition folders, filenames, and file bytes. The 0.3 MPa and 0.5 MPa series are outside this deposit.

- [File manifest](manifest.csv) lists the format, dated folder, byte count, and SHA-256 checksum of each original file.
- [CHF run index](chf-run-index.csv) links 122 experiment-workbook row identifiers to a one-based line number in the corresponding acquisition file.
- Most files with `.xls` or `.xlsx` extensions are tab-delimited LabVIEW exports. The `format` field identifies these as `labview_tab_separated`. Open them as tab-separated text using GBK or GB18030 as needed. The original log text and spreadsheet files retain their formats.
- Use a ZIP utility that preserves Unicode filenames when extracting the archive. The acquisition-folder date is listed in the manifest. Individual LabVIEW headers retain the original instrument clock.

## Figure source data

The CSVs preserve the values used by the Origin projects for English V1.0. Each folder describes the source workbook or plotting project and the paths to the acquisition records where a match is available. Figure 4 uses its boiling-curve workbook's area of 0.00906 m². The dimensionless CHF and Sudo processing workbook uses 0.004896 m² and calculates inlet mass flux using a 60 mm² section.

| Figure | Numerical source | Observations |
| --- | --- | ---: |
| 4 | [Wall superheat and heat flux](fig-04-boiling-curve.zip) | 20 |
| 6 | [Dimensionless CHF versus mass flux](fig-06-mass-flux.zip) | 26 |
| 7 | [Local heat transfer at two mass fluxes](fig-07-local-heat-transfer-by-mass-flux.zip) | 12 |
| 8 | [Dimensionless CHF versus inlet subcooling](fig-08-inlet-subcooling.zip) | 20 |
| 9 | [Dimensionless CHF by n-butanol concentration](fig-09-concentration.zip) | 40 |
| 10 | [Local heat transfer by n-butanol concentration](fig-10-local-heat-transfer-by-concentration.zip) | 30 |
| 12 | [Dimensionless CHF by alcohol species](fig-12-alcohol-species.zip) | 40 |
| 13 | [Original Sudo prediction and error](fig-13-original-sudo.zip) | 112 |
| 14 | [Modified Sudo calibration](fig-14-modified-sudo-calibration.zip) | 24 |
| 15 | [Modified Sudo prediction and error](fig-15-modified-sudo-comparison.zip) | 112 |

Figures 1–3 show the experimental setup and measurement locations. Figures 5 and 11 show flow visualization. The Figure 7 deposit covers the numerical curves. `qstar` denotes dimensionless CHF, and `wt_percent` denotes mass percent. CSVs use UTF-8 with a byte order mark.

## 中文说明

`raw-data` 集中归档低压试验原始记录和功率、工况日志。`manifest.csv` 可核对文件大小及 SHA-256，`chf-run-index.csv` 可按试验工作簿行号定位对应的原始采集文件和行号。

逐图数据以 `英文V1.0` 的图号为准。图 7 收录两条数值曲线，图 13 和 15 各收录预测对比与误差分布数据。图 12 同时保留 Origin 绘图值和对应工况组的测量表值。图 4、7、10 的说明给出了直接来源工作簿及行号。原始采集文件与这三张图的逐点配对尚待确认。

[Download checksums](SHA256SUMS.txt) cover the raw archive and the ten figure archives.
