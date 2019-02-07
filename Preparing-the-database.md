## Downloading a protein database
TANGO supports the download of the [uniref](https://www.uniprot.org/help/uniref) clustered databases (`uniref50`, `uniref90` and `uniref100`) as well as the NCBI non-redundant `nr` database. To download the uniref100 database run:

```
tango download uniref100
```
This will download the file `uniref100.fasta.gz` to directory `uniref100/`.

To download the taxonomy files needed do:
```
tango download taxonomy
```

If you want to use the `nr` database you have to download the protein id to taxonomy map file separately:
```
tango download idmap
```

### Optional arguments
```
usage: tango download [-h] [-d DLDIR] [--tmpdir TMPDIR] [-t TAXDIR] [-f]
                      [--skip_check]
                      {uniref100,uniref90,uniref50,nr,taxonomy,idmap}
```

`-d DLDIR`: By default, the databases are downloaded into a subdirectory in your current worker. Use the `-d` flag to specify another directory to store the files.

`--tmpdir TMPDIR`: Set a temporary directory to download files to. When download is finished the files will be moved to `DLDIR`. On a cluster this can be used to specify a temporary destination on a local drive.

`-t TAXDIR`: Directory to store NCBI taxonomy files and the ete3 sqlite database. This defaults to `taxonomy/` in your current directory.

`-f`: Force download of files.

`--skip_check`: After files are downloaded their integrity are checked. To disable this check use the `--skip_check` flag.

## Format the fastafile
Before creating the diamond database the fasta file has to be reformatted. For UniRef files this entails extracting protein id to taxonomy id mappings from the fasta records. In addition, diamond has a hardcoded protein id length limit of 14 characters so the reformatting stage also includes a check for protein ids longer than this limit. If such ids are found they are remapped to shorter ids.

Continuing with the uniref100 database as an example you can format it using:
```
tango format uniref100/uniref100.fasta.gz uniref100/uniref100.reformat.fasta.gz
```

### Optional arguments
```
usage: tango format [-h] [-f] [--forceidmap] [-m TAXIDMAP]
                    [--maxidlen MAXIDLEN] [--tmpdir TMPDIR]
                    fastafile reformatted
```

## Build the diamond database

```
tango build uniref100/uniref100.reformat.fasta.gz uniref100/prot.accession2taxid.gz taxonomy/nodes.dmp
```

### Optional arguments
```
usage: tango build [-h] [-d DBFILE] [-p THREADS] fastafile taxonmap taxonnodes
```