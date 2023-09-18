For everything related to the Lime SDR.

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