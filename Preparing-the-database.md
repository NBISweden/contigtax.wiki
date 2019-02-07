# Downloading a protein database
TANGO supports the download of the [uniref](https://www.uniprot.org/help/uniref) clustered databases (`uniref50`, `uniref90` and `uniref100`) as well as the NCBI non-redundant `nr` database. To download the uniref100 database run:

```
tango download uniref100
```
This will download the file `uniref100.fasta.gz` to  directory
## Optional arguments
```
usage: tango download [-h] [-d DLDIR] [--tmpdir TMPDIR] [-t TAXDIR] [-f]
                      [--skip_check]
                      {uniref100,uniref90,uniref50,nr,taxonomy,idmap}
```

`-d DLDIR`: By default, the databases are downloaded into a subdirectory in your current worker. Use the `-d` flag to specify another directory to store the files.