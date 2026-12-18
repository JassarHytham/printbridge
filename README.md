# PrintBridge

Print to a USB printer connected to another Windows PC on the same local network. PrintBridge adds a virtual printer to Windows, discovers shared printers on the LAN, and routes the job to the PC that owns the physical printer.

[Download v1.3.0](https://github.com/JassarHytham/printbridge/releases/tag/v1.3.0) · [How it works](#how-it-works) · [Build from source](#build-from-source)

## Demo

A typical setup: a printer is plugged into the office PC, but you want to print from a laptop. Share the printer in PrintBridge on the office PC, then print from the laptop to **Shared Printer (PrintBridge)**. Pick the office printer in the routing dialog. The office PC receives the job and sends it to the physical printer.

## Quick start

You'll need two Windows PCs on the same trusted local network, a printer that already works on the host PC, and administrator rights to install PrintBridge.

1. Download `PrintBridge-Setup.exe` from [Releases](https://github.com/JassarHytham/printbridge/releases) and run it on both PCs.
2. On the **host PC**, open PrintBridge from the tray, select **My Printers**, and check the printer you want to share.
3. On the **client PC**, open a document, choose **Shared Printer (PrintBridge)** in the normal Windows print dialog, and print.
4. In the **PrintBridge — where should this go?** dialog, choose the discovered printer, paper size, and number of copies. Save the destination as your default if you want subsequent jobs to skip the picker.

Use it on a trusted network. Don't expose the print or discovery ports to the internet.

## How it works

~~~text
Windows app → Virtual printer → Local listener → PrintBridge host → Physical printer
                                                 (on the LAN)      (via Ghostscript)
~~~

The virtual printer hands PostScript to a listener on the client. The host advertises its printers on the LAN, receives the selected job, and uses Ghostscript to print through Windows.

| Port | Purpose |
| --- | --- |
| TCP 9100 | Local virtual printer input, bound to loopback |
| UDP 49152 | Printer discovery on the local network |
| TCP 49153 | Job delivery between PCs |

## Build from source

On Windows, install the [.NET SDK](https://dotnet.microsoft.com/download) and ensure the .NET Framework 4.8 build tools are available. The WinForms app targets .NET Framework 4.8.

~~~powershell
dotnet build PrintBridge.sln -c Release
dotnet test PrintBridge.sln -c Release
~~~

To package the installer, see [Ghostscript setup](third_party/ghostscript/SOURCE.txt), install [Inno Setup 6](https://jrsoftware.org/isdl.php), then run `iscc installer/PrintBridge.iss` from the repository root. Review Ghostscript's redistribution terms before distributing a bundled installer.

- `src/PrintBridge.App` — tray app, discovery, job routing, and update UI
- `src/PrintBridge.Protocol` — discovery messages and print-job framing
- `src/PrintBridge.Spooler` — printer enumeration and Ghostscript integration
- `tests/` — configuration, protocol, loopback-print transport, and spooler tests

## Troubleshooting

- **No virtual printer:** Check the installation log at `C:\ProgramData\PrintBridge\install-printer.log`.
- **Host printer not listed:** Confirm both PCs are on the same trusted network, the printer is checked under **My Printers**, and firewall rules allow discovery and job delivery.
- **Job not printing:** Check the host tray app for the latest job status and confirm that the printer works locally.
