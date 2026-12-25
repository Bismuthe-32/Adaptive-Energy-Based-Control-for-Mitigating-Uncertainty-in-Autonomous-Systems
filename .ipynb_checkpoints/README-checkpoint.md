# Adaptive-Energy-Based-Control-for-Mitigating-Uncertainty-in-Autonomous-Systems

This research focuses on the derivation of an Energy-Based control paradigm meant for improved stability and reduced travel error under dynamic uncertainty in its environment. Our research extends to autonomous machines in general, such as industrial machines, drones, as well as AVs, however we plan to focus on only investigating on autonomous vehicles. Current autonomous vehicles struggle with multiple forms of payload variations in their environments. This includes LiDAR sensor disagreement, severe instability on low-friction terrain, such as snow or rain. We propose a novel, machine-learning based, energy-based function that allows autonomous vehicles to mitigate uncertainty in its environment, achieving smoother and faster control under fluctuating changes in their environments.

We use a differential drive robot, powered by an STM32 Nucleo Microcontroller and a Raspberry pi to provide local model inference. The model is lightweight and considers the robot's current state, which includes velocity (translational and rotational), and heading, as well as distance off of travel to predict next set of movements to reach control.

We use an ablational study to uncover the effects between traditional control paradigms. This includes LQR, PID, and system identification paradigms

Our research will improve stability of utonomous vehicles under environmental strain and uncertainty, leading to considerable advancements that doesn't restrict itself to self-driving cars.
