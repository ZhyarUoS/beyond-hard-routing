# Beyond Hard Routing: Fusing Flat and Hierarchical Heads for Scientific Abstract Classification

Code, data partitions and saved outputs for a manuscript currently **under review**.

Once the paper is accepted, this repository will be updated and the final citation and DOI will be shared here.

## Repository structure

| Folder | Content |
|---|---|
| `notebooks/` | `01_training_pipeline.ipynb` (data preparation, training, decoding, report) and `02_evaluation_from_saved_models.ipynb` (re-evaluation from the saved logits) |
| `data/WoS-46985/`, `data/WoS-11967/` | `labels_<id>.csv` (partition, matches to WoS-46985, near-duplicate flags, text hashes), `leaf_table_<id>.csv`, `audit_<id>.txt`, `manifest_<id>.json`, `protocol_lock.json`, `lr_frozen.json` |
| `runs_46985/`, `runs_11967/` | Saved outputs per variant and seed (validation and test logits, decoding metadata). The `.pt` model checkpoints are not included because of their size |
| `predictions_46985/`, `predictions_11967/` | Per-document predictions for every system, seed and split (CSV) |
| `results/WoS-46985/`, `results/WoS-11967/` | Result tables (T1 to T12, including the length-bin analysis for WoS-46985) |
| `tok_46985/`, `tok_11967/` | Cached tokenisation of the abstracts (token ids) |

## Data

The Web of Science collections are not redistributed here. They are available from Mendeley Data:
https://doi.org/10.17632/9rw3vkcfy4.6

`labels_<id>.csv` contains document identifiers, split assignment, labels, match and near-duplicate flags and text hashes, but no abstract text. Download `Data.xlsx` from Mendeley Data to run notebook 1.

## Running the notebooks

Both notebooks are written for Google Colab with Google Drive. Set `BASE` in the configuration cell to your Drive folder.

Notebook 1 creates the working folder `protocol_S/` under `BASE`. Notebook 2 reads it from `MODEL_ROOT` and writes to `protocol_S_check/`. The notebooks expect this layout:

```
protocol_S/<id>/labels_<id>.csv, leaf_table_<id>.csv, audit_<id>.txt, manifest_<id>.json, protocol_lock.json
protocol_S/<id>/runs/            <- runs_<id>/ (and lr_frozen.json from data/WoS-<id>/)
protocol_S/<id>/predictions/     <- predictions_<id>/
protocol_S/<id>/tok/             <- tok_<id>/
protocol_S/<id>/report/          <- results/WoS-<id>/
```

where `<id>` is `46985` or `11967`. To reproduce the reported numbers without retraining, rebuild this layout under `BASE/protocol_S` from the folders above and run notebook 2.

## Software

The evaluation was run with torch 2.14.1+cu130, transformers 5.24.1, scikit-learn 1.6.1, SciPy 1.16.3, pandas 2.2.3 and NumPy 2.4.6.

## Citation

Rostam, Z. R. K., & Kertész, G. (2026). Beyond hard routing: Fusing flat and hierarchical heads for scientific abstract classification. Manuscript under review.

## License

*(Add a license.)*

## Contact

Zhyar Rzgar K. Rostam, Obuda University, Budapest, Hungary — kwekha.rostam.zhyar@nik.uni-obuda.hu