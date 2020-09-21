# dCache Overview

dCache is a powerful data storage platform used for many data intensive projects, that can be interfaced with in a number of ways. Our ADA (Advanced dCache API) interface is based on the dCache API and the webdav protocol to access and process your data on dCache from any platform and with various authentication methods.

## Example usage

### Generic workflow on Spider

![Spider_ADA_example_simple](https://user-images.githubusercontent.com/12894031/86337875-f5c62d80-bc51-11ea-87cd-142881ea3289.png)

### Automated workflow on Spider

![Spider_ADA_example_automated](https://user-images.githubusercontent.com/12894031/86337814-e2b35d80-bc51-11ea-865d-7da677bf7987.png)


## Browser

### View repository in browser

dCache storage can be viewed both through the Ada tools or through your browser using the web client, this is just one additional way you can explore the storage space. You can log-in using you Spider credentials [spexone-username]

NOTE: you may be asked for a browser certificate, just select cancel and you will be asked for your credentials

`https://webdav-secure.grid.surfsara.nl/pnfs/grid.sara.nl/data/spexone/disk/ `

## rClone / webdav

**rclone** is a webdav client that supports by default 4 parallel streams of data, and is installed on the spider platform. 

**macaroons** are a token based authentication method supported by dCache. Macaroons can be used to give access to dCache data in a very granular way. This enables data managers autonomously share their data in dCache without having to reach out to SURFsara to request access. 

### Create a macaroon

``` /bash
get-macaroon \ 
    --url https://webdav.grid.surfsara.nl:2880/pnfs/grid.sara.nl/data/spexone/disk/ \
    --duration P7D \ 
    --chroot \ 
    --user spexone-klutz \ 
    --permissions DOWNLOAD,UPLOAD,DELETE,MANAGE,LIST,READ_METADATA,UPDATE_METADATA \
    --ip '0.0.0.0/0' #totally open example \
    --output rclone spexone 
```


### Share macaroons

The config file generated in the step above can be shared with project members and collaborators for them to access their data. The holder of this config file can operate on the dCache project data directly and thus, the config file should be shared with the project team in a non-public space, for example user's home directories, or the 'Shared' or 'Data' project space directories on Spider.

`cp spexone.conf /project/spexone/Data/`


### Copy data from dCache

`rclone --config=spexone.conf copy spexone:/[SOURCE] ./[DESTINATION] -P`

Example, copy an existing test folder to Spider

`rclone --config=spexone.conf copy spexone:/surf-tests/ ./surf-tests/ -P`


### Write data to dCache

`rclone --config=spexone.conf copy ./[SOURCE]/ spexone:[DESTINATION] -P`

Example:

`rclone --config=spexone.conf copy ./surf-tests/ spexone:/surf-tests-new/ -P`


## Ada

ADA is a wrapper of tools created by SURFsara to simplify your interactions with dCache. Rclone can support uploading and downloading data but other operations such as listing or deleting files and directories can be performed directly on the dCache API. ADA wraps all of this functionality into one clean package saving you the hassle of having to download and troubleshoot multiple packages and dependencies. ADA is installed on Spider

### Check your access to the system

`ada --tokenfile spexone.conf --whoami`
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

`ada --tokenfile spexone.conf --mkdir [DIRECTORY]`


### Move files on dCache

`ada --tokenfile spexone.conf --mv [SOURCE] [DESTINATION]`

### List files on dCache

`/ada --tokenfile spexone.conf --longlist [DIRECTORY]`

### Recursively remove folders 

`ada --tokenfile spexone.conf --delete [DIRECTORY] --recursive --force`

