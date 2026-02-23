# Welcome to Drive Me Crazy
This is a facinating project to understand visualization using Looker Studio. 

## Task
The problem centers on the inherent difficulty of predicting urban traffic flow, which is characterized by complex spatial-temporal dependencies. Standard models often fail because they treat traffic as a simple time-series, ignoring the propagation delay—the time it takes for a traffic surge at one sensor (upstream) to reach another (downstream).

The challenge was to integrate four diverse datasets (PeMS04, PeMS07, PeMS08, and NYCTaxi) into a unified system and implement a state-of-the-art Propagation Delay-Aware Dynamic Long-Range Transformer (PDFormer) to outperform traditional methods.

## Description
This project solves the traffic prediction problem through a multi-stage data science pipeline:

Data Integration: Merged highway (PeMS) and urban taxi data (NYC) into a unified 4D tensor (Samples, Time, Nodes, Features).

Feature Engineering: Calculated a custom delay_matrix and adj_matrix to quantify the relationship and time-lag between 307 different traffic nodes.

Modeling: Implemented a PDFormer that uses dynamic self-attention to "look ahead" at upstream traffic pulses.

Benchmarking: Compared the PDFormer against a traditional LSTM baseline, achieving a significant reduction in Mean Absolute Error (MAE), especially in high-density congestion zones.

Visualization: Developed an interactive Looker Studio dashboard to visualize real-time predictions vs. actual traffic patterns.

## Installation
This project requires Python 3.8+ and several data science libraries.

Clone the repository:

Bash
git clone https://git.us.qwasar.io/drive_me_crazy_203603_mtphqx/
cd drive-me-crazy

Install dependencies:

Bash
pip install numpy pandas torch scikit-learn matplotlib seaborn
Data Setup:
Ensure the raw datasets (pems04.npz, etc.) are placed in the root directory. Note: These files are ignored by Git to prevent repository bloat.

## Usage
The project is organized into modular Jupyter Notebooks to be executed in sequence:

Data Analysis & Preprocessing:
Run dataset_analysis.ipynb to clean the data and generate the unified_st_dataset.npz.

Traditional Baseline:
Run drive_me_crazy_tradi.ipynb to train the LSTM model and generate y_pred_tradi.npy.

PDFormer Training:
Run drive_me_crazy_pdformer.ipynb to train the transformer and generate the final looker_studio_data.csv.

Bash
# Example of running a notebook via command line (optional)
jupyter nbconvert --to notebook --execute dataset_analysis.ipynb
### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
