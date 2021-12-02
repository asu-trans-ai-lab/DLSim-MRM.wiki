# DLSIM Users Guide

Working Document Version 1.0

Please feel free to send any questions, feedback, and corrections to Dr. Cafer Avci (cafer.avci@aalto.fi) or Dr. Xuesong (Simon) Zhou (xzhou74@asu.edu) by adding comments in this document.

Permission is granted to copy, distribute and/or modify this document under the terms of the GNU Free Documentation License, Version 1.3 or any later version published by the Free Software Foundation; with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A copy of the license is included in http://www.gnu.org/licenses/fdl.htmlwww.gnu.org/licenses/fdl.html

## Table of Contents

[DLSIM Users Guide](https://github.com/asu-trans-ai-lab/DLSim/wiki/User-Guide)

[1. Introduction 1](#Introduction)

[1.1. Motivation 2](#11-Motivation)

[1.2 System Architecture 4](#12-System-Architecture)

[1.3. 5 steps of performing traffic analysis using CSV files 6](#13-5-steps-of-performing-traffic-analysis-using-CSV-files)

[2. Getting Started from NeXTA graphical user interface and running DLSIM 7](#2-Getting-Started-from-NeXTA-graphical-user-interface-and-running-DLSIM)

[Step 1: Download and locate the project folder, check CSV network files 7](#Step-1-Download-and-locate-the-project-folder-check-CSV-network-files)

[Step 2: Visualize and validate network in NeXTA using shortest path finding 8](#Step-2-Visualize-and-validate-network-in-NeXTA-using-shortest-path-finding)

[Step 3. Run DLSIM as a Windows console application from File Explorer 10](#Step-3-Run-DLSIM-as-a-Windows-console-application-from-File-Explorer)

[3. Toy Examples for Computing Static User Equilibrium 11](#3-Toy-Examples-for-Computing-Static-User-Equilibrium)

[3.1 Two-corridor example 11](#31-Two-corridor-example)

[3.2 Detailed data structure description 12](#32-Detailed-data-structure-description)

[4. Detailed data structure descriptions 15](#4-Detailed-data-structure-descriptions)

[4.1 Input for network data 15](#41-Input-for-network-data)

[4.2 Input for demand data 17](#42-Input-for-demand-data)

[4.3 Assignment and simulation configuration file 17](#43-Assignment-and-simulation-configuration-file)

[4.4 Input for signal timing and service layer 19](#44-Input-for-signal-timing-and-service-layer)

[4.5 Output file 19](#45-Output-file)

[Appendix: From mathematical modeling to network-based assignment and simulation 21](#Appendix-From-mathematical-modeling-to-network-based-assignment-and-simulation)


## Introduction

Motivated by a wide range of transportation network analysis needs, static traffic assignment (STA) and dynamic traffic assignment (DTA) models have been increasingly recognized as a set of important tools for assessing operational performances of those applications at different spatial resolutions (e.g., network, corridor and individual segment levels) and across various analysis temporal regimes (e.g., peak hours, entire day and second-by-second). The mathematical modeling and related volume-delay functions are described in Appendix.

The advances of STA and DTA are built upon the capabilities of integrated flow assignment and simulation models in describing the formation, propagation, and dissipation of traffic congestion in a transportation network.

1. **Bridging the gap from macroscopic static assignment to mesoscopic dynamic assignment**

   Planning practitioners have recognized the full potential of DTA modeling methodologies that describe the propagation and dissipation of system congestion with time-dependent trip demands in a transportation network. In April 2009, the TRB Network Modeling Committee conducted a DTA user survey through the FHWA TMIP mail list, which identified the following top 5 technical barriers:

* DTA requires more data than are available or accessible to most users (47%)

* Setting up a DTA model consumed inordinate resource (44%)

* Cost/benefit of implementation is unclear (45%)

* DTA tools take too long to run (35%)

* The underlying modeling approaches are not transparent (35%)

The development goal of DTALite aims to provide an integrated open-source package for strategic traffic analysis that includes both static traffic assignment and dynamic traffic simulation to reflect the impact of road capacity constraints. The underlying volume-delay models include BPR functions and its extension of BPR-X. Three traffic stream models, namely, point queue model, spatial queue model and simplified kinematic wave models, are embedded in the mesoscopic simulator to describe queueing behavior at bottlenecks with tight capacity constraints.

1. **Adopting open network standard of GMNS**
   
   General Travel Network Format Specification is a product of Zephyr Foundation, which aims to advance the 
    field through flexible and efficient support, education, guidance, encouragement, and incubation. Further  
    details can be found in 
   
   https://zephyrtransport.org/projects/2-network-standard-and-tools/

2. **Integrated graphic user interface and analysis package**

   NeXTA (Network eXplorer for Traffic Analysis) is another open-source graphic user interface (GUI) for transportation network analysis, while the lower-case “e” stands for education with broader impacts. With both open-source traffic assignment/simulation engine (as a simple Windows console application) and graphic user interface, the software suite of DTALite + NeXTA aims to

* provide an open-source code base to enable transportation researchers and software developers to expand its range of Strategic Traffic Assignment capabilities to various traffic management analysis applications.

* present results to other users by visualizing traffic flow dynamics and traveler route choice behavior in an integrated 2D environment.

* provide a free education tool for students to understand the complex decision-making process in transportation planning and optimization processes.

1. parallel computing on shared memory multi-core computer

   Emerging multi-core computer processor techniques are offering unprecedented available parallel computing power, on most of laptops and desktops currently available in the market. To exploit this paradigm change in computing, we will require a new software architecture and algorithm design so as to facilitate the most efficient use of emergent parallel hardware.

2. Integrated signal timing optimization (to be added)

3. Integrated OD demand estimation through path flow estimator (to be added)

   The latest software release can be downloaded at our Github website. The source code can be downloaded at https://github.com/asu-trans-ai-lab/DLSIM. Table 1 illustrates the contents of different folders at Github https://github.com/asu-trans-ai-lab/DLSIM.

Table 1. contents of folders at Github.

## 1.1. Motivation

## 1.2. System Architecture