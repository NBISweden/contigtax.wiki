## Conda installation
The easiest way to obtain TANGO is via conda:

```
conda install -c bioconda tango
```
## Github version
You can also clone the [GitHub repo](https://github.com/johnne/tango) and make sure to install the following dependencies:

- python (>=3.5)
- diamond
- biopython
- ete3
- pandas
- tqdm

Then run:

```
python setup.py install
```