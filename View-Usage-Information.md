# Checking Total Usage data

## Core Hours

### sacct overview

sacct is a slurm tool that allows users to query their usage from the slurm database. The sacct tools are documented here:
https://slurm.schedmd.com/sacct.html

These slurm queries result in a users total usage for a user. The sum of Raw CPU times / 3600 gives total core usage for the defined period. `-d Produces delimited results for easier exporting / reporting`

**Example:**
```bash
# look into the details of your usage by job
sacct \
    -X #sum\
    -S2020-07-01 -E2020-07-30 \
    --format=jobid,jobname,cputimeraw,user,alloccpus,state,partition,account,exitcode

#view the spexone project usage and your user's usage
sreport \
    -t second \
    -T cpu cluster \
    AccountUtilizationByUser \
    Start="2020-07-01" \
    End="2020-07-30"
```

## Spider storage

As a mounted filesystem spider storage can be queried with local linux commands, but for optimal performance we recommend querying some preconfigured `fattr` tags. 

The total usage of local spider storage is the total usage of spexone home folders and project space together.

Please note that this will show your current usage, not the max, or average for the month.

**Example**

```bash
# Project
getfattr -d -m ceph.dir.rbytes /project/spexone/

# Home
getfattr -d -m ceph.dir.rbytes /home/spexone-[USER]
```

## Grid or external storage

As there is only a tape allocation, the allocation is totally in the spexone directory below. Conveniently rclone provides a command to query object number and size
``` bash
# reminder generate a token
get-macaroon \
  --url https://webdav.grid.surfsara.nl:2880/pnfs/grid.sara.nl/data/spexone/disk/ \
  --user spexone-klutz \
  --permissions DOWNLOAD,UPLOAD,DELETE,MANAGE,LIST,READ_METADATA,UPDATE_METADATA \
  --duration P7D \
  --output rclone spexone_token \
  --ip '0.0.0.0/0' \
  --chroot

#get total for any folder
rclone --config=spexone_token.conf size spexone_token:/
```

## Disclaimer

There are additional tools to query other users usage within a project project, but at the moment this functionality is only available to Spider admins, so for now only project and personal account totals are availabe