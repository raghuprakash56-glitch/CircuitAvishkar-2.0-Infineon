# Day 4 – Command-Line Practice Worksheet

**Operating system / terminal:** __________________  
**Date:** __________________

## Practice folder
Use a safe personal practice location. The commands below are examples; choose the matching section for your operating system.

### Windows Command Prompt
```bat
mkdir CircuitAvishkar_Practice
cd CircuitAvishkar_Practice
mkdir Notes
cd Notes
type nul > day4_notes.txt
echo Practising command line navigation. > day4_notes.txt
type day4_notes.txt
cd ..
dir
```

### Windows PowerShell
```powershell
New-Item -ItemType Directory -Name CircuitAvishkar_Practice
Set-Location CircuitAvishkar_Practice
New-Item -ItemType Directory -Name Notes
Set-Location Notes
New-Item -ItemType File -Name day4_notes.txt
Set-Content day4_notes.txt "Practising command line navigation."
Get-Content day4_notes.txt
Set-Location ..
Get-ChildItem
```

### Linux / macOS
```bash
mkdir -p CircuitAvishkar_Practice/Notes
cd CircuitAvishkar_Practice/Notes
touch day4_notes.txt
printf "Practising command line navigation.\n" > day4_notes.txt
cat day4_notes.txt
cd ..
ls
```

## Record your results

| No. | Task | Command used | Actual result |
|---:|---|---|---|
| 1 | Display current directory | | |
| 2 | List directory contents | | |
| 3 | Create a practice folder | | |
| 4 | Enter the practice folder | | |
| 5 | Create a text file | | |
| 6 | Display the text file content | | |
| 7 | Return to parent directory | | |

## Reflection
- Which command was new to you?
- What happens when you use `cd ..`?
- Why should you verify the current directory before a file operation?
- What error did you face, if any, and how did you resolve it?

## Evidence
Screenshot filename: __________________

Run the commands on your own device and record the observed results. Do not treat these example commands as proof of execution.
