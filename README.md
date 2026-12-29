# ATCMDer for nRF Connect for Desktop

> **Unofficial.** ATCMDer is a personal project. It is not made, endorsed or supported by Nordic Semiconductor and is not an official Nordic tool. Please do not send questions about it to Nordic (DevZone); use the [Issues](../../issues) of this repository.

ATCMDer is a serial terminal app for [nRF Connect for Desktop](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-Desktop). It is made for working with the AT command interface of cellular modems and the shell of a device: send predefined commands with one click, run a list of commands one after another, look commands up in a searchable reference and see the whole exchange as a sequence chart. It is ported from the Python/PySide6 [ATCMDer](https://github.com/olleheugene/atcmder) desktop tool.

![ATCMDer](./docs/image-20261123122907610.png)

## Features

-   **Terminal** with ANSI colours. *Line* mode has an input line with command history; *Shell* mode sends every key to the device, for shells with their own line editing and tab completion (Zephyr shell, Linux console). Find (Ctrl/Cmd+F), Clear Terminal, Save terminal log, optional timestamps.
-   **AT command slots:** pages of 10 slots with a text field, ASCII / HEX mode and a **Send** button. Check several slots and press **Sequential** to send them in order with a time interval in between. The slots are saved and restored at start-up; slot lists are loaded and saved as YAML.
-   **AT COMMANDS:** a searchable list of commands for nRF9160, nRF91x1 and nRF93M1 modems, read from the technical documentation of the AT command reference (the last list is kept for offline use), and the Radio test shell commands for the nRF5x Series. The family follows the selected device. Add your own commands and groups, load and save them as `.yaml`, `.json` or `.txt`.
-   **HIGHLIGHT:** terminal lines that contain one of ten texts are coloured.
-   **SEQUENCE CHART:** the TX / RX exchange with the time between messages, as a **Table**, a **Diagram** or **Chat** (speech bubbles). Export as text.
-   **DFU:** upload an image over MCUboot serial recovery.
-   **HELP:** a short guide inside the app.

![AT COMMANDS](./docs/image-20261123123517405.png)

![SEQUENCE CHART](./docs/image-20261123123633496.png)

## Install

Requires nRF Connect for Desktop 5.2.0 or newer and an internet connection. The launcher installs and updates the app from this repository.

1. Open nRF Connect for Desktop, then **Settings** > **App sources** > **Add source**.
2. Enter this URL and click **Add**:

    ```
    https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-atcmder-release/main/source.json
    ```

3. The source is listed as `eugene-atcmder`. Find **ATCMDer** in the app list and click **Install**, then **Open**.

## Use

1. Select a device with the device selector (top left). If the device has one serial port it is selected for you; with two or more ports choose one under **Serial Port** ("Select a serial port").
2. Press **Connect**.
3. Type a command in the input line of the TERMINAL tab and press Enter, or click **Send** on a slot.
4. Check several slots (click their numbers) and press **Sequential** to send them one after another.

The HELP tab of the app and the [Changelog](./Changelog.md) have more.

## Update, roll back, uninstall

-   **Update:** when a new version is released, an **Update** button appears at ATCMDer in the app list. Click it.
-   **Another version:** the menu (▾) next to **Open** has **Install other version**; the last 5 versions are offered.
-   **Uninstall:** the same menu has **Uninstall**.

## Install without the app sources (local app)

Download `pc-nrfconnect-atcmder-<version>.tgz` from [Releases](../../releases) and unpack it into the local apps folder of nRF Connect for Desktop (replace an existing copy):

```sh
DEST="$HOME/.nrfconnect-apps/local/pc-nrfconnect-atcmder"
rm -rf "$DEST" && mkdir -p "$DEST"
tar -xzf pc-nrfconnect-atcmder-<version>.tgz -C "$DEST" --strip-components=1
```

On Windows use the folder `.nrfconnect-apps\local\pc-nrfconnect-atcmder` in your home directory. Restart nRF Connect for Desktop; ATCMDer appears under **Local apps**. A local app shows a dialog at start-up when a newer release is available and can update itself from it.

If ATCMDer is installed both ways, it is listed twice; remove the local copy by deleting its folder.

## Troubleshooting

-   **Add source fails:** check the internet connection and the URL above.
-   **ATCMDer is listed twice:** one copy is a local app; delete `~/.nrfconnect-apps/local/pc-nrfconnect-atcmder`.
-   **The AT command list is for the wrong modem:** choose the family under **Family** in the AT COMMANDS tab. A device without a Nordic board number (for example a plain USB-UART adapter) is not recognised automatically.
-   Problems and ideas: [Issues](../../issues).

## About this repository

This repository only publishes the installable packages (Releases) and the launcher information (`registry/`, `source.json`); it contains no source code. The license terms of the package are in the `LICENSE` file inside it.
