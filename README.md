# Atri_Task

## Setup
pip install numpy pandas matplotlib wandb keras

## Training
Open Assignment_notebook.ipynb and run all cells in order.
Data is loaded automatically via keras.datasets.

## Evaluation
Test accuracy is reported after the training cell in Q7.
Confusion matrix is plotted immediately after.

## Results
Best val_accuracy: 0.89033
Best test accuracy: 0.8801
Config: relu, nadam, lr=0.001, xavier, 3 layers, hidden_size=128
