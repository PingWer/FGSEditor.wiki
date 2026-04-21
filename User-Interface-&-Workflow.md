This page provides a detailed overview of the FGSEditor workspace and how to integrate it into your video encoding pipeline.

*Overview of the FGSEditor main workspace.*

## The Static Editor (Single Event)
The primary interface is designed for surgical modification of a single FGS event, providing three main control areas:

### 1. Interactive Plotter
A graphical environment where you can click and drag points to define scaling curves (`sY`, `sCb`, `sCr`). This determines the grain intensity distribution across different luminance and chrominance levels.

### 2. Sidebar Controls
A comprehensive panel for adjusting global parameters, including:
*   **AR Coefficients**: Control the spatial correlation and "clumping" of the grain.
*   **Scaling Shifts**: Determine the overall intensity multiplier.
*   **Presets**: Quickly select carefully curated grain profiles.

### 3. Grain Preview
A real-time plot at the bottom of the interface rendering the grain based on the AFGS1 specification.

> [!NOTE]
> **Mathematical vs. Psychovisual Strength**: The preview displays the exact variance injected into the pixels. Due to "Luma Masking," the same grain strength often appears vibrant in mid-tones but becomes less perceptible in very dark or very bright areas.

---

## The Dynamic Timeline (Multi-Event)
For projects requiring temporal grain changes, the Timeline Editor allows you to manage multiple FGS events:
*   **Event Tracking**: Visualize every grain change across the video's duration.
*   **Temporal Precision**: Modify start and end times for specific segments using Frames, Seconds, or Timecodes.

---

## Video Integration
*   **Open Video**: Drag and drop an MKV or IVF file. FGSEditor will use `grav1synth` to extract existing FGS metadata.
*   **Save & Apply**: Generates a **new output file** with your updated grain parameters applied via `grav1synth`, leaving your source file untouched.