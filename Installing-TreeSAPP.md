### System requirements:

TreeSAPP requires any Python versions 3.5, 3.6, 3.7 and 3.8. Python 2.x isn't supported and never will be, sorry for any inconvenience.

### Conda
TreeSAPP and most of its dependencies can be installed in its own environment using conda.

```bash
conda create -n treesapp_cenv -c bioconda -c conda-forge treesapp
conda activate treesapp_cenv
```
If you plan on building your own reference packages you will also require [USEARCH](https://www.drive5.com/usearch/) and [OD-Seq](https://github.com/hallamlab/TreeSAPP/wiki/Installing-TreeSAPP-dependencies#od-seq).

### Singularity
If you're working in an HPC environment and don't have conda installed, we also have a 
[singularity](https://sylabs.io/guides/3.5/user-guide/) container available:
```bash
singularity pull library://cmorganl/default/treesapp
singularity exec treesapp.sif treesapp
```

### PyPI
The most recent version of TreeSAPP is hosted on the Python Package Index (PyPI) and can be installed using `pip install treesapp`.
 Alternatively you can install the latest development version of TreeSAPP locally with `git clone`.
 In either case we recommend installing within a virtual environment using the python package [`virtualenv`](https://virtualenv.pypa.io/en/latest/).
```bash
cd ~/bin
virtualenv ~/bin/treesapp_venv
source ~/bin/treesapp_venv/bin/activate
git clone https://github.com/hallamlab/TreeSAPP.git
cd TreeSAPP/
python setup.py sdist
pip install dist/treesapp*.tar.gz
```

If you opted to install TreeSAPP either using `pip` or by cloning the development version from GitHub you will need to
[install dependencies](https://github.com/hallamlab/TreeSAPP/wiki/Installing-TreeSAPP-dependencies) that you do not already
have installed (i.e. they will need to be in you're environment's path).
