# VSCode wont run debugging

## Issue

You've created a VSCode .Net Core console project, added the .Net Core debugger and added a breakpoint. But debugging gives this error:

	.pdb' is a Windows PDB. These are not supported by the cross-platform .NET Core debugger.

## Solution

Add the following line to project.json, inside "buildOptions":

	"debugType": "portable"

## Full solution

### Project.json

	{
		"version": "1.0.0-*",
		"buildOptions": {
			"emitEntryPoint": true,
			"debugType": "portable"
		},
		"dependencies": {
			"Microsoft.NETCore.App": {
				"type": "platform",
				"version": "1.0.0"
			}
		},
		"frameworks": {
			"netcoreapp1.0": {
			"imports": "dnxcore50"
			}
		}
	}

### Launch.json

	{
		"version": "0.2.0",
		"configurations": [
			{
			"name": ".NET Core Launch (console)",
			"type": "coreclr",
			"request": "launch",
			"preLaunchTask": "build",
			"program": "${workspaceRoot}/bin/Debug/netcoreapp1.0/CommandPattern Sandbox.dll",
			"args": [],
			"cwd": "${workspaceRoot}",
			"stopAtEntry": true,
			"externalConsole": true,
			"env": {
				"ASPNETCORE_ENVIRONMENT": "Development"
			}
			}
		]
	}