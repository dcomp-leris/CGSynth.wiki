# Troubleshooting and FAQ

## Common Issues

- FFmpeg not in PATH
  - Install FFmpeg and ensure it is on your PATH.

- OpenCV lacks GStreamer
  - Rebuild OpenCV with `-D WITH_GSTREAMER=ON`. See [[Build Guide: OpenCV with GStreamer]].

- VMAF filters missing in ffmpeg
  - Build/install `libvmaf`, then rebuild FFmpeg with `--enable-libvmaf`. See [[Build Guide: FFmpeg with VMAF]].

- PCAP decode artifacts
  - Check RTP ordering, payload type, packet loss. Validate in Wireshark.

- Python dependency conflicts
  - Use separate venvs (e.g., 3.8 for generation, 3.12.2 for metrics).

- Frame mismatch during metrics
  - Verify synchronization, frame counts, and dimensions.

- `import gi` fails (`ModuleNotFoundError: No module named 'gi'`)
  - On Ubuntu 22.04, `gi` (PyGObject) comes from system packages, not pip.
  - Install GI dependencies:
    - `sudo apt install -y python3-gi python3-gi-cairo gir1.2-gtk-3.0 gir1.2-gdkpixbuf-2.0 libcairo2-dev libgirepository1.0-dev gobject-introspection`
  - Create the CGReplay venv with system site packages (Python ≥ 3.10), e.g.:
    - `python3.10 -m venv --system-site-packages ~/venvs/cgsynth`
    - `source ~/venvs/cgsynth/bin/activate`
  - Verify:
    - `python -c 'import gi; print("GI works")'`

- OpenCV fails to import with errors like `_ARRAY_API not found` or `numpy.core.multiarray failed to import`
  - This usually indicates a NumPy ABI mismatch (OpenCV built against NumPy 1.x but the venv uses NumPy 2.x).
  - Ensure the venv has `numpy<2` (e.g., `pip install 'numpy<2'`) before building OpenCV.
  - Rebuild/install OpenCV targeting the same Python/venv and NumPy version.

- GStreamer error: `gst_parse_error: no element "x264enc"`
  - The H.264 encoder plugin (`x264enc`) is missing.
  - Install GStreamer encoder/extra plugins:
    - `sudo apt install gstreamer1.0-plugins-ugly gstreamer1.0-plugins-bad gstreamer1.0-libav`
  - Verify with `gst-inspect-1.0 x264enc`.

- QR/barcode decoding fails with zbar-related errors
  - Install `libzbar` system libraries:
    - `sudo apt install libzbar0 libzbar-dev`

## CGReplay specific
- Ensure a `server/<Game>/` folder exists when `config.yaml` sets `Running:game` to that name.
- The game folder must contain frames in sequential order.
- Create `logs` folders in both `player/` and `server/` directories.

## VMAF/FFmpeg build errors
- Missing tools (e.g., `nasm`, `meson`, `ninja`): install via apt.
- If Meson/Ninja build fails for libvmaf, set up a Python venv and rerun Meson as per error hints.
- Run `sudo ldconfig` after installing libraries.
