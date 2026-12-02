# Sony IMX708 (Raspberry Pi Camera Module 3)

Status: supported

## Driver

`driver/imx708.c` is the Raspberry Pi kernel driver (rpi-6.12.y, commit
6b7a0deb1c50) with three changes for the TI kernel, listed in its header:

- The embedded data pad is removed, as for imx477.
- `IMX708_XCLR_MIN_DELAY_US` is raised from 8ms to **500ms**, as for imx477.
- The subdev keeps the `imx708 <bus>-<addr>` name. The Raspberry Pi driver
  renames it to `imx708`, `imx708_wide`, `imx708_noir` or
  `imx708_wide_noir` after reading the module ID, which `camera-isp-sdk`
  does not match (it looks for `<entity> `) and which is not unique with two
  cameras. The variant is still logged with the camera module ID.

It builds without warnings against the T3 6.12.24-ti kernel:

```bash
task drivers SENSORS=imx708 KDIR=/path/to/kernel-build
```

## Bayer order

The driver reports `SRGGB10_1X10` without flips, and `[mode] code` follows
it. The demosaic (CFA) coefficients are in **BGGR** phases (`[dcc] cfa=BGGR`):
imx230's, moved with `dcc fit-cfa`. With a red and a blue object side by
side on a beige table, the same scene through `tiovxisp` with the same DCC
binaries:

| Driver reports, caps | CFA phases | Red object | Blue object | Table |
|---|---|---|---|---|
| **RGGB, `rggb10`** | **BGGR** | **red** | **blue** | **beige** |
| BGGR (driver changed to report it), `bggr10` | BGGR | blue-violet | orange-red | blue-grey |

![The same red and blue blocks with both combinations](colour-check.jpg)

Left, the first row: a frame from the application's 512x288 stream (the
small square is its overlay). Right, the second row: `camera-isp-sdk
pipeline imx708 --sink jpeg`, scaled to the same size.

The second row is what the usual rule (CFA phases = `[mode] code`) gives,
and its colours are swapped. The first row is what this descriptor ships,
and what the 60 fps measurements below ran with. Why the
demosaic phase differs from the reported order was not found. `tiovxisp`
takes only the phase of its 2A statistics (`sensor_img_phase`) from the
caps order.

The sensor's test patterns are no help here: with the first row the solid
colour pattern with only red set comes out blue, and the colour bars are
the same bytes with both rows. Check colours with real objects.

## Mode and frame rate

1536x864 is the driver's 2x2 binned mode (a 3072x1728 centre crop of the
4608x2592 array, 16:9, narrower field of view than the full array). Lines
take 5216 / 566.4 MHz = 9.21 us, so 60 fps is 1810 lines and `setup` sets
`V4L2_CID_VBLANK` to 1810 - 864 = **946**; the driver's default frame length
gives 30 fps. The mode goes to 120 fps with VBLANK 41, which needs
`[ae] range0` shortened to the new frame time.

Other driver modes: 4608x2592 at 14 fps and 2304x1296 (full field of view,
binned) at 56 fps. Changing the mode needs `camera-isp-sdk dcc fit-h3a imx708`.

## ISP tuning

Bootstrapped from imx230 (10-bit, black level 64 like the IMX708), then:

- **Colour matrix** (`imx708_rgb2rgb_dcc.xml`): the Raspberry Pi tuning's
  CCM at 5000 K (`src/ipa/rpi/vc4/data/imx708.json` of raspberrypi/libcamera,
  commit 9f4754cbc6f9, linearly interpolated between its 4640 K and
  5910 K matrices), in S12Q8 with each row summing to 256. One matrix for all
  colour temperatures; a version with four colour temperature regions from
  the same tuning gave no visible difference indoors.
- **Gamma** (`lut_viss_fcc_gamma.txt`): TI's IMX219 10-bit LUT with a black
  clip of 1.2% and a mid-tone contrast curve on top. The imx230 curve left
  the image flat and grey.
- **Defect pixel correction** (`imx708_viss_otf_dpc.xml`): TI's IMX219
  10-bit settings.
- **Demosaic** (`imx708_cfa_dcc.xml`): imx230's, moved to BGGR with
  `camera-isp-sdk dcc fit-cfa` (`[dcc] cfa=BGGR`, see "Bayer order").
- **AWB** (`imx708_awb_alg_ti3_tuning.xml`): imx230's, unchanged. Deriving
  the AWB references from the Raspberry Pi tuning was tried several ways and
  always shifted the image yellow or blue; the imx230 references give
  neutral greys indoors.

Measured on the same indoor scene before and after the colour matrix and
gamma: the image goes from washed-out grey to natural colour, the 8-bit
output range on a licence plate from 77–209 to 54–227, and the
variance of the Laplacian on a crop of it (a sharpness measure) from 41 to
332. Frame rate is unchanged.

## Focus

The module's lens actuator is a DW9817 at I2C address `0x0c`, on the same
bus as the sensor (5 for CSI0 on 6.12.24-ti). The T3 kernel has no driver
for it and the overlay does not describe it, so the lens sits at its rest
position, focused at about 0.5 m. It can be driven by hand:

```bash
# Keep the sensor (and so the module's regulators) powered; otherwise the
# lens drops back to rest when the driver suspends it.
echo on | sudo tee /sys/bus/i2c/devices/5-001a/power/control
sudo i2cset -y 5 0x0c 0x02 0x00     # leave standby
sudo i2cset -y 5 0x0c 0x03 0x01     # position, high byte
sudo i2cset -y 5 0x0c 0x04 0xc7     # position, low byte: 0x1c7 = 455
```

The position is a 10-bit value. 512 is the rest position (no current, about
0.5 m); about 445 focuses at infinity, 455 a few metres out. There is no
autofocus.

## Measured

On a T3 Gemstone O1, camera on CSI0, after a clean boot (nothing else had
opened the camera):

- `camera-isp-sdk setup imx708`: 1536x864 `SRGGB10_1X10`, VBLANK 946,
  **59.99 fps** from the driver's timing.
- `camera-isp-sdk pipeline imx708 --sink fake --frames 900 --run`:
  **60.28 fps average, 0 dropped**; about **15% of one A53 core**
  (user+sys over wall time).
- With an application pipeline (two `tiovxmultiscaler` outputs into
  `appsink`, object detection on both C7x) the camera runs at 60.0 fps.
- Whole board at 12 V with that application, the camera and ArduPilot
  running: 7.2 W (5.4 W with the camera pipeline stopped).

## Bring-up checklist

- [x] Driver probes: `dmesg | grep imx708`, entity `imx708 5-001a` (CSI0)
- [x] `camera-isp-sdk setup imx708` configures 1536x864 SRGGB10 and sets
      VBLANK 946
- [x] RAW capture works: `v4l2-ctl -d /dev/video-imx708-cam0 --stream-mmap --stream-count=10`
      (set the format first, `--set-fmt-video=width=1536,height=864,pixelformat=RG10`;
      59.7 fps, measured with the driver variant that reported BGGR)
- [x] `camera-isp-sdk pipeline imx708 --sink fake --run` reaches 60 fps
- [x] AE converges (`GST_DEBUG=tiovxisp:6` shows the exposure and gain settling)
- [ ] Colours and white balance tuned — colour matrix and gamma are; AWB is
      imx230's, neutral indoors but not tuned for this sensor

Verified on a T3 Gemstone O1 with Ubuntu 22.04 and kernel 6.12.24-ti.
