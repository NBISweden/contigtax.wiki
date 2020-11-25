## Conda
The easiest way to obtain contigtax is via conda:

```bash
conda install -c bioconda contigtax
```

## Docker
contigtax can also be run through a Docker container:

```bash
# Pull the image
docker pull nbisweden/contigtax
# Run a container and mounting the current directory inside the container
docker run --rm -v $(pwd):/work nbisweden/contigtax
```

Now you can run contigtax as you would normally by appending the commands to the end of the `docker run ...` call, *e.g.*:

```bash
docker run --rm -v $(pwd):/work nbisweden/contigtax download taxonomy
```

## GitHub
You can also clone the [GitHub repo](https://github.com/NBISweden/contigtax) and make sure to install the following dependencies:

```yaml
  - python (>=3.5)
  - diamond
  - biopython
  - ete3
  - pandas
  - tqdm
```

Then run:

```
python setup.py install
```