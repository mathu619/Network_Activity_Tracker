# Requirements

| What | Needed |
|---|---|
| Windows | Windows 11, or Windows 10 version 2004 or later |
| Processor | 64-bit Intel or AMD |
| Permission | Administrator permission once, while installing. The tool itself runs with normal rights. |
| Disk space | About 12 MB for the tool. The history adds roughly 7 MB per day of heavy use. |
| Browser | An up-to-date Edge, Chrome or Firefox, to show the dashboard |

## Nothing else to install

The tool only uses parts that Windows already includes: Windows PowerShell 5.1, .NET Framework 4.8 with its C# compiler, SQLite, and the tracing tool `logman`. You do not need Python, Node.js or any other package, and installing works without an internet connection.

## Where it does not work

- Windows on ARM processors
- Windows in S mode
- PCs with Smart App Control switched on, because it blocks programs that do not come from a known company. Please leave it on.

The installer checks the processor, the Windows version and Smart App Control before it changes anything.
