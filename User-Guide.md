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

## 1.1. Motivation

## 1.2. System Architecture