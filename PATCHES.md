Patches
=======

Fixes in stock ath12k
---------------------

* 0001 restore the RX buffer ring filter when the monitor stops
* 0002 turn the monitor status ring off when the monitor stops
* 0003 take the HT MCS index from HT-SIG as given in monitor RX
* 0004 skip vdevs without a station in the per-chain RSSI stats
* 0005 free the firmware stats that are not handed over
* 0006 remove the monitor vdev when the hardware is stopped
* 0007 restore the user's country after suspend
* 0008 check the buffer lengths of each MSDU in monitor RX
* 0009 drop the queued management frames of a removed interface
* 0010 free only the management frames of the deleted link
* 0011 don't reuse management buffer IDs at once
* 0012 fix the layout of large MSDUs in monitor RX
* 0013 take the RX errors from the descriptor in monitor RX
* 0014 remove the FCS from raw frames in monitor RX
* 0015 set the RX flags of each MSDU afresh in monitor RX
* 0016 deliver each MSDU of an A-MSDU in monitor RX

Monitor beside a station or AP
------------------------------

* 0017 run the monitor vdev beside other interfaces
* 0018 give monitor frames for our own interfaces to them too
* 0019 give monitor frames for MLO link addresses to our interfaces
* 0020 reset the REO's sequence numbers when the monitor stops
* 0021 give protected management frames from monitor RX to our interfaces
* 0022 hand the PN state over between the REO and the monitor path
* 0023 keep frames of the previous key out of the PN state
* 0024 accept frames that were sent again in monitor RX
* 0025 take the channel from the descriptor in monitor RX

Injection
---------

* 0026 send injected frames as given on AP and station interfaces
* 0027 cap the management frames given to the firmware at once
* 0028 send the queued management frames in flush
* 0029 send other management frames before injected ones
* 0030 send injected frames at the rate given in radiotap
* 0031 send injected data to a station on the data path

Regulatory
----------

* 0032 add user_reg_hints module parameter
