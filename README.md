# Bayesian Model of Gaze Direction Perception

This project was developed as part of the **Cognitive Robotics** coursework at **Queen Mary University of London** (MSc Artificial Intelligence program).

It implements a **Bayesian computational model** inspired by the study:

> Ricciardelli, P., Bayliss, A. P., & Driver, J. (2013). *Gaze perception, attention, and social cognition: Insights from Bayesian models*. Current Biology, 23(8), R341–R350.

---

## Project Overview

The goal of this project is to model how humans infer others’ gaze direction under perceptual uncertainty using a Bayesian approach.

- The model combines **prior beliefs** about gaze direction with **noisy sensory evidence** to infer the most likely direction of gaze.
- A **posterior distribution** is computed to represent the observer’s updated belief after observing uncertain input.
- This framework captures how humans integrate uncertain information when interpreting gaze direction.

---

## Implementation

- Implemented in Python using Jupyter Notebook: `EMS729P.ipynb`
- Uses **TensorFlow Probability** for probabilistic inference.
- Employs **Hamiltonian Monte Carlo (HMC)** sampling to estimate the posterior.
- Generates and visualizes simulated gaze perception data with added sensory noise.

---

## Academic Context

This work was completed as part of the **Cognitive Robotics** module (EMS729P)  
at **Queen Mary University of London**, MSc Artificial Intelligence program.

The project demonstrates the application of **Bayesian cognitive modeling**  
to simulate perceptual decision-making in gaze direction inference.

---

## Author

**Sarya Demir**  
MSc Artificial Intelligence — Queen Mary University of London  
GitHub: [@saryademir](https://github.com/saryademir)
