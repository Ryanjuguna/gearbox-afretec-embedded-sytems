Project Sentinel: Low-Cost Passive Radar for Coastal & Wildlife Security
Project Sentinel leverages Passive Coherent Location (PCL) and Embedded Machine Learning (TinyML) to provide 24/7 surveillance for the Kenyan Blue Economy and Wildlife Conservation sectors. By "recycling" ambient radio signals (DVB-T2/Starlink), we detect objects without transmitting, making the system low-power, covert, and cost-effective.

**The Mission (Impact Thesis)**
Kenya faces significant economic and ecological threats that Project Sentinel aims to mitigate:

Blue Economy Security: Combatting Illegal, Unreported, and Unregulated (IUU) fishing, which costs Kenya approximately Sh45 billion ($300M) annually (as of Feb 2026).

Wildlife Protection (Sky Fence): Detecting the micro-Doppler signatures of poaching drones in national parks to protect endangered species, aligned with the KWS Strategic Plan 2024–2028.

Dual-Use Utility: A single, invisible "radio dome" that protects both marine resources and critical terrestrial infrastructure.

**Technical Architecture (The 80/20 Rule)**
This project repurposes the signal processing core from "Project Aegis" for terrestrial deployment on Microcontrollers (RP2040/ESP32) as part of the Afretec/Gearbox training.

**1. The Signal Engine (DSP)**
We use existing emitters as "Illuminators of Opportunity" (IoO):

Forward Scatter Detection: Identifying the "radio shadow" created when a ship passes between a signal source and our receiver.

Fast Fourier Transform (FFT): Implemented using optimized libraries like CMSIS-DSP or ESP-DSP to convert raw IQ data into frequency-domain visibility.

**2. The Intelligence Layer (TinyML)**
Micro-Doppler Analysis: Using Short-Time Fourier Transforms (STFT) to generate spectrograms. This allows us to distinguish between the periodic wingbeats of a bird and the high-frequency "flicker" of a drone's motors (achieving up to 96% accuracy in recent benchmarks).

Clutter Suppression: Custom algorithms designed to filter out "Sea Clutter" (waves) and local interference to reveal "Dark Vessels" with no AIS transponders.

**Gearbox/Afretec Implementation Roadmap**
Phase 1 (Sensing): Interface RTL-SDR / KrakenSDR with a microcontroller via SPI/I2C for low-rate data sampling.

Phase 2 (Processing): Port the Cross-Ambiguity Function (CAF) logic to C++ for real-time Range-Doppler mapping.

Phase 3 (Intelligence): Deploy a compressed TensorFlow Lite model on the edge node for target classification.

Phase 4 (Power): Design a solar-powered enclosure for remote field deployment in National Parks or Coastal sites.

**Key Sources & Technical References**
IGAD Report (2026): "Regional Monitoring, Control and Surveillance Systems to Combat IUU Fishing."

KWS Strategic Plan 2024–2028: Focus on Conservation Technology & Innovation.

Research Paper (2025): "Intelligent Detection of Low–Slow–Small Targets Based on Passive Radar" (MDPI).

Aegis Carry-Over: Passive Coherent Location (PCL) Geometric Foundations.
