![alt text](https://github.com/asu-trans-ai-lab/DLSim/blob/main/media/DLSIM_Data_Flow_Chart.jpeg)

# 1.Basic input
node link settings
assignment_mode = ue: (macroscopic) routing module  

routing module -> static MOE files
assignment_mode = dta: (macroscopic) routing module -> (mesoscopic) simulation module 

(macroscopic) routing module -> static MOE files as the model based estimates
(mesoscopic) simulation module -> dynamic MOE files as simulation based estimates 

**Key point: Understand the connection and recognize potential inconsistency between different resolutions **
**Needs for using internally consistent VDF such as fluid queue based VDF**

1. static_link_performance.csv, vs dynamic_link_performance.csv

# 2. Routing Module
static_link_performance is generated VDF based estimates

dynamic_link_performance is generated from the meso simulation 

travel time used in routing engine

## first stage: static VDF based estimates as initial values for travel time 
 + LR price based modifications 
  
## second stage: 
for VMS and real time information users, consider additional LR price based modifications in the second stage routing before simulation 


run iteratively through VDF for estimating travel time for the entire analysis period 
--> generate the static link_performance file, 
--> generate VDF based estimated travel time in path_flow.csv
--> generate OD-level VDF based travel time in accessibility.csv

# 3. Simulation Module 

insider simulator 
  for VMS and real time information users, consider additional simulated travel time from the queueing 

for each simulation time interval

end for

--> generates the dynamic link_performance file 
--> generate averaged simulated travel time in path_flow.csv
--> genenate the experienced path-level travel time for individual vehicles in agent.csv
--> generate the experienced link-level time sequences for individual vehicles in trajectory.csv

# 4. Scenario modeling
macroscopic process
use modified travel time in VDF based routing 

mesoscopic process
reduced time-dependent outflow capacity in the queue-based simulation

# 5. Two external components:
## 5.1 MeshAPI
Macroscopic-level data exchanges 
 link-based static signal timing data based cycle time, green time for each analysis period 
 link-based static capacity, perceived travel time for routing through LR prices and credit on entire analysis period 
 route suggestions for each OD pair for different agent types (e.g. sov, hov, trucks)

Mesoscopic-level data exchanges:  
 link-based dynamic capacity, signal timing data for each second/min
 route suggestions for each OD pair, information classes, individual vehicles

## 5.2 NeXTA
reads static and dynamic files
static MOE is displayed as text through the configuration tool, link volume and speed visualized at time = 0 
dynamic MOE is displayed through dynamic MOE dialog, link volume, speed and density, visualized at time > 0 during 24-hour horizon


