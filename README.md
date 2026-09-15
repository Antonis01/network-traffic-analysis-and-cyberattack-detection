# Network Traffic Analysis and Cyberattack Detection

## Setup

### 1. Install dependencies

Tested with Python 3.14.7.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Download the dataset

From the project root, run:

```bash
mkdir -p data/exported
curl -L -o ~/Downloads/network-intrusion-dataset.zip \
  https://www.kaggle.com/api/v1/datasets/download/chethuhn/network-intrusion-dataset
unzip -j ~/Downloads/network-intrusion-dataset.zip "*.csv" -d data/
```

Expected structure after extraction:

```
data/
├── Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
├── Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv
├── Friday-WorkingHours-Morning.pcap_ISCX.csv
├── Monday-WorkingHours.pcap_ISCX.csv
├── Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv
├── Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv
├── Tuesday-WorkingHours.pcap_ISCX.csv
├── Wednesday-workingHours.pcap_ISCX.csv
└── exported/
```

### 3. Run the notebooks

```bash
jupyter lab
```

Run the notebooks in order:

1. `01_exploratory_data_analysis.ipynb`: cleans the raw CSVs and exports `data/exported/exported_data.csv`
2. `02_classification.ipynb`
3. `03_clustering.ipynb`
