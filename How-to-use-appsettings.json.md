This how `appsettings.json` template:

```
{
    "appsettings": {
        "rootPhotoFolder": "<main folder with images>",
        "excludeFolders": "<folders in rootPhotoFolder to exclude>",
        "contactSheetFolder": "<result folder>",
        "contactSheetFileNameTemplate": "<output image name template>",
        "contactSheetRootFolderOnLevel": <generate contactsheet for folder(s) on this level. (0 means that generate contactsheet for root folder)>,
        "contactSheetSubfolderDeepLevel": <how deep program should list files. (2-3 are good values)>,
        "contactSheetStyle": "<conctactsheet color schema. (Available values : Dark/Light)>",
        "contactSheetExistsAction": "<what program should do if output contactsheet image exists (Available values : Skip/Override/Ask)>",
        "thumbnail": {
            "maxWidth": <width of contactsheet item>,
            "maxHeight": <height of contactsheet item>
        }
    }
}
```

## Details ##

* `rootPhotoFolder` - main folder with images. Example: `d:\images`
* `excludeFolders` - excluded folders, separated by `,`. Example : `d:\images\backup;d:\images\contactsheet`
* `contactSheetFolder` - output folder for contactsheet images. Example : `d:\images\contactsheet`
* `contactSheetFileNameTemplate` - output contactsheet image name template: Example : `{currentFolderName}.jpg` where `{currentFolderName}` is macro.
* `contactSheetRootFolderOnLevel` - generate contactsheet for folder(s) on this level. See also .... (to be continued)
* `contactSheetSubfolderDeepLevel` - how deep program should list files for each subfolder on level specified by `contactSheetRootFolderOnLevel`
* `contactSheetStyle` - output contactsheet style. Available is `Dark` or `Light`
* `contactSheetExistsAction` - what program should do if output contactsheet image exists. Available is 'Ask', 'Override' or 'Skip'
* `thumbnail` -> `maxWidth`/`maxHeight` - output contactsheet item widht and height
