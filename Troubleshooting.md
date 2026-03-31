# Troubleshooting

In order to diagnose issues, the following information is useful to submit privately if possible.

## Your computer

* Operating system name and version
* If applicable: Assistive technology name and version


## Files

A copy of the files that you are trying to convert can be helpful if you are able to share them.


## About info

Open the "About" dialog and press the button "Copy information to clipboard" <img width="22" alt="Screenshot 2023-12-01 at 10 48 47" src="https://github.com/daisy/pipeline-ui/assets/734730/8dd5a8b1-ff9f-4729-a6b7-30502ff08ee1">

Then paste the information in your message.        


## Logs
To help us quickly pinpoint an issue, first delete all the old log files from the folders below. Then run the Pipeline, make the problem happen, and exit the Pipeline. And then send us the newly-created log files from the same folders.

Newer beta releases have enhanced logging by default. If you are not running a beta release, you can enable enhanced logging by going into your [settings file](#settings-file) and changing the value of logLevel:

```
"logLevel": "debug"
```

This would provide a more detailed set of log files.


### Pipeline app v1.11 and newer

_Includes 1.11-beta-4 and after._

#### Windows

* `C:\Users\<username>\AppData\Roaming\pipeline-ui\engine-logs\`
* `C:\Users\<username>\AppData\Roaming\pipeline-ui\app-logs`

#### MacOS

* `/Users/<username>/Library/Logs/DAISY Pipeline/engine-logs`
* `/Users/<username>/Library/Logs/DAISY Pipeline/app-logs`

### Pipeline app older than 1.11

_Includes 1.11-beta-3 and earlier._

#### Windows

* `C:\Users\<username>\AppData\Roaming\pipeline-ui\pipeline-logs\`
* `C:\Users\<username>\AppData\Roaming\pipeline-ui\logs`


#### macOS

* `/Users/<username>/Library/Application Support/pipeline-ui/pipeline-logs`
* `/Users/<username>/Library/Logs/pipeline-ui`


## Settings file

_Before sending us your settings file, please redact any sensitive info e.g. API keys._

### Windows
`C:\Users\<username>\AppData\Roaming\pipeline-ui\settings.json`

### Mac
`/Users/<username>/Library/Application Support/pipeline-ui/settings.json`

