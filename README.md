# seus-body-ripples-patcher
Lightweight Fabric mod that automatically patches SEUS Renewed with PTGI-style body-reactive water ripples and live in-game sliders.

disclamer! not afflated with seus/seus Ether


SEUS Renewed Body Ripples Patcher

A lightweight, version-independent Fabric client mod that automatically patches SEUS Renewed with SEUS PTGI HRR 2.1 Reforged-style body-reactive water ripples—without the heavy path-tracing FPS cost or native C++ physics libraries.

Features

• True Reflection & Refraction Warping: Modifies waterNormal.xyz directly inside gbuffers_water.fsh before sky reflections, sun specular glints, and underwater refraction are calculated.
• Body Movement Detection: Reacts to your player's movement (cameraPosition vs previousCameraPosition) and fades out cleanly when flying above water.
• Live In-Game Sliders: Adds Body Ripple Strength, Body Ripple Radius, Body Ripple Speed, and Body Ripple Wave Count directly to the top of SEUS Renewed's Shader Pack Settings.
• Cross-Version & Cross-Platform: Pure Java Fabric mod with zero Minecraft class dependencies—works on Minecraft 1.20 through 26.3+ across Windows, macOS (Apple Silicon), and Linux (x86_64 & ARM64).
• Copyright Safe: Contains zero SEUS shader files; safely generates a patched copy (SEUS-Renewed-BodyRipples.zip) from your own local SEUS-Renewed-v1.0.1.zip on startup.

Installation

1. Install Fabric Loader and Iris Shaders for your Minecraft version.
2. Download seus-body-ripples-patcher-1.0.0.jar from the Releases tab and place it in your mods/ folder.
3. Place your original SEUS-Renewed-v1.0.1.zip in your shaderpacks/ folder.
4. Launch Minecraft—the mod will automatically generate SEUS-Renewed-BodyRipples.zip and select it in Iris.

Credits

• Original SEUS Renewed shaderpack by Sonic Ether.
• Ripple style inspired by SEUS PTGI HRR 2.1 Reforged.
