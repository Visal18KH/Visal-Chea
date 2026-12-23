# Visal-Chea
I am a creator of DataLink Studio.

DataLink Studio 1.1.0
========================

What it is
  A program that connects the forms of Visual Studio (WinForms) to the tables of SQL Server on a chart,
  and writes the Read / Insert / Update / Delete / Search code for you.

What you need
  - Windows 10 (version 1903 or newer) or Windows 11. These already contain .NET Framework 4.8.
  - Windows 7 / 8.1 / older Windows 10: install .NET Framework 4.8 first.
  - Visual Studio projects (a .sln or .csproj) and a SQL Server that you can reach.

Which projects it supports
  - C# WinForms projects: .NET Framework 4.8 (old style or new style .csproj) and newer .NET (.NET 10 is recommended: Microsoft stopped updating .NET 8 and 9 on 10 November 2026;
    the program still works with them and shows a warning).
  - A newer .NET project needs the NuGet package Microsoft.Data.SqlClient (the program tells you when it is needed).
  - Visual Basic (.vbproj) and F# (.fsproj) projects are NOT supported: the program writes C# code only.
    If a solution has both, the C# projects are used and the others are shown in a message.

How to start
  Setup version   : run DataLinkStudio-Setup-1.1.0.exe, then open "DataLink Studio" from the Start menu.
  Portable version: unzip the folder (any folder you like) and run DataLinkStudio.exe.

About the Windows warning "Windows protected your PC" (SmartScreen)
  Windows shows this for every program that is new and not signed with a paid certificate.
  It does not mean that the program is bad. If you got the file from the person who made it:
    1. Click "More info"   2. Click "Run anyway".
  You can also check the file: compare its SHA-256 with the one in SHA256.txt
  (in PowerShell:  Get-FileHash .\DataLinkStudio-Setup-1.1.0.exe).

Your data and your safety
  - It does not need an administrator password and does not change anything of Windows.
  - Its settings are saved in your own folder:  %AppData%\DataLinkStudio
  - A SQL Server password that you choose to keep is saved encrypted with your Windows account
    (it cannot be read on another account or another computer).
  - It connects only to the SQL Server that you type in. It sends nothing to the internet.
  - The code that it writes into your Visual Studio project is written only when you press the button
    that says so, and "Clean Code" removes it again.

If something goes wrong
  - Your work is protected: while the chart has changes that are not saved, a copy is made every 2 minutes.
    If the program or Windows stops suddenly, the program offers to restore it the next time you start.
  - Before the program changes a file of your project, it saves a copy in the folder _ConnectorBackup (next to your project).
  - Everything that the Output window shows, and every error with its details, is written to a log file:
        %AppData%\DataLinkStudio\log.txt        (Help > Open Log Folder)
    If an unexpected error window appears, press "Copy error" and send the text to the person who helps you.
    The log stays on your computer. Nothing is sent anywhere.
  - Help > Getting Started (F1) explains the steps and has a small sample database script to try the program.

Remove it
  Setup version   : Settings > Apps > DataLink Studio > Uninstall.
  Portable version: delete the folder. (Settings stay in %AppData%\DataLinkStudio; delete that folder too if you want.)

