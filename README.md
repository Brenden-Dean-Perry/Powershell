# Powershell
A basic repo to document common powershell commands and usage. 

Intended to be quick and short reference wiki.

This is not intended to be a complete reference, but rather a quick reference for common commands and usage.

## Windows Run Shortcut
To open PowerShell, press
Ctrl + R, then type `powershell` and hit enter.

To run as administrator, from Ctrl + R, type `powershell`, then press Ctrl + Shift + Enter.

# Common Commands

## Miscellaneous

### echo - Display a message or output text
This command displays a message or outputs text to the console.
```powershell
echo "Hello, World!"
```

### Clear - Clears the window content
This command clears all history for the interactive window.
```powershell
clear
```

### Get-Date - Display the current date and time
This command displays the current date and time in the console.
```powershell
Get-Date
```

### App Version - Display the version of PowerShell
This command displays the version of PowerShell that is currently running.
```powershell
$PSVersionTable.PSVersion
```

### Version of Application - Display the version of a specific application
This command displays the version of a specific application:
```powershell
ApplicationName --version
```

Or
```powershell
ApplicationName -v
```

Or
```powershell
ApplicationName.exe -version
```

### Comments
This command is used to add comments in the script. Comments are ignored by the interpreter and are used to provide explanations or notes for the code.
``` powershell
# This is a comment
```

Multi-line comments can be created using the `<#` and `#>` syntax:
``` powershell
<#
 This is a multi-line comment
 that can span multiple lines
#>
```

#### git diff - Compare files or directories
Note: This command is not a native PowerShell command, but it can be used in PowerShell if Git is installed and available in the system's PATH.
```powershell
git diff --no-index file1.txt file2.txt
```

This command compares the contents of two files or directories and displays the differences between them. The `--no-index` option allows you to compare files that are not part of a Git repository.

## Environment

### Set Environment Variable - Set an environment variable
This command sets an environment variable with a specified name and value, allowing you to store configuration settings or other information for use by applications and scripts.

Set temporary environment variable (only for the current session):
```powershell
$env:<variable_name> = "<value>"
```

Set persistent environment variable (available in all future sessions):

Warning: Do not store sensitive information in environment variables, as they can be accessed by other users or processes on the system.
Should be used only when necessary and with caution.
```powershell
setx <variable_name> <value>
```

For example, this command sets an environment variable named "MY_VARIABLE" with the value "Hello, World!":
```powershell
setx MY_VARIABLE "Hello, World!"
```

## Navigation 
### pwd - Print working directory path
This command displays the current working directory path.
```powershell
pwd 
```
Output:
```
C:\Users\<username>\...
```

### cd - Change directory
This command is used to change the current working directory to the specified path or directory name.

Change to the specified directory:
```powershell
cd <directory_path>
```
Or:

```powershell
cd <directory_name>
$ Example: cd Desktop
```

Return to the current directory. Does not change the current working directory:
``` powershell
cd . 
```

Return to the previous directory
``` powershell
cd ..
```

### ls - List directory contents
This command lists the contents of a directory, including files and subdirectories. You can specify a path or directory name to list its contents.
``` powershell
ls <directory_path>

$ Or

ls <directory_name>
```

### dir - List directory contents (alias for ls)
This command is an alias for the `ls` command and can be used to list the contents of a directory.
``` powershell
dir <directory_path>

$ Or

dir <directory_name>
```

### Where.exe - Display the path of an executable
This command displays the path of an executable file, allowing you to locate the file on the system.
```powershell
where.exe <executable_name>
```


### tree - Display directory structure
This command displays the directory structure in a tree-like format, showing the hierarchy of files and directories.
```powershell
tree <directory_path>
```

### ii- Invoke-Item - Open a file or directory
This command opens the specified file or directory using the default application associated with its file type.
```powershell
ii <file_or_directory_path>
```

Open the current directory using the default file explorer
``` powershell
ii .
```

## File and Directory Management
### mkdir - Make a new directory
This creates a new directory (folder) with the specified name.
```powershell
mkdir <directory_name>
``` 

### cp - Copy files or directories
This command copies the specified files or directories to a new location.
```powershell
cp <source> <destination>
```

### mv - Move or rename files or directories
This command moves or renames the specified files or directories.
```powershell
mv <source> <destination>
```

### rm - Remove files or directories
This command removes the specified files or directories.
```powershell
rm <file_or_directory_name>
```

### Get-Content - Display file content (alias gc)
This command displays the content of a specified file, allowing you to view its contents in the console.
```powershell
Get-Content -Path <file_path>
```

Example, this command displays the content of a file named "example.txt":
```powershell
Get-Content -Path "example.txt"
```

