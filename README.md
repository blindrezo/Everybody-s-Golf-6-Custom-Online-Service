# みんなのGOLF 5, 6 & ポータブル2 Custom Online Service
**Everybody's Golf / Hot Shots Golf 5, 6 & Portable 2**: a project aimed at reverse engineering the online services of
みんなのGOLF 5 (Hot Shots Golf: Out of Bounds, Everybody's Golf: World Tour), みんなのGOLF 6
(Hot Shots Golf: World Invitational, Everybody's Golf) and みんなのGOLF ポータブル2 (Everybody's Golf 2)
to make them playable online once again on emulators and real hardware.

## Supported versions

### みんなのGOLF 5 / Everybody's Golf: World Tour / Hot Shots Golf: Out of Bounds

| Platform      | Hardware           | Region | Title ID  | Version                      | Status     |
|---------------|--------------------|--------|-----------|------------------------------|------------|
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30011 | PlayStation Move Taiou (DS3) | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | EU     | NPEA00335 | 1.00 (PSN)                   | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | US     | NPUA80765 | 1.00 (PSN)                   | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30011 | PlayStation Move Taiou (DS3) | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | EU     | NPEA00335 | 1.00 (PSN)                   | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | US     | NPUA80765 | 1.00 (PSN)                   | ✅ Working |

### みんなのGOLF 6 / Everybody's Golf / Hot Shots Golf: World Invitational

| Platform      | Hardware           | Region | Title ID  | Version     | Status     |
|---------------|--------------------|--------|-----------|-------------|------------|
| PlayStation 3 | Physical (CFW/HEN) | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | EU     | NPEA00424 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30089 | 1.27 (disc) | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | JP     | NPJA00086 | 1.27 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | EU     | NPEA00424 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30089 | 1.27 (disc) | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | NPJA00086 | 1.27 (PSN)  | ✅ Working |
| PS Vita       | Physical (HENkaku) | US     | PCSA00009 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | EU     | PCSF00006 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | JP     | PCSC00001 | 1.36        | ✅ Working |
| PS Vita       | Emulator (Vita3K)  | US     | PCSA00009 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | EU     | PCSF00006 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | JP     | PCSC00001 | 1.36        | Untested   |

### みんなのGOLF ポータブル2 / Everybody's Golf 2

| Platform | Hardware          | Region | Title ID  | Version | Status     |
|----------|-------------------|--------|-----------|---------|------------|
| PSP      | Physical          | JP     | UCJS10075 | 1.09    | ✅ Working |
| PSP      | Physical          | EU     | UCES00767 | 1.00    | Untested   |
| PSP      | Emulator (PPSSPP) | JP     | UCJS10075 | 1.09    | ✅ Working |
| PSP      | Emulator (PPSSPP) | EU     | UCES00767 | 1.00    | ✅ Working |

**みんなのGOLF 5:** choose the normal version, not the PlayStation Move one, when the game asks (PlayStation Move versions
are not supported yet). The original discs (JP 2007, EU BCES00068, US BCUS98115) are not supported.

**みんなのGOLF ポータブル2:** everyone who plays on PPSSPP needs version 2.0.1 or newer. With older versions the ball lands in
different places for each player.

## Installation

### PlayStation 3

Download the latest **PS3_Plugin** file from the [Releases](../../releases) section.

1. Copy "PS3\plugin\mngpatch.sprx" and "PS3\plugin\mngpatch.txt" to "/dev_hdd0/plugins/"
   using webMAN file manager, FTP or USB stick.
2. Add this line to the boot plugin list (Cobra: "/dev_hdd0/boot_plugins.txt", HEN: "/dev_hdd0/boot_plugins_hen.txt")
   ```
   /dev_hdd0/plugins/mngpatch.sprx
   ```
   then reboot the Console.
3. Start the game and you should be able to go online.

If neither a **PSN ID** nor a usable **Username** is found you'll appear as **mg6player** (**mg5player** in みんなのGOLF 5).

### PC (RPCS3)

Download the latest **PC_RPCS3** file from the [Releases](../../releases) section.

Needs [Python 3](https://www.python.org/downloads/) (on **Windows** tick "Add python.exe to PATH" when installing) and the game installed in RPCS3.

1. Close RPCS3 if you have it open.
2. - If on **Windows** Double-click "PC\MNG_RPCS3_setup.bat".
   - If on **Linux** open the **Terminal** and **CD** to the folder you have the script under and type ```bash MNG_RPCS3_setup.sh``` (or double-click it and choose Run).
   - If on **macOS** open the **Terminal** and **CD** to the folder you have the script under and type ```bash MNG_RPCS3_setup.command``` (or right-click it > Open).
3. If you are using **RPCN** just press enter when prompted to type a username, if not type in your preferred username.
4. Start RPCS3 and the game, then choose Online.

With an RPCN account (Configuration > RPCN) your RPCN name is used; without one, the name you typed.

The tool changes only the MG5/MG6 patches and the network settings of these games and keeps backups (*.bak-mng).

### PS Vita

Download the latest **Vita_Plugin** file from the [Releases](../../releases) section.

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
3. Your name in the game is your Vita's **Username** (on an activated Vita that is your **PSN ID**).
   If it has fewer than 3 usable letters or numbers, you'll appear as **mg6player**.
4. Reboot the Vita, start the game and choose Online.

### PSP and PPSSPP (みんなのGOLF ポータブル2 / Everybody's Golf 2)

#### PPSSPP with the setup

Download the **PSP_PPSSPP** file from the [Releases](../../releases) section (part of every release after 2.0.0; until then use
the DNS way below).

Needs PPSSPP 2.0.1 or newer and [Python 3](https://www.python.org/downloads/).

1. Start PPSSPP once if you never did, then close it.
2. - If on **Windows** Double-click "PSP\MNG_PPSSPP_setup.bat" and give it your PPSSPP folder. If you used PPSSPP's installer, just press Enter.
   - If on **Linux** open the **Terminal** in the PSP folder and type ```bash MNG_PPSSPP_setup.sh```
   - If on **macOS** open the **Terminal** in the PSP folder and type ```bash MNG_PPSSPP_setup.command```
3. Start PPSSPP and the game, then choose the online (infrastructure) mode.

The tool only changes PPSSPP's settings file (backup: ppsspp.ini.bak). Other games' online servers keep working.

#### With DNS: a real PSP, or PPSSPP without the setup (also on a phone)

There is nothing to install. This DNS only works for みんなのGOLF ポータブル2, not for みんなのGOLF 5 and 6.

First look up the DNS address: open the command line (Windows) or Terminal (Linux, macOS) and type
```
nslookup mingolps3.mooo.com
```
The address is the last number shown, below the server's name. It can change: if the game stops connecting, look it up again.

**PSP**
1. Go to Settings > Network Settings > Infrastructure Mode > [New Connection]. Make this connection just for this game,
   because nothing else works with this DNS.
2. Choose your WLAN as usual, then Address Settings: Custom.
3. IP Address Setting: Automatic. DNS Setting: Manual. Enter the address as **Primary DNS** and leave Secondary DNS as it is.
4. Proxy Server: Do Not Use. Save. The PSP's own connection test may fail with this DNS; try the game anyway.
5. Start the game, choose the online mode and pick this connection.

**PPSSPP**
1. In Settings > Networking switch on networking/WLAN.
2. In the Infrastructure part switch "Autoconfigure" off and enter the address as the DNS server.
3. Start the game and choose the online (infrastructure) mode.

Switch "Autoconfigure" back on to play other games online.
