# Everybody's Golf 6 Custom Online Service
A project aimed at reverse engineering the online services of Everybody's Golf 6 to make it playable online once again on emulators and real hardware

## Supported versions

| Platform      | Hardware           | Region | Title ID  | Version     | Status     |
|---------------|--------------------|--------|-----------|-------------|------------|
| PlayStation 3 | Physical (CFW/HEN) | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Physical (CFW/HEN) | EU     | NPEA00424 | 1.03 (PSN)  | Untested   |
| PlayStation 3 | Physical (CFW/HEN) | JP     | BCJS30089 | 1.27 (disc) | Untested   |
| PlayStation 3 | Physical (CFW/HEN) | JP     | NPJA00086 | 1.27 (PSN)  | ✅ Working |
|---------------|--------------------|--------|-----------|-------------|------------|
| PlayStation 3 | Emulator (RPCS3)   | US     | NPUA80864 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | EU     | NPEA00424 | 1.03 (PSN)  | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | BCJS30089 | 1.27 (disc) | ✅ Working |
| PlayStation 3 | Emulator (RPCS3)   | JP     | NPJA00086 | 1.27 (PSN)  | Untested   |
|---------------|--------------------|--------|-----------|-------------|------------|
| PS Vita       | Physical (HENkaku) | US     | PCSA00009 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | EU     | PCSF00006 | 1.09        | ✅ Working |
| PS Vita       | Physical (HENkaku) | JP     | PCSC00001 | 1.36        | ✅ Working |
|---------------|--------------------|--------|-----------|-------------|------------|
| PS Vita       | Emulator (Vita3K)  | US     | PCSA00009 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | EU     | PCSF00006 | 1.09        | Untested   |
| PS Vita       | Emulator (Vita3K)  | JP     | PCSC00001 | 1.36        | Untested   |

## Installation

### PlayStation 3

Download the latest **PS3_Plugin-Artemis** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

Option A (recommended): the plugin - patches the game by itself every time you start it.

1. Copy "PS3\plugin\mg6patch.sprx" and "PS3\plugin\mg6patch.txt" to "/dev_hdd0/plugins/"
   using webMAN file manager, FTP or USB stick.
2. Add this line to the boot plugin list (Cobra: "/dev_hdd0/boot_plugins.txt", HEN: "/dev_hdd0/boot_plugins_hen.txt")
   ```
   /dev_hdd0/plugins/mg6patch.sprx
   ```
   then reboot the Console.
4. Start the game and you should be able to go online.

Option B: Artemis codes (if you'd rather not use a plugin)

Use "PS3\Artemis\US\art.txt" (US), "PS3\Artemis\EU\art.txt" (EU) or "PS3\Artemis\JP\art.txt" (JP) depending on the version of your copy of the game.

1. Copy the art.txt for your version to "/dev_hdd0/tmp/".
2. If you  are using **webMAN MOD** go to (http://"Your PS3 IP address"/setup.ps3) turn on the Artemis option and save. If you are not using **webMAN MOD** open the **Artemis** app and select **Start a Game**, the app will exit to the **XMB** and you can start the game from there.
3. Start the game. At the title screen press PS to open the in-game XMB and hold START until
   Artemis says it attached. Go back to the game and choose Online.
   Attach BEFORE choosing Online, every time you start the game.

If neither a **PSN ID** nor a usable **Username** is found you'll appear as **mg6friendps3**.

### PC (RPCS3)

Download the latest **PC_RPCS3** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

Needs [Python](https://www.python.org/ftp/python/3.15.2/Python-3.15.2.tar.xz) (tick "Add python.exe to PATH" when installing) and the game installed in RPCS3.

1. Close RPCS3 if you have it open.
2. Double-click "PC\MG6_RPCS3_setup.bat". It asks for your RPCS3 folder (the one with **rpcs3.exe**) and,
   if you don't use an RPCN account, for the name to play under.
3. Start RPCS3 and the game, then choose Online.
With an RPCN account (Configuration > RPCN) your RPCN name is used; without one, the name you typed.
The tool changes only the MG6 patches and the network settings of these games and keeps backups (*.bak-mg6).

### PS Vita

Download the latest **Vita_Plugin** file from the [Releases](https://github.com/HbSpartanIV/Everybody-s-Golf-6-Custom-Online-Service/releases) section.

Needs HENkaku/Enso (taiHEN) and VitaShell.

1. Copy "Vita\ur0\tai\mg6net.suprx" to "ur0:tai/"
2. Open "ur0:tai/config.txt" in VitaShell (or "ux0:tai/config.txt" if that is the one you use)
   and add these lines at the end of the file:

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
