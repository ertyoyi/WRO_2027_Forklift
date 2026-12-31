

https://github.com/user-attachments/assets/1733fd86-02bc-4bda-858e-ec7bdaa90d56



https://github.com/user-attachments/assets/10d17a21-6be7-4f14-a781-e7be48e9019f

# [Team Name] — WRO 2027 Autonomous Vehicle for Future Engineers

Hey! It's me, the creator of this repository. Here, we'll document the real challenges we face while participating in and building our model for WRO 2027.

---

# Table of Contents

1. [Introduction](#1-introduction)
   - [1.1 The Team](#11-the-team)
   - [1.2 Vision](#12-vision)
2. [Project Planning](#2-project-planning)
   - [2.1 Core Constraints](#21-core-constraints)
   - [2.2 Decision](#22-decision)
3. [Digital Simulation](#3-Digital-Simulation)
   - [3.1 First Rule Implimentation](#31-First-Rule-Implimentation)
   - [3.2 Random Crates and drop off](#32-Random-Crates-and-drop-off)
---

## 1. Introduction

We are team **[Team Name]**, competing in the WRO 2027 **Future Engineers** category. This is our first time competing in WRO.

### 1.1 The Team

<!-- {An Image Will Be Here} -->

| **Name of the Partner** | **Designation** | **Grade** | **Role in the Group** |
| :--- | :--- | :--- | :--- |
| **Adult Name** | **Coach** | N.A. | Guides strategy and competition rules, reviews safety and testing plans, and helps keep the team organized. |
| **Student Name** | **Partner 1** | 9 | Software, vision logic, digital simulation, and GitHub documentation. |
| **Student Name** | **Partner 2** | 9 | Mechanical chassis, wiring, power distribution, and physical assembly. |

### 1.2 Vision

As a first-time WRO team, our goal is to build a reliable, modular autonomous robot from scratch rather than relying on off-the-shelf kits. We want to understand every layer of our machine—from power safety and wiring to low-level motor control and onboard computer vision—so our design is easy to debug, improve, and document openly for other students.

---

## 2. Project Planning

Based on official clues about the upcoming WRO season theme, the next competition focuses on a **smart warehouse**—involving crates being picked up and dropped off in designated sectors or areas based on visual/environmental cues.

### 2.1 Core Constraints

**We faced several difficulties early on while figuring out how to plan and simulate the core smart warehouse concept under our constraints:**

- **Limited Component Library & Hardware Access:** We currently lack a ready-made library of robotics components (chassis parts, specialized sensors, mounts, and spare electronics) for rapid physical prototyping and testing.
- **Zero-Rupee Prep Phase:** No hardware or registration spending until the official **WRO India 2027** rules are released (January 15, 2027).
- **Limited Budget for Hardware, Software & Registration:** Our budget cannot be wasted on expensive or unnecessary parts; every rupee has to be justified before purchasing.
- **Allotting Budget for Registration:** Based on previous seasons' rules requiring **₹20,000 INR** for registration, setting aside that amount upfront has been a major challenge.

### 2.2 Decision

Because of the constraints listed above—especially our limited component library and zero-rupee prep phase—we decided to **build and test the robot digitally on a PC first** before purchasing any physical hardware.

By creating a lightweight browser-based simulation, we can test our smart warehouse logic, navigation rules, and crate-handling strategy directly on our computer without spending money or risking hardware damage early on.

---

## 3. Digital Simulation

We knew that we would be creating a website for the digital simulation, so we started with the basic rules and core simulation loop first.

### 3.1 First Rule Implimentation

We built our initial simulation around one core rule: **if there is a crate, the vehicle moves to that crate, picks it up, and drops it off in its designated sector.** 

![First Rule Implementation Simulation](./images/First%20Rule%20Implementation%20photo.png)

![First Rule Implementation Simulation](./videos/ScreenRecording2026-12-30185506.mp4)



This is a simple UI with options like **Auto Drive** and **Reset Floor** and the placement of crates and drop-off area were pre-placed where **orange boxes** represent crates and **green area** marks drop off area.





---

### 3.2 Random Crates and drop off
