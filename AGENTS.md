# Agent rules: citadel-surveillance

- Owner profile: `embedded`. Status ONBOARDING: no builds, installs, downloads, firmware flashing or camera/Jetson changes until the design is agreed and Akila grants coding permission.
- Never commit video, recordings, keys or certificates. TLS keys live in chmod 600 files outside git.
- Never expose a stream beyond the Tailnet. No tailscale funnel, no port forwards.
- Hands-on steps (flashing the camera, Jetson setup, sudo) are Akila's, as throwaway scripts in /mnt/data/scratch/handoffs/.
- Heavy jobs on compute-hub go through `hub-slot run`. Hub GPU is AMD (VAAPI), not CUDA.
- Commit as di55olve88 <di55olve88@users.noreply.github.com>.
