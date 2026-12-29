# Day 4 – Command Line and File Navigation Guide

## What is a command-line interface?
A command-line interface (CLI) lets a user interact with an operating system by typing commands in a terminal.

A few benefits:
- Navigate directories quickly.
- List and organise files.
- Run programs and utilities.
- Repeat tasks consistently.

Always check the command and current directory before running file-changing or deletion commands.

## Windows Command Prompt

| Purpose | Command | Description |
|---|---|---|
| Show current directory | `cd` | Prints the current location |
| List files | `dir` | Lists files and folders |
| Change directory | `cd foldername` | Opens a subfolder |
| Move one level up | `cd ..` | Goes to parent directory |
| Create directory | `mkdir Practice` | Creates a folder |
| Create an empty file | `type nul > notes.txt` | Creates a file |
| Display text file | `type notes.txt` | Prints file contents |
| Clear screen | `cls` | Clears terminal display |

## Windows PowerShell

| Purpose | Command |
|---|---|
| Show current directory | `Get-Location` |
| List files | `Get-ChildItem` |
| Change directory | `Set-Location Practice` |
| Move one level up | `Set-Location ..` |
| Create directory | `New-Item -ItemType Directory -Name Practice` |
| Create a text file | `New-Item -ItemType File -Name notes.txt` |
| Display file contents | `Get-Content notes.txt` |
| Clear screen | `Clear-Host` |

## Linux / macOS terminal

| Purpose | Command |
|---|---|
| Show current directory | `pwd` |
| List files | `ls` |
| Change directory | `cd Practice` |
| Move one level up | `cd ..` |
| Create directory | `mkdir Practice` |
| Create empty file | `touch notes.txt` |
| Display text file | `cat notes.txt` |
| Clear screen | `clear` |

## Safe command-line habits
- Check your location before creating or changing files.
- Use a practice folder with your own files.
- Read commands before executing them.
- Avoid unfamiliar commands copied from the internet.
- Do not run commands requiring administrator/root privileges unless authorised.
- Avoid destructive commands such as recursive deletion unless the task explicitly requires it and you fully understand the target.
- Never run scripts from unknown sources.

Command names differ by operating system. Use the section that matches your terminal.
