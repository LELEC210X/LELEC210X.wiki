For everything related to the Lime SDR.

# `libusb:error [op_open] libusb couldn't open USB device)` (when using WSL)

If you are trying to launch a GNU Radio application and the following error occurs, it might be because the udev service is not running.
```
libusb:error [op_open] libusb couldn't open USB device /dev/bus/usb/002/003: Permission denied.
libusb:error [op_open] libusb requires write access to USB device nodes.
```
To resolve this and avoid making a one-time patch, we will update the ./etc/wsl.conf file to start the udev service at WSL startup. Go up to the root directory, and enter the `etc` directory. Then you will edit the wsl.conf as administrator with `sudo nano ./wsl.conf`. Here are the two lines you must add to the file:
```
[boot]
command="service udev start"
```
You can then save and exit the editor by pressing Ctrl+X.
Do not forget to restart WSL afterwards. In a command prompt on your Windows system, run `wsl --shutdown` then relaunch WSL.


# `AttributeError: module 'limesdr_fpga' has no attribute 'source'`

Please refer to page 6 of H3b, especially the part with `sudo ldconfig` command.

Otherwise, try any of the followings:

+ check if the connection between the lime and your pc is correctly done;
+ try to reopen your VM (sometimes it can be a GNU Radio bug);
+ delete the GNU Radio block and replace it (<kbd>CTRL</kbd>+<kbd>C</kbd> and <kbd>CTRL</kbd>+<kbd>V</kbd>);
+ delete the build directory in `gr-limesdr` (not (only) `gr-fsk` which is for the demodulation)
  and repeat the procedure indicated in H3, which modifies the lime's FPGA.
+ restart GNU Radio.

If none of the proposed solutions work, please call the assistant.

# `device_handler::open_device(): No Lime devices found`

If you ever encounter this error when trying to connect to the Lime SDR, please check out https://github.com/LELEC210X/LELEC210X/discussions/34.