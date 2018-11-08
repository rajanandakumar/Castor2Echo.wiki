```bash
# Note that all the below has been tested on lxplus7 on 8 November 2018
# This cannot be completely automatised right now due to a few quirks that
# need to be handled by hand.

# Work from a specific directory to avoid contamination
mkdir cmp-MC-DST
cd cmp-MC-DST/

# Define what SE we are sync-ing
echo "RAL_MC-DST;prod" >> seDef.csv

# Get the latest dump from ECHO. Remember to pick up the latest timestamp
gfal-copy gsiftp://gridftp.echo.stfc.ac.uk/lhcb:accounting/lhcb/dump_20181105 se.csv

# Download the famous comparison script from Chris Haen from JIRA (or pick it up from whereever).
# Note that the command below will not work, as this location is behind authentication. So, get
# it from a web browser and save it ...
wget https://its.cern.ch/jira/secure/attachment/166828/166828_cmp-echo-dump.py

# Get the current list of files from DFC
mysql -u DiracRO -p -h dbod-dfc -P 5506 FileCatalogDB -e "SELECT SEName, CONCAT(d.Name, '/', f.FileName) from FC_DirectoryList d JOIN FC_Files f on d.DirID = f.DirID JOIN FC_Replicas r on f.FileID = r.FileID JOIN FC_StorageElements s  on s.SEID=r.SEID where SEName in ('RAL_MC-DST')" > fc.csv

# Fix the tabs and convert it into a ; separated file
sed -e '/SEName/d' -e 's/\t/;/g' -i fc.csv

# Run the comparison. Note that the default python (on CVMFS) will fail as it misses
# the IPython.core.interactiveshell. It works from the system installed python though
/usr/bin/python cmp-echo-dump.py
cat dataNotCopiedToRAL.csv | awk -F "," '{print $3}' > dataNotCopied.csv
sed -e '/lfn/d' -i dataNotCopied.csv

# And now you should have a "dataNotCopied.csv" file of just LFNs which you can pass to the copy scripts
# on lxplus7 to do the syncing.

### NOTE : You will find another file "dataToBeRemoved.csv" also created by the dump script above.
### Please ignore this. This is not valid until all the SEs are synchronised. Until then, spurious
### good files will also be listed here.
### And in any case, ALWAYS BEWARE OF DELETING FILES. It is not an operation to be done lazily.

```