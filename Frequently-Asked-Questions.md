## Known problems

### Failing to download/update the taxonomic database

There's a known bug in the `ete3` package that can cause error messages along the lines of:

>  sqlite3.IntegrityError: UNIQUE constraint failed: synonym.spname, synonym.taxid

This has to do with how `ete3` creates the sqlite database from the NCBI taxonomy

### Error in `contigtax assign` step
> ValueError: The truth value of a Series is ambiguous. Use a.empty, a.bool(), a.item(), a.any() or a.all().