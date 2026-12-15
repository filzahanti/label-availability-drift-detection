# Label Availability and Concept Drift Detection Quality

Code and results for the paper *"Label availability and concept drift detection quality: comparing supervised and unsupervised detectors"*.

Six drift detectors (ADWIN, DDM, Page-Hinkley, KSWIN, KS_Test, MMD) are compared at label availability levels from 100% to 1% on SEA, Agrawal, and ELEC2 streams with a Hoeffding Tree (River 0.21.2), 30 seeds, 5,400 runs.

## Structure

- `notebooks/`: run in order from 01 to 05. Notebooks 01–03 run the experiments (several hours). Notebooks 04–05 compute the paper's tables from the CSV files (seconds).
- `results/`: all result files. `results_all_datasets_MASTER.csv` contains all 5,400 runs.

## Usage

```
pip install -r requirements.txt
```

Notebook comments and outputs are in Indonesian.

## License

MIT