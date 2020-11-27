# Lab
### Step 1-2
Setup and login
### Step 3: Deleting Malicious Files
- Powershell ISE
  - Run as admin
  - `Get-ChildItem -Path C:\   -Include *.ogg*,*.flac*,*.mp4*   -Recurse   -ErrorAction   SilentlyContinue`
    - `Get-ChildItem` finds files and folders inside of specified location
    - `-Path` specifies location
    - `-Include` specifies files we are searching for
    - `-Recurse` includes subdirectories
    - `-ErrorAction` specifies what to do in case of error
    - `Silently continue` to ignore errors

SUBMIT: Take a screenshot that shows the output of a command to demonstrate the files have been removed.
