## Powershell

	icacls %localappdata%\Packages\Microsoft.MicrosoftEdge_8wekyb3d8bbwe\RoamingState --% /grant *S-1-15-2-3624051433-2125758914-1423191267-1740899205-1073925389-3782572162-737981194:(OI)(CI)F

## Using paranthesis in powershell command line arguments

Just to add to this old question, in PowerShell 3.0 you can now use --% to tell PowerShell to stop processing anything else on the line, so you can use something like this:
icacls.exe $path --% /grant "Everyone:(OI)(CI)(F)"

Source: http://stackoverflow.com/questions/8581487/powershell-calling-icacls-with-parantheses-included-in-parameters