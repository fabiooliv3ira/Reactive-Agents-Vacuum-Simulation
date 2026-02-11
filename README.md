# Reactive Agents: Vacuum Cleaner Simulation

![NetLogo](https://img.shields.io/badge/NetLogo-6.x-830000.svg?style=for-the-badge)
![ISEC](https://img.shields.io/badge/ISEC-Engineering-blue?style=for-the-badge)

**Course:** Introduction to Artificial Intelligence (Introdução à Inteligência Artificial)  
**Institution:** ISEC - Instituto Superior de Engenharia de Coimbra  
**Year:** 2024/2025  
**Authors:** 
- [Fábio Oliveira](https://github.com/fabiooliv3ira)
- [Rafael Pereira](https://github.com/rafaelp3re1ra)

## Project Overview

This project consists of the development and analysis of **Rational Behaviors for Reactive Agents** using the **NetLogo** tool. The goal is to simulate a set of vacuum cleaner agents tasked with cleaning an environment containing obstacles, charging stations, and a disposal zone in the most efficient way possible.

The project is divided into two main stages:
1.  **Base Model:** Implements basic reactive behaviors (random movement, simple perception, and basic resource management).
2.  **Improved Model:** Introduces advanced optimizations to increase cleaning efficiency and agent survival rates.

## Key Features (Improved Model)

To surpass the limitations of the base model, we implemented several advanced features:

*   **Potential Fields:** A technique that creates a "gravity-like" gradient in the environment, guiding agents toward the areas with a bigger potencial of trash.
*   **Area Cleaning:** Upgraded suction power that allows agents to clean all 8 surrounding patches simultaneously.
*   **Smart Resource Management:** Implementation of "Nearest Charger" and "Nearest Disposal Zone" logic to minimize travel time.
*   **Kamikaze Mode:** A desperate state where agents prioritize task completion over survival when time is running out.


## Experimental Results & Hypotheses

The simulation's performance was evaluated through a series of controlled experiments. Each hypothesis was tested with multiple iterations to ensure statistical relevance.

### Base Model Evaluation
The base model relies on random walk and limited memory. Tests showed its high dependence on environmental factors:

*   **Hypothesis 1 (Agent Density):** *Does increasing the number of agents increase the cleaned area?*
    *   **Result:** **Confirmed.** With 5 agents, only 22.07% of trash was collected. Increasing to 15 agents raised the efficiency to **66.25%**.
*   **Hypothesis 2 (Environmental Complexity):** *Do obstacles significantly hinder cleaning efficiency?*
    *   **Result:** **Confirmed.** Increasing obstacles from 25 to 100 caused a drop in cleaned area from **45.25% to 32.87%**, as agents frequently got stuck in "pockets".
*   **Hypothesis 3 (Logistics):** *Does the number of chargers affect survival rates?*
    *   **Result:** **Confirmed.** Survival rates are low in the base model, but increased from **9% (1 charger) to 17% (5 chargers)**.

### Improved Model Evaluation
The improved model introduced strategic behaviors that drastically changed the outcomes:

*   **Hypothesis 4 (Spatial Memory):** *Does knowing the location of chargers and disposal zones from the start improve survival?*
    *   **Result:** **Confirmed.** Survival rates skyrocketed from **25% to 94%**, and the trash collected increased from **50.74% to 90%** compared to the base memory logic.
*   **Hypothesis 5 (Potential Fields):** *Does gradient-based movement optimize cleaning time?*
    *   **Result:** **Strongly Confirmed.** This was the most impactful improvement. The time to reach 100% cleanliness dropped from **10,000 ticks (random walk) to just 591.6 ticks** using Potential Fields.
*   **Hypothesis 6 (Quality vs. Quantity):** *Can a few "Powerful" agents outperform many "Common" agents?*
    *   **Result:** **Confirmed.** 5 "Powerful" agents (with Area Cleaning and 30-unit capacity) achieved **99.94%** efficiency, nearly matching the performance of 10 "Common" agents (15-unit capacity), proving that individual capabilities can compensate for lower numbers.

### Comparative Summary Table

| Metric | Base Model (Avg) | Improved Model (Avg) | Improvement |
| :--- | :---: | :---: | :---: |
| **Cleaning Efficiency** | ~40-60% | **100%** | **+40%** |
| **Survival Rate** | ~13% | **94%** | **+623%** |
| **Avg. Ticks to Finish** | >10,000 | **~591** | **94% Faster** |
