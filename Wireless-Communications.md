For everything related to the wireless communications.

# How to properly test the wireless communications chain

If you suspect an error in the wireless (or wired) communications chain,
or if you want to test it,
you should put yourself in conditions where this can be done independently of the other blocks involved in the project (e.g., the classification part).

This is indeed what you did during H3a and H3b. However, to do it with the complete project,
you can follow the steps given here, and in the wireless characterization methodology (see Moodle).

1. **Make sure to use the MCU in radio evaluation mode.** In this mode,
   the MCU sends a given number of packets with a fixed delay, containing numbers from 0 to 99.
   Those are known packets, hence you know what you should get at the receiver,
   and it is way easier to debug in this case! To properly *activate* this mode,
   go to `config.h` and change the `RUN_CONFIG` variable.
   Then, you can also look at `eval_radio.h` and `eval_radio.c`,
   where you can modify the TX power range,
   the number of packets to send and the length of the packets.
   As detailed in the characterization methodology,
   every time you will press on the blue button of the MCU, it will send `N_PACKETS` packets every second by default,
   increasing the transmit power by one dBm each time.
   To change the delay between packets, you are invited to modify it in `eval_radio.c`,
   in the two `HAL_Delay()` calls in the last `for` loop. Values are in milliseconds.

2. Use the GNU Radio applications named `eval_limesdr` or `eval_limesdr_fpga`.
   Those applications are the ones you used in H3a/b and H4,
   and expect to work with packets of length 100,
   as the ones sent when the MCU is in radio evaluation mode.
   Use first the GUI in GNU Radio to set the different parameters properly,
   namely the preamble detection threshold and the RX gain
   (see other sections in this wiki explaining how to set them and what could be the errors if you do it wrongly).
   Their values will depend on the kind of communication you are doing,
   either a wired or a wireless communication.
   If you set them appropriately, you should receive the packets counting from 0 to 99.


# How to properly set the RX gain

This gain is always applied at the receiver, i.e., the Line SDR.
You should set it such that the received signal is above your preamble detection threshold
(for the software preamble detector), but not too high, for two reasons: 1)
you don't want to amplify the noise such that it gets above your preamble detection threshold, and,
2) you don't want to saturate the signal, especially if you are doing a wired communication
or a wireless communication with both antennas very close to each other. To check the signal level and quality,
use the GNU Radio GUI, in the time domain.
You will see some samples of the signal passing by.

**Be patient**, GNU Radio cannot show you all the samples it is getting,
your brain won't be able to process them.
Hence, it is dropping most of the samples,
and you should get lucky to see some samples from a packet passing by sometimes.
Otherwise, you can record a signal using `record_capture.grc`,
and then open the saved `.mat` file in Python for example, but it would be a bit overkill here.

Looking at those samples, you can get an idea if your gain is too small
(samples are very close to zero), or too large,
if the signal is completely saturated and does not look like
beautiful sine waves, as expected for an FSK modulation.

# How to properly set the preamble detection threshold (in software)

To set `detect_threshold`, do it accordingly with the chosen RX gain.
First, choose the gain such that, for your particular communication conditions,
you have a signal that is not too low nor saturated.
Then, look at the noise level you have in this case (for the chosen RX gain!),
and set detect_threshold above this noise level.

# Common bugs

## Not receiving any packets

Take a look at your detecting threshold.
Are you sure that the signal from the received packet is indeed above the threshold that you set?
If you have activated the preamble detection in hardware,
also make sure that its threshold is not too high.
Alternatively, make sure that you are indeed sending packets, at the good carrier frequency!


## All my packets are wrong

This could be related to multiple issues, and you are encouraged to add them here. Most probably:

+ the packet length in GNU Radio is not the same as the packet length set in the MCU;

+ or maybe the RX gain is too high,
  and the received signal is saturating. Try lowering it (e.g., setting it to 30 dB);


## Packets full of 0s or full of 1s (255) alternatively, and sometimes "random packets"

