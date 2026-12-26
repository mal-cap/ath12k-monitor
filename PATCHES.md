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
* 0017 clear the monitor state when its vdev fails to stop
* 0018 return the error when the monitor vdev can't be put up
* 0019 undo the monitor start when the ring setup fails
* 0020 reset all rings at a monitor stop even if one fails
* 0021 remove the monitor's link when its vdev fails to start
* 0022 restart the monitor on the new channel after a switch
* 0023 stop the monitor while suspended with WoWLAN
* 0024 leave management, null and PS-Poll frames to the firmware

Monitor beside a station or AP
------------------------------

* 0025 run the monitor vdev beside other interfaces
* 0026 give monitor frames for our own interfaces to them too
* 0027 give monitor frames for MLO link addresses to our interfaces
* 0028 reset the REO's sequence numbers when the monitor stops
* 0029 hand the PN state over between the REO and the monitor path
* 0030 keep frames of the previous key out of the PN state
* 0031 accept frames that were sent again in monitor RX
* 0032 take the channel from the descriptor in monitor RX

Injection
---------

* 0033 send injected frames as given on AP and station interfaces
* 0034 cap the management frames given to the firmware at once
* 0035 send the queued management frames in flush
* 0036 send other management frames before injected ones
* 0037 send injected frames at the rate given in radiotap
* 0038 send injected data to a station on the data path

From Linux 7.5
--------------

* 0039 fix wrong register read for RU start index of 80_3 segment
* 0040 fix potential OOB access due to unverified hardware link id
* 0041 fix HE BA mode configuration for AP mode
* 0042 report TX status for broadcast and multicast frames
* 0043 don't count a vdev restart as a started vdev

Posted, not merged
------------------

* 0044 fix MLO 4-way handshake timeout
  By Miaoqing Pan (Qualcomm), ported to 7.4:
  https://ratatoskr.run/ath12k/2026/08/17415195
  Linux 7.5 fixes this with a larger series instead, so drop it there.
* 0045 skip connection_loss_work for MLO beacon miss
  By Jose Ignacio Tornos Martinez:
  https://ratatoskr.run/ath12k/2026/08/17364837
* 0046 reset rx-status flags in ath12k_wifi7_dp_rx_h_mpdu()
  By Lorenzo Bianconi (Qualcomm):
  https://ratatoskr.run/ath12k/2026/12/18090668
* 0047 stop a running station vdev before starting it again
  By Christopher Griffin:
  https://lore.kernel.org/all/20261111-ath12k-sta-vdev-start-once-v1-1-a01ed78d5460@gmail.com/
* 0048 hold txmgmt_idr_lock while freeing pending mgmt frames
  By Changyul Lee, ported to our series:
  https://ratatoskr.run/ath12k/2026/11/17941576

Regulatory
----------

* 0049 add user_reg_hints module parameter
