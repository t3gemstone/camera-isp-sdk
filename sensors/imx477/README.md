# Sony IMX477 (Raspberry Pi HQ Camera)

Status: supported

## Driver

`driver/imx477.c` is the Raspberry Pi kernel driver (rpi-6.12.y, commit
43c132e8863c) with three changes for the TI kernel, listed in its header:

- The embedded data pad is removed; `MEDIA_BUS_FMT_SENSOR_DATA` does not
  exist outside the Raspberry Pi kernel, and TI's CSI-2 receiver filters
  embedded data out by data type.
- Modes whose width the capture DMA cannot take are cropped with the
  sensor's digital crop: 2028x1080 to **1920x1080**, 2028x1520 to
  **2016x1520**, 1332x990 to **1328x990**. 4056x3040 and 4056x2160 are
  unchanged.
- `IMX477_XCLR_MIN_DELAY_US` is raised from the datasheet's 8ms to **500ms**.
  With 8ms the first register write of `imx477_start_streaming()` fails with
  `-EREMOTEIO` and `VIDIOC_STREAMON` returns -121. The regulators are not
  described in the device tree, so the driver has no supply-ready signal to
  wait on and the fixed delay has to cover the whole power-up. Values between
  8ms and 500ms were not tested.

It builds without warnings against the T3 6.12.24-ti kernel:

```bash
task drivers SENSORS=imx477 KDIR=/path/to/kernel-build
```

`task package` puts the built `imx477.ko` into the package.

If capture shows corrupted first lines, the sensor's embedded data output
(register `0xbcf1`) is the first thing to look at.

## Installing on a T3 Gemstone O1

The T3 image has no `imx477` module and the T3 package repository has no
`kernel-module-imx477`. Build it on a computer (README step 3, `task drivers`)
and install it on the board:

```bash
sudo mkdir -p /lib/modules/6.12.24-ti/updates
sudo cp imx477.ko /lib/modules/6.12.24-ti/updates/
sudo depmod -a
modinfo -F depends imx477   # v4l2-cci,videodev,v4l2-fwnode,v4l2-async,mc
```

Add `k3-am67a-t3-gem-o1-csi0-imx477.dtbo` (or `csi1`, matching the connector)
to `overlays=` in `/boot/uEnv.txt` and reboot. The module then loads at boot
and `dmesg` shows `imx477 5-001a: Device found is imx477`. To view the camera
on a computer:

```bash
sudo bash -c 'source /opt/t3-edgeai-env; camera-isp-sdk setup && camera-isp-sdk pipeline imx477 --sink stream --run'
ffplay -fflags nobuffer -flags low_delay tcp://<board-ip>:5000   # on the computer
```

A full step-by-step walkthrough is in
[journal/2026-12-05-imx477-gemstone-o1.md](../../journal/2026-12-05-imx477-gemstone-o1.md).

## Frame rate

The driver's `frm_length_default` for this mode is 2197 lines (the same value
the 2028x1520 mode uses upstream), which gives

    pixel_rate / (line_length * frame_length) = 840e6 / (11252 * 2197) = 34 fps

The 50 fps the mode is named for needs `V4L2_CID_VBLANK` set to **413**
(frame length 1493). `sensor.conf` has `vblank=413` and `camera-isp-sdk setup`
writes it after setting the format (setting the format resets it to the
driver's default). If `pipeline --sink fake` still shows 34 fps, the control
was reset after `setup` (for example by another `media-ctl` call); set it by
hand. Doing so gives a measured **50.12 fps with no dropped frames**:

```bash
v4l2-ctl -d /dev/v4l-imx477-subdev0 --set-ctrl=vertical_blanking=413
```

The CPU cost of the ISP pipeline at 50 fps is about **9% of one core**
(`--sink fake`, 15 s, user+sys over wall time).

## ISP tuning

Bootstrapped. 12-bit dependent components (decompand, H3A mux
LUT, CFA, NSF4) come from TI's IMX390 linear tuning, with the black level set
to the IMX477's 256; the colour matrix, gamma (TI's LUT, see below) and AWB
tuning come from
`imx230`.

Measured on hardware, indoors under mixed light:

- **White balance is usable.** With `sink_0::ae-mode=2 sink_0::awb-mode=2` and
  the exposure set by hand, colours are not obviously wrong.
- **Gamma (fixed 2026-12-05).** The first `lut_viss_fcc_gamma.txt` was a
  linear ramp, so VISS applied no tone curve and the output median was
  20/255. It is now TI's gamma LUT, the same as `imx230` and `ov5647`; on the
  board the live image is clearly brighter and looks right. Boards that
  installed an older package need the new `dcc_viss.bin`
  (`task dcc SENSORS=imx477`, then copy it to `/opt/imaging/imx477/linear/`).
- **The first two frames have no white balance applied** (G/R 1.36, G/B 1.68);
  frame 2 onwards is neutral. Discard them, or expect a green first frame.

## Other modes

Edit `[mode]`, then `camera-isp-sdk dcc fit-h3a imx477` and adjust `[ae] range0` to
the new frame time. `vblank` is for 1920x1080 at 50 fps: remove it to get
the driver's default frame length, or recompute it for the new mode
(docs/sensor-descriptor.md). Full resolution (4056x3040) runs at 10 fps over the two
lanes.

## Bring-up checklist

- [x] Driver probes: `dmesg | grep imx477`, entity `imx477 5-001a` (CSI0; the
      I2C bus number depends on the kernel, it is 5 on 6.12.24-ti)
- [x] `camera-isp-sdk setup imx477` configures 1920x1080 RAW12
- [x] RAW capture works: `v4l2-ctl -d /dev/video-imx477-cam0 --stream-mmap --stream-count=10`
      (set the format first, `setup` does not write it to the video node:
      `--set-fmt-video=width=1920,height=1080,pixelformat=RG12`)
- [x] `camera-isp-sdk pipeline imx477 --sink fake --run` reaches 50 fps
      (34 fps if `V4L2_CID_VBLANK` is not 413, see "Frame rate")

Verified on a T3 Gemstone O1 with Ubuntu 22.04 and kernel 6.12.24-ti
(2026-11-16; again on 2026-12-05 from a stock image: driver built against
t3gemstone/linux `53c028f880`, installed under `updates/`, ISP photo and
`--sink stream` live view).
