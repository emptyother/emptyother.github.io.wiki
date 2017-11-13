# Source: <https://technet.microsoft.com/en-us/library/hh847834.aspx>

The following sample script includes comment-based help. 

Notice the blank lines between the closing "#>" and the Param statement. 
In a script that does not have a Param statement, there must be at least
two blank lines between the final comment in the help topic and the first
function declaration. Without these blank lines, Get-Help associates the
help topic with the function, not the script.

<#
	.SYNOPSIS 
	Performs monthly data updates.

	.DESCRIPTION
	The Update-Month.ps1 script updates the registry with new data generated
	during the past month and generates a report.
    
	.PARAMETER InputPath
	Specifies the path to the CSV-based input file.

	.PARAMETER OutputPath
	Specifies the name and path for the CSV-based output file. By default, 
	MonthlyUpdates.ps1 generates a name from the date and time it runs, and
	saves the output in the local directory.

	.INPUTS
	None. You cannot pipe objects to Update-Month.ps1.

	.OUTPUTS
	None. Update-Month.ps1 does not generate any output.

	.EXAMPLE
	C:\PS> .\Update-Month.ps1

	.EXAMPLE
	C:\PS> .\Update-Month.ps1 -inputpath C:\Data\January.csv

	.EXAMPLE
	C:\PS> .\Update-Month.ps1 -inputpath C:\Data\January.csv -outputPath C:\Reports\2009\January.csv
#>

param ([string]$InputPath, [string]$OutPutPath)

function Get-Data { }
...
