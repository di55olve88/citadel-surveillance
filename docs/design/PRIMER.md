# Design primer: citadel-surveillance (draft, Dec 29 2026)

Status: onboarding. This explains the proposed design. It is not approved. Q347 to Q350 are still open, with defaults at Wed Dec 30, 6:00 PM PST.

## The big picture
The system has four parts in a line: the camera, a host computer, a secure messaging layer, and the viewers.

The camera is the Wyze Cam v2. Inside it is a small chip that already compresses video in hardware, at up to full HD and fifteen frames a second. The camera's factory software won't hand that video to anything but Wyze's cloud. So the plan is to load an open replacement firmware called Thingino. The camera then serves a normal local video stream on the home network, with no cloud involved.

The host is the hub for testing and the Jetson TX2 for the final version. It pulls the stream from the camera and hands it to the messaging layer.

The messaging layer is Zenoh. It is a publish-and-subscribe system: the host publishes video under a name, and any approved viewer subscribes to that name. Zenoh carries the data over QUIC, a modern transport that has encryption built in and recovers well on unreliable links such as Wi-Fi.

## Where hardware acceleration fits
The camera has already done the hardest part, the compression. So the first version doesn't decompress and recompress anything. It passes the camera's compressed video straight through, which keeps delay and processor load low.

Graphics hardware comes in at two places. Viewers use their own hardware to decompress video for display. The host can also make a smaller, lower-quality copy for slow links. On the hub that uses the graphics card. On the Jetson it uses NVIDIA's dedicated video engines.

A later stage could put the Jetson's graphics processor to work on analysis, such as spotting motion or people. That would need its own design.

## Security
Every Zenoh link is encrypted. The proposal goes further: each device gets its own certificate from our own private authority. That way the host and viewers prove who they are to each other, and access rules decide who may publish and who may watch.

One honest gap: the short hop from the camera to the host is plain, unencrypted video on the home network. That hop is protected only by the camera's password and by network rules that limit which machines can reach the camera.

## Why Rust
The Jetson TX2's last supported software is old: Ubuntu 18.04 with an old Python. Current Zenoh for Python won't run there. Zenoh itself is written in Rust, and Rust programs can be built for both the hub and the Jetson from one codebase. So Rust, together with the GStreamer video framework, is the proposed language.

The catch is that the Jetson's GStreamer is an older version. The code has to stick to features that version supports.

## The planned stages
1. Get a stream off the camera.
2. Run the full pipeline on the hub and watch it from another device.
3. Measure delay, load and reliability.
4. Move the same software to the Jetson.
5. Harden it: certificates, unattended running and monitoring.

Nothing gets built or flashed until you approve the design.
