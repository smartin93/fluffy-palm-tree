Graph Coarsening Methods: SGBGC, Leiden and METIS

This project uses Xia et al.'s SGBGC code as the foundation for comparing Leiden and METIS graph coarsening methods.

Original code: https://github.com/mxjun17/Granular-Ball-Node-Classifction

How to run:

Download and extract the project files from the following link:

https://github.com/smartin93/fluffy-palm-tree/blob/main/GBNC-main.zip

Navigate to the extracted GBNC-main directory.

Install the required libraries:

pip install torch torch_geometric numpy pandas networkx igraph leidenalg  psutil

Additional METIS dependencies may be required.

Run the Leiden implementation:

python main_leiden.py --dataset cora --ball_r 0.5 --epochs 200

Run the METIS implementation:
python main_metis.py --dataset cora --ball_r 0.5 --epochs 200

Run Baseline modified to include metrics
python main.py --dataset cora --ball_r 0.5 --epochs 200

Available datasets: cora, citeseer, pubmed, cs, and physics. Change the dataset parameter to run the other datasets.
