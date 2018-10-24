See also: [Releases page](https://github.com/bvn-architecture/RevitBatchProcessor/releases)

### 1.4

Updates:

- Can now process **Revit 2019** files (if Revit 2019 is installed, of course!)
- Improved Revit file version / build number detection. Can now detect very old (i.e. pre-2015) Revit files including those that come from discipline-specific versions (e.g. MEP, Structure, etc. ... these discipline-based versions were available up to Revit 2016). However, in order to process such files you would need to choose a specific version of Revit that RBP supports (Revit 2015-2019) in order to process them.

### 1.3.3

Updates:
- New BatchRevitDynamo.dll module provides functions that can execute batch processing tasks programmatically. By importing this module via Dynamo's Import Library mechanism, these functions can be used directly as nodes in Dynamo scripts!
- New BatchRevitDynamo.dll module functions / nodes:
  - `RevitBatchProcessing.RunTask()`
  - `RevitBatchProcessing.RunSingleTask()`
  - `RevitBatchProcessing.RunTaskAdvanced()`
  - `RevitBatchProcessing.RunTaskFromSettingsFile()`
  - `RevitBatchProcessing.RunTaskOnListFile()`

Fixes:
- Fix bug in handling the internal time-out waiting for the session script host to start.
- When running in single task mode, show an error if the specified Revit version is not installed or the addin is not installed for it.
- Handles error that can occur if attempting to create a new local file from an existing local file. Show a more helpful error message.
- Dialog box handler correctly handles dialog boxes with win32-style buttons. Explicitly handles 'Autodesk Customer Involvement Program' dialog box. Explicitly handles 'Opening Worksets' dialog rather than use the fall-back dialog handler.
- Tweaks to log output related to settings.

### 1.3.0

Updates:
- Simplified UI. Less-used features are hidden under a 'Show Advanced Settings' tick box. (Issue #13)
- New option to Discard Worksets when detaching from a central file. (Issue #15)
- When closing the UI mid-processing, given the option to terminate task processing (i.e. to kill the BatchRvt.exe process) (Issue #16)
- Add Revit session / file processing Time-out functionality to the UI (Issue #12)

Fixes:
- Fixes a (rare!) bug when accessing `EnvironmentVariables` property of `ProcessStartInfo`. The script host will not initialize under this scenario.
- Adds an internal time-out (set to 10 minutes) for terminating the Revit session due to the script host failing to initialize and begin task / file processing. Of course, this will very rarely happen!
- Fixes bug in Single Task processing mode (was broken due to a regression introduced with session progress tracking / recovery).
- Fixes handling of Revit file paths that are too long (now correctly filters them out).

### 1.2.8

Updates / Fixes:

- If the Revit session crashes mid-file processing, any remaining files that would have otherwise been processed in that same session are now processed in a new Revit session. Previously these files would be left unprocessed.
- Add optional task / file time-out setting. If the time-out is reached, the Revit session is forcibly terminated and a new Revit session started for the remaining files. (This is NOT currently configurable in the UI; only configurable in the exported / imported settings file; the property name is `"processingTimeOutInMinutes"`).
- If the Revit Dynamo module cannot be loaded, logs a more meaningful error message for the user ('There must be EXACTLY ONE VERSION of Dynamo installed!').
- Before processing each Revit file in the Revit session, detects if the monitoring BatchRvt process has terminated and aborts the operation, showing an error message to the user.
- Add optional parameter `clearTransmitted` to `revit_file_util.SaveAsNewCentral()` function that allows for clearing the transmitted flag when saving the new central file. Note that this is set to False by default (because it would cause an error if applied to non-transmitted Central files).
- Improve error handling / filtering when processing the Revit file list.

### 1.2.6

Updates / Fixes:

- Fix bug in `revit_file_util.SaveAs()` function. Function did not actually save the file.

### 1.2.5

Updates / Fixes:

- Supports Excel file as Revit File List (if Excel is installed).

### 1.2.4

Updates / fixes:

Fixes issue #8 - Adds support for common alternative Revit installation paths for Revit 2015, 2016. (e.g. Revit Architecture 2016).

### 1.2.3

Updates / fixes:

- Fixes issue #7 - Some Revit dialog boxes are not handled in Revit 2018
- Fixes issue #5 - Can't see entire window contents (e.g. start button) when using Windows Display setting size > 100%
- Captures internal Revit error stream output and logs it to the console with the prefix *[REVIT ERROR MESSAGE]*. Useful for troubleshooting Revit crashes, etc.

### 1.2.2

Updates / fixes:

* Fix potential issue with broken relative paths in Dynamo script.

### 1.2

Updates / Fixes:

- Detect Revit process's output messages that didn't originate from RBP code. Prepend such messages with timestamp and message marker `[ REVIT MESSAGE ]` indicating that they're messages from the Revit process itself.

### 1.1

Updates / Fixes:

- Supports Dynamo scripts as task scripts!

### 1.0

Updates / Fixes:

- Initial stable release with installer.