# hp-laptop-battery-cap-toggle

Small PowerShell script for supported HP laptops on Windows that pops up a Yes/No box whenever you plug in your charger, asking if you want to cap charging at 80% via HP's **Battery Health Manager** BIOS setting. Unplugging automatically switches it back to **Let HP Manage My Battery Health** (charges up to 100%).

> Note: I vibe coded ts with Claude and tested it on my HP EliteBook 840 G8 (Windows 11). It edits a real HP BIOS setting via WMI. I'm not liable for anything that happens when using it. Do whatever you want with it. Use at your own risk. Enjoy :)

## Requirements

- A supported HP business laptop (EliteBook, ProBook, ZBook, etc.) that exposes `Battery Health Manager` under `root\HP\InstrumentedBIOS`. Consumer HP laptops may not have this setting.  You can check in PowerShell with Get-CimInstance -Namespace root\HP\InstrumentedBIOS -ClassName HP_BIOSSetting | Where-Object Name -eq "Battery Health Manager" | Select-Object Name, Value, PossibleValues—if the option names look slightly different, just swap $capValue and $normalValue in the script to match.
- **Administrator privileges** (required by HP's WMI interface to change BIOS settings).
- **No BIOS Administrator password** set (the script uses `<utf-8/>` for an empty password). Do NOT commit your real password if you fork or upload this.

## Setup

1. Save `hp-battery-limit.ps1` somewhere permanent (for example, `C:\Scripts\hp-battery-limit.ps1`).
> Note: If you have a BIOS password add it in after &lt;utf-8/&gt;, e.g. "`<utf-8/>`YourPassword"

3. Run it from an **Administrator** PowerShell window to test:
   ```powershell
   powershell -ExecutionPolicy Bypass -File C:\Scripts\hp-battery-limit.ps1
4. To automate: run Command Prompt as administrator and run schtasks /create /tn "hp-battery-limit" /tr "powershell -WindowStyle Hidden -ExecutionPolicy Bypass -File C:\Scripts\hp-battery-limit.ps1" /sc onlogon /rl highest
   Open Task Scheduler and double click hp-battery-limit. Go to the Triggers tab and click New. Select "On workstation unlock" (Or whatever you want it to start running from).

> Note: If you click Yes and shut down or stop the script before unplugging, the BIOS stays on Maximize Battery Health Management. To undo it anytime, stop the script (or delete the Task Scheduler task) and set Battery Health Manager back to Let HP Manage My Battery Health in BIOS (F10 at startup)

If you got questions lmk
