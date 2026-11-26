# Himalaya-GNN

### Self-Supervised Contrastive Graph Neural Networks for Earthquake Intensity Prediction in Nepal

## Overview

Himalaya-GNN explores the application of Graph Neural Networks (GNNs) and self-supervised contrastive learning for earthquake intensity prediction in Nepal.

The project focuses on representing seismic information as graphs and investigating how graph-based machine learning can capture relationships between seismic events and monitoring stations.

## Project Objectives

- Explore graph-based representations of seismic data in Nepal.
- Investigate Graph Neural Networks for earthquake-related prediction tasks.
- Apply self-supervised contrastive learning concepts.
- Evaluate model performance using appropriate regression metrics.

## Project Structure

```text
Himalaya-GNN/
├── data/
│   ├── graphs/
│   │   └── nepal_graphs.pkl
│   └── metadata/
│       ├── event_station_candidates.csv
│       └── nepal_stations.csv
├── notebooks/
│   └── Himalaya_GNN.ipynb
├── report/
├── results/
│   └── logs/
│       └── download_log.csv
├── src/
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook
- Graph-based machine learning methods

## Installation

Clone the repository:

```bash
git clone https://github.com/madametussaud/Himalaya-GNN.git
cd Himalaya-GNN
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook notebooks/Himalaya_GNN.ipynb
```

Run the notebook cells in sequence.

## Repository Contents

- **data/graphs/** – Graph data used in the project.
- **data/metadata/** – Nepal seismic station and event-station metadata.
- **notebooks/** – Project implementation and experiments.
- **results/logs/** – Data-processing and download logs.

## Project Scope

This repository focuses on earthquake intensity prediction research in Nepal using graph-based machine-learning approaches.

## Future Work

Potential directions include exploring improved graph representations, experimenting with different learning strategies, and evaluating model performance on additional seismic data from Nepal.

## Author

**Mitali Vaibhav**

GitHub: [@madametussaud](https://github.com/madametussaud)
