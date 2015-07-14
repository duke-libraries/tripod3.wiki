## Ingesting the W. Duke & Sons sample

1. Get the T3-wdukesons-sample-ingest.zip file from DUL-Hydra Sample Ingests in the shared Duke Box space, and put it in the same directory as the root directory your tripod3 repository. For example, the path to my tripod3 repository is ~/Projects/tripod3/tripod3, so I would put it in ~/Projects/tripod3. The file is just under 800 MB, so it may take a few minutes to download.

2. Open a terminal, cd into the directory where you placed the zip archive, and unzip it with the -o ("overwrite") flag. The -o flag will force the unzip utility to write the structure in place, so that files will end up in the same directories where you have previously set up ingest batches.

    ```
    $ cd ~/Projects/tripod3
    $ unzip -o T3-wdukesons-sample-ingest.zip
    ```

3. Now you are ready to set up a folder ingest for the "W. Duke, Sons & Co. Advertising Materials, 1880-1910" collection, as described for the Blake collection in the [tripod3/README.md](https://github.com/duke-libraries/tripod3/blob/master/README.md) file - with one important change. **NOTE** - when configuring the job via the Ingest Folder page, enter "10" into the Length of Item Identifier field.

4. The sample consists of about 138 TIF files. On my setup, it took less than 20 minutes to ingest the image files.

***
## Summary of contents

* dscsi01360 - 7-page item, a cigarette card mounted on a page within a folio, titled "album with unidentified actress."
* dscsi03001-dscsi03018 - 18 cigarette cards, comprising the series (in our collection), "N171 Actors and Actresses."
* dscsi03268-dscsi03272 - 5 cigarette cards sampled from the series, "N226 Naval Vessels of the World."
* dscsi04001 - The 40-page "Tobacco Cards  Scrapbook." 
* dscsi04067 - The 20-page booklet, "Life of Edgar Allan Poe."
* dscsi04098-dscsi04102 - 5 silks sampled from the series, "S33 National Flags."
* dscsi06017-dscsi06019 - 3 tobacco tags sampled.
* dscT001-dscT003 - three target files.
