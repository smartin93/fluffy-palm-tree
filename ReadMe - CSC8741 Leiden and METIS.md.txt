Graph Coarsening Methods: SGBGC, Leiden and METIS

This project uses Xia et al.'s SGBGC code as the foundation for comparing Leiden and METIS graph coarsening methods.

Original code: https://github.com/mxjun17/Granular-Ball-Node-Classifction

How to run:

Download and extract the project files from the following link:

https://github.com/smartin93/fluffy-palm-tree/blob/main/GBNC-main.zip

Navigate to the extracted GBNC-main directory.

Install the required libraries:

pip install torch torch_geometric numpy pandas networkx igraph leidenalg

Additional METIS dependencies may be required.

Run the Leiden implementation:

python main_leiden.py --dataset cora

Run the METIS implementation:

python main_metis.py --dataset cora

Available datasets: cora, citeseer, pubmed, cs, and physics. Change the dataset parameter to run the other datasets.