To use FGSEditor effectively, ensures you have the following components set up on your system.

## FFmpeg / FFprobe
*   **Purpose**: Used exclusively to probe video metadata (resolution, frame rate, and color space).
*   **Requirement**: You must have `ffmpeg` and `ffprobe` installed and available in your system **PATH**.

> [!IMPORTANT]
> These components are **not distributed** with FGSEditor and must be installed independently from [ffmpeg.org](https://ffmpeg.org).

## grav1synth
*   **Purpose**: A dedicated CLI tool for injecting, extracting, and applying FGS data to AV1 bitstreams.
*   **Distribution**: 
    *   **Windows**: A pre-compiled binary is included with the FGSEditor package.
    *   **Linux/macOS**: Users must provide their own `grav1synth` binary and ensure it is accessible via the system PATH.