# USB route for the Wyze Cam v2 (research, plan only)

Status: DRAFT, not yet reviewed. Card rd t_7c74ff95. No flashing, builds or installs.
Replaces the Wi-Fi/Thingino route (Q347 A superseded, Akila Dec 29 2026).

Evidence labels: [checked] = I read it in the source myself on Dec 29 2026.
[search] = from an OpenCode search result, source URL given, not yet checked
(the Wyze support site blocks scripted fetches; Akila or a browser run can confirm).

## 1. What it needs

- Stock Wyze firmware: the USB-A port on the back is power-out/accessory only. No video over USB. [search]
- Wyze's official "webcam firmware" (V2Webcam.zip holding demo.bin, no published version,
  file dated 2020-03-27) turns the v2 into a UVC webcam. Supported: Cam v2 and Cam Pan v1 only.
  Not available for v3 or Pan v2/v3. [search]
  https://support.wyze.com/hc/en-us/articles/360041605111-Webcam-Firmware-Instructions
  https://support.wyze.com/hc/en-us/articles/7816811330331-More-Wyze-Cam-v3-FAQs
- Install is the standard Wyze manual flash: demo.bin at the root of a FAT32 microSD, hold
  Setup while powering on until the LED goes solid blue, wait 3-4 min. This IS a firmware flash,
  so it is Akila's hands-on step. [search]
  https://support.wyze.com/hc/en-us/articles/360031490871-How-to-flash-your-Wyze-Cam-firmware-manually
- Cable: USB-A to USB-A from the camera's rear USB-A port to the host. The micro-USB port stays
  power-only. Wyze says a USB-C-to-A cable "may work". [search] A 10 m A-to-A cable worked; a
  USB-over-CAT6 extender gave a black image. [checked]
  https://www.jericoaragon.com/homelab/wyze-cam-experiments
- Enumerates as "HD USB Camera", USB ID 18d1:0001, bound by the stock Linux uvcvideo driver
  (no extra driver). [search]

## 2. Reversible?

Yes, by the same SD-card procedure: download stock v2 firmware from Wyze release notes, rename it
to demo.bin and flash it again. Wyze: once on webcam firmware the camera "will not be able to
connect to the Wyze app, unless you manually flash it back to stock firmware". [search]
https://support.wyze.com/hc/en-us/articles/360024852172-Release-Notes-Firmware
Risk: any SD flash can brick on power loss mid-write. Mitigation: download both images (webcam +
stock) before starting and check their hashes; never flash on a switched outlet.

## 3. UVC formats (v4l2-ctl --list-formats-ext on webcam firmware) [checked]

| Format | 640x360 | 1280x720 | 1920x1080 |
|---|---|---|---|
| H264 (compressed) | 30 fps | 30 fps | 30 fps |
| MJPG | 30 fps | 30 fps | 30 fps |
| YUYV 4:2:2 (raw) | 30 fps | 5 fps | 5 fps |

Source: https://www.jericoaragon.com/homelab/wyze-cam-experiments
Caveats: the 30 fps at 1080p is what the descriptor advertises; the sensor datasheet reportedly
says 1080p15 [search], so measured fps must be logged in the spike. Raw YUYV is useless above 360p
(USB 2.0 bandwidth). Known harmless dmesg noise: "Failed to query (GET_INFO) UVC control 6" [search]
(https://community.octoprint.org/t/issue-with-webcam-wyze/28507). Rule of thumb from the same
blog: about 3 UVC cameras per USB controller.

## 4. Host capture

Same pipeline shape on both hosts, since both use uvcvideo + V4L2:

- Native H.264, no encode (pass-through):
  `gst-launch-1.0 v4l2src device=/dev/videoN ! video/x-h264,width=1920,height=1080,framerate=30/1 ! h264parse config-interval=-1 ! <zenoh sink>`
- MJPEG fallback (if the camera's H.264 is poor: GOP, bitrate not settable):
  - hub (AMD RX 460, VAAPI): `v4l2src ! image/jpeg ! jpegdec ! videoconvert ! vah264enc` (or vaapih264enc on older GStreamer). Polaris VCE does H.264 encode.
  - TX2 (L4T): `v4l2src ! image/jpeg ! nvv4l2decoder mjpeg=1 ! nvv4l2h264enc` (HW JPEG decode + NVENC), or nvjpegdec.
- Checks for the spike (Akila runs, read-only): `v4l2-ctl --list-formats-ext`, `v4l2-ctl -d /dev/videoN --list-ctrls`
  (is bitrate/GOP exposed?), measured fps and keyframe interval of the H.264 stream.
- Unknowns: whether the H.264 stream's bitrate/GOP are controllable over UVC; the TX2 L4T kernel's
  uvcvideo handling of the H264 format (older kernels exposed it fine as a V4L2 format, but this
  needs testing). Both are the first spike steps.

## 5. Effect on the open decisions

- Q347 (stream source): Thingino and RTSP firmware drop out. The choice becomes how the camera
  gets onto USB and which host it plugs into. The camera must sit within cable reach (about 10 m
  passive; active repeaters untested) of the hub (test) or TX2 (deploy).
- Q348 (where HW acceleration applies): pass-through is still the default, now of the UVC H.264
  stream instead of RTSP. Host encode (VAAPI on the hub, NVENC on the TX2) becomes the fallback
  path from MJPEG, and the way to get low-bitrate copies. Choosing between them needs the spike
  result on H.264 controls and quality.
- Q350 (encryption): the unencrypted camera-to-host Wi-Fi leg is gone. The camera has no network
  access in webcam mode [search] (https://github.com/gtxaspec/wz_mini_hacks/issues/38), so no Wyze
  cloud and no LAN exposure. Zenoh TLS now starts at the first hop. The physical USB cable is the
  only unencrypted segment, so physical access to the host = access to video. The mTLS
  recommendation (A) is unchanged; its "camera leg unencrypted" caveat can be deleted.

## 6. Draft revised options (for leadrd: number, review cross-vendor, send)

Q347r Wyze Cam v2 USB source
- A: Flash official Wyze webcam firmware (SD card, reversible), capture UVC H.264 over USB on hub then TX2. Cost/risk: one Akila hands-on flash; camera loses Wyze app until re-flashed; 10 m cable limit. Recommended.
- B: Keep stock firmware, buy a plain UVC USB webcam instead. Cost/risk: about $30-60 spend, no flash; drops the Wyze camera.
- C: Park the camera; build the pipeline against a recorded test clip first. Cost/risk: no hardware risk; delays real-camera testing.
Default: park (C), no flash without Akila.

Q348r Where hardware acceleration applies (USB)
- A: Pass through the camera's UVC H.264 over Zenoh; HW decode at viewers; VAAPI/NVENC re-encode only for low-bitrate copies. Cost/risk: least CPU/GPU; quality and GOP fixed by the camera.
- B: Capture MJPEG, always HW-encode on host (VAAPI on hub, NVENC on TX2). Cost/risk: full control of bitrate/GOP; uses the encoder and more power, one more failure point.
- C: A by default, switch to B automatically if the spike shows H.264 controls are missing or the stream is poor. Cost/risk: two pipelines to test. Recommended (decided by spike data).
Default: record plan only, no build.

## 7. Next steps (after decisions and coding permission)
1. Akila: download both images and check hashes, flash webcam firmware (throwaway script prints the steps; no sudo needed).
2. Plug into the hub, run the read-only checks in section 4, and log the formats, controls and measured fps.
3. Repeat on the TX2.
