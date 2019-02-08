## The DIRAC storage elements (SE) to be transferred

* RAL_MC-DST (Done + 2 re-syncs)
* RAL-DST (Done + 2 re-syncs)
* RAL-USER (Done)
* RAL-FAILOVER (Migrated in Dec 2018)
* RAL-BUFFER (Ongoing)

The aim is to do a first pass of the transfers and then one (or maybe two) passes to synchronise the extra files before switching the DIRAC endpoints from Castor to Echo. This issue is also being tracked in JIRA

https://its.cern.ch/jira/browse/LHCBDIRAC-798

* Chris Haen's notes on exactly how to compare the DFC and the ECHO dump is at

https://its.cern.ch/jira/browse/LHCBDIRAC-798?focusedCommentId=2179702&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-2179702

## For each storage element :

* Get the list of files known to (LHCb)DIRAC from the DFC using the following command, replacing 'RAL_MC-DST' with your favourite SE from the above list. This command has to be run from within CERN (lxplus) as the dbod will not allow connections from outside CERN

``
mysql -u DiracRO -p -h dbod-dfc -P 5506 FileCatalogDB -e "SELECT CONCAT(d.Name, '/', f.FileName) from FC_DirectoryList d JOIN FC_Files f on d.DirID = f.DirID JOIN FC_Replicas r on f.FileID = r.FileID JOIN FC_StorageElements s  on s.SEID=r.SEID where SEName in ('RAL_MC-DST')" > fc.csv
``

* Start submitting the transfers in turn using the file fc.csv created above (rename it as you please and use that file name)

Refer to the [sister wiki](https://github.com/rajanandakumar/Castor2Echo/wiki/Casto2Echo-migration-:-(Re)Sync-ing-a-given-SE) for how to (Re)Sync the SEs after the transfers for it are done.