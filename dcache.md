# dCache Overview

dCache is a powerful data storage platform used for many grid computing projects, that can be interfaced with in a number of ways

## Browser

### View repository in browser

dCache storage can be viewed both through the Ada tools or through your browser using the web client, this is just one additional way you can explore the storage space. You can log-in using you Spider credentials [spexone-username]

NOTE: you may be asked for a browser certificate, just select cancel and you will be asked for your credentials

`https://webdav.grid.surfsara.nl:2880/pnfs/grid.sara.nl/data/spexone/disk/ `

## rClone / webdav

**rclone** is a webdav client that supports up to 4 parallel streams of data, and is downloaded onto the spider platform by default. 

**macaroons** are a token based authentication method supported by dCache. Macaroons can be used to give access to dCache data in a very granular way. This enables data managers autonomously share their data in dCache without having to reach out to SURFsara to request access. 

### Create a macaroon

``` /bash
get-macaroon \ 
    --url https://webdav.grid.surfsara.nl:2880/pnfs/grid.sara.nl/data/spexone/disk/ \
    --duration P7D \ 
    --chroot \ 
    --user spexone-klutz \ 
    --permissions DOWNLOAD,UPLOAD,DELETE,MANAGE,LIST,READ_METADATA,UPDATE_METADATA \
    --output rclone spexone
```

more information on macaroons [here](http://doc.grid.surfsara.nl/en/latest/Pages/Advanced/storage_clients/webdav.html?highlight=macaroons#sharing-data-with-macaroons)

### Share macaroons

The config file generated in the step above can be shared with project members and collaborators for them to access their data.

`scp spexone.conf [destination]`

### Write data to dCache

`rclone --config=spexone.conf copy ./[SOURCE]/ spexone:[DESTINATION] -P`


### View your directory in dCache

`rclone --config=spexone.conf ls spexone:/`

### Copy data from dCache

`rclone --config=spexone.conf copy spexone:/[SOURCE] ./[DESTINATION] -P`


## Ada

ADA is a wrapper of tools created by SURFsara to simplify your interactions with dCache. Rclone can support uploading and downloading data but as a heirarchical storage system that automatically archives data to tape dCache requires staging data before it is possible to read and write. It is also important to check the location of your data on dCache whether is it stored on Disk or has been moved to tape. Ada wraps all of this functionality into one clean package saving you the hassle of having to download and troubleshoot multiple packages and dependancies

### Download Ada package

`git clone https://github.com/sara-nl/SpiderScripts.git`


### Check your access to the system

`./SpiderScripts/ada/ada --tokenfile spexone.conf --whoami`
``` json
{
  "status": "AUTHENTICATED",
  "uid": 51539,
  "gids": [
    51181
  ],
  "username": "spexone-klutz",
  "rootDirectory": "/pnfs/grid.sara.nl/data/spexone/disk",
  "homeDirectory": "/"
}
```
### Create a directory on dCache

`./SpiderScripts/ada/ada --tokenfile spexone.conf --mkdir [DIRECTORY]`


### Move files on dCache

`./SpiderScripts/ada/ada --tokenfile spexone.conf --mv [SOURCE] [DESTINATION]`

### List files on dCache

`./SpiderScripts/ada/ada --tokenfile spexone.conf --longlist [DIRECTORY]`


### Recursively remove folders 

`./SpiderScripts/ada/ada --tokenfile spexone.conf --delete [DIRECTORY] --recursive --force`

