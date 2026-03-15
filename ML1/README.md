## Machine Learning for Robot Kinematics

This repository contains the implementation of a machine learning project developed for the Machine Learning course of the MSc in Artificial Intelligence and Robotics at Sapienza University of Rome.

The goal of the project is to learn the forward kinematics of robotic manipulators using supervised learning methods.
Different machine learning models are trained to approximate the mapping between joint angles and end-effector position.

The project investigates how well machine learning models can approximate robot kinematics and how dataset size affects prediction accuracy.

---

### Problem Description

Forward kinematics describes the relationship between the joint configuration of a robot and the resulting position of the end-effector.

Given a vector of joint angles:

𝑞=(𝑞1,𝑞2,...,𝑞𝑛)

the goal is to predict the corresponding Cartesian coordinates of the end-effector:

(𝑥,𝑦)

Instead of computing the analytical solution, this project trains machine learning models to learn the kinematic mapping from data.

The experiments are performed on robotic arms with different numbers of degrees of freedom.

---

### Robots Studied

Three different robotic manipulators are considered:

#### r2 – 2 Degrees of Freedom

A planar robot arm with two joints.

Tasks performed:
- learn the forward kinematics
- estimate the Jacobian matrix
- evaluate prediction accuracy

#### r3 – 3 Degrees of Freedom

A robot with three joints.

Tasks performed:
- learn forward kinematics

- analyze generalization across different datasets

- compare machine learning models


#### r5 – 5 Degrees of Freedom

A higher dimensional robot arm.

Tasks performed:

- forward kinematics regression

- comparison between neural networks and kernel methods

- evaluation of dataset size effects

---

### ML Models

The following models were used in the experiments.

#### Neural Networks

Feed-forward neural networks are trained to approximate the nonlinear mapping between joint angles and Cartesian coordinates.

They are evaluated on:

- prediction accuracy

- generalization ability

- sensitivity to dataset size

#### Support Vector Regression (SVR)

Kernel-based regression is used as a baseline model.

SVR allows comparison between:

- neural networks

- classical machine learning methods

---


### Experiments

Several experiments were conducted to analyze the behavior of the models.

#### Dataset size analysis

Datasets of different sizes were used:

- 1k samples

- 100k samples

- 400k samples

This allows evaluating how the amount of training data influences model performance.


---

### Technologies Used

Python
NumPy
scikit-learn
Jupyter Notebook
Matplotlib

---

### Learning Objectives

This project focuses on:

- applying machine learning to robotic systems

- learning nonlinear kinematic mappings from data

- comparing neural networks and kernel-based regression

- understanding the effect of dataset size on model accuracy

- evaluating machine learning models for physical systems
