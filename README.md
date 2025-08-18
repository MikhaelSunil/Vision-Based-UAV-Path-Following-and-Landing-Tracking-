# Vision-Based UAV Path Following and Landing Tracking

This project implements an **autonomous flight control system** for the **Parrot Mambo drone** using **MATLAB and Simulink**.  
The drone is capable of **tracking a line, predicting turns, correcting yaw, and performing autonomous landing** based on visual markers.


##  Features

- **Line Tracking**  
  The drone follows a predefined line on the ground using real-time image processing.

- **Turn Prediction & Yaw Correction**  
  Predicts upcoming turns from the line trajectory and adjusts yaw to maintain smooth navigation.

- **Dynamic Adaptation**  
  Responds to sudden changes in direction such as sharp turns or intersections.

- **Autonomous Landing**  
  Detects a special landing marker on the ground and executes an automated descent and safe landing sequence.

- **MATLAB + Simulink Integration**  
  MATLAB handles image processing and decision-making, while Simulink manages control, simulation, and deployment.

- **Deployable on Parrot Mambo Drone**  
  Compatible with the Parrot Mambo using MATLAB’s official support package.

---

##  Technology Stack

- **MATLAB** – Image processing & flight control logic  
- **Simulink** – Model-based control design & simulation  
- **Parrot Mambo Support Package** – Deployment & communication with the drone  

---

## 📂 Project Structure
│  
├── controller/           
├── libraries/           
├── linearAirframe/       
├── mainModels/         
├── nonlinearAirframe/    
├── resources/   ← *(Add screenshots, demo images, or GIFs here)*            
├── support/           
├── tasks/                
├── tests/                
├── utilities/  
├── work/                 
│  
├── MinidroneCompetition.prj    
├── waypoints2.csv            
└── README.md              



![Drone Simulation](assets/sim_img.png)
![Drone Simulation_video](assets/sim_vid.gif)


📹 [Watch Simulation Video](https://youtu.be/eX6ALJ665qU)


