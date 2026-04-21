Understanding the underlying mechanics of AFGS1 is key to mastering film grain synthesis in FGSEditor.

## 1. Grain Size
**Grain Size** refers to the spatial dimension of synthesized grain particles. 
*   FGSEditor offers presets ranging from small "digital" noise to large "8mm" clumps. 
*   **Technical Detail**: Larger grain sizes are achieved by scaling the Auto-Regressive (AR) coefficients. As grain size increases, higher AR shifts are often required to maintain stability.

## 2. Photon Noise Model
The Photon Noise Model is based on the official **SVT-AV1-HDR** implementation with added enhancements.
*   **Functionality**: Simulates realistic camera sensor noise based on physics, eliminating the need for manual curve drawing.
*   **Parameters**: Adjust **ISO strength**, **Sensor Format** (e.g., 8mm, 16mm, 35mm, IMAX), and **Transfer Functions** (SDR, HDR/PQ, HLG). 
*   **Synergy**: This feature can be combined with **Grain Size** to create highly realistic grain patterns that match specific film stocks or camera sensors.

## 3. Grain Seeds
The **Seed** is the starting point for the random grain pattern generator. 
*   **Carefully Chosen**: FGSEditor utilizes a pool of carefully selected seeds (including the Netflix seeds archive). This ensures randomness and avoids repeating patterns found in unintended seed values.
*   **Consistency**: A specific seed paired with identical parameters will always produce a deterministic, reproducible grain pattern. This is essential for matching grain across split encodes or scene transitions.