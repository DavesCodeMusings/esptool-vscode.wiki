# How to flash your ESP device from VS Code
The ESPTool Visual Studio Code extension gives access to the esptool Python module from within VS Code. It let's you browse for firmware files using a file dialog and start flashing with a click of the mouse.

## Flashing a device
After installing the [ESPTool extension](https://marketplace.visualstudio.com/items?itemName=DavesCodeMusings.esptool) and its Python dependencies, you can flash your ESP device like this:

1. Press CTRL + SHIFT + P to access the command palette.
2. Start typing _ESPTool_ to locate the extension's available commands.
3. Select _Write Firmware File (write_flash)_
4. Browse for the firmware file.
5. Confirm the overwrite and watch the progress in the terminal window.

>You may need to hold the BOOT button on your device if you get an error about not being in boot mode.

## Installing supporting software to make this work
The extension itself provides a convenient interface around the ESPTool Python module. It doesn't do the actual work of flashing. (The goal is to let you point and click instead of typing command-line options.) As such, you need to have the ESPTool Python module working first.

If you're currently flashing using command-line (e.g. `py.exe -m esptool write_flash`) you're ready to go.

If you don't have this set up yet, fear not, it's pretty easy.

1. Visit python.org and download the latest 3.x version.
2. Install Python using the defaults.
3. Use Python's pip tool to install the ESPTool module.
4. Verify things work using the command-line method of flashing.

See the [ESPTool docs](https://docs.espressif.com/projects/esptool/en/latest/esp32/) for more information.
