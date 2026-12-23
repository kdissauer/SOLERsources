# SOLERsources
This code suite includes Python code to detect and analyze coronal dimmings (based on Dissauer et al. 2018) and flare ribbons (following Kazachenko et al. 2017) as well as combining both observations with filament detections (based on Pötzi et al. 2015) to create combined masks of all three phenomena for further scientific analysis.
Example Data can be found here: https://drive.google.com/drive/folders/10mBDcqnR-L61Pv91iwIcbS01wLKeC1i_?usp=share_link 

## Setup

- Notebook: `./SOLERsources/SOLERsources_demo.ipynb`
- Conda environment name: `SOLERsources`
- Environment files: `SOLERsources_demo.environment.yml`
 `requirements.txt`

### Requirements (direct packages)

| Package | Version | Installed with |
|---|---|---|
| `python` | 3.13.18 | conda |
| `jupyter` | 1.1.1 | conda |
| `aiapy` | 0.12.1 | conda |
| `ipykernel` | 7.4.0 | conda |
| `matplotlib` | 3.10.9 | conda |
| `scikit-image` | 0.26.0 | conda |
| `sunpy` | 8.0.1 | conda |


### Install the environment via conda

```bash
cd ./path_to_the_demo_folder/
conda env create -f "SOLERsources_demo.environment.yml"
conda activate SOLERsources
```

All packages come from conda-forge; no `pip:` subsection is needed.

If an environment with that name already exists, choose another name with
`conda env create -f "SOLERsources_demo.environment.yml" -n <new-name>`,
or remove it with
`conda env remove -n SOLERsources`.

To make the environment selectable in Jupyter:

```bash
python -m ipykernel install --user --name SOLERsources --display-name "SOLERsources"
```
### Install using requirements.txt

Installation of all packages with correct version can be done using the requirements.txt file using the pip install -r requirements.txt in the terminal. NOTE: it is recommended to run SOLERwave in its own virtual environment to avoid conflicts with other packages/package version.
  
## Demo Program

To demonstrate the functionality of the tool a Demo Jupyter Notebook (SOLERsources_demo.ipynb) is included, which calls the functions in the correct order.

To run the notebook use
```bash
jupyter notebook SOLERsources_demo.ipynb
```

**Select kernel** `SOLERsources' in the top-right corner of the jupyter notebook (or go to Kernel > Change Kernel).
