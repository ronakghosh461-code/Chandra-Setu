🌕 Project Chandra Setu (Selene Architecture V2.5)

A fully integrated, self-sustaining 3D lunar outpost designed around the ISRO Chandra Vihan precursor lander.

Chandra Setu (Lunar Bridge) is an interactive WebGL simulation of a next-generation lunar base. Built using Three.js, this project visualizes a scalable architecture that bridges the gap between initial robotic landings and a permanent human presence on the Moon's South Pole.

📑 Table of Contents

About The Project

Interactive 3D Features

Core Architectural Modules

How to Run (Local Deployment)

Simulation Controls

Evaluation Criteria Addressed

Technologies Used

🚀 About The Project

Chandra Setu is not just a static 3D model; it is a live, real-time simulation featuring dynamic lighting, active pipeline telemetry, and an autonomous AI rover.

The architecture strictly adheres to realistic lunar environmental constraints, focusing on In-Situ Resource Utilization (ISRU), radiation shielding, and sustainable food/power generation, all monitored via an on-screen HUD (Heads-Up Display).

⚙️ Interactive 3D Features

Real-Time HUD Telemetry: Live tracking of ECLSS (Environmental Control and Life Support Systems), pipeline flow, and structural integrity.

Dynamic Resource Pipelines: Visual particle flows map the transfer of Processed H2O/O2, LED Bio-Nutrients, High-Voltage Power, Waste Heat, and Regolith Slurry between modules.

AI Rover State Machine: The "Thermal Miner" rover operates completely autonomously using a coded state machine (TRANSIT ➡️ EXCAVATING ➡️ MICROWAVE BAKING ➡️ TRANSPORTING ➡️ OFFLOADING).

Dynamic Lighting & Physics: Features a stark, accurate lunar lighting model, including deep space shadows, a tracking primary sun, and Earth-shine bounce lighting.

🏗️ Core Architectural Modules

The base is built upon a primary octagonal foundation pad, expanding outward to fulfill all mandatory survival criteria:

Chandra Vihan Precursor Base: The central anchor of the base, featuring deployable circular fan solar arrays and a bio-core.

Habitat Regolith Shield: Encased in a massive 3.2m thick regolith shield reinforced by an Icosahedron lattice. Features a Suitport Airlock System to prevent abrasive lunar dust from entering the sterile habitat.

Thermal ISRU Extractor: A dedicated plant that bakes raw regolith using high-heat kiln bands to extract trapped volatiles (Water and Oxygen).

Opaque Bio-Module: Rejects risky transparent greenhouses in favor of a heavily insulated, opaque cylinder utilizing optimized purple/pink LED-driven hydroponics.

Energy & Waste Heat Grid: Tracks the sun with dedicated solar arrays while towering vertical thermal radiators reject dangerous vacuum waste heat into space.

Deep Space Comm Array: A 20m dynamic truss mast that physically tracks Earth's position in the sky to maintain high-bandwidth telemetry.

💻 How to Run (Local Deployment)

Because the simulator is built with vanilla HTML, CSS, and JavaScript (using a CDN for Three.js), there are no complex build steps, npm installs, or server setups required.

Clone the repository:

git clone https://github.com/ronakghosh461-code/Chandra-Setu.git


Navigate to the project directory:

cd Chandra-Setu


Open the Simulator:
Simply double-click the lunar_architecture_simulator.html file to open it in your preferred modern web browser (Chrome, Edge, Firefox, or Safari recommended).

🎮 Simulation Controls

Interact with the WebGL canvas using your mouse:

Rotate Camera: Left Click + Drag

Pan Camera: Right Click + Drag

Zoom: Scroll Wheel

(Note: On-screen HUD labels will dynamically track with 3D elements in the world space as you move the camera).

🎯 Evaluation Criteria Addressed

This architecture was designed to fulfill specific hackathon/project constraints:

✅ Mandatory Areas: Addressed Energy (Solar Arrays), Water & Oxygen (ISRU), Food (LED Bio-Module), Communication (Earth-tracking array), and Waste Management (Thermal Radiators).

✅ Scientific Feasibility: Utilizes scientifically backed concepts like Suitports (for dust mitigation), Microwave Regolith Baking, and Opaque Hydroponics (radiation avoidance).

✅ Design Format: Delivered as a fully coded, interactive digital 3D model.

✅ Originality: A unique, modular expansion built around a specific ISRO-inspired precursor lander.

🛠️ Technologies Used

HTML5 / CSS3: For the UI HUD overlays, custom fonts (Chakra Petch), and styling.

JavaScript (ES6): Core logic, AI rover state machine, and animation loops.

Three.js (r128): The WebGL 3D library used to render geometries, materials, particle pipelines, and lighting.

OrbitControls.js: For smooth, physics-based camera interaction.

Project developed for Lunar Architecture challenges. The bridge to the lunar future.
