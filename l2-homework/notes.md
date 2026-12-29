Clone Depth
-----------
1st question from assignment: Although a shallow close (e.g. --branch main --depth 1) speeds the clone considerably, it is not clear how to get enough, in this way, to ensure being able to build a specific version (especially if the last known release, not release-candidate, is a large number of commits in the past). --revision exists, but it does not seem to supported with the version of Git provide in my distro's package management. In this case, probably easier to just do a normal, rather than shallow, clone.

Notes on Board
--------------
Raspberry Pi 4b (64-bit): note that this uses the device tree provided by the firmware rather than the embedded one.
Therefore: rpi_arm64_defconfig

2nd Question from assignment: the DTB filename encodes your model. For Rpi 4 it's bcm2711-rpi-4-b.dtb. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?
The pattern is <processor>-rpi-<model>-<revision>.dtb
So for the Raspberry Pi 2 Model B (v1.2), it would be "bcm2837b0-rpi-2-b.dtb"

3rd Question: bootcode.bin is not needed for RPI4, since this is included in EEPROM. start*.elf and fixup*.dat firmware is needed (see filename start4.elf) - presumably because different raspberry pi models have different processors; documentation indicates that all of the files suffixes should be included (the firmware will choose based on config.txt), but we don't need cut-down, debug or extended camera support so just startup4.elf and fixup4.dat will be included (and explicitly specified in config.txt). Presumably disable-bt overlay is needed because the serial port is still shared with the bluetooth support?

