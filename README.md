# みんなのGOLF 5 & 6 Custom Online Service
**Everybody's Golf / Hot Shots Golf 5 & 6**: a project aimed at reverse engineering the online services of
みんなのGOLF 6 (Hot Shots Golf: World Invitational, Everybody's Golf) and みんなのGOLF 5
(Hot Shots Golf: Out of Bounds, Everybody's Golf: World Tour) to make them playable online once again on emulators and real hardware.

## Supported versions

### みんなのGOLF 6 / Everybody's Golf / Hot Shots Golf: World Invitational

| Platform      | Hardware           | Region | Title ID  | Version     | Status     |
|---------------|--------------------|--------|-----------|-------------|------------|
| PlayStation 3 | Physical (CFW/HEN) | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | EU     | NPEA00424 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30089 | 1.27 (disc) | Untested   |
| PlayStation 3 | Physical (CFW/HEN) | JP     | NPJA00086 | 1.27 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | EU     | NPEA00424 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30089 | 1.27 (disc) | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | NPJA00086 | 1.27 (PSN)  | Untested   |
| PS Vita       | Physical (HENkaku) | US     | PCSA00009 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | EU     | PCSF00006 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | JP     | PCSC00001 | 1.36        | ✅ Working |
| PS Vita       | Emulator (Vita3K)  | US     | PCSA00009 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | EU     | PCSF00006 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | JP     | PCSC00001 | 1.36        | Untested   |

### みんなのGOLF 5 / Everybody's Golf: World Tour / Hot Shots Golf: Out of Bounds

| Platform      | Hardware           | Region | Title ID  | Version                          | Status        |
|---------------|--------------------|--------|-----------|----------------------------------|---------------|
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30011 | PlayStation Move Taiou (pad)     | ✅ Working    |
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30011 | 1.01 (2007 disc)                 | Untested      |
| PlayStation 3 | Physical (CFW/HEN) | EU     | BCES00068 | 1.00 (disc)                      | Not yet       |
| PlayStation 3 | Physical (CFW/HEN) | US     | BCUS98115 | 1.00 (disc)                      | Not yet       |
| PlayStation 3 | Physical (CFW/HEN) | EU     | NPEA00335 | 1.00 (PSN)                       | Not yet       |
| PlayStation 3 | Physical (CFW/HEN) | US     | NPUA80765 | 1.00 (PSN)                       | Not yet       |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30011 | PlayStation Move Taiou (pad)     | ✅ Working    |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30011 | 1.01 (2007 disc)                 | ⚠️ Partial (no tournaments) |
| PlayStation 3 | Emulator (RPCS3)   | EU     | BCES00068 | 1.00 (disc)                      | ✅ Working    |
| PlayStation 3 | Emulator (RPCS3)   | US     | BCUS98115 | 1.00 (disc)                      | ✅ Working    |
| PlayStation 3 | Emulator (RPCS3)   | EU     | NPEA00335 | 1.00 (PSN)                       | ✅ Working    |
| PlayStation 3 | Emulator (RPCS3)   | US     | NPUA80765 | 1.00 (PSN)                       | ✅ Working    |

PlayStation Move versions (`Move.self`, `*_Move.self`) are not supported yet: choose the normal version when the game asks.

## Installation

### PlayStation 3

Download the latest **PS3_Plugin** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

1. Copy "PS3\plugin\mg6patch.sprx" and "PS3\plugin\mg6patch.txt" to "/dev_hdd0/plugins/"
   using webMAN file manager, FTP or USB stick.
2. Add this line to the boot plugin list (Cobra: "/dev_hdd0/boot_plugins.txt", HEN: "/dev_hdd0/boot_plugins_hen.txt")
   ```
   /dev_hdd0/plugins/mg6patch.sprx
   ```
   then reboot the Console.
4. Start the game and you should be able to go online.

If neither a **PSN ID** nor a usable **Username** is found you'll appear as **mg6friendps3**.

### PC (RPCS3)

Download the latest **PC_RPCS3** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

Needs [Python 3](https://www.python.org/downloads/) (on **Windows** tick "Add python.exe to PATH" when installing) and the game installed in RPCS3.

1. Close RPCS3 if you have it open.
2. - If on **Windows** Double-click "PC\MG6_RPCS3_setup.bat".
   - If on **Linux** open the **Terminal** and **CD** to the folder you have the script under and type ```bash MG6_RPCS3_setup.sh``` (or double-click it and choose Run).
   - If on **macOS** open the **Terminal** and **CD** to the folder you have the script under and type ```bash MG6_RPCS3_setup.command``` (or right-click it > Open).
3. If you are using **RPCN** just press enter when prompted to type a username, if not type in your preferred username.
4. Start RPCS3 and the game, then choose Online.
5. 
With an RPCN account (Configuration > RPCN) your RPCN name is used; without one, the name you typed.

The tool changes only the MG5/MG6 patches and the network settings of these games and keeps backups (*.bak-mg6).

### PS Vita

Download the latest **Vita_Plugin** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

Needs a modded Vita on firmware 3.60 or above and VitaShell.

1. Copy "Vita\ur0\tai\mg6net.suprx" to "ur0:tai/"
2. Open "ur0:tai/config.txt" in VitaShell and add these lines at the end of the file:
   
  EU   
   ```
   *PCSF00006
   ur0:tai/mg6net.suprx
   ```
  US
   ```
   *PCSA00009
   ur0:tai/mg6net.suprx
   ```
  JP
   ```
   *PCSC00001
   ur0:tai/mg6net.suprx
   ```
4. Your name in the game is your Vita's **Username** (on an activated Vita that is your **PSN ID**).
   If it has fewer than 3 usable letters or numbers, you'll appear as **mg6player**.
5. Reboot the Vita, start the game and choose Online.
