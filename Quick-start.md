# How to start with `nCtShGen` #
To generate contactsheet for folder configured in `appsettings.json` just run
`.\nCtShGen.exe` with command `generate`, like below:

`>.\nCtShGen.exe generate`

`Generate` command has options : 
* `--photoFolder` / `-p` - override parameter `rootPhotoFolder` from `appsettings.json`
* `--csFolder` / `-c` - override parameter `contactSheetFolder` from `appsettings.json`
* `--overrideAction` / `-o` - override parameter `contactSheetExistsAction` from `appsettings.json`. Available values : `Skip`, `Override`, `Ask` 
* `--logLevel` / `-l` - change default logging level from `Information` to specified. Available values : `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`

#### Examples ####
`.\nCtShGen.exe generate --overrideAction=Ask` - generate contactsheet but ask whether to overwrite if output file exists

