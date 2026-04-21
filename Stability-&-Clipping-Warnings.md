FGSEditor performs real-time validation of your parameters to prevent digital artifacts. Understanding these alerts is critical to producing high-quality grain.

*Visual examples of the clipping and stability warnings.*

> [!WARNING]
> Ignoring these alerts can lead to unstable grain patterns or loss of detail.

## 1. Grain Clipping ("Unsafe Preset")
Represented by **red markers** on the plotter labeled **"⚠ clips"**. 
*   **What it means**: The mathematical combination of your scaling curve, strength, and AR coefficients is so strong that the resulting grain values would move outside the legal video range (16–235 for limited range content).
*   **Effect**: The grain will "flatline" at the black or white points, losing its natural texture and creating "crushed" or "blown-out" patches in the noise itself.
*   **Consideration**: While sometimes used intentionally for extreme stylistic effects, clipping generally indicates that the grain is too aggressive.

## 2. AR Filter Stability ("AR Shift Warning")
Indicated by a **bright red** `ar_coeff_shift` box in the Sidebar.
*   **What it means**: Your Auto-Regressive coefficients are too high relative to the `ar_coeff_shift` value. Mathematically, the sum of your coefficients divided by $2^{shift}$ must be less than 1.0. 
*   **Effect**: If the sum exceeds this limit, the grain generator becomes unstable. Instead of natural noise, you will see repeating patterns, geometric artifacts, or purely "static" vertical/horizontal blocks.
*   **How to Fix**: Increase the `ar_coeff_shift` value or decrease the individual `cX` coefficients until the red warning disappears.

## 3. Chroma Grain & Linking
*   **Avoid Chroma Noise/Grain**: Generally, it is best to avoid chroma noise (`sCb`/`sCr`) unless required for a specific artistic look. In most cases, especially for **Animated Content**, chroma noise should be avoided as it can introduce unnatural color variations.
*   **Chroma Linking**: if you do use chroma grain, enable the `chroma_from_luma` flag to ensure grain intensity follows luminance changes naturally.