Using the alias `gc` for Get-Content:
```powershell
gc -Path "example.txt"
```

Using tail or head to display the last or first lines of a file:
```powershell
gc -Path "example.txt" -Tail 10
```
Or:
```powershell
gc -Path "example.txt" -Head 10
```

### New-Item - Create a new file or directory (alias ni)
This command creates a new file or directory with the specified name and type.
```powershell
New-Item -Path <path> -Name <name> -ItemType <type>
```
Example, this command creates a new text file named "example.txt" in the current directory:
```powershell
New-Item -Path . -Name "example.txt" -ItemType "File"
```

Shortcut to create a new file using ni (alias for New-Item):
```powershell
ni -Path . -Name "example.txt" -ItemType "File"
```

With inital value:
```powershell
ni -Path . -Name "example.txt" -ItemType "File" -Value "This is the initial content of the file."
```

Create with forcing directory creation:
```powershell
ni -Path "C:\path\to\directory" -Name "example.txt" -ItemType "File" -Force
```

Redirecting output to create a new file:
```powershell
"This is the initial content of the file." > "example.txt"
```

Or the result of a command:
```powershell
Get-Process > "processes.txt"
```

## File Exporting
### Export-Csv - Export data to a CSV file
This command exports data to a CSV file, allowing you to save structured data in a tabular format.
```powershell
<command> | Export-Csv -Path <file_path> -NoTypeInformation
```

Example, this command exports the output of the `Get-Process` cmdlet to a CSV file named "processes.csv":
```powershell
Get-Process | Export-Csv -Path "processes.csv" -NoTypeInformation
```

### Out-File - Write output to a file
This command writes the output of a command to a file, allowing you to save the results for later use.
```powershell
<command> | Out-File -FilePath <file_path>
```

Example, this command writes the output of the `Get-Process` cmdlet to a file named "processes.txt":
```powershell
Get-Process | Out-File -FilePath "processes.txt"
```

## System Administration and Processes
### hostname - Display the system hostname
This command displays the hostname of the system, which is the unique name assigned to the computer on a network.
```powershell
hostname
```

### systeminfo - Display system information
This command displays detailed information about the system, including the operating system version, hardware configuration, and installed updates.
```powershell
systeminfo
```

### Get-Process - Display running processes
This command displays a list of running processes on the system, including their process IDs, names, and resource usage.
```powershell
Get-Process
```

### Stop-Process - Terminate a process
This command terminates a specified process by its name or process ID.
```powershell
Stop-Process -Name <process_name>
```
Example, this command terminates a process named "notepad":
```powershell
Stop-Process -Name "notepad"
```

### Start-Process - Start a new process
This command starts a new process or application, allowing you to launch programs from the command line.
```powershell
Start-Process -FilePath <application_path>
```

### Get-Service - Display system services
This command displays a list of system services, including their status (running, stopped, etc.) and other details.
```powershell
Get-Service
```

Or, to display a specific service:
```powershell
Get-Service -Name <service_name>
```

### Restart-Service - Restart a service
This command restarts a specified service, allowing you to stop and start it again.
```powershell
Restart-Service -Name <service_name>
```

## Networking
### Test-Connection - Test network connectivity
This command tests network connectivity to a specified host or IP address, similar to the ping command.
```powershell
Test-Connection -ComputerName <host_or_ip_address>
```

Example, this command tests network connectivity to www.google.com:
```powershell
Test-Connection  www.google.com
```

### Get-NetIPAddress - Display network configuration
This command displays the network configuration of the system, including IP addresses, subnet masks, and default gateways.
```powershell
Get-NetIPAddress
```

## Help and Documentation
### Get-Help - Display help information
This command displays help information for a specified cmdlet or command, providing details about its usage, parameters, and examples.
```powershell
Get-Help <cmdlet_or_command_name>
```
Example, this command displays help information for the `Get-Process` cmdlet:
```powershell
Get-Help Get-Process
```

### Get-Command - List available commands
This command lists all available cmdlets, functions, and scripts in the current session, allowing you to explore the available commands.
```powershell
Get-Command
```
With a specific name or pattern:
```powershell
Get-Command <name_or_pattern>
```
Example, this command lists all commands that start with "Get-":
```powershell
Get-Command Get-*
```
Note: * is a wildcard character that can be used to match multiple characters in a command name.

Example of getting all commands that contain "Process":
```powershell
Get-Command *Process*
```

### Get-Member - Display object properties and methods
This command displays the properties and methods of an object, allowing you to explore its structure and capabilities.
```powershell
Get-Member -InputObject <object>
```
Example, this command displays the properties and methods of the output of the `Get-Process` cmdlet:
```powershell
Get-Process | Get-Member
```