This is an easy fix: look at your RX gain.
If it is too high, packets are saturating,
meaning that the Lime SDR will give you samples saturated at 1 or -1,
hence demodulated in 0s or in 1s. Check the section about how to set the RX gain.


## Packets full of 0s or full of 1s (255), but not alternating 0s and 1s

This can mean that you are only decoding the same FSK symbol, i.e.,
always the one associated to 0s, for example.
This could happen if the carrier frequency offset (CFO) is so large
that the two FSK frequencies are shifted to the same side of the axis $f=0$ (in baseband).
Look at the estimated carrier frequency offset, and if it is larger than 10 kHz (in absolute value),
you should probably correct its *static part*, i.e., adapt the carrier frequency in GNU Radio to match this offset.
For example, instead of setting the carrier frequency to 868 MHz in GNU Radio,
set it to 868.001 MHz. It is as easy as that,
and really depends on the MCU and Lime SDR devices you are using.

## Packets full of 0s or full of 1s (255), but the previous tips didn't help

Since the CFO can be estimated only in a certain range,
it may happen that GNU Radio tells you that the CFO is -12000 Hz,
but that actually it should be above +12000Hz. To fix this, you should
take a closer look at how Moose's algorithm work.

## Packets are wrong on my computer, but valid on someone's computer

If the same GNU Radio code works on some computer, but not on another computer,
this is **most likely a performance issue**.

First, check that your laptop is powered directly and is in performance mode. Usually,
portable computers tend to reduce their clock frequency to save battery, which can reduce performances.

Second, and maybe most importantly, you need to write **efficient code** for demodulation and synchronization.
The best is to use NumPy arrays and NumPy functions only, and avoid Python loops as much as possible, as they will
dramatically reduce performances.

After comparing our code (not the best at all) with the code of students (working, but super slow), we measured
the following timings:

```
"--- 20 packets received with 20 error(s) --- # <- Student code

sto_estimation statistics: mean execution time of 0.00087s. (std: 0.0015s.)
cfo_estimation statistics: mean execution time of 8.7e-05s. (std: 3.7e-05s.)
demodulate statistics: mean execution time of 0.014s. (std: 0.012s.)

"--- 19 packets received with 2 error(s) ---  # <- Our code

sto_estimation statistics: mean execution time of 0.00052s. (std: 0.00079s.)
cfo_estimation statistics: mean execution time of 0.00011s. (std: 4.7e-05s.)
demodulate statistics: mean execution time of 0.001s. (std: 0.0012s.)
```

If your code is too slow, GNU Radio won't be able to keep up with the imposed data rate, and all packets
will therefore fail.

Here, by using NumPy functions as much as possible, we managed to have an execution time
an order of magnitude smaller!

To help you measure the execution time of your methods, please do the following in your code:

```python
from .utils import timeit
```

Then, add `@timeit` right before any function you would like to measure. E.g., in `gr-fsk/python/demodulate.py`:

```python
from .utils import timeit

@timeit
def demodulate(y, B, R, Fdev):
    ...
```

Then, run your program as usual. The statistics will be printed at exit.

# GNU Radio -  No module named `fsk`

If this issue occurs, you may need to specify the `PYTHONPATH` environment variable to point to the
installation directory of your custom package.

When compiling (`sudo make install`), the terminal prints lines with:

```
...
-- Installing: /usr/local/lib/python3/dist-packages/fsk/...
-- Up-to-date: /usr/local/lib/python3/dist-packages/fsk/...
...
```

The `/usr/local/lib/python3/dist-packages/` must be added to your `PYTHONPATH` to fix the aforementioned issue:

```
echo 'export PYTHONPATH="/usr/local/lib/python3/dist-packages/:$PYTHONPATH"' >> ~/.bashrc
```

And do not forget to relaunch the terminal! You can use `exec bash` to this end.

> **NOTE:** if this path is different, update it accordingly.