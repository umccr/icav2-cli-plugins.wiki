- [Ls](#ls)
  - [Help](#help)
  - [Autocompletion](#autocompletion)
  - [GIF Example](#gif-example)
- [View](#view)
  - [Autocompletion](#autocompletion-1)
  - [GIF Example](#gif-example-1)
- [S3-Sync Commands](#s3-sync-commands)
  - [s3-sync-upload usage](#s3-sync-upload-usage)
  - [s3-sync-download usage](#s3-sync-download-usage)
  - [GIF Example](#gif-example-2)
  - [Autocompletion](#autocompletion-2)


## Ls

Traverse a file system as if it's a posix file system. 

Use the --long-listing, --time, and --reverse commands to sort your output. 

### Help

```text
Usage:
    icav2 projectdata ls help
    icav2 projectdata ls [-l | --long-listing]
                         [-t | --time]
                         [-r | --reverse]
    icav2 projectdata ls <data_path>
                         [-l | --long-listing]
                         [-t | --time]
                         [-r | --reverse]


Description:
    List data in directory, similar to ls in a posix file system

Options:
    <data_path>             Optional, data path, defaults to '/'
    -l, --long-listing      Optional, use long-listing format to show owner, modification timestamp and size
    -t, --time              Optional, sort items by time
    -r, --reverse           Optional, reverse order

Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set

Example: icav2 projectdata ls /reference_data/
```

### Autocompletion

Use the `<tab>` command to traverse through files and folders as you would with a regular file system

### GIF Example

![gif_example](gifs/projectdata_ls.gif)

## View

Stream a file to stdout (or your browser) with the projectdata view subcommand

```text
icav2 projectdata view --help
Usage:
    icav2 projectdata view help
    icav2 projectdata view <data_path>
                           [-b | --browser]


Description:
    View a file to stdout

Options:
    <data_path>             Required, path to file
    -b, --browser           Optional, display in browser


Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Required, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    BROWSER                  Optional, required if --browser is set

Example: icav2 projectdata view /output_data/tiny.fastq.gz | zcat | head
```

### Autocompletion

Use the `<tab>` command to traverse through files and folders as you would with a regular file system


### GIF Example

![gif_example](gifs/projectdata_view.gif)

## S3-Sync Commands

Uses the aws s3 sync command to upload and download directories.  

User can specify multiple additional s3 parameters to test uploads / downloads OR to upload / download only certain files. 

Can also specify a write-script-path so the output script can be copied to a server that does not have access to the icav2 cli.  

### s3-sync-upload usage

```text
$ icav2 projectdata s3-sync-upload --help
Usage:
    icav2 projectdata s3-sync-upload help
    icav2 projectdata s3-sync-upload <upload_path> <data_path>
                                     [-w=<file_path> | --write-script-path=<file_path> ]
                                     [-s=<s3_sync_arg> | --s3-sync-arg=<s3_sync_arg>]...


Description:
    Upload a folder to icav2 using aws s3 sync.


Options:
    <upload_path>                                      Required, the source directory, directory must exist
    <data_path>                                        Required, path to icav2 data folder you wish to upload to

    -w=<file_path>, --write-script-path=<file_path>    Optional, write out a script instead of invoking aws s3 command
                                                       that holds the AWS S3 Sync parameters.
                                                       upload path parameter folder does not necessarily need to exist if this option
                                                       is set. Parent folder of this parameter must exist.

    -s=<s3_sync_arg>, --s3-sync-arg=<s3_sync_arg>      Other arguments are sent to aws s3 sync, specify multiple times for multiple arguments


Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Required, taken from "$HOME/.icav2/.session.ica.yaml" if not set


Extras:
    AWS CLI V2 must be installed

    You MUST have write permissions to this project to run this command

Examples: icav2 projectdata s3-sync-upload $HOME/test_inputs/ /test_data/inputs/
    icav2 projectdata s3-sync-upload $HOME/test_inputs/ /test_data/inputs/ --s3-sync-arg --dryrun
    icav2 projectdata s3-sync-upload $HOME/test_inputs/ /test_data/inputs/ --s3-sync-arg --exclude='*' --s3-sync-arg --include='*.bam'
```

### s3-sync-download usage

```text
Usage:
    icav2 projectdata s3-sync-download help
    icav2 projectdata s3-sync-download <data_path> <download_path>
                                     [-w=<file_path> | --write-script-path=<file_path> ]
                                     [-s=<s3_sync_arg> | --s3-sync-arg=<s3_sync_arg>]...


Description:
    Download a folder from icav2 using aws s3 sync.


Options:
    <data_path>                                        Required, path to icav2 data folder you wish to download from
    <download_path>                                    Required, the local download directory, parent folder must exist

    -w=<file_path>, --write-script-path=<file_path>    Optional, write out a script instead of invoking aws s3 command
                                                       that holds the AWS S3 Sync parameters.
                                                       download path parameter parent folder does not necessarily need to exist if this option
                                                       is set. Parent folder of this parameter must exist.

    -s=<s3_sync_arg>, --s3-sync-arg=<s3_sync_arg>      Other arguments are sent to aws s3 sync, specify multiple times for multiple arguments


Environment variables:
    ICAV2_BASE_URL           Optional, default set as https://ica.illumina.com/ica/rest
    ICAV2_PROJECT_ID         Optional, taken from "$HOME/.icav2/.session.ica.yaml" if not set
    ICAV2_ACCESS_TOKEN       Required, taken from "$HOME/.icav2/.session.ica.yaml" if not set


Extras:
    AWS CLI V2 must be installed

    Due to permission requirements with aws s3 sync, you MUST have write permissions to this project to run this command

Examples: icav2 projectdata s3-sync-download /test_data/outputs/ $HOME/outputs/
    icav2 projectdata s3-sync-download /test_data/outputs/ $HOME/outputs/ --s3-sync-arg --dryrun
    icav2 projectdata s3-sync-download /test_data/outputs/ $HOME/outputs/ --s3-sync-arg --exclude='*' --s3-sync-arg --include='*.bam'    
```


### GIF Example

![s3-sync-upload-gif](gifs/s3_sync_upload.gif)

### Autocompletion

Use the `<tab>` command to traverse through files and folders as you would with a regular file system
