# Stochastic Hypergraph Co-contrastive Learning for Single-Cell RNA-seq Data Imputation

This repository implements the SH-CoCL framework, which performs uncertainty-aware imputation for single-cell RNA-seq (scRNA-seq) data by learning stochastic hypergraph structures and optimizing cell representations through co-contrastive learning.

<p align="center">
  <img src="SH-CoCL.jpg"/>
</p>

[
]()# Usage

Run the script：
```bash
python main.py --data_path data/counts.csv --drop_rate 0.55 --p 0.85 --tau 0.7 --epochs 200
```

### Arguments

| Argument       | Description                                       | Default                       |
|----------------|---------------------------------------------------|-------------------------------|
| `--use_gpu`    | Whether to use GPU (1 for CUDA, 0 for CPU)        | `1`                           |
| `--data_path`  | Path to the input expression matrix               | `counts.csv` |
| `--drop_rate`  | Dropout simulation rate                           | `0.55`                        |
| `--p`          | Top-p threshold for hyperedge selection           | `0.85`                        |
| `--tau`        | Gumbel-Softmax temperature parameter              | `0.7`                         |
| `--epochs`     | Number of training epochs                         | `200`                         |

---






```
