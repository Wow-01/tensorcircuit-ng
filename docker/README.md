# Container environments

Use a maintained Python 3.12+ container image and install TensorCircuit-NG with the backend required by your application. For GPU workloads, select a current image supported by that backend and follow its CUDA installation guide.

The CUDA 11 Docker recipes and the old benchmark dependency snapshots contained end-of-life packages and have been retired. Their original contents remain available in the Git history for reproducing historical results. Use the supported dependency manifests in `requirements/` for new environments.
