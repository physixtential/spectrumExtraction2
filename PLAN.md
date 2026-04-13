# Houdini Ocean Spectrum Extraction Plugin
**Method Chosen:** Analysis-by-Synthesis via Iterative Optimization (The "Digital Twin" Approach)

## 1. Overview
This method uses an optimization loop treating Houdini as a forward renderer. Starting with an estimated 3D camera position and a default Houdini Ocean Spectrum, we project the simulated 3D ocean onto a 2D plane matching the camera. An optimization algorithm (Gradient Descent or Genetic Algorithm) iteratively tweaks the Ocean Spectrum parameters (Wind Speed, Direction, Directional Bias, Chop, Phase/Seed) and Camera Transform (Height, Pitch) to minimize pixel-space error between the simulated 2D projection and the actual video plate.

### Why this is the best option for Production VFX:
1. **Guaranteed Native Compatibility:** Directly yields native Houdini parameter values (Wind, Fetch, Seed) which can be simulated against and art-directed.
2. **Solves the "Low Angle" Problem:** Analysis-by-Synthesis handles occlusion and perspective compression naturally, whereas pixel/depth-map based methods fail on low angles.
3. **Perfect Camera-to-Surface Lock:** Because the camera parameters and wave phase/seed are optimized simultaneously against the same error metric, the camera position is perfectly locked to the wave data.
4. **Art Directability:** Yields native nodes which can easily be tweaked by VFX artists after extraction.

---

## 2. Required Data & Inputs
To prevent the algorithm from getting stuck in "local minima", we must constrain the search space. 

### A. Hard Camera & Optical Data (Non-Negotiables)
* **Precise Focal Length (mm)**
* **Sensor Size / Film Gate (mm)**
* **Lens Distortion Model** (Plate must be undistorted, or distortion applied to Houdini render)
* **Framerate (FPS)** (Crucial for gravity and phase speed)

### B. Spatial Priors (Camera Transform Limits)
* **2D Horizon Line / Vanishing Point:** Calculates and locks Camera Pitch and Camera Roll.
* **Estimated Camera Height (Min/Max Bounds)**
* **Camera Tracking State:** Static, Nodal, or Translating (Requires imported track).

### C. Image Processing Data (Cost Function Targets)
* **Exclusion Masks (Garbage Mattes):** Rotoscope masking out anything that isn't water.
* **Optical Flow Maps:** Represents vector motion of the water frame-to-frame.
* **High-Contrast Feature Maps:** Specular Highlights (sun glints) and Foam/Whitewater to track wave crests.

### D. Ocean Parameter Priors (Initial Guesses)
* **Approximate Wind Direction (Degrees)**
* **Estimated Wave Amplitude / Sea State**
* **Spectrum Type Selection** (Deep water vs. Shallow)

---

## 3. Houdini UI and User Workflows
The extraction tool will be built as a single Houdini Digital Asset (HDA) with custom Python Viewer States and embedded COPs.

### A. Plate Setup
The HDA takes the path to the video sequence and pipes it directly into the `Background Image` parameter of an internal Camera. The user views the sequence correctly scaled through the HDA's camera viewport.

### B. Horizon Line Tool (Python Viewer State)
* **UI:** A `[ Draw Horizon Line ]` button.
* **Interaction:** Clicking activates a custom Python Viewer State. The user clicks the left and right sides of the horizon in the plate.
* **Under the Hood:** Python reads the 2D screen coordinates and mathematically calculates the exact 3D Camera Pitch and Roll based on the focal length and sensor size.

### C. Garbage Mattes (Masking)
* **Method 1 (COPs Roto Workflow):** Clicking `[ Create Roto Matte ]` generates an internal COP network and opens a Composite View. The user draws and keyframes 2D splines over non-water elements.
* **Method 2 (3D Frustum Painting):** Clicking `[ Paint Garbage Matte ]` generates a camera-parented Grid projecting the plate. The user paints an attribute mask natively in the 3D viewport over obstacles.

---

## 4. Development & Testing Strategy
We will utilize `hython` (Houdini's headless Python executable) to rapidly iterate and automate the core logic before moving to the GUI.

### Phase 1: Core Logic & Headless Automation (Autonomous)
1. **Math Validation:** Pure Python tests using `numpy`/`scipy` to validate camera projection and horizon math.
2. **Node Graph Generation:** Headless `hython` scripts to build the HDA, initialize nodes, and wire the logic.
3. **The Optimization Loop:** Generating a "Synthetic Ground Truth" (a rendered frame of a known Ocean Spectrum) and ensuring our optimizer can perfectly reconstruct the parameters headlessly.

### Phase 2: UI & Viewer States (Requires GUI validation)
1. **Milestone 1:** Test the basic HDA instantiation and camera background image setup.
2. **Milestone 2:** Validate the Python Viewer State for the Horizon Line drawing and COP network generation.
3. **Milestone 3:** Perform a full manual extraction on a test plate and visually evaluate the resulting 3D Ocean overlay.