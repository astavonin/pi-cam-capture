# Camera Setup

## Raspberry Pi Configuration

To use multiple cameras or specify sensors manually, edit `/boot/firmware/config.txt`:

```ini
# Disable automatic detection so manual overlays take effect
camera_auto_detect=0

[all]
dtoverlay=imx708,always-on,cam0    # Camera Module 3
dtoverlay=imx477,always-on,cam1    # High Quality Camera
```

`camera_auto_detect=0` is required — without it the firmware tries to detect one camera automatically and conflicts with the manual overlays. Each `dtoverlay` line names the sensor driver, marks it `always-on`, and assigns it to a CAM port (`cam0` or `cam1`). Reboot after editing.

## Finding Attached Cameras

Use `rpicam-hello` to list connected cameras and their available capture modes:

```bash
rpicam-hello --list-cameras
```

Example output with two cameras connected:

```
Available cameras
-----------------
0 : imx708 [4608x2592 10-bit RGGB] (/base/.../imx708@1a)
    Modes: 'SRGGB10_CSI2P' : 1536x864 [120.13 fps]
                             2304x1296 [56.03 fps]
                             4608x2592 [14.35 fps]

1 : imx477 [4056x3040 12-bit RGGB] (/base/.../imx477@1a)
    Modes: 'SRGGB10_CSI2P' : 1332x990 [120.05 fps]
           'SRGGB12_CSI2P' : 2028x1080 [50.03 fps]
                             2028x1520 [40.01 fps]
                             4056x3040 [10.00 fps]
```

The camera index reported here corresponds to the device index passed to `V4L2Device::new(index)`.

## Mapping Cameras to V4L2 Nodes

`v4l2-ctl --list-devices` lists all V4L2 nodes grouped by CSI controller but does not identify sensor models. Use `media-ctl` to find which sensor is connected to each controller:

```bash
media-ctl -d /dev/media1 --print-topology
media-ctl -d /dev/media2 --print-topology
```

Look for the entity feeding into the `csi2` sink pad — that is the sensor name:

```
pad0: SINK
    <- "imx708":0 [ENABLED,IMMUTABLE]
```

The first `/dev/videoN` node listed under a controller in `v4l2-ctl --list-devices` is the capture node for that sensor. Example mapping with IMX708 and IMX477 connected:

| `rpicam-hello` index | Sensor | `/dev/media*` | Capture node |
|---|---|---|---|
| 0 | IMX708 | `/dev/media1` (`1f00110000.csi`) | `/dev/video8` |
| 1 | IMX477 | `/dev/media2` (`1f00128000.csi`) | `/dev/video0` |

The capture node index is what you pass to `V4L2Device::new(index)` — index 0 means `/dev/video0`, index 8 means `/dev/video8`.
