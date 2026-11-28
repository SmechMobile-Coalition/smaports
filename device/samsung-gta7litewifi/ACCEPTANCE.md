# SM-T220 (MT6765) systemd port: acceptance gates

A subsystem counts as "working" only when every gate for it passes on the tablet
itself, running the new kernel under systemd. Nothing is marked done from a
build succeeding or a module loading. Each gate records its command and output
in `port/evidence/<subsystem>-<date>.txt`.

## Base (must pass before any subsystem work counts)
- B1: kernel is >= 5.4 (`uname -r`) and `systemd --version` reports 262.x as PID 1.
- B2: USB RNDIS comes up and `ssh user@172.16.42.1` works without the serial console.
- B3: root mounts from eMMC; `systemctl is-system-running` is `running` or `degraded`
  with the failed units listed and explained.
- B4: three clean reboots in a row reach B1-B3 with no manual steps.
- B5: no kernel oops, WARN or EMI MPU violation in `dmesg` after boot.

## Touch
- T1: `evtest` lists the Himax device and reports ABS_MT_POSITION_X/Y.
- T2: a tap at each screen corner and the centre reports coordinates within 5% of
  the expected position (800x1340 panel).
- T3: two simultaneous fingers report two tracking IDs.
- T4: survives suspend/resume (screen off, power button, screen on) with touch working.

## Audio
- A1: `aplay -l` lists the card; the speaker path plays a 1 kHz tone at a safe volume
  and you confirm it is audible.
- A2: headphone jack insert/remove produces input events and switches the output.
- A3: `arecord` captures from the microphone; the recording has non-silent samples.
- A4: PipeWire/WirePlumber starts under systemd and `pw-play` works.

## Camera
- C1: `/dev/video*` and `/dev/media*` exist and `media-ctl -p` shows the sensor.
- C2: `v4l2-ctl` captures one frame from the rear and one from the front sensor.
- C3: neither frame is black or constant (non-trivial pixel variance).
- C4: capture works after a reboot, not only after a manual driver load.

## Wi-Fi
- W1: `wlan0` exists after a clean boot with a single driver load (no rmmod/insmod).
- W2: `iw dev` and a scan list nearby networks.
- W3: association to the target network and `ping` to the gateway succeeds.
- W4: no EMI MPU, CMDQ or PWRAP errors in `dmesg`; stays up for 30 minutes.

## Rules
1. A gate fails if it needs a manual step the next boot would not repeat.
2. A gate is not re-scored by editing it. Changes need a dated note in this file.
3. Each flash is logged in `port/FLASH-LOG.md` with the image hash and the result.
4. A kernel crash during any gate is a failure of that gate, and the pstore log goes
   into the evidence file.
