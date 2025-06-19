# scLHGCL: Single-cell RNA-seq Imputation with Learnable Hypergraph-Guided Contrastive Learning

This repository implements a simple pipeline for **imputing missing values in single-cell RNA-seq (scRNA-seq) data** using a **learnable  hypergraph** constructed via a Gumbel-Softmax mechanism.

<p align="center">
  <img src="scLHGCL.jpg"/>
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
