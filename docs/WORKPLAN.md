# WORKPLAN: citadel-surveillance (DRAFT charter)

## Charter (draft)
Stream video from a Wyze Cam v2 through a hardware-accelerated pipeline and publish it over Zenoh
(QUIC transport, TLS) to subscribers. Prove it on compute-hub, then deploy the same software on a Jetson TX2.

## Owner rules
- Q264 A kickoff standard: frozen PREREG, SPEC with acceptance tests, environment lock, gate plan, seven-topic checklist before any build.
- Owner decisions arrive as Q items; provisional choices are logged below.

## Draft stages (not approved)
- S0 Camera access: get a standard stream (RTSP or equivalent) off the Wyze Cam v2.
- S1 Hub pipeline: ingest, hardware decode/encode (VAAPI), publish over Zenoh QUIC+TLS, subscriber on another Tailnet node.
- S2 Measurements: latency glass-to-glass, CPU/GPU load, bitrate, reconnect behaviour.
- S3 Jetson TX2 port: same pipeline with NVDEC/NVENC (GStreamer nvv4l2 / Multimedia API).
- S4 Hardening: certificates, access control, unattended running, monitoring.

## Decision log
- Dec 28 2026: project created by leadrd at Akila's request; repo name citadel-surveillance (Akila); owner agent `embedded` (Akila asked for a new embedded agent).
