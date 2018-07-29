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
