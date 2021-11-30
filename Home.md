# Welcome to the DLSim wiki!
Dynamic traffic assignment is an increasingly concerned tool for traffic analysis and evaluation. Its implementation attracts practitioners’ great interest meanwhile facing several big challenges. This document is aimed at providing the procedure of applying DTA method into practical projects with approaches for those challenges. The specific tools are DLSim (Deep Learning Based Traffic Simulation) and NeXTA (a visualization tool). 

# 1. Introduction to Dynamic Traffic Assignment Model
The process of dynamic traffic assignment program can be described according to the following Figure 1.
The basic data input for a dynamic network loading program (f) includes time-dependent origin-destination demand (a) and the traffic network (b) with road capacity constraints on links and nodes. However, it is a challenge to obtain accurate dynamic demand and real-world network data required for practical application.
Through calculating the dynamic travel time (c) of all links (free-flow travel time is used at first iteration), the route choice model (d) embeds a standard time-dependent least-cost path algorithm (e) to generate paths for all agents. The combination between least cost and the behavior of traveler’s choice is also still one challenging issue.
The core dynamic network loading program (f) loads previously generated agents on the traffic network for the entire planning horizon, which produces link-based traffic states (h) that describes time-varying traffic states at the link level using traffic flow model (g) and updates the dynamic travel time database (c). 
At the following step within an iterative assignment process, the route choice module (d) will again re-compute the route selection for each agent using updated travel times (c), for another iteration of dynamic network loading (f), until the model is converged or reaches the maximum number of iterations. 

#  High-level introduction
## Data files 
### Input file
Data files
node.csv
link.csv
demand and setings.csv
video about the use of QGIS for visualizing network file Rachel's video link.
### output
link_performance.csv 

TD_link_performance.csv

path.csv

agent.csv

trajectory.csv

#  Visualization of NeXTA



***

***
