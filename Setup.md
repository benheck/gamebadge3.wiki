Before you can upload the gameBadge3 code to your Raspberry Pi Pico, you'll need to complete a few prerequisite setup steps. This page walks you through these steps. Do not skip any of these steps; be sure to complete each one to get your gameBadge3 up and running!

# Set up the IDE

## Install the Arduino IDE

1. Download the appropriate version of the [Arduino IDE](https://www.arduino.cc/en/software) for your platform (Windows, macOS, or Linux). You can use either a 2.0.x version of the IDE or the 1.8.x (legacy) version - both will work for the gameBadge3.
2. Install the Arduino IDE. If you need help, refer to the [installation instructions](https://www.arduino.cc/en/Guide) on the Arduino website.

# Install the Adafruit Libraries

To set up the Pico as a mass storage device, there are two Arduino libraries that you need to install, which were created by Adafruit - **SdFat** and **SPIFlash**.

1. From within the Arduino IDE, open up the Library Manager ( **Tools** menu > **Manage Libraries**).

2. In the search field of the Library Manager, enter `adafruit sdfat`.

3. Find the library called "**SdFat - Adafruit Fork**", and click the `Install` button.

   ![](images/arduino-sdfat.png)

4. While still in the Library Manager, search for the library called "**Adafruit SPIFlash**", and click the `Install` button to install it.

   ![](images/arduino-spiflash.png)

5. If prompted to install the library dependencies, click `Install All`.

   ![](images/spiflash-dependencies.png)

# Install the Pico Board Profile

The next step is to install the Pico library so your board is recognized and usable within the Arduino IDE.

1. From within the Arduino IDE, open **File** > **Preferences.**

2. In the Preferences dialog, enter the following URL in the "Additional Boards Manager URLs" field: `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json` and click **OK**.

   ![](images/pico-library.png)

3. Click on the **Tools** menu, and choose **Board** > **Boards Manager**.

   ![](images/boards-manager-menu.png)

4. In the Boards Manager dialog, find the board called "Raspberry Pi Pico/RP2040" by Earle F. Philhower. Click the **Install** button to install version 2.7 of this board profile.

   ![](images/board-manager-pico.png)

4. After the board profile installs, close the Boards Manager by clicking the icon on the sidebar:

   ![](images/close-bm.png)

## Enable the Flash Drive

Next, you will need to turn your Pico into a flash drive by formatting the top half of the 2MB flash as a file system.

1. Download the gameBadge3 git repository from https://github.com/benheck/gameBadge3, by clicking `Code` > `Download ZIP`.

   ![](images/download-repo.png)

2. Open the ZIP file you downloaded, and extract the contents into a folder.

3. Within the Arduino IDE, load the `SdFat_format.ino` sketch. The file is located at `code\utilities and test code\SdFat_format`.

4. Once the sketch is open, click on the **Tools** menu, select `Boards` > `Raspberry Pi Pico/RP2040` > `Raspberry Pi Pico W`:

   ![](images/select-pico-w-board.png)

5. Click `Tools` > `Flash Size` > `2MB (Sketch: 1MB, FS: 1MB)`. This will configure the Pico to split the 2MB flash into two portions. 1MB will be used for the sketch, and the remaining 1MB will be used as a mass storage device.

   ![](images/pico-flash-config.png)

6. Click `Tools` > `CPU Speed` > `125MHz`:

   ![](images/select-cpu.png)

7. Click `USB Stack` > `Adafruit TinyUSB`:

   ![](images/usb-stack.png)

8. Now, plug the Pico into your USB port, and turn it on while holding down the white button. This will put the Pico into UF2 mode, which mounts it as a file system that you can upload flash binaries to.

   ![](images/pico-bootsel.jpg)

9. In the Arduino IDE, select UF2 as the port, by clicking on `Tools` > `Port` > `UF2 Board`:

   ![](images/pico-port.png)

10. Click the `Upload` button in the Arduino IDE.

    ![](images/arduino-upload.png)

11. After the sketch uploads, the Pico will reset and reconnect to your computer. You'll next need to select the proper USB port that the Pico used. Click `Tools` > `Port` and choose the appropriate COM port. In the following screen shot, the Pico used `COM3`, but this may be different for your computer.

    ![](images/arduino-port.png)

12. Open the Serial Monitor by clicking `Tools` > `Serial Monitor`:

    ![](images/arduino-serial.png)

13. In the Serial Monitor window, type `OK` and press Enter. When it's done, you should see the message that the chip was formatted.

    ![](images/sdformat.png)

14. While still in the Arduino IDE, open up the `msc_external_flash` sketch. You'll find this in the `code\utilities and test code\msc_external_flash` folder of the gameBadge3 git repository that you downloaded earlier.

15. Once that sketch is open, upload the sketch to the Pico. This sketch will enable the Pico to be presented to your operating system as a flash drive.

    

16. Your Pico should disconnect from the computer and then reconnect as a flash drive with 1MB of storage! You can now move on to loading up the code onto your gameBadge3!

# Import the gameBadge3 Libraries

Next, you'll need to import the gameBadge3 libraries from the git repository into your Arduino library collection. There are two custom libraries you will need:

* **pico_ST7789** - enables the Pico to interface with an LCD that uses the ST7789 chipset.
* **gameBadgePico** - the gameBadge3 game engine

1. Determine which folder Arduino is storing your library files in. The default location will be one of the following:

   * **Windows**: `C:\Users\{username}\Documents\Arduino\libraries`
   * **macOS**: `/Users/{username}/Documents/Arduino/libraries`
   * **Linux**: `/home/{username}/Arduino/libraries`

   If you are having trouble finding your library folder, take a look at [this Arduino help article](https://support.arduino.cc/hc/en-us/articles/4415103213714-Find-sketches-libraries-board-cores-and-other-files-on-your-computer).

2. Navigate to the location that you extracted the gameBadge3 git repository to in an earlier step.

3. Copy the **gameBadgePico** folder and the **pico_ST7789** folder from the `code\Arduino libraries` into the Arduino library location from step 1.

4. When done correctly, you should see those two folders along with the other Arduino libraries that you previously installed:

   ![](images/arduino-libraries.png)

# Upload the gameBadge3 Code

The final step is to go ahead and upload the code onto your gameBadge3!

1. Open the Arduino IDE.

2. Plug your gameBadge3 into your computer's USB port, and turn it on.

3. Check to ensure that you're using the correct board settings:

   * **Board**: `Raspberry Pi Pico W`
   * **Port**: The COM port that your Pico is connected to
   * **Flash Size**: `2MB (Sketch: 1MB, FS: 1MB)`
   * **USB Stack**: `Adafruit Tiny USB`

4. Click the Upload button:

   ![](images/upload-gb3.png)

One the upload is complete, your gameBadge3 will restart. You should then be greeted with the MGC 2023 splash screen.

Congratulations - you're gameBadge3 is now ready to use!