
SYMPTOMS
	If you log on to a computer as a regular user, and if you try to use Microsoft Visual Studio .NET to create a custom event log to register events, you may receive the following error message:
	An unhandled exception of type 'System.Security.SecurityException' occurred in mscorlib.dll
	Additional information: Requested registry access is not allowed.


CAUSE
	This problem occurs because the user account that you used to log on does not have sufficient permissions. 

	The first time that you call the EventLog.CreateEventSource() method to create a custom event log, the custom event log entry is created under the following registry subkey:
	HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Eventlog
	To create this subkey entry, you must have permission to write. However, the regular user account does not have permission to write. Therefore, you receive the error message that is mentioned in the "Symptoms" section.


WORKAROUND
	Important This section, method, or task contains steps that tell you how to modify the registry. However, serious problems might occur if you modify the registry incorrectly. Therefore, make sure that you follow these steps carefully. For added protection, back up the registry before you modify it. Then, you can restore the registry if a problem occurs. For more information about how to back up and restore the registry, click the following article number to view the article in the Microsoft Knowledge Base:
	322756 How to back up and restore the registry in Windows
	To work around this problem, use one of the following methods:
		○ Grant permission to create a custom event log
		○ Install the custom event log as an administrator
	Grant permission to create a custom event log
		1. Log on to the computer as an administrator.
		2. Click Start, click Run, type regedit in the Open box, and then click OK. The Registry Editor window appears.
		3. Locate the following registry subkey:
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Eventlog
		4. Right-click Eventlog, and then click Permissions. The Permissions for Eventlog dialog box appears.
		5. Click Advanced. The Advanced Security Settings for Eventlog dialog box appears.
		6. In the Name column, double-click the Users group. The Permission Entry for Eventlog dialog box appears.
		7. Select the Set Value check box, select the Create Subkey check box, and then click OK.
		8. Quit Registry Editor, and then log off from the administrator account.
		9. Log on to the computer as a regular user.
		10. Try to create a custom event log by using Visual Studio .NET, and then try to write to this event log by using an application that is built on Visual Studio .NET.
	Install the custom event log as an administrator
		1. Log on to the computer as an administrator.
		2. Use the CreateEventSource method in Visual Studio .NET to create a custom event log and an event log source.
		3. Log off from the administrator account.
		4. Log on to the computer as a regular user.
		5. Run the application to write the entry to the custom event log.

Fra <http://support2.microsoft.com/kb/842795>

Fungerte ikke, her er enda en løsning:
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\EventLog\Security

La fulle rettigheter til disse nøklene for brukerne "Authenticated Users" og "Network Service". Jeg får finne ut hvem av dem som FAKTISK fungerte. Originalt så hadde Authenticated Users kun rettighet til å lese eventlog og Network Service eksisterte ikke på noen.
